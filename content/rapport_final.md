# Rapport final

## Desserte en transports publics des communes fribourgeoises : analyse statistique et cartographique, avec un focus sur le district de la Broye

**Autrice :** Lou Cusin  
**Cours :** Géoinformatique II – Université de Lausanne  
**Année :** 2026

---

## 1. Contexte et objectifs

Les transports publics jouent un rôle important dans la mobilité quotidienne et l'accessibilité des territoires. Cependant, leur répartition spatiale varie selon les caractéristiques des communes.

Ce projet étudie la répartition des arrêts de transports publics dans les 119 communes du canton de Fribourg, avec une attention particulière portée aux 17 communes du district de la Broye.

### Question de recherche

Dans quelle mesure la population et la superficie des communes fribourgeoises permettent-elles d'expliquer le nombre d'arrêts de transports publics à leur disposition, et quelles communes de la Broye semblent moins bien desservies ?

### Hypothèses

- **H1 :** les communes les plus peuplées disposent généralement de davantage d'arrêts.
- **H2 :** des communes de population semblable peuvent présenter une desserte différente.
- **H3 :** certaines communes rurales disposent de peu d'arrêts par rapport à leur population.

Le plan d'étude repose sur une analyse exploratoire des données, une comparaison de modèles de régression linéaire et une représentation cartographique des écarts entre les valeurs observées et estimées.

---

## 2. Méthodologie

### 2.1. Géodonnées

Les quatre jeux de données ont été téléchargés le 4 novembre 2026.

| Données | Fournisseur | Type | Système de coordonnées | Rôle |
|---|---|---|---|---|
| Arrêts de transports publics | OFT | Vecteur, points | EPSG:4326 | Variable à expliquer après comptage |
| Limites communales au 01.01.2026 | OFS | Vecteur, polygones | EPSG:2056 | Unités spatiales, superficie et cartographie |
| Population résidante permanente en 2025 | OFS / Open Data Fribourg | Table | Non applicable | Variable explicative |
| Typologies communales | OFS / Open Data Fribourg | Table | Non applicable | Interprétation des résultats |

**Sources et liens de téléchargement :**

- [OFT – Service Points (today)](https://data.oev-info.ch/)
- [OFS – Limites communales](https://www.agvchapp.bfs.admin.ch/fr/boundaries?SnapshotDate=01.01.2026&Unit=Communes)
- [Population résidante permanente – Open Data Fribourg](https://opendata.fr.ch/explore/dataset/01_02_pop_res_perm_sex_natio/)
- [Typologies communales – Open Data Fribourg](https://opendata.fr.ch/explore/dataset/22_typologies/)

Les données vectorielles ne possèdent pas de résolution matricielle comparable à celle d'un raster. Les limites communales utilisées correspondent aux géométries généralisées K4. Leur précision géométrique exacte n'a pas été vérifiée.

### 2.2. Chaîne de prétraitements

Les traitements sont automatisés dans le notebook maître Python, principalement avec Pandas et GeoPandas.

1. Chargement des quatre jeux de données sources.
2. Reprojection des arrêts dans le système suisse MN95 (EPSG:2056).
3. Filtrage des points de service afin de conserver les arrêts pertinents, actifs et validés.
4. Sélection des communes fribourgeoises.
5. Jointure spatiale et comptage des arrêts par commune.
6. Jointures attributaires avec la population et les typologies à partir des identifiants OFS.
7. Calcul des superficies en km² et du nombre d'arrêts pour 1 000 habitants.
8. Export des couches intermédiaires et du tableau d'analyse dans le GeoPackage.

Le filtrage permet de passer de 29 005 points de service à 27 146 points à l'échelle suisse. Le tableau final comprend 119 communes, 1 036 arrêts et une population totale de 350 918 habitants.

Le schéma de la chaîne de traitements est présenté en annexe.

### 2.3. Modélisation statistique

Deux modèles de régression linéaire sont comparés :

- **Modèle A :** nombre d'arrêts expliqué par la population.
- **Modèle B :** nombre d'arrêts expliqué par la population et la superficie.

Les données sont réparties entre un échantillon d'entraînement de 95 communes et un échantillon de test indépendant de 24 communes. Une validation croisée à cinq plis permet de comparer les modèles sur l'échantillon d'entraînement.

Le modèle retenu est évalué sur l'échantillon de test, puis réajusté sur les 119 communes pour produire les résultats cartographiques.

Les résidus correspondent à la différence entre le nombre d'arrêts observé et le nombre estimé.

Des intervalles de prédiction à 95 % sont privilégiés aux intervalles de confiance, car l'objectif est d'évaluer les écarts observés pour chaque commune individuelle et non uniquement l'incertitude sur la relation moyenne estimée.

---

## 3. Résultats

### 3.1. Comparaison et évaluation des modèles

La population présente une forte corrélation avec le nombre d'arrêts (0,89), tandis que la superficie présente une corrélation plus modérée (0,47).

| Modèle | R² | RMSE (arrêts) | MAE (arrêts) |
|---|---:|---:|---:|
| Population uniquement | 0,76 | 5,01 | 3,48 |
| Population et superficie | 0,83 | 4,24 | 2,72 |

*Résultats de la validation croisée.*

Le modèle B est retenu, car il explique davantage de variabilité et réduit les erreurs de prédiction.

Sur l'échantillon de test indépendant, il obtient :

- R² = 0,75 ;
- RMSE = 3,27 arrêts ;
- MAE = 2,17 arrêts.

Après réajustement sur l'ensemble des communes, le R² atteint 0,87.

L'équation approximative du modèle final est :

**Nombre d'arrêts estimé = 1,2555 + 0,0017 × population + 0,1838 × superficie (km²)**

À superficie égale, 1 000 habitants supplémentaires sont associés à environ 1,7 arrêt supplémentaire.

### 3.2. Analyse spatiale des résultats

À l'échelle cantonale, 113 communes se situent dans leur intervalle de prédiction à 95 %, quatre au-dessus et deux en dessous. Bulle et Marly se situent sous la borne inférieure.

Dans la Broye, les principaux écarts négatifs sont les suivants :

| Commune | Arrêts observés | Arrêts estimés | Résidu (arrêts) |
|---|---:|---:|---:|
| Saint-Aubin | 3 | 6,3 | −3,3 |
| Belmont-Broye | 14 | 16,9 | −2,9 |
| Cugy | 4 | 6,4 | −2,4 |
| Nuvilly | 1 | 2,9 | −1,9 |
| Cheyres-Châbles | 6 | 7,5 | −1,5 |
| Châtillon | 1 | 2,3 | −1,3 |

À l'inverse, Estavayer possède 40 arrêts contre 27,6 estimés, soit un résidu positif de 12,4 arrêts dépassant la borne supérieure de son intervalle de prédiction.

Aucune commune de la Broye ne se situe sous la borne inférieure de son intervalle de prédiction. Les écarts négatifs constituent donc des pistes d'investigation plutôt que des preuves de sous-desserte.

### 3.3. Carte finale

<div style="text-align: center;">
  <img src="https://raw.githubusercontent.com/wolfyflow/portfolio/main/content/carte_finale.png" alt="Carte des résidus du modèle de régression dans les communes fribourgeoises" style="width: 100%; height: auto;">
</div>

*Figure 1 – Les communes de la Broye ont-elles autant d'arrêts de transports publics que prévu ? Écart entre le nombre d'arrêts observé et estimé. Réalisation : Lou Cusin, 24 décembre 2026.*

La carte finale, réalisée dans QGIS en projection MN95 (EPSG:2056), représente les résidus à l'aide d'une palette divergente. Les couleurs chaudes indiquent des écarts négatifs et les couleurs froides des écarts positifs. Le district de la Broye est délimité par un contour noir renforcé.

Les cartes analytiques des prédictions et des résidus sont également présentées dans le notebook maître, accessible dans la rubrique « Mon projet ».

### 3.4. Incertitudes

**Incertitudes de mesure**

La précision planimétrique exacte des arrêts et des limites communales, exprimée en mètres, n'a pas pu être confirmée auprès des fournisseurs. Une incertitude de localisation peut notamment modifier l'attribution d'un arrêt situé à proximité d'une limite communale.

Une erreur d'attribution d'un arrêt entraîne une variation de 1 arrêt dans le comptage de la commune concernée, soit une variation relative de 33,3 % pour une commune comptant initialement 3 arrêts. Cette valeur illustre la sensibilité du comptage et ne constitue pas une estimation de la précision réelle des données.

Les données démographiques correspondent à 2025, tandis que les limites communales et les arrêts correspondent à 2026. Ce décalage temporel constitue une source supplémentaire d'incertitude.

**Incertitudes d'estimation**

Sur l'échantillon de test, le RMSE est de 3,27 arrêts et le MAE de 2,17 arrêts. Les intervalles de prédiction à 95 % permettent de représenter l'incertitude associée aux estimations individuelles.

Les tests de Breusch-Pagan et de Shapiro-Wilk indiquent respectivement une variance non constante et une distribution non normale des résidus. Les intervalles doivent donc être interprétés avec prudence.

**Incertitudes de visualisation**

La représentation cartographique repose sur cinq classes délimitées par les seuils −6, −3, +3 et +6 arrêts.

La classe centrale couvre une amplitude de 6 arrêts, tandis que les deux classes intermédiaires couvrent chacune une amplitude de 3 arrêts. Cette discrétisation entraîne une perte de précision visuelle : deux communes appartenant à une même classe peuvent présenter des résidus différents.

Les classes extrêmes sont ouvertes et ne permettent pas de distinguer précisément les valeurs au-delà des seuils. Les couleurs représentent l'amplitude des écarts et non leur significativité statistique.

### 3.5. Discussion et conclusion

L'hypothèse H1 est soutenue par la forte relation entre population et nombre d'arrêts. L'hypothèse H2 est également soutenue, puisque des différences subsistent entre les communes après prise en compte de leur population et de leur superficie.

L'hypothèse H3 est partiellement soutenue. Certaines communes rurales présentent des résidus négatifs, mais les communes rurales disposent en médiane de 3,78 arrêts pour 1 000 habitants, contre 2,71 pour les communes urbaines.

Dans la Broye, Saint-Aubin, Belmont-Broye et Cugy présentent les principaux écarts négatifs. Toutefois, aucun de ces écarts ne dépasse la borne inférieure de son intervalle de prédiction.

La principale limite de cette étude est que le nombre d'arrêts ne représente pas directement la qualité de la desserte. Les fréquences de passage, les correspondances et les distances d'accès ne sont pas prises en compte.

L'autocorrélation spatiale des résidus n'a pas été testée. Une analyse complémentaire pourrait intégrer des indicateurs d'accessibilité et des modèles adaptés aux données de comptage, tels que les régressions de Poisson ou binomiale négative.

---

## 4. Données, métadonnées et reproductibilité

Le projet est organisé dans un GeoPackage unique comprenant 11 couches réparties dans quatre groupes :

| Groupe | Contenu |
|---|---|
| `source` | 4 couches de données sources |
| `temp` | 3 couches intermédiaires |
| `input` | 1 tableau d'analyse |
| `results` | 3 couches de résultats |

Les métadonnées renseignent notamment la provenance, les descriptions, les systèmes de coordonnées et l’historique des traitements. Elles sont enregistrées dans le projet QGIS et le GeoPackage.

Les licences et les conditions d’utilisation des quatre jeux de données sources ont fait l’objet d’une vérification à partir des métadonnées officielles, des conditions générales des portails de téléchargement et de la documentation disponible.

Les données de population et de typologies communales sont publiées sous licence CC BY-SA 4.0. Les limites communales de l’OFS sont mises à disposition selon les conditions OPEN BY, avec obligation de citer la source. Les conditions générales de la plateforme Open Data TP Suisse autorisent la réutilisation des données sous réserve d’attribution et de mise à jour.

Deux incertitudes subsistent néanmoins : l’existence d’éventuelles restrictions spécifiques à la redistribution des géométries K4 et l’application de l’obligation de mise à jour des données OFT dans le cadre d’une archive scientifique figée destinée à garantir la reproductibilité du projet. Les informations publiques consultées et les fichiers téléchargés n’ont pas permis de lever ces incertitudes. Une confirmation directe auprès des fournisseurs serait nécessaire pour les résoudre définitivement.

Les sources sont référencées dans le rapport et les métadonnées du projet.

La documentation des sources, l'utilisation de formats ouverts, l'organisation des données et la mise à disposition du code contribuent au respect des principes FAIR.

Le projet empaqueté comprend le GeoPackage, le notebook maître, le projet QGIS, les cartes finales, le script de métadonnées, le README et le fichier d'environnement.

Pour reproduire l'analyse :

1. Télécharger et décompresser le projet.
2. Consulter le fichier `README.md`.
3. Préparer l'environnement Python à partir de `environment.yml`.
4. Conserver le GeoPackage et le notebook dans le même dossier.
5. Exécuter toutes les cellules du notebook.

Le notebook peut charger directement les couches sources du GeoPackage fourni lorsque les fichiers sources individuels ne sont pas disponibles dans le dossier `data/`.

Les chemins sont relatifs et la graine aléatoire est fixée. La reproductibilité du projet a été vérifiée sur Google Colab. L'environnement défini dans `environment.yml` a été recréé avec succès à l'aide de Pixi et de Conda sous Python 3.12. Les 26 cellules de code ont été exécutées sans erreur dans les deux environnements, reproduisant les résultats scientifiques et les 11 couches du GeoPackage. L'exécution intégrale du notebook avec Jupyter dans l'environnement Conda a également été validée après isolation de la configuration spécifique à Google Colab.

## Utilisation de l’intelligence artificielle

Dans le cadre de ce projet, j’ai utilisé ChatGPT (OpenAI) et Claude (Anthropic) comme outils d’assistance pour la résolution de problèmes techniques, l’explicitation de certaines étapes méthodologiques, la reformulation de passages du rapport, l’aide à la mise en page ainsi que la vérification de la cohérence du travail final.

Ces outils m’ont également aidée à élaborer, générer et corriger du code Python lorsque je rencontrais des difficultés durant la construction de mon projet.

### Téléchargement du projet

[Télécharger le projet complet et les géodonnées (ZIP)](https://unils-my.sharepoint.com/:u:/r/personal/lou_cusin_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Flou%5Fcusin%5Funil%5Fch%2FDocuments%2Fcusin%5Flou%5Fprojet%2Ezip&parent=%2Fpersonal%2Flou%5Fcusin%5Funil%5Fch%2FDocuments&share=cQoGMih7zn%5FWTIpgeIIJSQC5EgUDA%5F4n0d8CwsHBvEwAHLZd9g)

Le notebook maître et les résultats complémentaires sont accessibles dans la rubrique « Mon projet » de ce site.

---

## Annexe – Schéma de la chaîne de prétraitements

```mermaid
flowchart TD
    A["Arrêts OFT"] --> E["Reprojection MN95"]
    E --> F["Filtrage des arrêts"]
    B["Limites communales OFS"] --> G["Sélection des communes fribourgeoises"]
    F --> H["Jointure spatiale et comptage"]
    G --> H
    C["Population 2025"] --> I["Jointures attributaires"]
    D["Typologies communales"] --> I
    H --> I
    I --> J["Calcul des superficies et des indicateurs"]
    J --> K["Tableau input : 119 communes"]
    K --> L["Comparaison des modèles"]
    L --> M["Prédictions, résidus et incertitudes"]
    M --> N["Export des couches results"]
    N --> O["Carte finale QGIS"]
