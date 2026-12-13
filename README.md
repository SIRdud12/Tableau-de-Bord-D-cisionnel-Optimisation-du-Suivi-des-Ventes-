# Tableau de Bord Décisionnel - Optimisation du Suivi des Ventes (Power BI)

Solution de Business Intelligence complète réalisée sous **Power BI** pour analyser la performance commerciale à partir de données de ventes brutes, avec un focus sur le suivi du chiffre d'affaires et l'analyse des commandes annulées.

## Stack technique

| Composant | Outil / Technologie |
| :--- | :--- |
| **BI & Reporting** | Power BI Desktop & Power BI Service |
| **ETL & Préparation** | Power Query (nettoyage, typage, normalisation) |
| **Mesures & Calculs** | DAX (Data Analysis Expressions) |
| **Charte graphique** | Thème JSON personnalisé (`Loomey Lime Theme.json`) |

## Ce qui a été mis en place

### 1. Préparation et modélisation des données
- Nettoyage du jeu de données `sales_2.csv` (typage, suppression des doublons, standardisation).
- Normalisation de la table plate en **schéma en étoile** (table de faits + dimensions Clients, Produits, Régions) avec relations optimisées.

### 2. Indicateurs & mesures DAX
- Suivi du **chiffre d'affaires total** et du **volume de ventes**.
- Analyse des pertes liées aux **commandes annulées** (volume et manque à gagner).
- Segmentation temporelle et géographique de la performance commerciale.

### 3. Visualisation & gouvernance
- Navigation multi-onglets avec **signets (Bookmarks)** et **info-bulles dynamiques (Tooltips)**.
- Mise en page responsive pour consultation mobile.
- **Row-Level Security (RLS)** pour restreindre la vue des données par rôle/région.

## Contenu du dépôt

```text
.
├── sales_2.csv              # Données brutes des ventes
├── Loomey Lime Theme.json   # Thème JSON personnalisé Power BI
└── README.md
```
