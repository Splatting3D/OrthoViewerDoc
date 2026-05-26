[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visor GeoTIFF rápido en el navegador para ortofotos, ortomosaicos y mapas raster

**OrthoViewer** es un visor GeoTIFF local-first basado en el navegador, creado para quienes necesitan abrir, inspeccionar, anotar, medir y presentar imágenes raster geoespaciales grandes sin iniciar un paquete GIS de escritorio pesado.

Abra la plataforma aquí: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Si trabaja con entregables de cartografía con drones, ortomosaicos UAV, imágenes de levantamiento aéreo, escenas satelitales, archivos GeoTIFF tiled, rasters BigTIFF o archivos locales de ortofotos, OrthoViewer le ofrece una forma directa de ver el archivo en el navegador, mantener los datos en su máquina y pasar rápidamente de la inspección a la comunicación.

## Ver el vídeo de introducción

El vídeo corto a continuación presenta el flujo de trabajo de OrthoViewer: abrir un raster grande, moverse por el mapa, añadir contexto útil y convertir una imagen geoespacial en algo más fácil de revisar y compartir.

[![Ver el vídeo de introducción de OrthoViewer](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Enlace directo al vídeo: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Por qué existe OrthoViewer

Muchos flujos de trabajo GIS son potentes pero pesados. A veces no necesita un proyecto GIS de escritorio completo, un servidor de tiles remoto ni un proceso de importación largo. Simplemente necesita responder preguntas como:

- ¿Puedo abrir rápidamente este archivo GeoTIFF o BigTIFF grande?
- ¿Está alineado, completo y visualmente limpio este ortomosaico?
- ¿Puedo marcar un punto, trazar una línea, delimitar un área y exportar el resultado como GeoJSON?
- ¿Puedo crear una guided map tour corta o un vídeo renderizado en el navegador para un cliente, compañero o stakeholder?
- ¿Puedo mantener esta revisión ligera sin construir un proyecto GIS completo?

OrthoViewer se centra en ese ciclo práctico de visualización y revisión. Es un visor GeoTIFF en línea rápido para archivos locales, un visor de ortofotos para entregables raster grandes, un visor de mapas raster para QA rápida y un espacio de trabajo web GIS ligero para anotación y presentación.

## Promesa principal del producto

**Manejo local de archivos.** Abre un archivo local `.tif` o `.tiff` desde su navegador. El producto está construido en torno al procesamiento local en el navegador en lugar de exigir subida antes de visualizar.

**Navegación en rasters grandes.** El visor usa tiled rendering, procesamiento GeoTIFF en worker, cache warming y pan/zoom con MapLibre para que imágenes masivas puedan explorarse con sensación de mapa de escritorio.

**Acción tras la visualización.** OrthoViewer enfatiza anotación de puntos, líneas y polígonos en imágenes DOM, herramientas de medición prácticas, exportación vectorial GeoJSON, guided map tours y exportación de vídeo local.

## Funciones principales

### Abrir archivos GeoTIFF y ortofoto grandes en el navegador

Arrastre y suelte un GeoTIFF o elija un archivo local desde la página de inicio. OrthoViewer analiza el índice TIFF, detecta niveles de imagen fuente y monta el raster en un espacio de trabajo tipo mapa. Puede abrir un archivo para inspección o seleccionar dos archivos `.tif` / `.tiff` alineados para entrar en modo comparación.

### Navegación raster tiled fluida

Tras abrir un archivo, OrthoViewer lo presenta como un mapa raster interactivo. Puede desplazarse, hacer zoom e inspeccionar la imagen en una interfaz de mapa familiar. Internamente, OrthoViewer usa un protocolo de tiles `geotiff://` personalizado con renderizado MapLibre, prioridad de tiles del viewport visible, cache warming en segundo plano y tiles raster WebP generados en el navegador.

### Comparar dos GeoTIFF alineados

OrthoViewer puede abrir dos archivos GeoTIFF locales a la vez para comparación visual cuando los archivos incluyen metadatos CRS y transform compatibles. El modo comparación admite cámaras de mapa sincronizadas, diseños lado a lado izquierda/derecha o arriba/abajo, y comparación swipe arrastrable en direcciones horizontal o vertical.

Esto es útil para levantamientos antes/después, comprobaciones diseño vs construido, vuelos repetidos de drones, imágenes estacionales, progreso de construcción y revisión de calidad entre dos entregables raster. En modo swipe, los keyframes del tour también pueden recordar la posición swipe para que una presentación guiada muestre el mismo estado de comparación durante la reproducción.

### Inspeccionar metadatos, overview y apariencia de la imagen

El espacio de trabajo incluye un diálogo de metadatos GeoTIFF para tamaño de archivo, formato TIFF, disposición de almacenamiento, dimensiones de imagen, tamaño de tile, compresión, GeoKeys, campos model transform, niveles fuente, NoData y etiquetas de documento relacionadas cuando estén disponibles. Un pequeño overview map puede mostrar la extensión completa del raster y el viewport actual mientras navega.

Para inspección visual, el panel de mejora de imagen proporciona presets y controles manuales de contraste, brillo, saturación y nitidez. Estos ajustes son ayudas de visualización en el navegador; ayudan a revisar ortofotos de bajo contraste, imágenes de sitio lavadas o detalle raster denso sin cambiar el archivo original.

### Anotar y medir puntos, líneas y áreas poligonales en imágenes DOM

OrthoViewer incluye un espacio de trabajo dedicado de anotación y medición DOM. DOM suele significar **Digital Orthophoto Map** en flujos de producción geoespacial: una ortofoto u ortomosaico corregido utilizable como referencia raster tipo mapa.

- **Anotaciones de puntos** para ubicaciones, defectos, puntos de control, notas de campo o objetivos de inspección.
- **Anotaciones de líneas** para carreteras, límites, transectos, trazados de servicios, rutas de acceso y comprobaciones de distancia.
- **Anotaciones poligonales** para parcelas, zonas de trabajo, secciones de tejado, parcelas agrícolas, regiones cut/fill o áreas de interés.

El flujo está diseñado para ser lo bastante rápido para revisión de campo y QA orientada al cliente: elija herramienta de punto, línea o polígono, haga clic en el raster DOM, etiquete el resultado y siga dibujando. Las mediciones pueden mostrarse u ocultarse, y los conjuntos de datos compatibles pueden usar modos de medición geodesic o cartesian.

### Importar, superponer y exportar datos vectoriales GeoJSON

Tras dibujar anotaciones de puntos, líneas y polígonos en un DOM, ortofoto u ortomosaico, puede exportar el resultado como archivo vectorial GeoJSON para software GIS, informes, pipelines de automatización o seguimiento de incidencias. El espacio de anotación independiente también puede importar entidades GeoJSON, colocarlas en el mapa cuando el raster contiene los metadatos de georreferenciación requeridos, agrupar anotaciones por tipo de geometría, mostrar etiquetas y mediciones, y reexportar el conjunto actualizado.

El editor de map tour también admite importación GeoJSON overlay para límites de proyecto, entidades conocidas, áreas de trabajo planificadas o capas de incidencias. Las entidades overlay importadas pueden mostrarse durante la edición del tour e incluirse opcionalmente al exportar GeoJSON de anotaciones del tour. La colocación y exportación GeoJSON dependen de que el GeoTIFF contenga la información model transform y de referencia de coordenadas requerida.

### Crear guided map tours y exportar vídeos

OrthoViewer incluye un editor de map tour para vistas de mapa guardadas a través de un GeoTIFF. Añada keyframes, renombre paradas, ajuste tiempos, añada texto de anotación, elija geometría callout punto/línea/polígono, redimensione cuadros de texto de anotación, elija paisaje 16:9 o retrato 9:16, configure branding intro/outro, previsualice reproducción y exporte tour JSON.

El editor incluye un onboarding walkthrough, importación/exportación de tour JSON, un rail de keyframes reordenable, presets configurables de resolución y frecuencia de fotogramas para exportación de vídeo, y controles conscientes de comparación cuando hay dos rasters abiertos. En flujos de comparación, mapas primario y secundario pueden tener texto de anotación independiente compartiendo la misma geometría de punto, línea o polígono.

Cuando el navegador admite la configuración de codificación de vídeo seleccionada, OrthoViewer puede renderizar frames del tour localmente y exportar un vídeo desde la secuencia guided map. Esto es útil para actualizaciones a clientes, informes de progreso de drone mapping, explicaciones de inspección de sitio y clips de presentación a partir de imágenes raster geoespaciales.

### Interfaz localizada

La plataforma incluye un selector de idioma y cadenas de interfaz localizadas para inglés, chino simplificado, japonés, coreano, turco, alemán, ruso, francés, español, italiano, árabe y portugués brasileño. El visor permanece local en el navegador independientemente del idioma seleccionado.

## Flujos de trabajo típicos

1. **Revisión GeoTIFF rápida:** abra un GeoTIFF tiled o BigTIFF, desplácese y haga zoom, use paneles de metadatos y overview, ajuste mejora de imagen y abra herramientas de anotación o tour cuando necesite salida compartible.
2. **Comparación de dos rasters:** abra dos GeoTIFF alineados, cambie entre vistas swipe y lado a lado, compare diseños izquierda/derecha o arriba/abajo y capture estados de comparación en keyframes de map tour.
3. **QA DOM / ortomosaico:** compruebe costuras, huecos, áreas borrosas, bordes, detalles de tejado, parcelas agrícolas o cobertura de levantamiento; añada anotaciones de punto, línea o polígono; muestre mediciones geodesic o cartesian; exporte GeoJSON.
4. **Comparación GeoJSON overlay:** importe límites de proyecto o entidades conocidas, compárelas con el raster y exporte nuevas anotaciones o datos de anotaciones del tour.
5. **Map tour y vídeo orientado al cliente:** guarde keyframes, añada texto explicativo de anotación y geometría, previsualice reproducción y exporte vídeo si su navegador admite la configuración seleccionada.

## Conceptos raster admitidos

OrthoViewer está construido para flujos GeoTIFF tiled locales, incluyendo indexación Classic TIFF y BigTIFF, descubrimiento de niveles IFD y subIFD, acceso a bloques tiled TIFF, selección de overview desde niveles de pirámide TIFF existentes, parsing y decoding basado en worker, gestión de caché del navegador y tipos de compresión TIFF comunes cuando el navegador lo permite.

Nota de compatibilidad importante: OrthoViewer está orientado a archivos **tiled GeoTIFF**. El almacenamiento stripped TIFF no está admitido en el visor actual, por lo que los TIFF stripped deben convertirse a tiled GeoTIFF antes de abrir.

La comparación de dos archivos requiere además metadatos de georreferenciación que puedan colocar el raster secundario en el espacio del mapa primario. Archivos con CRS ausente, CRS no admitido, metadatos transform ausentes o sistemas de referencia de coordenadas incompatibles no pueden compararse en el visor de navegador actual.

## Documentación, comentarios y solicitudes de funciones

Este repositorio se usa como espacio de documentación, comentarios del producto y recopilación de requisitos para la plataforma OrthoViewer. Si encuentra un problema, desea sugerir una mejora de flujo, necesita soporte para un escenario GeoTIFF o DOM production específico, o tiene una idea para una mejor experiencia de anotación, medición, GeoJSON o video tour, puede abrir un issue.

Repositorio público: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Los informes de issue útiles incluyen navegador y sistema operativo, tipo de raster implicado, flujo que intentaba completar, capturas o archivos de ejemplo cuando se puedan compartir, y el comportamiento deseado para anotación, medición, exportación vectorial, edición de tour o exportación de vídeo.

## Probarlo

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Traiga un GeoTIFF tiled, BigTIFF, ortofoto u ortomosaico y explórelo directamente en su navegador.

## Palabras clave

visor GeoTIFF, visor GeoTIFF en línea, visor GeoTIFF navegador, visor TIF, visor ortofoto, visor ortomosaico, visor DOM, anotación DOM, medición DOM, visor raster geoespacial, visor mapa raster, QA cartografía drones, inspección ortofoto UAV, comparación GeoTIFF, comparación ortomosaico, comparación swipe, comparación raster lado a lado, mejora de imagen, metadatos GeoTIFF, overview map, anotación punto, anotación línea, anotación polígono, medición de distancia, medición de área, medición geodesic, medición cartesian, importación GeoJSON, overlay GeoJSON, exportación vectorial GeoJSON, anotación web GIS, guided map tour, exportación vídeo navegador, GIS local-first.
