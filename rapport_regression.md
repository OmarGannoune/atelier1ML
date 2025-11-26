# Atelier 1 – Régression  
**Machine Learning – FST Tanger**  
**2024/2025**

## Introduction
Ce rapport présente les différentes étapes de l’atelier portant sur :
- la régression linéaire simple,
- la régression linéaire multiple,
- la régression polynomiale.

Les outils utilisés : **Python, Pandas, Scikit‑Learn, Matplotlib**.

---

# Partie 1 – Exploration et Visualisation des Données

## 1. Exploration des datasets
Dans cette partie, nous explorons les jeux de données :
- *Experience vs Salary*  
- *Insurance*  
- *China GDP*

(Toutes les analyses seront visibles dans le notebook joint.)

## 2. Résumé statistique
Un résumé statistique est généré via `pandas.describe()`.  
Il permet d’interpréter :
- la moyenne,
- l’écart‑type,
- les min / max,
- la distribution générale.

## 3. Nuage de points : Expérience vs Salaire
Le graphe montre une relation linéaire positive entre les variables.

## 4. Scatter Matrix – Assurance
Une matrice de dispersion permet d'observer les corrélations entre les caractéristiques.

---

# Partie 2 – Régression Linéaire Simple (Experience / Salary)

- Entraînement du modèle avec `LinearRegression()`.
- Prédiction des valeurs du test set.
- Visualisation de la droite de régression.
- Évaluation avec MSE, RMSE et MAE.

---

# Partie 3 – Régression Multiple (Insurance Dataset)

- Analyse EDA  
- Sélection de 3 features importantes  
- Normalisation / Standardisation  
- Entraînement du modèle  
- Prédiction  
- Évaluation (MSE, RMSE, MAE)

---

# Partie 4 – Régression Polynomiale (China GDP)

- Modèle linéaire
- Modèle polynomial avec `PolynomialFeatures()`
- Visualisation comparée
- Évaluation des deux modèles

---

# Conclusion
Cet atelier permet de comprendre :
- comment manipuler des données en Machine Learning,
- comment entraîner différents modèles de régression,
- comment interpréter les performances à l’aide de métriques standard.

Toutes les étapes techniques, visualisations et résultats sont disponibles dans le notebook fourni.
