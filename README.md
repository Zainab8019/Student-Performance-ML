# Student Performance Analysis and Prediction

## Présentation du projet

Ce projet a été réalisé dans le cadre de notre Master en groupe de trois. Il consiste à analyser les performances des étudiants à partir du dataset *Student Performance* et à appliquer différentes méthodes de Machine Learning et de Deep Learning.

L'objectif est de mieux comprendre les facteurs liés à la réussite scolaire et de tester plusieurs modèles pour prédire les résultats des étudiants.

## Rapport du projet

Le rapport complet du projet est disponible ici :

[Consulter le rapport PDF](rapport/rapport_student_performance_KHALIL_ZAHID_BAALI.pdf)

## Dataset

Nous utilisons le dataset **Student Performance** provenant de l'UCI Machine Learning Repository.

- Source : https://archive.ics.uci.edu/dataset/320/student+performance
- Fichier utilisé : `student-mat.csv`
- Nombre d'observations : 395 étudiants.

## Travail réalisé

Le projet est organisé autour de plusieurs parties :

- **Analyse et préparation des données :** nettoyage, exploration et visualisation des données.
- **Réduction de dimensionnalité :** PCA, LDA et Isomap.
- **Sélection de variables :** identification des caractéristiques les plus liées à la réussite.
- **Apprentissage supervisé :** régression logistique, KNN, SVM, arbres de décision et Random Forest.
- **Apprentissage non supervisé :** K-Means, DBSCAN et Gaussian Mixture Models.
- **Deep Learning :** mise en place et évaluation d'un réseau de neurones artificiels (ANN).

## Organisation du projet

```text
Student-Performance-ML/
│
├── dataset/
│   └── student-mat.csv
│
├── notebooks/
│   ├── 01_Data_Preprocessing_EDA.ipynb
│   ├── 02_Dimensionality_Reduction.ipynb
│   ├── 03_Linear_Models.ipynb
│   ├── 04_SVM_Kernel_Methods.ipynb
│   ├── 05_Tree_Based_Models.ipynb
│   ├── 06_Model_Evaluation.ipynb
│   ├── 07_Clustering_Density_Estimation.ipynb
│   └── 08_Deep_Learning_ANN.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Répartition du travail

Le travail a été réparti entre les trois membres du groupe :

- **Zainab Zahid :** préparation des données, analyse exploratoire, réduction de dimensionnalité et sélection de variables.
- **Fatima Ezzahra Baali :** apprentissage supervisé et comparaison des modèles de classification.
- **Fatima Ezzahra Khalil :** clustering et réseaux de neurones artificiels.

## Installation et exécution

Pour récupérer le projet :

```bash
git clone https://github.com/Zainab8019/Student-Performance-ML.git
cd Student-Performance-ML
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

Ouvrir ensuite le dossier avec VS Code et exécuter les notebooks avec l'extension Jupyter.

## Méthodologie

Pour les expériences de classification, nous définissons une variable `Pass` :

- `Pass = 1` si la note finale `G3` est supérieure ou égale à 10.
- `Pass = 0` sinon.

Afin de réaliser une prédiction sans utiliser les notes intermédiaires, `G1`, `G2` et `G3` ne sont pas utilisées comme variables explicatives dans cette tâche.

Pour le clustering, les notes et la variable cible sont également exclues des données utilisées pour former les groupes.

Les performances des modèles sont étudiées à l'aide de différentes métriques, notamment Accuracy, Precision, Recall, F1-score et les matrices de confusion.

## Remarque

Ce projet est un travail académique. Les résultats obtenus dépendent du dataset utilisé et ne permettent pas nécessairement de généraliser les conclusions à tous les étudiants.
