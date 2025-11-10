# Analyse des Données Iris avec Pandas et Seaborn

## Description

Ce projet est un notebook Jupyter qui démontre l'analyse exploratoire de données (EDA) sur le dataset Iris, un ensemble de données classique en apprentissage automatique. Le notebook charge les données, les explore, calcule des statistiques de base, effectue des regroupements, et crée des visualisations attractives avec Seaborn pour identifier des patterns et des insights.

### Objectifs

- Charger et nettoyer les données
- Calculer des statistiques descriptives
- Regrouper les données par catégorie (espèces d'iris) et calculer des moyennes
- Créer des visualisations pour illustrer les tendances, distributions et relations entre variables
- Identifier des patterns intéressants, comme les distinctions entre espèces

Le dataset Iris contient 150 observations de fleurs d'iris avec 4 caractéristiques numériques (longueur/largeur des sépales et pétales) et une variable catégorielle (espèce : Setosa, Versicolor, Virginica).

## Prérequis

- Python 3.x
- Bibliothèques requises :
  - pandas
  - matplotlib
  - seaborn

Installez-les via pip :

```bash
pip install pandas matplotlib seaborn
```

## Comment Exécuter

1. Clonez ou téléchargez le repository
2. Ouvrez le notebook `Analyzing Data.ipynb` avec Jupyter Notebook ou Jupyter Lab :
   ```bash
   jupyter notebook "Analyzing Data.ipynb"
   ```
3. Exécutez les cellules séquentiellement (Shift + Enter)

Le notebook charge les données directement depuis une URL publique (UCI Machine Learning Repository), donc aucune donnée locale n'est nécessaire.

## Contenu du Notebook

### Tâche 1 : Chargement et Exploration

- Chargement des données CSV
- Renommage des colonnes
- Affichage des premières lignes, forme, types de données, valeurs manquantes et duplicatas
- Statistiques descriptives avec `describe()`

### Tâche 2 : Analyse de Base

- Regroupement par espèce et calcul des moyennes (ex. : longueur des sépales)
- Identification de patterns : hiérarchie de taille entre espèces (Setosa < Versicolor < Virginica), corrélations positives entre dimensions, variabilité intra-espèce

### Tâche 3 : Visualisations

Quatre types de graphiques avec Seaborn pour une esthétique professionnelle :

1. **Graphique Linéaire** : Simulation de tendance temporelle en triant les données (évolution de la longueur des sépales)
2. **Graphique à Barres** : Comparaison de la longueur moyenne des pétales par espèce
3. **Histogramme** : Distribution de la longueur des sépales (bimodale due aux espèces)
4. **Nuage de Points** : Relation entre longueur des sépales et pétales, coloré par espèce (clusters distincts)

Chaque visualisation inclut un titre, des labels, une légende, et une interprétation textuelle.

## Insights Principaux

- Les espèces se distinguent clairement par taille : Setosa petites et homogènes, Virginica grandes et variables
- Fortes corrélations entre longueurs de pétales/sépales, idéales pour la classification ML
- Le dataset est propre (aucune valeur manquante), mais adapté pour des extensions comme le clustering ou la prédiction

## Améliorations Possibles

- Ajouter des modèles ML (ex. : KMeans pour clustering)
- Intégrer d'autres datasets pour comparaison
- Utiliser Streamlit pour une app interactive

## Contact

Pour toute question, contactez-moi par mail : **febon.s.daniel01@gmail.com**

---

*Projet réalisé dans le cadre de l'apprentissage de l'analyse de données avec Python*
