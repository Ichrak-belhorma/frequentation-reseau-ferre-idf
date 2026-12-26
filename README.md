# Fréquentation du réseau ferré francilien

Quelles gares d'Île-de-France sont les plus chargées, et qu'est-ce qui change le week-end ?

<!-- Quand le tableau de bord est prêt, enlève cette ligne et la suivante :
![Tableau de bord](images/dashboard.png) -->

**Projet en cours.** Python · Pandas · SQL · Power BI

## Résultats

- À compléter : conclusion 1, avec un chiffre
- À compléter : conclusion 2, avec un chiffre
- À compléter : conclusion 3, avec un chiffre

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
