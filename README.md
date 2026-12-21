# Scoring bancaire et ciblage marketing

## 1. Présentation du projet

Ce projet porte sur l'analyse des données bancaires et la construction d'un modèle de scoring d'appétence destiné à améliorer le ciblage des campagnes marketing.

L'étude s'appuie sur les caractéristiques des clients, leur situation financière et leur historique de contact afin d'identifier ceux qui présentent la plus forte probabilité de souscrire à un dépôt à terme (DAT).

Le travail est organisé en deux parties complémentaires : une analyse exploratoire des données, suivie d'une phase de modélisation et d'évaluation de plusieurs algorithmes de Machine Learning.

## 2. Problématique

**Comment exploiter les données bancaires et les techniques de Machine Learning pour identifier les clients les plus susceptibles de souscrire à un dépôt à terme et optimiser les campagnes marketing ?**

L'objectif est de construire un score d'appétence permettant de hiérarchiser les clients selon leur probabilité de souscription et d'aider les équipes marketing à mieux orienter leurs efforts de prospection.

## 3. Présentation des données

Le projet utilise le jeu de données `bank.csv`, qui contient des informations relatives aux clients d'une banque et aux campagnes de commercialisation de dépôts à terme.

La variable cible est `y` :
- `yes` : le client a souscrit à un dépôt à terme ;
- `no` : le client n'a pas souscrit.

Les variables explicatives couvrent notamment :

- **Caractéristiques sociodémographiques :** âge, profession, situation matrimoniale et niveau d'éducation ;
- **Situation financière :** solde bancaire, crédit immobilier et prêt personnel ;
- **Informations de contact :** canal de communication, mois de contact et nombre de contacts ;
- **Historique marketing :** campagnes précédentes et résultats des contacts antérieurs.

Le jeu de données comporte 4 521 observations, dont 521 souscriptions positives, soit environ 11,5 % de la population étudiée.

Cette répartition met en évidence un déséquilibre entre les deux classes, qui constitue un enjeu important pour la modélisation.

## 4. Démarche méthodologique

### Partie 1 – Analyse exploratoire des données (EDA)

Cette première étape vise à comprendre les données et à identifier les facteurs susceptibles d'influencer la souscription.

Les principales analyses réalisées sont :

- Exploration de la structure et de la qualité des données ;
- Analyse du déséquilibre de la variable cible ;
- Étude du taux de souscription selon les tranches d'âge et les catégories socioprofessionnelles ;
- Analyse de la relation entre le solde bancaire et la souscription ;
- Étude de l'influence des crédits, du canal de contact et de la saisonnalité ;
- Analyse de l'historique des campagnes marketing ;
- Étude de l'impact du nombre de contacts sur le taux de conversion ;
- Analyse des distributions, des corrélations et des modalités inconnues.

Cette analyse permet également de formuler des hypothèses métier et d'identifier des variables pertinentes pour la phase de modélisation.

### Partie 2 – Modélisation Machine Learning

La deuxième partie consiste à construire et comparer plusieurs modèles de classification afin de prédire la probabilité de souscription.

#### 4.2.1 Préparation des données

Les principales opérations réalisées sont :

- Ingénierie de variables à partir des résultats de l'EDA ;
- Création de variables telles que `surcontacte`, `has_previous`, `balance_neg` et `pdays_flag` ;
- Traitement des valeurs manquantes par imputation ;
- Encodage des variables catégorielles avec One-Hot Encoding ;
- Transformation et standardisation des variables numériques pour la régression logistique ;
- Partition stratifiée des données en ensembles d'entraînement (80 %) et de test (20 %).

Une attention particulière est accordée à la prévention de la fuite de données (*data leakage*). La variable `duration` est notamment exclue, car elle correspond à la durée de l'appel et n'est connue qu'après le contact avec le client.

#### 4.2.2 Construction et comparaison des modèles

Quatre algorithmes sont étudiés :

- Régression logistique ;
- Random Forest ;
- XGBoost ;
- LightGBM.

L'optimisation des hyperparamètres est effectuée avec `GridSearchCV` et une validation croisée stratifiée à cinq plis.

Une régularisation est appliquée afin de limiter le surapprentissage et d'améliorer la capacité de généralisation des modèles.

#### 4.2.3 Évaluation des performances

Les modèles sont comparés à l'aide de plusieurs métriques :

- Accuracy ;
- Precision ;
- Recall ;
- F1-score ;
- AUC-ROC ;
- PR-AUC (*Average Precision*).

Compte tenu du déséquilibre des classes, la PR-AUC est retenue comme métrique principale pour l'optimisation et la sélection du modèle.

#### 4.2.4 Optimisation du seuil de décision

Au-delà du seuil classique de 0,5, une analyse du seuil de décision est réalisée à l'aide du score F-beta, avec β = 2.

Ce choix accorde davantage d'importance au rappel afin de limiter le nombre de souscripteurs potentiels qui ne seraient pas détectés par le modèle.

#### 4.2.5 Interprétabilité et scoring

L'interprétabilité est étudiée à l'aide de SHAP afin d'identifier les variables qui contribuent le plus aux prédictions.

Enfin, le modèle retenu est appliqué à l'ensemble des clients pour générer deux nouvelles variables :

- `score_appetence` : probabilité estimée de souscription ;
- `cible_prioritaire` : indicateur permettant d'identifier les clients prioritaires selon le seuil retenu.

Le résultat est exporté dans un fichier `bank_scored.csv`, destiné à faciliter la priorisation des actions marketing.

## 5. Principaux enseignements

L'étude met en évidence plusieurs éléments importants :

- Le taux de souscription varie selon les caractéristiques sociodémographiques et financières des clients.
- L'historique des campagnes précédentes constitue une information utile pour apprécier l'appétence.
- La multiplication des appels peut entraîner une baisse de l'efficacité des campagnes.
- Le déséquilibre des classes impose de privilégier des métriques adaptées à la détection des souscripteurs.
- Le choix du seuil de décision doit tenir compte des objectifs opérationnels de la campagne.

L'analyse par déciles montre notamment qu'en ciblant les 30 % de clients ayant les scores les plus élevés, le modèle permet de retrouver environ 64 % des souscripteurs réels dans les résultats présentés.

## 6. Limites de l'étude

Les performances du modèle doivent être interprétées en tenant compte de plusieurs limites :

- Le déséquilibre de la variable cible rend la détection de la classe minoritaire plus difficile.
- La précision sur la classe des souscripteurs reste perfectible.
- Le choix du seuil de décision implique un compromis entre précision et rappel.
- Les résultats dépendent du jeu de données utilisé et ne garantissent pas les mêmes performances sur d'autres populations bancaires.

Le modèle constitue donc un outil d'aide à la décision et non un substitut à l'expertise des équipes marketing.

## 7. Technologies et bibliothèques utilisées

- **Python** : langage de programmation ;
- **Pandas et NumPy** : manipulation et traitement des données ;
- **Matplotlib et Plotly** : visualisation des données ;
- **Scikit-learn** : prétraitement, modélisation et évaluation ;
- **XGBoost et LightGBM** : algorithmes de gradient boosting ;
- **SHAP** : interprétabilité des modèles ;
- **Jupyter Notebook** : environnement de développement.

## 8. Structure du projet

```text
scoring-bancaire-ciblage-marketing/
│
├── scoring_bancaire_partie_1.ipynb
├── scoring_bancaire_partie_2.ipynb
├── data/
│   └── bank.csv
├── README.md
└── requirements.txt
```

## 9. Installation et exécution

### Cloner le dépôt

```bash
git clone https://github.com/Nafina19/scoring-bancaire-ciblage-marketing.git
```

### Installer les dépendances

```bash
pip install pandas numpy matplotlib plotly scikit-learn xgboost lightgbm shap joblib jupyter
```

### Lancer les notebooks

```bash
jupyter notebook
```

Exécuter les notebooks dans l'ordre :

1. `scoring_bancaire_partie_1.ipynb` : analyse exploratoire des données ;
2. `scoring_bancaire_partie_2.ipynb` : modélisation et scoring.

**Remarque :** le fichier `bank.csv` doit être placé dans le dossier `data/` pour respecter le chemin utilisé dans les notebooks. Les bibliothèques optionnelles peuvent être installées selon les modèles et analyses que l'on souhaite exécuter.

## 10. Auteur

**Nafissatou Gassama**

Étudiante en Master 2 Modélisation Statistique et Informatique (MSI) à l'Université Cheikh Anta Diop de Dakar (UCAD).

- GitHub : [Nafina19](https://github.com/Nafina19)
