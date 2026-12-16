# Student Performance Analysis and Prediction Using ML and Deep Learning

Projet académique en groupe de trois : analyse des performances des étudiants avec des méthodes supervisées, non supervisées et un réseau de neurones.

## Dataset

Source : UCI Machine Learning Repository — Student Performance  
https://archive.ics.uci.edu/dataset/320/student+performance

Pour commencer, téléchargez `student-mat.csv` et placez-le dans le dossier `dataset/`. Le fichier n'est pas inclus dans ce dépôt ZIP.

## Problématique

- Classification : prédire la réussite (`Pass = 1` si `G3 >= 10`, sinon `0`).
- Régression : prédire la note finale `G3`.
- Clustering : identifier des profils d'étudiants sans utiliser la cible comme entrée.
- Deep Learning : comparer un MLP/ANN aux modèles classiques.

**Attention à la fuite de données :** pour prédire la réussite à partir des caractéristiques initiales, ne pas utiliser `G1` et `G2` comme variables explicatives. `G3` est la cible. Pour le clustering, exclure également les notes et la cible.

## Structure

```text
Student-Performance-ML/
├── dataset/                 # student-mat.csv
├── notebooks/               # notebooks organisés par thème
├── results/
│   ├── supervised/
│   ├── unsupervised/
│   └── deep_learning/
├── reports/                 # rapport final
├── src/                     # scripts Python partagés 
├── README.md
├── requirements.txt
└── .gitignore
```

## Répartition du travail

- **Zainab Zahid** : préparation des données, EDA, PCA/LDA/Isomap et sélection de variables.
- **Fatima Ezzahra Baali** : modèles supervisés — régression/logistic regression, KNN, SVM et noyaux, arbres, Random Forest, évaluation.
- **Fatima Ezzahra Khalil** : clustering — K-Means, DBSCAN, GMM/EM — et Deep Learning — MLP/ANN, régularisation et optimisation.



## Installation

Python 3.11 ou 3.12 conseillé.

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Ouvrir les notebooks :

```bash
jupyter notebook
```

Exécuter les notebooks depuis le dossier `notebooks/`. Les chemins relatifs supposent cette organisation.

## GitHub — workflow de groupe

Le propriétaire du dépôt ajoute les deux autres membres comme collaborateurs.

Branches proposées :
- `feature/zainab-data-analysis`
- `feature/fatib-supervised`
- `feature/fatik-unsupervised-deep-learning`

Chaque membre travaille dans sa branche et pousse ses propres notebooks :

```bash
git checkout -b feature/nom-de-branche
git add notebooks/nom_du_notebook.ipynb
git commit -m "Add notebook for ..."
git push -u origin feature/nom-de-branche
```

Ensuite, ouvrir une Pull Request vers `main`, faire une vérification, puis fusionner. Évitez de modifier le même notebook à plusieurs. Récupérez régulièrement la branche principale :

```bash
git checkout main
git pull origin main
```

## Méthodologie et bonnes pratiques

- Utiliser un `random_state` identique pour les comparaisons.
- Ajuster le preprocessing uniquement sur les données d'entraînement dans les expériences supervisées (utiliser `Pipeline`).
- Rapporter plusieurs métriques, pas uniquement l'accuracy : precision, recall, F1 et matrice de confusion.
- Pour la régression : MAE, RMSE et R².
- Interpréter les résultats et mentionner les limites du dataset (taille, variables déclaratives, généralisation).
- Ne pas conclure qu'un modèle est meilleur sur la base d'une seule petite partition : une validation croisée peut compléter l'analyse.

## Notebooks

1. `01_Data_Preprocessing_EDA.ipynb`
2. `02_Dimensionality_Reduction.ipynb`
3. `03_Linear_Models.ipynb`
4. `04_SVM_Kernel_Methods.ipynb`
5. `05_Tree_Based_Models.ipynb`
6. `06_Model_Evaluation.ipynb`
7. `07_Clustering_Density_Estimation.ipynb`
8. `08_Deep_Learning_ANN.ipynb`
9. `09_Autoencoder_Optional.ipynb` 
