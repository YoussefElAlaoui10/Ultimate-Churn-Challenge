# 🏆 Ultimate Customer Churn Prediction Challenge

## 🎯 Aperçu du Projet

Ce dépôt contient l'ensemble des travaux réalisés dans le cadre de la compétition Kaggle **"Ultimate Customer Churn Prediction Challenge"**. L'objectif principal est de développer des modèles d'apprentissage automatique robustes pour prédire la probabilité qu'un client se désabonne (ou "churn") d'un service.

La prédiction précise du désabonnement est cruciale pour les entreprises, car elle permet de cibler proactivement les clients à risque avec des campagnes de rétention.

* **Lien vers la Compétition Kaggle :** [https://www.kaggle.com/competitions/ultimate-customer-churn-prediction-challenge/overview](https://www.kaggle.com/competitions/ultimate-customer-churn-prediction-challenge/overview)

## 📊 Jeu de Données

Le jeu de données se compose de deux fichiers (train.csv et test.csv) fournis par Kaggle. Il inclut une variété de caractéristiques décrivant les clients, leurs interactions avec le service, et leurs données démographiques.

* **Variable Cible :** `churn` (Binaire : 1 si le client se désabonne, 0 sinon).
* **Métriques d'Évaluation :** L'évaluation des soumissions se fera probablement sur l'**AUC (Area Under the ROC Curve)**, une métrique standard pour les problèmes de classification binaire déséquilibrée.

## 🛠️ Technologies et Dépendances

Ce projet est développé en Python et utilise les bibliothèques standards de la Data Science.

| Catégorie | Outils/Bibliothèques | Rôle |
| :--- | :--- | :--- |
| **Langage** | Python 3.x | Langage de programmation principal. |
| **Analyse & Manipulation** | Pandas, NumPy | Chargement, nettoyage et transformation des données. |
| **Modélisation** | Scikit-learn, XGBoost, LightGBM | Création, entraînement et évaluation des modèles. |
| **Visualisation** | Matplotlib, Seaborn | Exploration des données (EDA) et visualisation des résultats. |
| **Environnement** | google collab | Exploration interactive et prototypage. |

Toutes les dépendances nécessaires sont listées dans le fichier `requirements.txt`.
