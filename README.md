Prédiction des résultats du circuit ATP par apprentissage statistique

Présentation

Ce projet implémente un modèle de classification destiné à la prévision des issues de matchs de tennis professionnels (circuit ATP). L'approche repose sur la transformation de données historiques en indicateurs de performance dynamiques, permettant de modéliser le rapport de force entre deux joueurs au moment de la confrontation.

Le moteur de calcul privilégie les trajectoires de performance récentes et les statistiques de confrontations directes plutôt que le seul classement officiel ATP.

Méthodologie et ingénierie des variables

Le pipeline de données repose sur l'extraction de variables structurantes et le calcul d'indicateurs spécifiques :

Calcul de score ELO dynamique : Implémentation d'un algorithme de notation ELO mis à jour de manière itérative. Ce système permet de quantifier la forme réelle d'un joueur en pondérant chaque victoire par le niveau relatif de l'opposition.

Analyse Head-to-Head (H2H) : Intégration de l'historique des confrontations directes afin de capturer les éventuels avantages tactiques ou psychologiques propres à chaque duel.

Modélisation par Forêts Aléatoires (Random Forest) : Utilisation d'un classifieur composé de 300 arbres de décision. Cet algorithme permet de traiter les interactions non-linéaires entre les variables, telles que l'influence de la surface sur l'avantage lié au classement.

Régularisation et généralisation : Optimisation des hyperparamètres (notamment via min_samples_leaf) pour limiter le risque de sur-apprentissage et garantir la stabilité des prédictions sur les données hors-échantillon.

Source des données

Le projet utilise les jeux de données ouverts fournis par Jeff Sackmann (dépôt tennis_atp). Le script traite un historique de 10 ans (2013-2023), incluant une phase de nettoyage des données manquantes et un tri chronologique strict.

Outils et bibliothèques

Langage : Python 3.10+

Traitement de données : Pandas, NumPy

Machine Learning : Scikit-Learn

Visualisation : Matplotlib, Seaborn

Résultats et évaluation

Le modèle présente une exactitude (Accuracy) d'environ 65% sur l'ensemble de test.

L'analyse de l'importance des variables (Feature Importance) indique que le différentiel de score ELO constitue le prédicteur le plus significatif, confirmant l'intérêt des indicateurs dynamiques par rapport aux mesures de classement statiques.

Installation et exécution

# Récupération du dépôt
git clone [https://github.com/votre-username/tennis-prediction-ml.git](https://github.com/votre-username/tennis-prediction-ml.git)

# Installation des dépendances
pip install -r requirements.txt

# Exécution du script principal
python tennis_prediction_project.py


Développé par Elliot Gaudaire.