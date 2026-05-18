[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer : visualiseur GeoTIFF dans le navigateur pour orthophotos, DOM, orthomosaïques et cartes raster

**OrthoViewer** est un visualiseur GeoTIFF local-first pour ouvrir, parcourir, annoter, mesurer et présenter de grands rasters géospatiaux directement dans le navigateur, sans lancer un SIG desktop lourd.

Plateforme : [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Si vous travaillez avec des livrables de cartographie drone, des orthomosaïques UAV, des images aériennes, des scènes satellite, des GeoTIFF tuilés, des BigTIFF ou des archives locales d’orthophotos, OrthoViewer permet de garder les données sur votre machine et de les explorer rapidement dans le navigateur.

## Vidéo d’introduction

La vidéo présente le workflow OrthoViewer : ouvrir un grand raster, naviguer dans la carte, ajouter du contexte et transformer l’image en support de revue ou de partage.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Lien direct : [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Pourquoi OrthoViewer

Les outils SIG sont puissants, mais souvent trop lourds pour une revue rapide. OrthoViewer répond à des besoins concrets :

- ouvrir rapidement un grand GeoTIFF ou BigTIFF ;
- vérifier un DOM ou une orthomosaïque : alignement, trous, flou, couverture ;
- dessiner des points, lignes et polygones, puis mesurer distances et surfaces ;
- exporter les annotations en fichier vectoriel GeoJSON ;
- créer une visite cartographique ou une vidéo pour un client ou une équipe.

OrthoViewer est à la fois un online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer et espace Web GIS léger.

## Principes clés

**Fichiers locaux d’abord.** Vous ouvrez un `.tif` ou `.tiff` local depuis le navigateur. Le workflow ne dépend pas d’un upload préalable vers un serveur.

**Navigation fluide de grands rasters.** Rendu tuilé, traitement GeoTIFF dans un Worker, cache warming et pan/zoom MapLibre donnent une expérience proche d’une carte.

**De la revue à l’action.** OrthoViewer met l’accent sur l’annotation et la mesure de points, lignes et polygones sur DOM, l’export GeoJSON, les visites guidées et l’export vidéo local.

## Fonctionnalités principales

### Ouvrir de grands GeoTIFF et orthophotos dans le navigateur

Glissez-déposez un GeoTIFF ou choisissez un fichier local. OrthoViewer lit l’index TIFF, détecte les niveaux de source et affiche le raster dans un espace de travail cartographique.

### Navigation raster tuilée

Après ouverture, l’image devient une carte raster interactive. OrthoViewer utilise un protocole `geotiff://`, MapLibre, une priorité au viewport visible, un cache de fond et des tuiles WebP générées côté navigateur.

### Annotation et mesure sur DOM

Dans les workflows géospatiaux, DOM signifie généralement **Digital Orthophoto Map**. OrthoViewer permet de dessiner des géométries vectorielles directement sur un DOM, une orthophoto ou une orthomosaïque.

- **Points** : défauts, cibles d’inspection, points de contrôle, notes terrain.
- **Lignes** : routes, limites, transects, couloirs, mesures de distance.
- **Polygones** : parcelles, zones de travail, toitures, champs, mesures de surface.

Le workflow est rapide : choisissez un outil, cliquez sur le raster DOM, ajoutez un libellé et continuez. Les annotations peuvent être affichées, masquées, mesurées, supprimées, organisées et exportées.

### Export vectoriel

Les résultats peuvent être exportés en GeoJSON pour un SIG, un rapport, une automatisation ou un suivi d’issues. Le placement et l’export corrects dépendent des informations de transformation modèle et de référence de coordonnées présentes dans le GeoTIFF.

### Visites cartographiques et export vidéo

L’éditeur de visite enregistre des vues comme keyframes. Vous pouvez nommer les étapes, régler les durées, ajouter du texte, choisir des callouts point/ligne/polygone, utiliser 16:9 ou 9:16, configurer l’intro/outro et importer/exporter le Tour JSON.

Si le navigateur prend en charge les paramètres d’encodage choisis, OrthoViewer rend localement les frames et exporte une vidéo. C’est utile pour des comptes rendus client, rapports drone, explications de site et présentations.

## Workflows typiques

1. **Revue GeoTIFF rapide** : ouvrir un GeoTIFF tuilé ou BigTIFF, naviguer, puis utiliser annotations ou tour.
2. **QA DOM / orthomosaïque** : vérifier coutures, trous, flou, limites, toitures, cultures et couverture ; annoter ; exporter GeoJSON.
3. **Comparaison GeoJSON** : importer limites ou objets connus, comparer au raster, exporter de nouvelles annotations.
4. **Vidéo de visite client** : enregistrer des keyframes, ajouter explications et géométries, prévisualiser, exporter la vidéo.

## Concepts raster pris en charge

OrthoViewer vise les workflows GeoTIFF tuilés locaux : Classic TIFF et BigTIFF, niveaux IFD/subIFD, blocs TIFF tuilés, niveaux de pyramide existants, parsing/décodage Worker, cache navigateur et compressions TIFF prises en charge par le navigateur.

Note importante : OrthoViewer cible les **GeoTIFF tuilés**. Le stockage stripped TIFF n’est pas pris en charge ; convertissez-le en tiled GeoTIFF avant ouverture.

## Documentation, retours et demandes

Ce dépôt sert à la documentation, au feedback produit et à la collecte de besoins pour OrthoViewer. Les problèmes, améliorations de workflow, scénarios GeoTIFF ou DOM, idées d’annotation, mesure, GeoJSON ou vidéo sont bienvenus sous forme d’issue.

Dépôt public : [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Un issue utile indique le navigateur et le système, le type de raster, le workflow visé, des captures ou fichiers exemples partageables, et le comportement attendu pour l’annotation, la mesure, l’export vectoriel, l’édition de tour ou l’export vidéo.

## Essayer

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Apportez un tiled GeoTIFF, BigTIFF, orthophoto ou orthomosaic et explorez-le directement dans le navigateur.

## Mots-clés

visualiseur GeoTIFF, visualiseur GeoTIFF en ligne, visualiseur GeoTIFF dans le navigateur, visualiseur TIF, visualiseur orthophoto, visualiseur orthomosaïque, visualiseur DOM, annotation DOM, mesure DOM, visualiseur raster géospatial, visualiseur carte raster, QA cartographie drone, inspection orthophoto UAV, annotation point, annotation ligne, annotation polygone, mesure de distance, mesure de surface, export vectoriel GeoJSON, annotation Web GIS, visite cartographique guidée, export vidéo navigateur, GIS local-first.
