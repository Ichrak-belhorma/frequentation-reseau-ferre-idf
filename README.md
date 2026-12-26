# Fréquentation du réseau ferré francilien

Quelles gares d'Île-de-France sont les plus chargées, et qu'est-ce qui change le week-end ?

<!-- Quand le tableau de bord est prêt, enlève cette ligne et la suivante :
![Tableau de bord](images/dashboard.png) -->

Python · Pandas · SQL · Power BI

## Résultats

1. Quatre gares dominent : Saint-Lazare (21,4 millions de validations d'avril à juin), Gare du Nord (17,0 millions), Châtelet (13,6 millions) et Gare de Lyon (13,3 millions).
2. La fréquentation baisse le week-end : 7,27 millions de validations par jour en moyenne en semaine, 5,37 millions le samedi (-26 %) et 4,06 millions les dimanches et fériés (-44 %).
3. Les gares ne réagissent pas toutes pareil le samedi : La Défense perd 41 % de ses validations par rapport à la semaine, alors que Châtelet en gagne 11 %. C'est probablement lié aux bureaux d'un côté, aux commerces et aux loisirs de l'autre.

## Données

- **Source :** [Île-de-France Mobilités, validations par jour](https://data.iledefrance-mobilites.fr/explore/dataset/validations-reseau-ferre-nombre-validations-par-jour-2eme-trimestre/) (licence ODbL)
- **Période :** du 1er avril au 30 juin 2026
- **Taille :** 464 229 lignes
- **Limites :** on compte les validations à l'entrée, pas les voyageurs. Les sorties et les correspondances sans validation ne sont pas visibles.

## Méthode

1. `01_nettoyage.ipynb` : contrôle des données, regroupement par jour, gare et titre, ajout du type de jour
2. `02_analyse.ipynb` : requêtes SQL (SQLite) et graphiques
3. Tableau de bord Power BI

## Lancer le projet

1. Télécharger le CSV depuis la source et l'enregistrer sous `data/validations_2026_T2.csv`
2. Installer les outils et ouvrir les notebooks, dans l'ordre :

```bash
pip install -r requirements.txt
jupyter notebook
```
