# Rapport final

## Desserte en transports publics des communes fribourgeoises : analyse statistique et cartographique, avec un focus sur le district de la Broye

**Autrice :** Lou Cusin  
**Cours :** Géoinformatique II – Université de Lausanne  
**Orientation :** Géographie, environnement et sociétés  
**Année :** 2026

## 1. Introduction et problématique

Les transports publics jouent un rôle important dans la mobilité quotidienne et l'accessibilité des territoires. Cependant, leur répartition spatiale n'est pas homogène et certaines communes disposent de davantage d'arrêts que d'autres.

Dans le cadre de ce projet, j'ai souhaité étudier la répartition des arrêts de transports publics dans le canton de Fribourg, en m'intéressant plus particulièrement aux communes du district de la Broye.

L'objectif est de déterminer si les différences observées entre les communes peuvent être expliquées par leur population et leur superficie, puis d'identifier les communes qui disposent de moins ou de plus d'arrêts que ce que ces caractéristiques laisseraient prévoir.

### Question de recherche

Dans quelle mesure la population et la superficie des communes fribourgeoises permettent-elles d'expliquer le nombre d'arrêts de transports publics à leur disposition, et quelles communes de la Broye semblent moins bien desservies ?

### Hypothèses

- **H1 :** les communes les plus peuplées ont généralement davantage d'arrêts de transports publics.
- **H2 :** des communes ayant une population semblable peuvent présenter une desserte très différente.
- **H3 :** certaines communes rurales disposent de peu d'arrêts par rapport à leur population.

L'analyse porte sur les 119 communes du canton de Fribourg, afin de disposer d'un nombre suffisant d'observations pour construire le modèle statistique. Les résultats sont ensuite étudiés plus spécifiquement pour les 17 communes du district de la Broye.

## 2. Données utilisées

Quatre jeux de données ont été mobilisés pour réaliser cette analyse. Ils ont été téléchargés le 4 novembre 2026.

| Données | Source | Type | Utilisation |
|---|---|---|---|
| Arrêts de transports publics | Office fédéral des transports (OFT) | Données vectorielles ponctuelles | Comptage des arrêts par commune |
| Limites communales au 01.01.2026 | Office fédéral de la statistique (OFS) | Données vectorielles polygonales | Délimitation des communes et calcul des superficies |
| Population résidante permanente en 2025 | OFS, via Open Data Fribourg | Données tabulaires | Variable explicative |
| Typologies des communes | OFS, via Open Data Fribourg | Données tabulaires | Analyse des différences entre communes urbaines et rurales |

### Sources des données

- [OFT – Service Points (today)](https://data.oev-info.ch/)
- [OFS – Limites communales](https://www.agvchapp.bfs.admin.ch/fr/boundaries?SnapshotDate=01.01.2026&Unit=Communes)
- [Population résidante permanente – Open Data Fribourg](https://opendata.fr.ch/explore/dataset/01_02_pop_res_perm_sex_natio/)
- [Typologies des communes – Open Data Fribourg](https://opendata.fr.ch/explore/dataset/22_typologies/)

Les informations relatives à la provenance, aux traitements et aux conditions d'utilisation des données sont documentées dans les métadonnées du projet QGIS. Les licences propres à certains jeux de données restent à vérifier.

### Variables étudiées

La variable à expliquer est le nombre d'arrêts de transports publics par commune. Les deux variables explicatives retenues sont la population résidante permanente et la superficie communale en kilomètres carrés.

La typologie urbain-rural est également utilisée pour interpréter les résultats, mais elle n'est pas directement intégrée au modèle de régression.

## 3. Méthodologie

### 3.1. Exploration et prétraitement des données

Les traitements ont été réalisés en Python dans un notebook Jupyter, principalement à l'aide des bibliothèques Pandas et GeoPandas.

Le jeu de données initial de l'OFT contient 29 005 points de service à l'échelle suisse. Une première exploration a permis de constater que ces points ne correspondent pas tous à des arrêts accessibles aux voyageurs.

J'ai donc exclu les points d'exploitation sans type d'arrêt renseigné, les arrêts hors service et les points non validés. Après ce filtrage, 27 146 points ont été conservés à l'échelle nationale.

Les données relatives aux arrêts étaient initialement exprimées dans le système de coordonnées WGS 84 (EPSG:4326). Je les ai reprojetées dans le système suisse MN95 (EPSG:2056), afin de les rendre compatibles avec les limites communales et de pouvoir effectuer les calculs de superficie.

J'ai ensuite sélectionné les communes du canton de Fribourg et réalisé une jointure spatiale permettant d'associer chaque arrêt à la commune dans laquelle il se trouve.

Les données démographiques et les typologies communales ont été jointes à partir des numéros officiels des communes attribués par l'OFS.

Enfin, j'ai calculé la superficie de chaque commune en kilomètres carrés ainsi que le nombre d'arrêts pour 1 000 habitants.

### 3.2. Résultat des prétraitements

Le tableau final contient une ligne par commune fribourgeoise et rassemble l'ensemble des variables nécessaires à l'analyse.

| Indicateur | Valeur |
|---|---:|
| Nombre de communes étudiées | 119 |
| Nombre de communes dans la Broye | 17 |
| Nombre d'arrêts recensés par jointure spatiale | 1 036 |
| Population totale en 2025 | 350 918 |
| Communes rurales | 73 |
| Communes intermédiaires | 31 |
| Communes urbaines | 15 |
| Communes sans arrêt | 1 |

Les différentes étapes de traitement ont été enregistrées dans un GeoPackage, permettant de conserver les données sources, les couches intermédiaires et les résultats de l'analyse.

### 3.3. Analyse statistique

J'ai choisi d'utiliser une régression linéaire afin d'étudier la relation entre le nombre d'arrêts et les caractéristiques des communes.

Deux modèles ont été comparés :

- Modèle A : nombre d'arrêts expliqué uniquement par la population.
- Modèle B : nombre d'arrêts expliqué par la population et la superficie.

Les données ont été séparées en un échantillon d'entraînement de 95
