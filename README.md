🏡 Où acheter un logement avec mon budget en Île-de-France ?
🎯 Objectif du projet

Ce projet a pour objectif d'aider les particuliers à identifier les communes d'Île-de-France dans lesquelles ils peuvent envisager l'achat d'un logement en fonction de leur budget, de la surface souhaitée et du type de bien recherché (appartement ou maison).

À partir des données des Demandes de Valeurs Foncières (DVF) de 2024, le projet permet de :

Collecter les données immobilières des huit départements d'Île-de-France.
Nettoyer et traiter les données pour ne conserver que les ventes de maisons et d'appartements.
Calculer le prix moyen et le prix médian au m² par commune et par type de logement.
Comparer les prix immobiliers entre les communes.
Identifier les communes correspondant aux critères budgétaires de l'utilisateur.
Visualiser les résultats sur une carte interactive.

L'objectif final est de proposer un outil d'aide à la décision pour orienter une recherche immobilière en fonction de son pouvoir d'achat.

⚙️ Installation
Prérequis
Python 3.9 ou supérieur.
Jupyter Notebook ou Google Colab.
Une connexion Internet pour télécharger les données DVF et les contours géographiques.
Installation des dépendances

Installer les bibliothèques nécessaires :

bash
pip install pandas numpy folium requests


Les principales bibliothèques utilisées sont :

pandas : manipulation, nettoyage et analyse des données.
numpy : opérations numériques.
folium : création de cartes interactives.
requests : récupération des données géographiques via une API.
json : manipulation des données GeoJSON.
🚀 Lancement

Le projet est actuellement développé sous forme de notebook Jupyter, compatible avec Google Colab.

Ouvrir le notebook du projet dans Jupyter Notebook ou Google Colab.
Exécuter les cellules dans l'ordre, de l'importation des bibliothèques jusqu'à la génération de la carte.
Définir les critères de recherche :
Budget disponible (en euros).
Surface minimale souhaitée (en m²).
Type de logement : appartement ou maison.
Consulter les communes accessibles et explorer la carte interactive générée.

Exemple de paramètres :

python
budget = 300000  # Budget en euros
surface_souhaitee = 50  # Surface en m²
type_bien = "Appartement"


Le programme calcule le prix maximal au m² acceptable selon le budget et la surface souhaitée, puis identifie les communes dont le prix moyen au m² respecte ce seuil.

🏗️ Architecture du projet

Le projet est organisé autour d'un notebook regroupant les différentes étapes de traitement et de visualisation.

Fichier / Étape	Rôle
notebook.ipynb	Notebook principal contenant l'ensemble du projet.
Importation des bibliothèques	Chargement des outils nécessaires à l'analyse.
Chargement des données DVF	Téléchargement des transactions immobilières des huit départements d'Île-de-France.
Nettoyage et traitement	Filtrage des ventes, gestion des doublons et calcul du prix au m².
Analyse statistique	Calcul des prix moyens et médians par commune et type de bien.
Récupération géographique	Téléchargement des contours des communes au format GeoJSON.
Filtrage utilisateur	Sélection des communes selon le budget, la surface et le type de logement.
Cartographie	Génération d'une carte interactive avec Folium.
🧪 Tests et vérifications

Le projet ne dispose pas encore d'une suite de tests automatisés avec pytest.

Plusieurs vérifications sont néanmoins réalisées au cours du traitement :

Vérification du téléchargement des données pour chaque département.
Contrôle du nombre de lignes chargées.
Vérification de la présence des informations essentielles (prix, surface, commune).
Filtrage des valeurs aberrantes de prix au m² (inférieures à 500 €/m² ou supérieures à 30 000 €/m²).
Vérification du nombre de communes correspondant aux critères de recherche.
Contrôle de la génération de la carte et de l'affichage des informations géographiques.

Des tests automatisés pourraient être ajoutés ultérieurement pour vérifier les fonctions de nettoyage, de calcul des prix au m² et de filtrage des communes.

⚖️ Choix méthodologiques et limites
Choix méthodologiques

1. Utilisation des données DVF 2024

Les données DVF constituent une source publique permettant d'analyser les transactions immobilières réellement enregistrées.

2. Sélection des transactions

Seules les mutations de type « Vente » concernant les appartements et les maisons sont conservées.

3. Gestion des doubles comptages

Les transactions sont regroupées par identifiant de mutation (id_mutation), commune et type de bien afin de limiter les doubles comptages liés aux parcelles ou dépendances associées à une même vente.

La valeur foncière est conservée une seule fois et les surfaces bâties sont additionnées.

4. Calcul du prix au m²

Le prix au m² est calculé pour chaque mutation :

Prix au m² = Valeur foncière / Surface totale bâtie

Les prix moyens et médians sont ensuite calculés par commune et par type de logement.

5. Détection des valeurs aberrantes

Les transactions présentant un prix au m² inférieur à 500 € ou supérieur à 30 000 € sont exclues afin de limiter l'influence de valeurs extrêmes.

6. Critère d'accessibilité budgétaire

Le prix maximal au m² acceptable est calculé selon la formule :

Prix maximum au m² = Budget / Surface souhaitée

Les communes dont le prix moyen au m² est inférieur ou égal à ce seuil sont considérées comme accessibles.

Limites du projet

Plusieurs limites doivent être prises en compte dans l'interprétation des résultats :

Le prix moyen au m² est un indicateur statistique et ne garantit pas qu'un logement correspondant exactement aux critères soit disponible.
Les prix peuvent varier fortement au sein d'une même commune selon le quartier, l'état du bien, son emplacement et ses caractéristiques.
Les frais de notaire, les éventuels travaux, les charges et les coûts annexes ne sont pas intégrés dans le calcul du budget.
Les données utilisées concernent uniquement l'année 2024 et ne reflètent pas nécessairement les évolutions les plus récentes du marché immobilier.
Le regroupement des surfaces et des valeurs foncières repose sur des hypothèses de traitement qui peuvent introduire certaines approximations.
Les communes disposant de peu de transactions peuvent présenter des moyennes moins représentatives.

Les résultats doivent donc être considérés comme une première orientation pour une recherche immobilière et non comme une estimation immobilière individuelle.

🤖 Utilisation de l'intelligence artificielle

L'intelligence artificielle a été utilisée comme outil d'assistance au développement du projet.

Elle a notamment contribué à :

Structurer les différentes étapes du notebook.
Identifier les bibliothèques Python adaptées aux besoins du projet.
Faciliter la compréhension et la manipulation des données DVF.
Aider à la conception du traitement des transactions et à la gestion des doubles comptages.
Accompagner la création de la carte interactive avec Folium.
Identifier certaines erreurs et proposer des pistes de correction.
Améliorer la lisibilité et la documentation du code.

Les propositions générées par l'IA ont été analysées, adaptées et vérifiées en fonction des besoins du projet.

L'IA a donc été utilisée comme un assistant technique et non comme une source de données immobilières. Les données exploitées proviennent de sources publiques officielles.

📸 Captures d'écran

Les captures d'écran suivantes peuvent être ajoutées pour illustrer le fonctionnement du projet :

1. Analyse des données immobilières

Insérer ici une capture du tableau présentant les prix moyens et médians au m² par commune.

2. Paramétrage de la recherche

Insérer ici une capture des critères de recherche : budget, surface et type de logement.

3. Carte interactive des communes accessibles

Insérer ici une capture de la carte Folium avec les communes accessibles colorées selon leur prix moyen au m².

📚 Sources des données
DVF – Demandes de Valeurs Foncières : https://www.data.gouv.fr/
Fichiers géographiques DVF : https://files.data.gouv.fr/geo-dvf/latest/
API Découpage administratif (Geo API) : https://geo.api.gouv.fr/
Fond cartographique : OpenStreetMap

Projet réalisé dans le cadre d'un travail d'analyse de données immobilières et de visualisation géographique.
