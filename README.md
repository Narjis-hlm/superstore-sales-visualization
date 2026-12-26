# Analyse des ventes et des bénéfices — Sample Superstore

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TON_COMPTE/superstore-sales-visualization/blob/main/notebooks/Projet_visualisation.ipynb)

Projet de **visualisation de données** réalisé en équipe de trois à l'ENSMR (cycle ingénieur en Génie Informatique). Il analyse les ventes et la rentabilité d'une entreprise commerciale fictive afin d'identifier les produits, les régions et les périodes les plus performants.

**Démo interactive :** https://TON_COMPTE.github.io/superstore-sales-visualization/

## Problématique
Comment la visualisation des données permet-elle d'analyser les ventes et la rentabilité afin d'identifier les produits, les régions et les périodes les plus performants ?

## Jeu de données
Sample Superstore (9 994 lignes, 21 colonnes, 2014-2017), disponible sur Kaggle. Ce sont des données d'exemple d'une entreprise fictive : les résultats ne décrivent pas une entreprise réelle.

## Analyses réalisées
- Évolution des ventes par mois
- Ventes et bénéfices par catégorie et par sous-catégorie
- Comparaison des régions et carte des États-Unis
- Remises et bénéfices (nuage de points, boîtes à moustaches)
- Dashboard interactif avec filtres (année, région, catégorie, remise) et 7 KPI

## Principaux constats
- Ventes totales : 2 297 201 $, bénéfice total : 286 397 $, marge globale : 12,47 %.
- Technology est la catégorie la plus performante ; Furniture a une marge de seulement 2,49 %, contre 17,04 % pour Office Supplies.
- West a la meilleure marge (14,94 %), Central la plus faible (7,92 %) avec une remise moyenne de 24,04 % contre 10,93 % pour West.
- 10 États sur 49 sont déficitaires (perte cumulée d'environ 98 247 $), dont Texas (-25 729 $).
- Les remises élevées sont associées à des pertes (une corrélation, pas une preuve de causalité).

## Structure du dépôt
├── data/Sample-Superstore.csv Jeu de données
├── notebooks/Projet_visualisation.ipynb Notebook d'analyse et dashboard
├── docs/index.html Page web des graphiques interactifs
└── requirements.txt Bibliothèques Python utilisées

## Équipe
- [Narjis HLIMI](https://github.com/TON_COMPTE) — régions, carte, dashboard
- [Zineb NOM](LIEN_GITHUB) — préparation des données, KPI, évolution des ventes
- [Houda NOM](LIEN_GITHUB) — catégories, remises, sous-catégories

## Technologies
Python, pandas, Matplotlib, Seaborn, Plotly, ipywidgets, Google Colab.

## Exécuter le projet
Clique sur le badge « Open In Colab », puis **Exécution → Tout exécuter**. Le fichier CSV est téléchargé automatiquement depuis ce dépôt.
