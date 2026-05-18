[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: Browser-GeoTIFF-Viewer für Orthofotos, DOM, Orthomosaike und Rasterkarten

**OrthoViewer** ist ein lokal orientierter GeoTIFF-Viewer im Browser. Er hilft dabei, große georäumliche Rasterbilder zu öffnen, zu prüfen, zu annotieren, zu messen und zu präsentieren, ohne dafür sofort ein schweres Desktop-GIS zu starten.

Plattform: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Wenn Sie Drohnenkartierung, UAV-Orthomosaike, Luftbilder, Satellitenszenen, tiled GeoTIFF, BigTIFF oder lokale Orthofoto-Archive bearbeiten, können Sie mit OrthoViewer die Datei lokal behalten und direkt im Browser erkunden.

## Einführungsvideo

Das Video zeigt den OrthoViewer-Workflow: ein großes Raster öffnen, durch die Karte navigieren, Kontext hinzufügen und die Bilddaten für Review und Weitergabe nutzbar machen.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Direkter Link: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Warum OrthoViewer?

Viele GIS-Workflows sind leistungsfähig, aber für eine schnelle Sichtprüfung zu schwergewichtig. OrthoViewer beantwortet praktische Fragen:

- Kann ich ein großes GeoTIFF oder BigTIFF schnell öffnen?
- Ist dieses DOM oder Orthomosaik vollständig, scharf und sauber ausgerichtet?
- Kann ich Punkte, Linien und Polygone einzeichnen und Distanz oder Fläche messen?
- Kann ich die Ergebnisse als GeoJSON-Vektordatei exportieren?
- Kann ich eine kurze Kartenführung oder ein Browser-Video für Kunden oder Teams erstellen?

OrthoViewer ist ein online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer und leichter Web-GIS-Arbeitsbereich.

## Kernversprechen

**Lokale Dateiverarbeitung.** Sie öffnen eine lokale `.tif`- oder `.tiff`-Datei im Browser. Der Workflow ist nicht auf einen vorherigen Upload ausgelegt.

**Navigation großer Raster.** Tiled Rendering, Worker-seitige GeoTIFF-Verarbeitung, Cache-Warming und MapLibre-Pan/Zoom sorgen für ein kartentypisches Bediengefühl.

**Vom Betrachten zum Ergebnis.** OrthoViewer betont Punkt-, Linien- und Polygon-Annotation auf DOM-Bildern, Messwerkzeuge, GeoJSON-Vektorexport, geführte Kartentouren und lokalen Videoexport.

## Hauptfunktionen

### Große GeoTIFF- und Orthofoto-Dateien im Browser öffnen

Ziehen Sie ein GeoTIFF in die Anwendung oder wählen Sie eine lokale Datei. OrthoViewer liest den TIFF-Index, erkennt Bildlevel und zeigt das Raster in einer Kartenarbeitsfläche an.

### Flüssige tiled Raster-Navigation

Nach dem Öffnen wird das Bild als interaktive Rasterkarte dargestellt. OrthoViewer nutzt ein eigenes `geotiff://`-Tile-Protokoll, MapLibre-Rendering, sichtbereichsorientierte Priorisierung, Hintergrund-Cache und im Browser erzeugte WebP-Rastertiles.

### Punkt-, Linien- und Polygonmessung auf DOM-Bildern

DOM steht in georäumlichen Produktionsabläufen meist für **Digital Orthophoto Map**. OrthoViewer erlaubt Vektorgeometrien direkt auf DOM, Orthofoto oder Orthomosaik.

- **Punkte**: Fehler, Kontrollpunkte, Feldnotizen, Prüfziele.
- **Linien**: Straßen, Grenzen, Transekte, Leitungen, Wege, Distanzmessungen.
- **Polygone**: Flurstücke, Arbeitsbereiche, Dachflächen, Felder, Flächenmessungen.

Der Workflow ist schnell: Werkzeug auswählen, auf das DOM klicken, Label eingeben und weiterzeichnen. Annotationen können angezeigt, verborgen, gemessen, gruppiert, gelöscht und exportiert werden.

### Export als Vektordatei

Punkt-, Linien- und Polygonergebnisse können als GeoJSON exportiert werden. Die Datei kann in GIS-Software, Berichten, Automationen oder Issue-Tracking weiterverwendet werden. Korrekte Platzierung und Export hängen von Modelltransformation und Koordinatenreferenzinformationen im GeoTIFF ab.

### Kartentouren und Videoexport

Der Kartentour-Editor speichert Kartenansichten als Keyframes. Sie können Stopps benennen, Zeiten setzen, Annotationstext hinzufügen, Punkt-/Linien-/Polygon-Callouts wählen, 16:9 oder 9:16 nutzen, Intro/Outro-Branding konfigurieren und Tour JSON importieren oder exportieren.

Wenn der Browser die gewählten Encoding-Einstellungen unterstützt, rendert OrthoViewer die Tourframes lokal und exportiert ein Video. Das eignet sich für Kundenupdates, Drohnenkartierungsberichte, Standorterklärungen und Präsentationsclips.

## Typische Workflows

1. **Schneller GeoTIFF-Review**: tiled GeoTIFF oder BigTIFF öffnen, pan/zoom nutzen und bei Bedarf Annotation oder Tour starten.
2. **DOM / Orthomosaik-QA**: Nähte, Lücken, Unschärfe, Kanten, Dächer, Felder oder Abdeckung prüfen; Punkte, Linien, Polygone hinzufügen; GeoJSON exportieren.
3. **GeoJSON-Overlay-Vergleich**: Projektgrenzen oder bekannte Features importieren, mit dem Raster vergleichen und neue Annotationen exportieren.
4. **Kundentaugliche Tour und Video**: Keyframes speichern, Erklärungen und Geometrien hinzufügen, Wiedergabe prüfen und Video exportieren.

## Unterstützte Rasterkonzepte

OrthoViewer ist für lokale tiled GeoTIFF-Workflows gebaut: Classic TIFF und BigTIFF, IFD/subIFD-Level, tiled TIFF-Blöcke, vorhandene Pyramidenlevel, Worker-basiertes Parsen und Decoding, Browser-Cache und gängige TIFF-Kompressionen, soweit vom Browser unterstützt.

Wichtiger Hinweis: OrthoViewer zielt aktuell auf **tiled GeoTIFF**. Stripped TIFF wird nicht unterstützt und sollte vor dem Öffnen in tiled GeoTIFF umgewandelt werden.

## Dokumentation, Feedback und Anforderungen

Dieses Repository dient als Dokumentation, Produktfeedback und Anforderungssammlung für OrthoViewer. Probleme, Verbesserungen, bestimmte GeoTIFF- oder DOM-Szenarien sowie Wünsche zu Annotation, Messung, GeoJSON oder Video-Tour können als Issue eingereicht werden.

Öffentliches Repository: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Hilfreiche Issues enthalten Browser und Betriebssystem, den Rastertyp, den gewünschten Workflow, teilbare Screenshots oder Beispieldateien sowie das erwartete Verhalten für Annotation, Messung, Vektorexport, Tour-Bearbeitung oder Videoexport.

## Ausprobieren

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Bringen Sie ein tiled GeoTIFF, BigTIFF, Orthofoto oder Orthomosaik mit und erkunden Sie es direkt im Browser.

## Schlüsselwörter

GeoTIFF-Viewer, Online-GeoTIFF-Viewer, Browser-GeoTIFF-Viewer, TIF-Viewer, Orthofoto-Viewer, Orthomosaik-Viewer, DOM-Viewer, DOM-Annotation, DOM-Messung, georäumlicher Raster-Viewer, Rasterkarten-Viewer, Drohnenkartierung QA, UAV-Orthofoto-Prüfung, Punktannotation, Linienannotation, Polygonannotation, Distanzmessung, Flächenmessung, GeoJSON-Vektorexport, Web-GIS-Annotation, geführte Kartentour, Browser-Videoexport, lokales GIS.
