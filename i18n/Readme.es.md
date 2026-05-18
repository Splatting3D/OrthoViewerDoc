[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visor GeoTIFF en el navegador para ortofotos, DOM, ortomosaicos y mapas raster

**OrthoViewer** es un visor GeoTIFF local-first para abrir, revisar, anotar, medir y presentar grandes imágenes raster geoespaciales directamente en el navegador, sin iniciar un GIS de escritorio pesado.

Plataforma: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Si trabajas con entregables de mapeo con drones, ortomosaicos UAV, imágenes aéreas, escenas satelitales, GeoTIFF tiled, BigTIFF u ortofotos locales, OrthoViewer te permite mantener el archivo en tu equipo y explorarlo en el navegador.

## Video de introducción

El video muestra el flujo de OrthoViewer: abrir un raster grande, moverse por el mapa, añadir contexto y convertir la imagen en material útil para revisión o presentación.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Enlace directo: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Por qué OrthoViewer

Muchos flujos GIS son potentes, pero demasiado pesados para una revisión rápida. OrthoViewer ayuda a:

- abrir rápidamente un GeoTIFF o BigTIFF grande;
- revisar un DOM u ortomosaico: alineación, huecos, desenfoque y cobertura;
- dibujar puntos, líneas y polígonos, y medir distancia o área;
- exportar anotaciones como archivo vectorial GeoJSON;
- crear un recorrido de mapa o video para clientes y equipos.

OrthoViewer funciona como online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer y espacio Web GIS ligero.

## Promesa central

**Archivos locales primero.** Abres un `.tif` o `.tiff` local desde el navegador. El flujo no depende de subir primero el archivo a un servidor.

**Navegación de grandes rasters.** Renderizado tiled, procesamiento GeoTIFF en Worker, cache warming y pan/zoom con MapLibre permiten explorar imágenes grandes como mapas.

**De la visualización al resultado.** OrthoViewer prioriza anotación y medición de puntos, líneas y polígonos sobre DOM, exportación vectorial GeoJSON, recorridos guiados y exportación de video local.

## Funciones principales

### Abrir GeoTIFF y ortofotos grandes en el navegador

Arrastra un GeoTIFF o elige un archivo local. OrthoViewer lee el índice TIFF, detecta niveles de imagen y monta el raster en un espacio de trabajo tipo mapa.

### Navegación raster tiled

Tras abrir el archivo, OrthoViewer lo muestra como mapa raster interactivo. Usa protocolo `geotiff://`, MapLibre, prioridad para el viewport visible, caché en segundo plano y tiles WebP generados en el navegador.

### Anotación y medición en DOM

En producción geoespacial, DOM suele significar **Digital Orthophoto Map**. OrthoViewer permite dibujar geometría vectorial directamente sobre DOM, ortofotos u ortomosaicos.

- **Puntos**: defectos, objetivos, puntos de control, notas de campo.
- **Líneas**: caminos, límites, transectos, corredores, medición de distancia.
- **Polígonos**: parcelas, zonas de trabajo, techos, cultivos, medición de área.

El flujo es rápido: elige una herramienta, haz clic sobre el raster DOM, etiqueta el resultado y sigue dibujando. Las anotaciones se pueden mostrar, ocultar, medir, organizar, borrar y exportar.

### Exportar archivos vectoriales

Los resultados se exportan como GeoJSON para GIS, informes, automatización o seguimiento de issues. La colocación y exportación correcta dependen de la transformación del modelo y la información de referencia de coordenadas en el GeoTIFF.

### Recorridos de mapa y exportación de video

El editor de recorridos guarda vistas como keyframes. Puedes nombrar paradas, ajustar tiempos, añadir texto, usar callouts de punto/línea/polígono, elegir 16:9 o 9:16, configurar branding de intro/outro e importar/exportar Tour JSON.

Si el navegador soporta la configuración de codificación elegida, OrthoViewer renderiza los frames localmente y exporta un video. Es útil para reportes de drone mapping, actualizaciones a clientes, inspecciones y presentaciones.

## Flujos típicos

1. **Revisión rápida de GeoTIFF**: abre un tiled GeoTIFF o BigTIFF, navega y usa anotaciones o tour cuando necesites salida compartible.
2. **QA de DOM / ortomosaico**: revisa uniones, huecos, desenfoque, límites, techos, cultivos y cobertura; añade geometría; exporta GeoJSON.
3. **Comparación GeoJSON**: importa límites o features conocidos, compáralos con el raster y exporta nuevas anotaciones.
4. **Video de recorrido para cliente**: guarda keyframes, añade explicación y geometría, previsualiza y exporta video.

## Conceptos raster soportados

OrthoViewer está pensado para flujos locales de tiled GeoTIFF: Classic TIFF y BigTIFF, niveles IFD/subIFD, acceso a bloques TIFF tiled, niveles de pirámide existentes, parsing/decoding en Worker, caché del navegador y compresiones TIFF soportadas por el navegador.

Nota importante: OrthoViewer apunta a **tiled GeoTIFF**. El almacenamiento stripped TIFF no está soportado; conviene convertirlo a tiled GeoTIFF antes de abrirlo.

## Documentación, feedback y solicitudes

Este repositorio se usa como espacio de documentación, feedback de producto y recopilación de requisitos para OrthoViewer. Puedes abrir un issue para problemas, mejoras de flujo, escenarios GeoTIFF o DOM específicos, anotación, medición, GeoJSON o video tour.

Repositorio público: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Un issue útil incluye navegador y sistema operativo, tipo de raster, workflow esperado, capturas o archivos de ejemplo compartibles, y el comportamiento deseado para annotation measurement, vector export, tour editing o video export.

## Probar

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Trae un tiled GeoTIFF, BigTIFF, orthophoto u orthomosaic y explóralo directamente en el navegador.

## Palabras clave

visor GeoTIFF, visor GeoTIFF en línea, visor GeoTIFF en navegador, visor TIF, visor de ortofotos, visor de ortomosaicos, visor DOM, anotación DOM, medición DOM, visor raster geoespacial, visor de mapas raster, QA de mapeo con drones, inspección de ortofoto UAV, anotación de puntos, anotación de líneas, anotación de polígonos, medición de distancia, medición de área, exportación vectorial GeoJSON, anotación Web GIS, recorrido guiado de mapa, exportación de video en navegador, GIS local-first.
