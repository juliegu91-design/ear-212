Analyse du marché des micro-entreprises en Île-de-France
Objectif

Ce projet consiste à analyser le marché et la viabilité des micro-entreprises en Île-de-France sur les cinq dernières années disponibles.

Il vise à :

Analyser les créations et cessations d'entreprises.
Étudier la répartition sectorielle et géographique.
Calculer les taux de survie à 1, 3 et 5 ans.
Comparer des modèles de Machine Learning.
Identifier les secteurs et territoires présentant les meilleures opportunités.
Construire un score d'opportunité économique sur 100.
Produire des visualisations interactives avec Plotly.

Les analyses utilisent des données publiques issues de sources institutionnelles, notamment INSEE, SIRENE, BODACC, URSSAF et data.gouv.fr.

Installation

Le projet est développé sous Google Colab.

Les bibliothèques nécessaires sont installées directement dans le notebook.

Pour une exécution dans un environnement Python local, installer les dépendances avec :

bash
pip install -r requirements.txt

Lancement
Télécharger le notebook .ipynb.
Ouvrir Google Colab : https://colab.research.google.com/
Importer le notebook.
Exécuter les cellules dans l'ordre.
Architecture
Analyse_Micro_Entreprises_IDF.ipynb : notebook principal contenant la collecte, le traitement, les analyses, les modèles prédictifs et les visualisations.
README.md : documentation du projet.
requirements.txt : dépendances Python.
captures_ecran/ : illustrations des résultats.
Tests

Les contrôles portent notamment sur :

La disponibilité des sources.
La qualité des données collectées.
Les doublons et valeurs manquantes.
La cohérence des dates et des identifiants.
La cohérence des résultats statistiques.
Choix et limites

Les résultats dépendent de la disponibilité et de la qualité des données publiques.

Les données relatives au statut de micro-entrepreneur ne sont pas nécessairement identifiables dans toutes les sources.

Les taux de survie sont calculés uniquement lorsque les données historiques permettent un suivi fiable.

Les résultats prédictifs ne constituent pas une garantie de réussite économique.

Utilisation de l'IA

L'intelligence artificielle a été utilisée comme assistance au développement du projet, notamment pour :

La programmation Python.
La collecte et le traitement des données.
La conception des modèles de Machine Learning.
La création des visualisations.
La correction et l'amélioration du code.

Les résultats doivent provenir exclusivement des données réellement collectées et validées.

Captures d'écran

Les captures des analyses, graphiques interactifs et résultats seront ajoutées dans le dossier captures_ecran/.
