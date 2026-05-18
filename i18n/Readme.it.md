[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visualizzatore GeoTIFF nel browser per ortofoto, DOM, ortomosaici e mappe raster

**OrthoViewer** è un visualizzatore GeoTIFF local-first per aprire, esplorare, annotare, misurare e presentare grandi raster geospaziali direttamente nel browser, senza avviare un GIS desktop pesante.

Piattaforma: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Se lavori con rilievi drone, ortomosaici UAV, immagini aeree, scene satellitari, tiled GeoTIFF, BigTIFF o archivi locali di ortofoto, OrthoViewer ti permette di mantenere il file sul tuo computer e ispezionarlo nel browser.

## Video introduttivo

Il video mostra il flusso OrthoViewer: aprire un grande raster, navigare nella mappa, aggiungere contesto e trasformare l’immagine in materiale utile per revisione e condivisione.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Link diretto: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Perché OrthoViewer

Molti strumenti GIS sono potenti, ma troppo pesanti per una revisione rapida. OrthoViewer aiuta a:

- aprire rapidamente GeoTIFF o BigTIFF di grandi dimensioni;
- controllare DOM e ortomosaici per allineamento, buchi, sfocature e copertura;
- disegnare punti, linee e poligoni e misurare distanze o aree;
- esportare annotazioni come file vettoriale GeoJSON;
- creare map tour o video per clienti e team.

OrthoViewer è un online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer e workspace Web GIS leggero.

## Principi

**File locali prima di tutto.** Apri un `.tif` o `.tiff` locale dal browser. Il flusso non richiede un upload preliminare.

**Navigazione di raster grandi.** Rendering tiled, elaborazione GeoTIFF in Worker, cache warming e pan/zoom MapLibre rendono l’immagine navigabile come una mappa.

**Dalla visualizzazione al risultato.** OrthoViewer mette al centro annotazioni e misure di punti, linee e poligoni su DOM, export GeoJSON, tour guidati ed export video locale.

## Funzionalità

### Aprire grandi GeoTIFF e ortofoto nel browser

Trascina un GeoTIFF o scegli un file locale. OrthoViewer legge l’indice TIFF, rileva i livelli sorgente e mostra il raster in un workspace cartografico.

### Navigazione raster tiled

Il file viene visualizzato come mappa raster interattiva. OrthoViewer usa protocollo `geotiff://`, MapLibre, priorità al viewport visibile, cache in background e tile WebP generate nel browser.

### Annotazione e misura su DOM

Nei flussi geospaziali, DOM significa spesso **Digital Orthophoto Map**. OrthoViewer permette di disegnare geometrie vettoriali direttamente su DOM, ortofoto o ortomosaici.

- **Punti**: difetti, target, punti di controllo, note di campo.
- **Linee**: strade, confini, transetti, corridoi, misure di distanza.
- **Poligoni**: particelle, aree di lavoro, tetti, campi, misure di superficie.

Il flusso è rapido: scegli uno strumento, clicca sul raster DOM, aggiungi un’etichetta e continua. Le annotazioni possono essere mostrate, nascoste, misurate, ordinate, eliminate ed esportate.

### Export vettoriale

I risultati possono essere esportati come GeoJSON per GIS, report, automazioni o issue tracking. Posizionamento ed export corretti dipendono dalla trasformazione modello e dalle informazioni di riferimento coordinate nel GeoTIFF.

### Tour mappa ed export video

L’editor di tour salva viste mappa come keyframe. Puoi nominare tappe, regolare tempi, aggiungere testo, callout punto/linea/poligono, scegliere 16:9 o 9:16, configurare intro/outro e importare/esportare Tour JSON.

Se il browser supporta le impostazioni di encoding selezionate, OrthoViewer renderizza localmente i frame ed esporta un video. È utile per aggiornamenti cliente, report drone, spiegazioni di sito e presentazioni.

## Workflow tipici

1. **Revisione rapida GeoTIFF**: apri tiled GeoTIFF o BigTIFF, naviga e usa annotazioni o tour quando serve.
2. **QA DOM / ortomosaico**: controlla giunte, buchi, sfocature, bordi, tetti, campi e copertura; annota; esporta GeoJSON.
3. **Confronto GeoJSON**: importa limiti o feature note, confrontale con il raster ed esporta nuove annotazioni.
4. **Video tour per clienti**: salva keyframe, aggiungi spiegazioni e geometrie, controlla playback ed esporta video.

## Concetti raster supportati

OrthoViewer è pensato per workflow tiled GeoTIFF locali: Classic TIFF e BigTIFF, livelli IFD/subIFD, accesso a blocchi tiled TIFF, livelli piramidali esistenti, parsing/decoding in Worker, cache browser e compressioni TIFF supportate dal browser.

Nota: OrthoViewer supporta il target **tiled GeoTIFF**. Lo storage stripped TIFF non è supportato; va convertito in tiled GeoTIFF prima dell’apertura.

## Documentazione, feedback e richieste

Questo repository raccoglie documentazione, feedback di prodotto e requisiti per OrthoViewer. Problemi, miglioramenti, scenari GeoTIFF o DOM, idee su annotation measurement, GeoJSON o video tour sono benvenuti come issue.

Repository pubblico: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Un issue utile include browser e sistema operativo, tipo di raster, workflow desiderato, screenshot o file di esempio condivisibili e comportamento atteso per annotation measurement, vector export, tour editing o video export.

## Prova

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Porta un tiled GeoTIFF, BigTIFF, orthophoto o orthomosaic ed esploralo direttamente nel browser.

## Parole chiave

visualizzatore GeoTIFF, visualizzatore GeoTIFF online, visualizzatore GeoTIFF nel browser, visualizzatore TIF, visualizzatore ortofoto, visualizzatore ortomosaico, visualizzatore DOM, annotazione DOM, misura DOM, visualizzatore raster geospaziale, visualizzatore mappa raster, QA mappatura drone, ispezione ortofoto UAV, annotazione punto, annotazione linea, annotazione poligono, misura distanza, misura area, export vettoriale GeoJSON, annotazione Web GIS, tour mappa guidato, export video browser, GIS local-first.
