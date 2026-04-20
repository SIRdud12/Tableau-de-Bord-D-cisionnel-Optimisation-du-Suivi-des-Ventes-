# Tableau-de-Bord-D-cisionnel-Optimisation-du-Suivi-des-Ventes-
Présentation du Projet
Ce projet consiste en la création d'une solution de Business Intelligence complète sous Power BI. L'objectif est d'analyser la performance commerciale d'une entreprise à partir de données brutes, en mettant l'accent sur le suivi du chiffre d'affaires et l'analyse stratégique des commandes annulées.

Le projet couvre l'intégralité du cycle de vie de la donnée : de l'ETL (Power Query) à la publication sur le service Cloud.

 Stack Technique
Outil BI : Power BI Desktop & Power BI Service

ETL : Power Query (Nettoyage, typage et normalisation)

Langage : DAX (Data Analysis Expressions) pour les mesures calculées

Design : JSON (Thème personnalisé)

Fonctionnalités Clés
1. Ingénierie et Modélisation (Data Engineering)

Nettoyage de données : Traitement d'un dataset de ventes (format CSV), gestion des types, et suppression des doublons.

Normalisation : Décomposition de la table plate en un schéma en étoile performant (Tables de faits et tables de dimensions : Clients, Produits, Régions).

Optimisation : Création de relations entre les tables pour garantir l'intégrité référentielle.

2. Analyse de Données & DAX

Calcul du Chiffre d'Affaires total et volume de ventes.

Analyse des pertes : Création d'indicateurs sur les commandes annulées (quantité et manque à gagner).

Segmentation temporelle et géographique de la performance.

3. Visualisation & Expérience Utilisateur (UX)

Interface interactive : Mise en place d'un menu de navigation fluide entre les différents onglets.

Contextualisation : Utilisation d'info-bulles (Tooltips) dynamiques et de signets (Bookmarks) pour une analyse approfondie sans encombrer l'écran.

Design Responsive : Création d'une version optimisée pour mobile.

4. Gouvernance et Sécurité

Mise en œuvre de la Sécurité au niveau des lignes (RLS) pour restreindre l'accès aux données selon le rôle de l'utilisateur (ex: vue par région).

 Structure du Dépôt
/Données : Contient le fichier source sales_2.csv.

/Thèmes : Le fichier Loomey Lime Theme.json utilisé pour la charte graphique.

Rapport_Ventes.pbix : Le fichier source Power BI (Modèle et Visualisation).
