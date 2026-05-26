[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: Schneller Browser-GeoTIFF-Viewer für Orthofotos, Orthomosaike und Rasterkarten

**OrthoViewer** ist ein lokal orientierter, browserbasierter GeoTIFF-Viewer für alle, die große georäumliche Rasterbilder öffnen, prüfen, annotieren, messen und präsentieren müssen, ohne dafür ein schweres Desktop-GIS zu starten.

Plattform hier öffnen: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Wenn Sie mit Drohnenkartierungs-Lieferungen, UAV-Orthomosaiken, Luftbildern, Satellitenszenen, tiled GeoTIFF-Dateien, BigTIFF-Rastern oder lokalen Orthofoto-Archiven arbeiten, bietet OrthoViewer einen direkten Weg, die Datei im Browser anzuzeigen, die Daten auf Ihrem Rechner zu behalten und schnell von der Prüfung zur Kommunikation zu gelangen.

## Einführungsvideo ansehen

Das kurze Video unten stellt den OrthoViewer-Workflow vor: ein großes Raster öffnen, durch die Karte navigieren, nützlichen Kontext hinzufügen und ein georäumliches Bild leichter prüf- und teilbar machen.

[![OrthoViewer-Einführungsvideo ansehen](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Direkter Videolink: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Warum es OrthoViewer gibt

Viele GIS-Workflows sind leistungsfähig, aber schwergewichtig. Manchmal brauchen Sie kein vollständiges Desktop-GIS-Projekt, keinen Remote-Tile-Server und keinen langen Importprozess. Sie wollen nur Fragen beantworten wie:

- Kann ich diese große GeoTIFF- oder BigTIFF-Datei schnell öffnen?
- Ist dieses Orthomosaik ausgerichtet, vollständig und visuell sauber?
- Kann ich einen Punkt markieren, eine Linie ziehen, einen Bereich umreißen und das Ergebnis als GeoJSON exportieren?
- Kann ich eine kurze geführte Kartentour oder ein im Browser gerendertes Video für Kunden, Teammitglieder oder Stakeholder erstellen?
- Kann ich diese Prüfung leichtgewichtig halten, ohne ein vollständiges GIS-Projekt aufzubauen?

OrthoViewer konzentriert sich auf diese praktische Betrachtungs- und Prüfschleife. Es ist ein schneller Online-GeoTIFF-Viewer für lokale Dateien, ein Orthofoto-Viewer für große Raster-Lieferungen, ein Rasterkarten-Viewer für schnelle QA und ein leichter Web-GIS-Arbeitsbereich für Annotation und Präsentation.

## Kernversprechen des Produkts

**Lokale Dateiverarbeitung.** Sie öffnen eine lokale `.tif`- oder `.tiff`-Datei im Browser. Das Produkt ist auf browserlokale Verarbeitung ausgelegt, statt vor dem Ansehen einen Upload zu verlangen.

**Navigation großer Raster.** Der Viewer nutzt Tiled Rendering, Worker-seitige GeoTIFF-Verarbeitung, Cache-Warming und MapLibre-Pan/Zoom, damit riesige Bilder mit einem desktopähnlichen Kartengefühl erkundet werden können.

**Vom Betrachten zur Aktion.** OrthoViewer betont Punkt-, Linien- und Polygon-Annotation auf DOM-Bildern, praktische Messwerkzeuge, GeoJSON-Vektorexport, geführte Kartentouren und lokalen Videoexport.

## Hauptfunktionen

### Große GeoTIFF- und Orthofoto-Dateien im Browser öffnen

Ziehen Sie ein GeoTIFF per Drag-and-drop oder wählen Sie eine lokale Datei auf der Startseite. OrthoViewer parst den TIFF-Index, erkennt Quellbildlevel und bindet das Raster in eine kartenartige Arbeitsfläche ein. Sie können eine Datei zur Prüfung öffnen oder zwei ausgerichtete `.tif`- / `.tiff`-Dateien wählen, um in den Vergleichsmodus zu wechseln.

### Flüssige tiled Raster-Navigation

Nach dem Öffnen zeigt OrthoViewer das Bild als interaktive Rasterkarte. Sie können in einer vertrauten Kartenoberfläche schwenken, zoomen und das Bild prüfen. Im Hintergrund nutzt OrthoViewer ein eigenes `geotiff://`-Tile-Protokoll, MapLibre-Rendering, sichtbereichsorientierte Tile-Priorität, Hintergrund-Cache-Warming und im Browser erzeugte WebP-Rastertiles.

### Zwei ausgerichtete GeoTIFFs vergleichen

OrthoViewer kann zwei lokale GeoTIFF-Dateien gleichzeitig öffnen und visuell vergleichen, wenn die Dateien kompatible CRS- und Transform-Metadaten enthalten. Der Vergleichsmodus unterstützt synchronisierte Kartenkameras, links/rechts- oder oben/unten-Nebeneinander-Layouts und ziehbaren Swipe-Vergleich in horizontaler oder vertikaler Richtung.

Das ist nützlich für Vorher/Nachher-Vermessungen, Soll-Ist-Prüfungen, wiederholte Drohnenflüge, saisonale Bilder, Baufortschritt und Qualitätsprüfungen zwischen zwei Raster-Lieferungen. Im Swipe-Modus können Tour-Keyframes auch die Swipe-Position speichern, sodass eine geführte Präsentation denselben Vergleichszustand während der Wiedergabe zeigen kann.

### Metadaten, Übersicht und Bilddarstellung prüfen

Die Arbeitsfläche enthält einen GeoTIFF-Metadaten-Dialog für Dateigröße, TIFF-Format, Speicherlayout, Bildabmessungen, Tile-Größe, Kompression, GeoKeys, Modelltransformationsfelder, Quelllevel, NoData und zugehörige Dokument-Tags, sofern verfügbar. Eine kleine Übersichtskarte kann die gesamte Rasterausdehnung und den aktuellen Viewport während der Navigation anzeigen.

Für die visuelle Prüfung bietet das Bildverbesserungs-Panel Presets und manuelle Regler für Kontrast, Helligkeit, Sättigung und Schärfe. Diese Anpassungen sind browserseitige Betrachtungshilfen; sie helfen bei der Prüfung von kontrastarmen Orthofotos, ausgewaschenen Geländebildern oder dichten Rasterdetails, ohne die Originaldatei zu verändern.

### Punkte, Linien und Polygonflächen auf DOM-Bildern annotieren und messen

OrthoViewer enthält einen dedizierten DOM-Annotations- und Mess-Arbeitsbereich. DOM bedeutet in georäumlichen Produktions-Workflows meist **Digital Orthophoto Map**: ein korrigiertes Orthofoto oder Orthomosaik, das als kartenähnliche Rasterreferenz genutzt werden kann.

- **Punktannotationen** für Standorte, Defekte, Kontrollpunkte, Feldnotizen oder Prüfziele.
- **Linienannotationen** für Straßen, Grenzen, Transekte, Leitungsverläufe, Zufahrten und Distanzprüfungen.
- **Polygonannotationen** für Flurstücke, Arbeitszonen, Dachflächen, Felder, Cut/Fill-Bereiche oder Interessengebiete.

Der Workflow ist schnell genug für Feldprüfungen und kundenorientierte QA: Punkt-, Linien- oder Polygonwerkzeug wählen, auf das DOM-Raster klicken, Ergebnis beschriften und weiterzeichnen. Messungen können ein- oder ausgeblendet werden, und unterstützte Datensätze können geodätische oder kartesische Messmodi nutzen.

### GeoJSON-Vektordaten importieren, überlagern und exportieren

Nach dem Zeichnen von Punkt-, Linien- und Polygon-Annotationen auf einem DOM, Orthofoto oder Orthomosaik können Sie das Ergebnis als GeoJSON-Vektordatei für GIS-Software, Berichte, Automationspipelines oder Issue-Tracking exportieren. Der eigenständige Annotations-Arbeitsbereich kann auch GeoJSON-Features importieren, sie auf der Karte platzieren, wenn das Raster die erforderlichen Georeferenz-Metadaten enthält, Annotationen nach Geometrietyp gruppieren, Labels und Messungen anzeigen und den aktualisierten Satz erneut exportieren.

Der Kartentour-Editor unterstützt auch GeoJSON-Overlay-Import für Projektgrenzen, bekannte Features, geplante Arbeitsbereiche oder Issue-Layer. Importierte Overlay-Features können während der Tour-Bearbeitung angezeigt und optional beim Export von Tour-Annotations-GeoJSON einbezogen werden. GeoJSON-Platzierung und -Export hängen davon ab, dass das GeoTIFF die erforderlichen Modelltransformations- und Koordinatenreferenzinformationen enthält.

### Geführte Kartentouren erstellen und Videos exportieren

OrthoViewer enthält einen Kartentour-Editor für gespeicherte Kartenansichten durch ein GeoTIFF. Keyframes hinzufügen, Stopps umbenennen, Timing anpassen, Annotationstext hinzufügen, Punkt-/Linien-/Polygon-Callout-Geometrie wählen, Annotationstextboxen skalieren, Querformat 16:9 oder Hochformat 9:16 wählen, Intro/Outro-Branding konfigurieren, Wiedergabe voranzeigen und Tour-JSON exportieren.

Der Editor enthält eine Onboarding-Walkthrough, Import/Export für Tour-JSON, eine neu sortierbare Keyframe-Leiste, konfigurierbare Auflösungs- und Framerate-Presets für Videoexport und vergleichsbewusste Steuerungen, wenn zwei Raster geöffnet sind. In Vergleichs-Workflows können primäre und sekundäre Karten unabhängigen Annotationstext teilen, während dieselbe Punkt-, Linien- oder Polygongeometrie gemeinsam genutzt wird.

Wenn der Browser die gewählten Video-Encoding-Einstellungen unterstützt, kann OrthoViewer Tour-Frames lokal rendern und ein Video aus der geführten Kartensequenz exportieren. Das ist nützlich für Kundenupdates, Drohnenkartierungs-Fortschrittsberichte, Standortinspektions-Erklärungen und Präsentationsclips aus georäumlichen Rasterbildern.

### Lokalisierte Oberfläche

Die Plattform enthält eine Sprachauswahl und lokalisierte Oberflächenstrings für Englisch, Vereinfachtes Chinesisch, Japanisch, Koreanisch, Türkisch, Deutsch, Russisch, Französisch, Spanisch, Italienisch, Arabisch und Brasilianisches Portugiesisch. Der Viewer bleibt unabhängig von der gewählten Sprache browserlokal.

## Typische Workflows

1. **Schneller GeoTIFF-Review:** tiled GeoTIFF oder BigTIFF öffnen, schwenken und zoomen, Metadaten- und Übersichtspanels nutzen, Bildverbesserung anpassen und bei Bedarf Annotation- oder Tour-Tools öffnen, wenn teilbare Ausgabe nötig ist.
2. **Zwei-Raster-Vergleich:** zwei ausgerichtete GeoTIFFs öffnen, zwischen Swipe- und Nebeneinander-Ansicht wechseln, links/rechts- oder oben/unten-Layouts vergleichen und Vergleichszustände in Kartentour-Keyframes erfassen.
3. **DOM / Orthomosaik-QA:** Nähte, Lücken, Unschärfe, Kanten, Dachdetails, Felder oder Vermessungsabdeckung prüfen; Punkt-, Linien- oder Polygon-Annotationen hinzufügen; geodätische oder kartesische Messungen anzeigen; GeoJSON exportieren.
4. **GeoJSON-Overlay-Vergleich:** Projektgrenzen oder bekannte Features importieren, mit dem Raster vergleichen und neue Annotationen oder Tour-Annotationsdaten exportieren.
5. **Kundentaugliche Kartentour und Video:** Keyframes speichern, erklärenden Annotationstext und Geometrie hinzufügen, Wiedergabe voranzeigen und Video exportieren, wenn der Browser die gewählten Einstellungen unterstützt.

## Unterstützte Rasterkonzepte

OrthoViewer ist für lokale tiled GeoTIFF-Workflows gebaut, einschließlich Classic-TIFF- und BigTIFF-Indizierung, IFD- und subIFD-Level-Erkennung, tiled TIFF-Blockzugriff, Übersichtsauswahl aus vorhandenen TIFF-Pyramidenleveln, Worker-basiertes Parsen und Decoding, Browser-Cache-Management und gängiger TIFF-Kompressionstypen, soweit der Browser dies unterstützt.

Wichtiger Kompatibilitätshinweis: OrthoViewer zielt auf **tiled GeoTIFF**-Dateien ab. Stripped-TIFF-Speicherung wird im aktuellen Viewer nicht unterstützt; stripped TIFFs sollten vor dem Öffnen in tiled GeoTIFF konvertiert werden.

Der Zwei-Datei-Vergleich erfordert zusätzlich Georeferenz-Metadaten, die das sekundäre Raster im primären Kartenraum platzieren können. Dateien mit fehlendem CRS, nicht unterstütztem CRS, fehlenden Transform-Metadaten oder nicht übereinstimmenden Koordinatenreferenzsystemen können im aktuellen Browser-Viewer nicht verglichen werden.

## Dokumentation, Feedback und Feature-Anfragen

Dieses Repository dient als Dokumentations-, Produktfeedback- und Anforderungssammlungsraum für die OrthoViewer-Plattform. Wenn Sie ein Problem finden, eine Workflow-Verbesserung vorschlagen, Unterstützung für ein bestimmtes GeoTIFF- oder DOM-Produktionsszenario benötigen oder eine Idee für eine bessere Annotation-, Mess-, GeoJSON- oder Video-Tour-Erfahrung haben, können Sie gerne ein Issue eröffnen.

Öffentliches Repository: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Hilfreiche Issue-Berichte enthalten Browser und Betriebssystem, den betroffenen Rastertyp, den Workflow, den Sie abschließen wollten, Screenshots oder Beispieldateien, sofern teilbar, sowie das erwartete Verhalten für Annotation, Messung, Vektorexport, Tour-Bearbeitung oder Videoexport.

## Ausprobieren

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Bringen Sie ein tiled GeoTIFF, BigTIFF, Orthofoto oder Orthomosaik mit und erkunden Sie es direkt in Ihrem Browser.

## Schlüsselwörter

GeoTIFF-Viewer, Online-GeoTIFF-Viewer, Browser-GeoTIFF-Viewer, TIF-Viewer, Orthofoto-Viewer, Orthomosaik-Viewer, DOM-Viewer, DOM-Annotation, DOM-Messung, georäumlicher Raster-Viewer, Rasterkarten-Viewer, Drohnenkartierung QA, UAV-Orthofoto-Prüfung, GeoTIFF-Vergleich, Orthomosaik-Vergleich, Swipe-Vergleich, Nebeneinander-Rastervergleich, Bildverbesserung, GeoTIFF-Metadaten, Übersichtskarte, Punktannotation, Linienannotation, Polygonannotation, Distanzmessung, Flächenmessung, geodätische Messung, kartesische Messung, GeoJSON-Import, GeoJSON-Overlay, GeoJSON-Vektorexport, Web-GIS-Annotation, geführte Kartentour, Browser-Videoexport, lokales GIS.
