# Rapport final

## Desserte en transports publics des communes fribourgeoises : analyse statistique et cartographique, avec un focus sur le district de la Broye

**Autrice :** Lou Cusin  
**Cours :** Géoinformatique II – Université de Lausanne  
**Année :** 2026

---

## 1. Introduction et problématique

Les transports publics jouent un rôle important dans la mobilité quotidienne et l'accessibilité des territoires. Cependant, leur répartition spatiale n'est pas homogène et certaines communes disposent de davantage d'arrêts que d'autres.

Dans le cadre de ce projet, j'ai souhaité étudier la répartition des arrêts de transports publics dans le canton de Fribourg, en m'intéressant plus particulièrement aux communes du district de la Broye.

L'objectif est de déterminer si les différences observées entre les communes peuvent être expliquées par leur population et leur superficie, puis d'identifier les communes qui disposent de moins ou de plus d'arrêts que ce que ces caractéristiques laisseraient prévoir.

### Question de recherche

Dans quelle mesure la population et la superficie des communes fribourgeoises permettent-elles d'expliquer le nombre d'arrêts de transports publics à leur disposition, et quelles communes de la Broye semblent moins bien desservies ?

### Hypothèses

- **H1 :** les communes les plus peuplées disposent généralement de davantage d'arrêts de transports publics.
- **H2 :** des communes ayant une population semblable peuvent présenter une desserte très différente.
- **H3 :** certaines communes rurales disposent de peu d'arrêts par rapport à leur population.

L'analyse porte sur les 119 communes du canton de Fribourg, afin de disposer d'un nombre suffisant d'observations pour construire le modèle statistique. Les résultats sont ensuite étudiés plus spécifiquement pour les 17 communes du district de la Broye.

---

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

Les informations relatives à la provenance et aux traitements des données sont documentées dans les métadonnées du projet QGIS.

### Variables étudiées

La variable à expliquer est le nombre d'arrêts de transports publics par commune.

Les deux variables explicatives retenues sont :

- La population résidante permanente.
- La superficie communale en kilomètres carrés.

La typologie urbain-rural est également utilisée pour interpréter les résultats, mais elle n'est pas directement intégrée au modèle de régression.

---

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

- **Modèle A :** nombre d'arrêts expliqué uniquement par la population.
- **Modèle B :** nombre d'arrêts expliqué par la population et la superficie.

Les données ont été séparées en un échantillon d'entraînement de 95 communes et un échantillon de test de 24 communes.

Une validation croisée a été réalisée sur l'échantillon d'entraînement afin de comparer les performances des deux modèles.

Après avoir sélectionné et évalué le modèle le plus performant, je l'ai réajusté sur l'ensemble des 119 communes afin de produire les estimations et les résultats nécessaires à la réalisation de la carte finale.

### 3.4. Analyse des résidus

Pour chaque commune, j'ai calculé la différence entre le nombre d'arrêts réellement observé et celui estimé par le modèle de régression.

**Résidu = nombre d'arrêts observé − nombre d'arrêts estimé**

Un résidu négatif indique que la commune possède moins d'arrêts que prévu compte tenu de sa population et de sa superficie. À l'inverse, un résidu positif indique qu'elle en possède davantage.

Des intervalles de prédiction à 95 % ont également été calculés afin de prendre en compte l'incertitude du modèle et de distinguer les écarts ordinaires des écarts plus inhabituels.

---

## 4. Résultats

### 4.1. Relations entre les variables

L'analyse des corrélations montre que la population est fortement liée au nombre d'arrêts de transports publics, avec un coefficient de corrélation de 0,89.

La superficie présente également une corrélation positive avec le nombre d'arrêts, mais plus modérée, de 0,47.

La corrélation entre la population et la superficie est relativement faible (0,21). L'intégration de la superficie permet donc d'apporter une information complémentaire à celle de la population.

### 4.2. Comparaison des modèles

Les résultats de la validation croisée sont les suivants :

| Modèle | R² | RMSE | MAE |
|---|---:|---:|---:|
| Population uniquement | 0,76 | 5,01 | 3,48 |
| Population et superficie | 0,83 | 4,24 | 2,72 |

Le modèle intégrant la population et la superficie présente de meilleures performances. Il permet de réduire les erreurs de prédiction et d'expliquer une plus grande partie de la variabilité du nombre d'arrêts.

J'ai donc retenu ce deuxième modèle pour la suite de l'analyse.

### 4.3. Évaluation du modèle retenu

Sur l'échantillon de test, le modèle présente les performances suivantes :

| Indicateur | Résultat |
|---|---:|
| Coefficient de détermination (R²) | 0,75 |
| Racine de l'erreur quadratique moyenne (RMSE) | 3,27 arrêts |
| Erreur absolue moyenne (MAE) | 2,17 arrêts |

Le modèle explique ainsi environ 75 % de la variabilité du nombre d'arrêts dans l'échantillon de test, avec une erreur absolue moyenne d'environ deux arrêts par commune.

Une fois réajusté sur l'ensemble des 119 communes, le modèle présente un R² de 0,87.

L'équation approximative du modèle final est la suivante :

**Nombre d'arrêts estimé = 1,2555 + 0,0017 × population + 0,1838 × superficie**

Les résultats indiquent que :

- Une augmentation de 1 000 habitants est associée à environ 1,7 arrêt supplémentaire, à superficie égale.
- Une augmentation de 1 km² est associée à environ 0,18 arrêt supplémentaire, à population égale.

Ces résultats mettent en évidence l'importance de la population, mais également l'intérêt de prendre en compte la superficie des communes.

### 4.4. Analyse à l'échelle cantonale

L'analyse des résidus révèle des différences entre les communes fribourgeoises.

Certaines communes disposent de nettement moins d'arrêts que prévu, notamment Bulle, Marly et Val-de-Charmey.

Sur les 119 communes étudiées :

- 113 se situent dans l'intervalle de prédiction à 95 %.
- 4 se situent au-dessus de cet intervalle.
- 2 se situent en dessous.

Les deux communes situées sous la borne inférieure de l'intervalle sont Bulle et Marly.

Ces résultats montrent que, même si la population et la superficie permettent d'expliquer une grande partie de la répartition des arrêts, d'autres facteurs interviennent probablement dans l'organisation du réseau de transports publics.

### 4.5. Analyse du district de la Broye

Les communes de la Broye présentant les écarts négatifs les plus importants sont les suivantes :

| Commune | Arrêts observés | Arrêts estimés | Résidu |
|---|---:|---:|---:|
| Saint-Aubin | 3 | 6,3 | −3,3 |
| Belmont-Broye | 14 | 16,9 | −2,9 |
| Cugy | 4 | 6,4 | −2,4 |
| Nuvilly | 1 | 2,9 | −1,9 |
| Cheyres-Châbles | 6 | 7,5 | −1,5 |
| Châtillon | 1 | 2,3 | −1,3 |

Saint-Aubin est la commune de la Broye présentant le plus grand écart négatif par rapport au modèle.

À l'inverse, Estavayer dispose de 40 arrêts, alors que le modèle en estime environ 27,6. Son résidu positif de 12,4 arrêts est particulièrement important et dépasse la borne supérieure de l'intervalle de prédiction.

Toutefois, aucune commune de la Broye ne se situe sous la borne inférieure de l'intervalle de prédiction à 95 %.

Il n'est donc pas possible d'affirmer que certaines communes de la Broye sont significativement moins bien desservies sur la seule base de ce modèle. Les communes présentant les résidus les plus négatifs constituent plutôt des pistes pour une analyse complémentaire.

---

## 5. Analyse cartographique

### 5.1. Carte finale

Afin de représenter spatialement les résultats de mon analyse statistique, j'ai réalisé une carte dans QGIS illustrant les écarts entre le nombre d'arrêts de transports publics observé et le nombre estimé par le modèle de régression linéaire.

Cette carte permet de visualiser les différences entre les communes fribourgeoises en tenant compte de leur population et de leur superficie, avec une attention particulière portée au district de la Broye.
<div style="text-align: center;">
  <img src="https://raw.githubusercontent.com/wolfyflow/portfolio/main/content/carte_finale.png" alt="Carte finale" style="width: 100%; height: auto;">
</div>
*Figure 1 – Les communes de la Broye ont-elles autant d'arrêts de transports publics que prévu ? Écart entre le nombre d'arrêts observé et le nombre estimé selon la population et la superficie des communes fribourgeoises. Réalisation : Lou Cusin, 24 décembre 2026.*

### 5.2. Choix cartographiques

J'ai choisi une palette de couleurs divergente afin de distinguer les communes disposant de moins d'arrêts que prévu de celles qui en possèdent davantage.

Les couleurs rouges et orange représentent les résidus négatifs, tandis que les couleurs bleues représentent les résidus positifs. Les communes dont le nombre d'arrêts est proche de celui estimé sont représentées dans une couleur neutre.

Les cinq classes cartographiques sont les suivantes :

| Couleur | Écart au modèle | Interprétation |
|---|---|---|
| Rouge | Inférieur ou égal à −6 | Beaucoup moins d'arrêts que prévu |
| Orange | Supérieur à −6 et jusqu'à −3 | Moins d'arrêts que prévu |
| Blanc | Supérieur à −3 et jusqu'à +3 | Nombre proche de celui estimé |
| Bleu clair | Supérieur à +3 et jusqu'à +6 | Plus d'arrêts que prévu |
| Bleu foncé | Supérieur à +6 | Beaucoup plus d'arrêts que prévu |

Le district de la Broye est mis en évidence par un contour noir plus épais, permettant de le distinguer du reste du canton tout en conservant une vision d'ensemble.

La carte comprend une légende, une échelle graphique, une flèche indiquant le nord, les sources des données, le système de projection, le nom de l'autrice et la date de réalisation.

Le système de projection utilisé est le système suisse MN95 (EPSG:2056).

### 5.3. Interprétation de la carte

J'ai privilégié la représentation des résidus plutôt que celle du nombre brut d'arrêts, car ces derniers ne permettent pas de déterminer directement quelles communes disposent de moins d'arrêts que prévu au regard de leur population et de leur superficie.

La carte met notamment en évidence des écarts négatifs dans le centre et le sud du canton.

Dans le district de la Broye, la majorité des communes présentent un nombre d'arrêts relativement proche de celui estimé. Estavayer se distingue par un écart positif important.

Cette représentation permet de comparer les communes en tenant compte de leurs différences de population et de superficie, dans les limites du modèle utilisé.

Les classes de couleurs représentent l'importance des écarts au modèle et non leur significativité statistique.

---

## 6. Discussion des hypothèses

### H1 : les communes les plus peuplées disposent généralement de davantage d'arrêts

Cette hypothèse est soutenue par les résultats de l'analyse. La forte corrélation entre la population et le nombre d'arrêts montre que la population constitue la principale variable explicative du modèle.

### H2 : des communes de population semblable peuvent présenter une desserte différente

Cette hypothèse est également soutenue par les résultats. Des différences subsistent entre les communes, même lorsque leur population est comparable.

La superficie permet d'expliquer une partie de ces différences, mais d'autres facteurs, comme la structure du réseau, la répartition de l'habitat ou la localisation des activités, pourraient également intervenir.

### H3 : certaines communes rurales disposent de peu d'arrêts par rapport à leur population

Cette hypothèse est partiellement soutenue par les résultats.

Certaines communes rurales, notamment Val-de-Charmey, Grandvillard, Plasselb et Semsales, présentent des résidus négatifs.

Cependant, les communes rurales disposent en médiane de 3,78 arrêts pour 1 000 habitants, contre 2,71 pour les communes urbaines.

Il n'est donc pas possible de conclure que les communes rurales disposent systématiquement de moins d'arrêts par habitant. Leur superficie et la dispersion de leur population peuvent notamment contribuer à expliquer ces résultats.

---

## 7. Limites et perspectives

### 7.1. Limites de l'indicateur

La principale limite de ce projet réside dans le choix du nombre d'arrêts comme indicateur de la desserte en transports publics.

Le nombre d'arrêts ne renseigne pas directement sur la qualité du service. Une commune peut disposer de nombreux arrêts, mais être desservie par des lignes peu fréquentes. À l'inverse, une commune possédant peu d'arrêts peut bénéficier d'une desserte régulière et efficace.

Les fréquences de passage, les horaires, les correspondances et les distances parcourues par les habitants pour rejoindre les arrêts ne sont pas pris en compte dans cette analyse.

De plus, tous les types d'arrêts ont été comptabilisés de la même manière, indépendamment du mode de transport.

### 7.2. Limites statistiques

Le modèle de régression présente également certaines limites statistiques.

Les tests de Breusch-Pagan et de Shapiro-Wilk indiquent respectivement une variance non constante et une distribution non normale des résidus. Les intervalles de prédiction doivent donc être interprétés avec prudence.

Pour les petites communes, la borne inférieure des intervalles de prédiction est souvent ramenée à zéro, ce qui limite la capacité du modèle à identifier un éventuel manque d'arrêts.

L'autocorrélation spatiale des résidus n'a pas été testée. Il serait intéressant de déterminer si les écarts observés présentent une organisation spatiale statistiquement significative.

Enfin, l'analyse repose sur un échantillon de test relativement restreint et sur des données correspondant à une période précise.

### 7.3. Perspectives d'amélioration

Pour approfondir ce travail, il serait pertinent d'intégrer :

- Les fréquences de passage des transports publics.
- La densité de population.
- La répartition spatiale de l'habitat.
- Les distances entre les logements et les arrêts.
- Des indicateurs d'accessibilité aux services et aux emplois.
- Les différents modes de transports publics.

L'utilisation d'un modèle adapté aux données de comptage, comme une régression de Poisson ou binomiale négative, pourrait également être envisagée.

---

## 8. Conclusion

Ce projet avait pour objectif d'étudier dans quelle mesure la population et la superficie permettent d'expliquer le nombre d'arrêts de transports publics dans les communes fribourgeoises, avec une attention particulière portée au district de la Broye.

Les résultats montrent que la population constitue la principale variable explicative et que l'ajout de la superficie améliore les performances du modèle.

L'analyse des résidus permet de mettre en évidence les communes qui disposent de moins ou de plus d'arrêts que prévu compte tenu de leurs caractéristiques.

Dans la Broye, Saint-Aubin, Belmont-Broye et Cugy présentent les écarts négatifs les plus importants. Toutefois, ces écarts restent dans les intervalles de prédiction du modèle et ne permettent pas de conclure à une sous-desserte significative.

À l'inverse, Estavayer se distingue par un nombre d'arrêts nettement supérieur à celui estimé.

La carte finale permet de représenter spatialement ces résultats et de mettre en évidence les différences entre les communes fribourgeoises.

Ce travail m'a permis de mobiliser différentes compétences acquises dans le cadre du cours de Géoinformatique II, notamment la recherche et la documentation de géodonnées, le traitement de données vectorielles, la programmation en Python, la modélisation statistique et la réalisation d'une carte dans QGIS.

Il m'a également permis de comprendre l'importance du choix des indicateurs et de l'interprétation critique des résultats dans une analyse géographique.

---

## 9. Reproductibilité du projet

L'ensemble des traitements a été réalisé dans un notebook Python utilisant des chemins relatifs et une graine aléatoire fixe afin de faciliter la reproduction de l'analyse.

La carte finale a été réalisée dans QGIS. Un script Python a également été préparé pour renseigner les métadonnées des couches géographiques.

### 9.1. Organisation des géodonnées

Le GeoPackage est organisé en quatre catégories de couches :

| Préfixe | Contenu |
|---|---|
| `source_` | Données sources |
| `temp_` | Résultats intermédiaires des traitements |
| `input_` | Données utilisées pour l'analyse statistique |
| `results_` | Résultats du modèle et couches cartographiques |

Cette organisation permet de distinguer les données initiales, les différentes étapes de traitement et les résultats finaux.

### 9.2. Fichiers nécessaires

Les fichiers nécessaires à la reproduction du projet comprennent :

- Le notebook Python contenant les traitements et les analyses.
- Le GeoPackage contenant les données et les résultats.
- Le projet QGIS.
- Le script de renseignement des métadonnées.
- Le fichier `environment.yml` définissant l'environnement Python.
- Le fichier `README.md` décrivant les étapes nécessaires à l'exécution du projet.
- Les données sources.

### 9.3. Procédure de reproduction

Le fichier `README.md` décrit la procédure permettant de reproduire les traitements.

L'environnement Python peut être recréé à partir du fichier `environment.yml` à l'aide de Conda.

Les données sources doivent ensuite être placées dans le dossier `data/` avant l'exécution de l'ensemble des cellules du notebook.

Le projet QGIS permet de consulter les couches géographiques et de retrouver la mise en page de la carte finale.

### 9.4. Accès aux géodonnées

[Télécharger le projet complet et les géodonnées (ZIP)](https://unils-my.sharepoint.com/:u:/r/personal/lou_cusin_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Flou%5Fcusin%5Funil%5Fch%2FDocuments%2Fcusin%5Flou%5Fprojet%2Ezip&parent=%2Fpersonal%2Flou%5Fcusin%5Funil%5Fch%2FDocuments&share=cQq0TT4Pi%2DCIRLRkTamoXI2HEgUD2axGHtU%5Fujo%2DeXVaOhqjsQ)

Le code Python, les traitements et les résultats statistiques complémentaires sont également présentés dans la rubrique « Mon projet » de ce site.

---

*Lou Cusin – Géoinformatique II – Université de Lausanne – Décembre 2026.*
