# Smart Factory – Prédiction des pannes industrielles

## 1. Présentation du projet

Ce projet est réalisé dans le cadre du module **Python for AI – Master 1 ISA, Université de Tours**.

L'objectif est de développer un modèle de Machine Learning capable de détecter les risques de panne des machines industrielles à partir de leurs paramètres de fonctionnement, afin de faciliter la maintenance prédictive.

## 2. Jeu de données

Le projet utilise le dataset **AI4I 2020 Predictive Maintenance**, composé de 10 000 observations.

Les principales variables sont :

- Type de machine
- Température de l'air
- Température du processus
- Vitesse de rotation
- Couple mécanique
- Usure de l'outil

La variable cible est `Machine failure` :

- 0 : absence de panne (96,61 %)
- 1 : présence de panne (3,39 %)

Source : [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)

## 3. Méthodologie

Le projet suit les étapes suivantes :

1. Compréhension de la problématique.
2. Analyse exploratoire des données.
3. Étude des distributions et des corrélations.
4. Création de nouvelles variables (Feature Engineering).
5. Prétraitement et rééquilibrage des données.
6. Entraînement et comparaison des modèles.
7. Optimisation des hyperparamètres avec GridSearchCV.
8. Analyse de l'importance et sélection des variables.
9. Étude du seuil de décision.
10. Évaluation et interprétation des résultats.

## 4. Modèles utilisés

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)

## 5. Résultats

| Modèle | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 86,00 % | 18,26 % | 89,71 % | 30,35 % | 93,78 % |
| Decision Tree | 98,50 % | 79,69 % | 75,00 % | 77,27 % | 87,16 % |
| Random Forest | 99,10 % | 96,30 % | 76,47 % | 85,25 % | 97,31 % |
| KNN | 95,20 % | 37,72 % | 63,24 % | 47,25 % | 86,30 % |
| Random Forest optimisé (seuil 0,5) | 99,20 % | 94,83 % | 80,88 % | 87,30 % | 97,04 % |
| Random Forest optimisé (seuil 0,4) | 99,05 % | 87,69 % | 83,82 % | 85,71 % | 97,04 % |
| Random Forest (6 variables) | 99,05 % | 88,89 % | 82,35 % | 85,50 % | 97,14 % |

Random Forest optimisé présente un bon compromis entre la détection des pannes et la limitation des fausses alertes.

## 6. Technologies utilisées

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## 7. Exécution du projet

1. Ouvrir le notebook dans Google Colab.
2. Télécharger le dataset depuis la source indiquée.
3. Importer le fichier CSV dans l'environnement Colab.
4. Installer les bibliothèques nécessaires si besoin.
5. Exécuter les cellules du notebook dans l'ordre.

**Lien Google Colab :** (https://colab.research.google.com/drive/1YNKkjsV8ue-i3f4pK2qRzUMq7lD-iaaz?usp=sharing)

## 8. Limites et perspectives

- Validation du modèle sur des données industrielles réelles.
- Utilisation d'un ensemble de validation indépendant pour la sélection des variables et du seuil de décision.
- Étude des coûts associés aux fausses alertes et aux pannes non détectées.
- Intégration future dans un système de maintenance prédictive.

## 9. Auteur

- Douae BENTABET


**Formation :** Master 1 Intelligent Systems and Applications (ISA)

**Université :** Université de Tours

**Module :** Python for AI

**Année universitaire :** 2026–2027
