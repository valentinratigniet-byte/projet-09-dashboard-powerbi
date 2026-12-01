# Projet 09 — Dashboard exécutif Power BI

[![CI](https://github.com/valentinratigniet-byte/projet-09-dashboard-powerbi/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinratigniet-byte/projet-09-dashboard-powerbi/actions/workflows/ci.yml)

> **Une seule vue fiable de la performance commerciale.** Modèle en étoile propre,
> mesures DAX (YoY, cumuls, moyennes glissantes), drill-down et sécurité au niveau
> des lignes (RLS) — construit sur les données du
> [Projet 07](https://github.com/valentinratigniet-byte/projet-07-base-ecommerce).
>
> Ce repo contient **tout le travail de données et de conception** (modèle, DAX,
> maquette, RLS) + les données prêtes à importer. Le fichier `.pbix` s'assemble
> dans Power BI Desktop en suivant le guide ci-dessous.

🗺️ **[Schéma du dépôt (GitDiagram)](https://gitdiagram.com/valentinratigniet-byte/projet-09-dashboard-powerbi)** : vue d'ensemble générée automatiquement à partir du code.

## 📸 Aperçu

**Page 1 — Vue d'ensemble**
![Dashboard ventes — vue d'ensemble](outputs/page1-vue-ensemble.png)

**Page 2 — Détail produit**
![Dashboard ventes — détail produit](outputs/page2-detail.png)

## 🧱 Modèle en étoile

```mermaid
flowchart TD
    DIMC["dim_customer"] --- FACT((("fct_sales")))
    DIMP["dim_product"] --- FACT
    DIMD["dim_date<br/>table de dates"] --- FACT
    FACT --> BI["Power BI<br/>17 mesures DAX, RLS"]

    style FACT fill:#137A8B,color:#fff
    style BI fill:#E4A93C,color:#1a1a1a
```

## 🧭 Méthodologie : la démarche, étape par étape

**1. Partir de ce que la direction regarde en 5 secondes.** Avant d'ouvrir Power BI : 5 KPI (CA, croissance sur un
an, commandes, panier moyen, taux de récurrence), chacun avec la question à laquelle il répond, et une maquette des
2 pages ([docs/kpi-maquette.md](docs/kpi-maquette.md)). Le rapport se construit à partir de la maquette, pas
l'inverse.

**2. Préparer le modèle dans la base, pas dans Power BI.** Des vues SQL (`sql/star_schema.sql`) exposent un modèle en
étoile : 1 table de faits au grain de la ligne de commande et 3 dimensions dénormalisées. Power BI reçoit des tables
déjà propres ; les relations sont simples (1 → plusieurs, filtre à sens unique), sans ambiguïté.

**3. Contrôler les données avant de les visualiser.** 18 contrôles automatiques sur les 4 fichiers exportés
(doublons, orphelins, montants incohérents, pays hors référentiel), rejoués par la CI. Aucune anomalie, et c'est dit
tel quel : le jeu est généré, il n'y a pas d'incident à inventer. Un piège est quand même signalé : la jointure
stricte produit → catégorie ferait disparaître un produit sans catégorie.

**4. Définir les mesures avant les visuels.** Le CA du tableau de bord est le **CA validé** (commandes payées,
expédiées ou livrées). `dim_date` est marquée comme table de dates, sans quoi les calculs sur un an ou depuis le début
de l'année sont faux. `DIVIDE` remplace `/` partout pour gérer la division par zéro. Les 17 mesures sont commentées
dans [dax/measures.md](dax/measures.md).

**5. Raconter du général au détail.** Page 1 pour la direction (cartes KPI, tendance, catégories, pays), page 2 pour
creuser (catégorie → produit), reliées par drillthrough. Une seule couleur d'accent, des titres qui disent ce qu'il
faut retenir.

**6. Sécuriser selon le lecteur.** La RLS existe en deux versions : un rôle par pays (statique), puis un rôle unique
qui lit le pays de l'utilisateur connecté (`USERPRINCIPALNAME`), plus simple à maintenir quand les pays se multiplient.

**Ce que j'ai écarté et pourquoi :** un modèle « une grande table » (plus simple au début, mais il rend les calculs sur
plusieurs dimensions ambigus), les relations bidirectionnelles (elles créent des chemins de filtre imprévisibles), un
tableau de bord avec tous les indicateurs disponibles (la direction en lit 5).

## 🔬 Qualité des données (mesurée)

Données synthétiques (Faker, seed du [Projet 07](https://github.com/valentinratigniet-byte/projet-07-base-ecommerce))
exposées via les vues étoile de `sql/star_schema.sql` — 18 contrôles rejoués à chaque push par la CI (`tests/check_csv.py`)
directement sur les 4 CSV exportés (5 000 clients, 2 000 produits, 731 jours,
120 089 lignes de vente) :

| Contrôle | Résultat mesuré |
|---|---:|
| Doublons de clé (`customer_key`, `product_key`, `sku`, `email`) | 0 partout |
| `fct_sales` — orphelins vers `dim_customer` / `dim_product` / `dim_date` | 0 / 0 / 0 |
| `fct_sales` — doublons de ligne (toutes colonnes identiques) | 0 |
| `price` / `quantity` / `unit_price` ≤ 0 | 0 |
| `line_amount` ≠ `quantity × unit_price` (écart > 0,01) | 0 |
| `unit_price` de la vente ≠ `price` catalogue du produit | 0 |
| `country` hors référentiel ISO (`country_names`) | 0 sur 5 000 |

**Résultat : aucune anomalie.** Normal et honnête à dire tel quel — contrairement
au [Projet 01](https://github.com/valentinratigniet-byte/projet-01-analyse-ventes-ecommerce)
(données réelles Kaggle, imparfaites par nature), ce jeu est généré puis exposé
via des vues SQL qui imposent déjà l'intégrité référentielle : un audit qui ne
trouve rien confirme que la génération + les vues font leur travail, il n'y a
pas d'incident à inventer pour remplir un tableau.

**Un choix de conception à connaître (pas un bug)** : `dim_product`
(`sql/star_schema.sql`) relie `product` à `category` avec un `JOIN` **strict**
(pas de `LEFT JOIN`) — un produit sans catégorie valide disparaîtrait
silencieusement de la dimension, et donc de tout le modèle en étoile, au lieu
de tomber sur un `'unknown'` comme le fait le Projet 01. Vérifié sur la base
actuelle : les 2 000 produits ont tous une `category_id` valide (0 orphelin),
donc aucun impact aujourd'hui — mais c'est un piège silencieux à corriger
(`LEFT JOIN` + `COALESCE`) avant de brancher une vraie source moins propre.

## 📦 Contenu du repo

```
projet-09-dashboard-powerbi/
├── README.md
├── sql/
│   └── star_schema.sql       ← vues dim_/fct_ (marts) sur la base du projet 07
├── data/                     ← export CSV prêt pour Power BI (pas besoin de Docker)
│   ├── dim_customer.csv       (5 000 lignes)
│   ├── dim_product.csv        (2 000 lignes)
│   ├── dim_date.csv           (731 jours)
│   └── fct_sales.csv          (120 089 lignes)
├── dax/
│   └── measures.md           ← bibliothèque de mesures DAX commentées
└── docs/
    ├── modele.md             ← schéma en étoile + relations à créer
    ├── kpi-maquette.md       ← KPIs exécutifs + maquette des 2 pages
    ├── rls.md                ← sécurité au niveau des lignes
    └── data-dictionary.md    ← dictionnaire de données (généré depuis le .pbix)
```

## 🛠️ Construire le dashboard (Power BI Desktop)

1. **Importer les données** — *Accueil → Obtenir des données → Texte/CSV* → charger
   les 4 fichiers de `data/`.
   *(Alternative « live » : connecteur PostgreSQL sur `localhost:5433`, base
   `ecommerce`, et importer les vues `dim_*` / `fct_sales`.)*
2. **Créer les relations** — voir [docs/modele.md](docs/modele.md) (3 relations
   1 → *, filtre à sens unique).
3. **Marquer `dim_date`** comme table de dates (colonne `date`).
4. **Ajouter les mesures** — copier depuis [dax/measures.md](dax/measures.md) dans
   une table `_Mesures`.
5. **Construire les pages** — suivre [docs/kpi-maquette.md](docs/kpi-maquette.md)
   (vue d'ensemble + détail, drill-down, drillthrough).
6. **Configurer la RLS** — [docs/rls.md](docs/rls.md), puis *Publier* sur Power BI
   Service.
7. **Ajouter au repo** le `.pbix` final + captures dans `outputs/`.

## 🌟 Ce que le projet démontre

- **Modélisation** : étoile sans ambiguïté (1 faits + 3 dimensions dénormalisées).
- **DAX** : time intelligence correcte (YoY, YTD, MoM, moyenne glissante), ratios,
  classements — voir la bibliothèque commentée.
- **Storytelling** : KPIs hiérarchisés, titres-phrases, une couleur d'accent.
- **Gouvernance** : RLS statique et dynamique (`USERPRINCIPALNAME`).

## 🔄 Régénérer les données

Si tu modifies la base du projet 07 :

```bash
# base 07 lancée (docker compose up -d + python seed/seed.py)
docker exec -i p07_ecommerce_db psql -U portfolio -d ecommerce < sql/star_schema.sql
for v in dim_customer dim_product dim_date fct_sales; do
  docker exec p07_ecommerce_db psql -U portfolio -d ecommerce \
    -c "COPY (SELECT * FROM $v) TO STDOUT WITH CSV HEADER" > data/$v.csv
done
```

---

*Projet 09 du [Portfolio Data](https://github.com/valentinratigniet-byte). Consomme le modèle en étoile issu du Projet 07.
Prochaine brique : Projet 10 — pipeline ELT qui automatise cette chaîne
PostgreSQL → Power BI.*
