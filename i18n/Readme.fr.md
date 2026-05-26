[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer : visualiseur GeoTIFF rapide dans le navigateur pour orthophotos, orthomosaïques et cartes raster

**OrthoViewer** est un visualiseur GeoTIFF local-first, basé sur le navigateur, conçu pour les personnes qui doivent ouvrir, inspecter, annoter, mesurer et présenter de grandes images raster géospatiales sans lancer un lourd logiciel GIS de bureau.

Ouvrez la plateforme ici : [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Si vous travaillez avec des livrables de cartographie par drone, des orthomosaïques UAV, des images aériennes, des scènes satellite, des fichiers GeoTIFF tiled, des rasters BigTIFF ou des archives d'orthophotos locales, OrthoViewer vous offre un moyen direct de visualiser le fichier dans le navigateur, de conserver les données sur votre machine et de passer rapidement de l'inspection à la communication.

## Regarder la vidéo d'introduction

La courte vidéo ci-dessous présente le workflow OrthoViewer : ouvrir un grand raster, naviguer sur la carte, ajouter un contexte utile et transformer une image géospatiale en quelque chose de plus facile à examiner et à partager.

[![Regarder la vidéo d'introduction OrthoViewer](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Lien direct vers la vidéo : [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Pourquoi OrthoViewer existe

De nombreux workflows GIS sont puissants mais lourds. Parfois, vous n'avez pas besoin d'un projet GIS de bureau complet, d'un serveur de tuiles distant ou d'un long processus d'import. Vous avez simplement besoin de répondre à des questions comme :

- Puis-je ouvrir rapidement ce grand fichier GeoTIFF ou BigTIFF ?
- Cette orthomosaïque est-elle alignée, complète et visuellement propre ?
- Puis-je marquer un point, tracer une ligne, délimiter une zone et exporter le résultat en GeoJSON ?
- Puis-je créer une courte guided map tour ou une vidéo rendue dans le navigateur pour un client, un collègue ou une partie prenante ?
- Puis-je garder cette revue légère sans construire un projet GIS complet ?

OrthoViewer se concentre sur cette boucle pratique de visualisation et de revue. C'est un visualiseur GeoTIFF en ligne rapide pour les fichiers locaux, un visualiseur d'orthophotos pour de grands livrables raster, un visualiseur de cartes raster pour une QA rapide et un espace de travail web GIS léger pour l'annotation et la présentation.

## Promesse principale du produit

**Traitement local des fichiers.** Vous ouvrez un fichier local `.tif` ou `.tiff` depuis votre navigateur. Le produit est conçu autour d'un traitement local dans le navigateur plutôt que d'exiger un upload avant la visualisation.

**Navigation dans de grands rasters.** Le visualiseur utilise le tiled rendering, le traitement GeoTIFF côté worker, le cache warming et le pan/zoom MapLibre pour explorer des images massives avec une sensation de carte de bureau.

**Action après visualisation.** OrthoViewer met l'accent sur l'annotation de points, lignes et polygones sur des images DOM, des outils de mesure pratiques, l'export vectoriel GeoJSON, les guided map tours et l'export vidéo local.

## Fonctionnalités principales

### Ouvrir de grands fichiers GeoTIFF et orthophoto dans le navigateur

Glissez-déposez un GeoTIFF ou choisissez un fichier local depuis la page d'accueil. OrthoViewer analyse l'index TIFF, détecte les niveaux d'image source et monte le raster dans un espace de travail de type carte. Vous pouvez ouvrir un fichier pour inspection ou sélectionner deux fichiers `.tif` / `.tiff` alignés pour entrer en mode comparaison.

### Navigation raster tiled fluide

Une fois le fichier ouvert, OrthoViewer le présente comme une carte raster interactive. Vous pouvez vous déplacer, zoomer et inspecter l'image dans une interface cartographique familière. En coulisses, OrthoViewer utilise un protocole de tuiles `geotiff://` personnalisé avec rendu MapLibre, priorité des tuiles du viewport visible, cache warming en arrière-plan et tuiles raster WebP générées côté navigateur.

### Comparer deux GeoTIFF alignés

OrthoViewer peut ouvrir deux fichiers GeoTIFF locaux en même temps pour une comparaison visuelle lorsque les fichiers incluent des métadonnées CRS et transform compatibles. Le mode comparaison prend en charge des caméras de carte synchronisées, des mises en page côte à côte gauche/droite ou haut/bas, et une comparaison swipe déplaçable en directions horizontale ou verticale.

C'est utile pour les relevés avant/après, les vérifications conception/réalisé, les vols de drone répétés, l'imagerie saisonnière, l'avancement des travaux et la revue qualité entre deux livrables raster. En mode swipe, les keyframes de tour peuvent aussi mémoriser la position swipe afin qu'une présentation guidée affiche le même état de comparaison pendant la lecture.

### Inspecter les métadonnées, l'overview et l'apparence de l'image

L'espace de travail inclut une boîte de dialogue de métadonnées GeoTIFF pour la taille du fichier, le format TIFF, la disposition de stockage, les dimensions de l'image, la taille des tuiles, la compression, les GeoKeys, les champs model transform, les niveaux source, NoData et les tags de document associés lorsqu'ils sont disponibles. Une petite overview map peut afficher l'étendue complète du raster et le viewport actuel pendant la navigation.

Pour l'inspection visuelle, le panneau d'amélioration d'image fournit des préréglages et des contrôles manuels pour le contraste, la luminosité, la saturation et la netteté. Ces ajustements sont des aides de visualisation côté navigateur ; ils aident à examiner des orthophotos à faible contraste, des images de site délavées ou des détails raster denses sans modifier le fichier original.

### Annoter et mesurer des points, lignes et zones polygonales sur des images DOM

OrthoViewer inclut un espace de travail dédié d'annotation et de mesure DOM. DOM signifie généralement **Digital Orthophoto Map** dans les workflows de production géospatiale : une orthophoto ou orthomosaïque corrigée utilisable comme référence raster de type carte.

- **Annotations de points** pour les emplacements, défauts, points de contrôle, notes de terrain ou cibles d'inspection.
- **Annotations de lignes** pour les routes, limites, transects, tracés d'utilités, voies d'accès et vérifications de distance.
- **Annotations polygonales** pour les parcelles, zones de travail, sections de toit, parcelles agricoles, zones cut/fill ou zones d'intérêt.

Le workflow est conçu pour être assez rapide pour la revue sur le terrain et la QA orientée client : choisissez un outil point, ligne ou polygone, cliquez sur le raster DOM, étiquetez le résultat et continuez à dessiner. Les mesures peuvent être affichées ou masquées, et les jeux de données pris en charge peuvent utiliser des modes de mesure geodesic ou cartesian.

### Importer, superposer et exporter des données vectorielles GeoJSON

Après avoir dessiné des annotations de points, lignes et polygones sur un DOM, une orthophoto ou une orthomosaïque, vous pouvez exporter le résultat comme fichier vectoriel GeoJSON pour un logiciel GIS, des rapports, des pipelines d'automatisation ou le suivi d'issues. L'espace de travail d'annotation autonome peut aussi importer des entités GeoJSON, les placer sur la carte lorsque le raster contient les métadonnées de géoréférencement requises, regrouper les annotations par type de géométrie, afficher les labels et mesures, et réexporter l'ensemble mis à jour.

L'éditeur de map tour prend aussi en charge l'import GeoJSON overlay pour les limites de projet, les entités connues, les zones de travail planifiées ou les couches d'issues. Les entités overlay importées peuvent être affichées pendant l'édition de tour et éventuellement incluses lors de l'export GeoJSON d'annotations de tour. Le placement et l'export GeoJSON dépendent du fait que le GeoTIFF contienne les informations model transform et de référence de coordonnées requises.

### Créer des guided map tours et exporter des vidéos

OrthoViewer inclut un éditeur de map tour pour les vues de carte enregistrées à travers un GeoTIFF. Ajoutez des keyframes, renommez les arrêts, ajustez le timing, ajoutez du texte d'annotation, choisissez une géométrie callout point/ligne/polygone, redimensionnez les zones de texte d'annotation, choisissez paysage 16:9 ou portrait 9:16, configurez le branding intro/outro, prévisualisez la lecture et exportez le tour JSON.

L'éditeur inclut un onboarding walkthrough, import/export pour tour JSON, un rail de keyframes réordonnable, des préréglages configurables de résolution et de fréquence d'images pour l'export vidéo, et des contrôles adaptés à la comparaison lorsque deux rasters sont ouverts. Dans les workflows de comparaison, les cartes primaire et secondaire peuvent avoir un texte d'annotation indépendant tout en partageant la même géométrie point, ligne ou polygone.

Lorsque le navigateur prend en charge les paramètres d'encodage vidéo sélectionnés, OrthoViewer peut rendre localement les frames de tour et exporter une vidéo à partir de la séquence guided map. C'est utile pour les mises à jour client, les rapports d'avancement de drone mapping, les explications d'inspection de site et les clips de présentation à partir d'images raster géospatiales.

### Interface localisée

La plateforme inclut un sélecteur de langue et des chaînes d'interface localisées pour l'anglais, le chinois simplifié, le japonais, le coréen, le turc, l'allemand, le russe, le français, l'espagnol, l'italien, l'arabe et le portugais brésilien. Le visualiseur reste local au navigateur quelle que soit la langue sélectionnée.

## Workflows typiques

1. **Revue GeoTIFF rapide :** ouvrez un GeoTIFF tiled ou BigTIFF, déplacez-vous et zoomez, utilisez les panneaux de métadonnées et d'overview, ajustez l'amélioration d'image, puis ouvrez les outils d'annotation ou de tour lorsque vous avez besoin d'une sortie partageable.
2. **Comparaison de deux rasters :** ouvrez deux GeoTIFF alignés, basculez entre vues swipe et côte à côte, comparez les mises en page gauche/droite ou haut/bas, et capturez les états de comparaison dans les keyframes de map tour.
3. **QA DOM / orthomosaïque :** vérifiez les coutures, lacunes, zones floues, bords, détails de toit, parcelles agricoles ou couverture de relevé ; ajoutez des annotations point, ligne ou polygone ; affichez des mesures geodesic ou cartesian ; exportez GeoJSON.
4. **Comparaison GeoJSON overlay :** importez des limites de projet ou des entités connues, comparez-les au raster et exportez de nouvelles annotations ou des données d'annotations de tour.
5. **Map tour et vidéo orientée client :** enregistrez des keyframes, ajoutez du texte d'annotation explicatif et de la géométrie, prévisualisez la lecture et exportez une vidéo si votre navigateur prend en charge les paramètres sélectionnés.

## Concepts raster pris en charge

OrthoViewer est conçu pour les workflows GeoTIFF tiled locaux, y compris l'indexation Classic TIFF et BigTIFF, la découverte de niveaux IFD et subIFD, l'accès aux blocs tiled TIFF, la sélection d'overview à partir des niveaux de pyramide TIFF existants, le parsing et decoding basés sur worker, la gestion du cache navigateur et les types de compression TIFF courants lorsque le navigateur le permet.

Note de compatibilité importante : OrthoViewer cible les fichiers **tiled GeoTIFF**. Le stockage stripped TIFF n'est pas pris en charge dans le visualiseur actuel, les TIFF stripped doivent donc être convertis en tiled GeoTIFF avant ouverture.

La comparaison de deux fichiers exige en outre des métadonnées de géoréférencement capables de placer le raster secondaire dans l'espace de la carte primaire. Les fichiers avec CRS manquant, CRS non pris en charge, métadonnées transform manquantes ou systèmes de référence de coordonnées incompatibles ne peuvent pas être comparés dans le visualiseur navigateur actuel.

## Documentation, retours et demandes de fonctionnalités

Ce dépôt sert d'espace de documentation, de retours produit et de collecte des exigences pour la plateforme OrthoViewer. Si vous trouvez un problème, souhaitez suggérer une amélioration de workflow, avez besoin de prise en charge pour un scénario GeoTIFF ou DOM production spécifique, ou avez une idée pour une meilleure expérience d'annotation, de mesure, GeoJSON ou video tour, vous pouvez ouvrir une issue.

Dépôt public : [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Les rapports d'issue utiles incluent le navigateur et le système d'exploitation, le type de raster concerné, le workflow que vous tentiez de réaliser, des captures d'écran ou fichiers d'exemple lorsque partageables, et le comportement souhaité pour l'annotation, la mesure, l'export vectoriel, l'édition de tour ou l'export vidéo.

## Essayer

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Apportez un GeoTIFF tiled, BigTIFF, orthophoto ou orthomosaïque et explorez-le directement dans votre navigateur.

## Mots-clés

visualiseur GeoTIFF, visualiseur GeoTIFF en ligne, visualiseur GeoTIFF navigateur, visualiseur TIF, visualiseur orthophoto, visualiseur orthomosaïque, visualiseur DOM, annotation DOM, mesure DOM, visualiseur raster géospatial, visualiseur carte raster, QA cartographie drone, inspection orthophoto UAV, comparaison GeoTIFF, comparaison orthomosaïque, comparaison swipe, comparaison raster côte à côte, amélioration d'image, métadonnées GeoTIFF, overview map, annotation point, annotation ligne, annotation polygone, mesure de distance, mesure de surface, mesure geodesic, mesure cartesian, import GeoJSON, overlay GeoJSON, export vectoriel GeoJSON, annotation web GIS, guided map tour, export vidéo navigateur, GIS local-first.
