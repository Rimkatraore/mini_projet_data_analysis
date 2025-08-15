Mini Projet - Burkina Faso (GeoNames)
Description
Ce projet consiste à télécharger, extraire, nettoyer et analyser un jeu de données géographiques pour le Burkina Faso provenant de la base GeoNames. Les données sont ensuite filtrées selon plusieurs critères et exportées dans des fichiers CSV et Excel.

Contenu
BF.zip : fichier ZIP téléchargé contenant les données brutes GeoNames pour le Burkina Faso.

BF.txt : fichier texte extrait du ZIP; contient les données brutes.

burkina_location.csv : fichier CSV avec données nettoyées et colonnes sélectionnées.

gounghin.csv : fichier CSV avec les entrées contenant "gounghin".

mini_projet.xlsx : fichier Excel avec deux onglets :

gounghin : données filtrées sur "gounghin"

A_to_P : données dont le nom commence par les lettres A à P

Mini_Projet.ipynb : notebook Python avec tout le code d’extraction, traitement et export.

Étapes du projet
Import des bibliothèques : pandas, requests, zipfile, folium, matplotlib.

Téléchargement et extraction du fichier GeoNames depuis https://download.geonames.org/export/dump/BF.zip.

Chargement des données et sélection des colonnes pertinentes : ID, location_name, lat (latitude), long (longitude).

Filtres appliqués :

Extraction des lieux contenant "gounghin".

Extraction des lieux dont le nom commence par une lettre entre A et P.

Recherche des coordonnées minimales en latitude et longitude dans ce sous-ensemble.

Extraction de lieux à latitude >= 11 et longitude <= 0.5.

Export des résultats sous format CSV et Excel.

Prérequis
Python 3.x

Librairies Python : pandas, requests, zipfile, folium, matplotlib

Accès internet pour le téléchargement des données GeoNames

Instructions d’exécution
Cloner ou télécharger le projet.

Installer les dépendances requises (exemple : pip install pandas requests folium matplotlib).

Exécuter le notebook Mini_Projet.ipynb de manière séquentielle.

Les fichiers de sortie seront générés dans le même dossier.