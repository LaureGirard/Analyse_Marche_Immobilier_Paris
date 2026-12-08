
# Analyse du marché immobilier parisien (2021-2025)

### De la donnée brute à la recommandation opérationnelle

**Projet Data Analytics | Formation Business Analyst | Liora x École des Mines de Paris**

## Problématique métier

Où, quoi et quand prospecter pour maximiser les opportunités de mandats immobiliers à Paris ?

L'objectif de ce projet est de transformer les données publiques de transactions immobilières en un outil d'aide à la décision destiné à un directeur d'agence immobilière.

## Le projet en quelques chiffres

| Indicateur | Volume |
|---|---:|
| Période analysée | 2021-2025 |
| Lignes de données initiales | 420 058 |
| Transactions retenues après nettoyage | 158 852 |
| Zones géographiques étudiées (IRIS) | 992 |
| Adresses référencées | 138 970 |
| Pages décisionnelles Power BI | 7 |

## Démarche analytique

- Cadrage et reformulation du besoin métier
- Audit, nettoyage et fiabilisation des données
- Croisement de plusieurs sources de données
- Construction de référentiels géographiques et de prix
- Modélisation des données en étoile
- Définition de KPI et de scores multicritères
- Création de tableaux de bord interactifs
- Formulation de recommandations opérationnelles

## Principaux résultats

- Rebond du volume des transactions de 14,2 % en 2025 par rapport à 2024.
- Baisse de 12,1 % du prix médian estimé au m² des appartements entre 2021 et 2025.
- Identification des T2 comme segment le plus actif du marché des appartements.
- Identification des zones géographiques et des périodes à privilégier pour orienter les actions commerciales.

## Outil d'aide à la décision

Le rapport Power BI permet de :

- Analyser les tendances du marché.
- Comparer les performances géographiques.
- Identifier les typologies de biens à cibler.
- Anticiper les périodes de prospection.
- Hiérarchiser les opportunités grâce à un scoring multicritère.
- Comparer un bien avec son environnement immobilier.
- Simuler une valeur immobilière indicative.

## Aperçu du rapport Power BI

### Pilotage de la performance et indicateurs clés

![Vue globale](01-vue-globale.png)

### Recommandations opérationnelles et scoring multicritère

![Recommandations](05-recommandations.png)

### Simulation et aide à la décision

![Simulateur](07-simulateur.png)

[Consulter le rapport Power BI complet (7 pages, PDF)](rapport-power-bi.pdf)

## Environnement technique

- Python : Pandas, NumPy, GeoPandas, Matplotlib, Seaborn
- Jupyter Notebook
- Power BI
- Power Query
- DAX
- Modélisation en étoile
- Analyse statistique et géospatiale

## Notebooks Python

La préparation des données s'articule autour de quatre notebooks complémentaires :

| Notebook | Objectif |
|---|---|
| [01 - Audit des données](02_01_audit_donnees_dvf.ipynb) | Analyse exploratoire, identification des anomalies et diagnostic de la qualité des données |
| [02 - Nettoyage des données](02_02_nettoyage_dvf.ipynb) | Reconstruction des transactions, traitement des valeurs manquantes et aberrantes, enrichissement et contrôles qualité |
| [03 - Référentiel IRIS](02_03_fichier_reference_IRIS.ipynb) | Construction d'un référentiel géographique et de prix |
| [04 - Référentiel adresses](02_04_fichier_reference_adresses.ipynb) | Jointures spatiales, résolution des anomalies et fiabilisation du référentiel d'adresses |

Les notebooks sont mis à disposition à des fins de consultation méthodologique. Les données sources et les sorties d'exécution ne sont pas incluses.

## Sources de données

- [Demandes de valeurs foncières géolocalisées (DVF)](https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres-geolocalisees) : transactions immobilières, DGFiP.
- [Contours IRIS, édition 2024](https://data.iledefrance.fr/explore/dataset/iris/) : référentiel géographique, IGN et Insee.
- [Base Adresse Nationale (BAN)](https://adresse.data.gouv.fr/outils/telechargements) : référentiel d'adresses.

L'analyse repose sur les données disponibles lors de la réalisation du projet en août 2026. Les sources étant régulièrement actualisées, les résultats peuvent différer avec des versions ultérieures.

## Limites méthodologiques

Le simulateur repose sur des référentiels statistiques et non sur un modèle prédictif. Les résultats constituent un outil de priorisation et d'aide à la décision, et non une estimation immobilière définitive.

## À propos de l'auteure

Laure Girard

Professionnelle du contrôle de gestion et du pilotage de la performance, je développe mes compétences en Data Analytics et Business Intelligence afin de renforcer ma capacité à accompagner les opérationnels dans leurs prises de décision.
