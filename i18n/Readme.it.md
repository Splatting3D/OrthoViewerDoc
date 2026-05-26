[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visualizzatore GeoTIFF rapido nel browser per ortofoto, ortomosaici e mappe raster

**OrthoViewer** è un visualizzatore GeoTIFF local-first basato sul browser, pensato per chi deve aprire, ispezionare, annotare, misurare e presentare grandi immagini raster geospaziali senza avviare un pesante pacchetto GIS desktop.

Apri la piattaforma qui: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Se lavori con deliverable di mappatura drone, ortomosaici UAV, immagini di rilievo aereo, scene satellitari, file GeoTIFF tiled, raster BigTIFF o archivi locali di ortofoto, OrthoViewer offre un modo diretto per visualizzare il file nel browser, mantenere i dati sulla tua macchina e passare rapidamente dall'ispezione alla comunicazione.

## Guarda il video introduttivo

Il breve video qui sotto presenta il workflow OrthoViewer: aprire un raster grande, muoversi sulla mappa, aggiungere contesto utile e trasformare un'immagine geospaziale in qualcosa di più facile da revisionare e condividere.

[![Guarda il video introduttivo OrthoViewer](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Link diretto al video: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Perché esiste OrthoViewer

Molti workflow GIS sono potenti ma pesanti. A volte non serve un progetto GIS desktop completo, un tile server remoto o un lungo processo di import. Ti serve solo rispondere a domande come:

- Posso aprire rapidamente questo grande file GeoTIFF o BigTIFF?
- Questo ortomosaico è allineato, completo e visivamente pulito?
- Posso segnare un punto, tracciare una linea, delimitare un'area ed esportare il risultato come GeoJSON?
- Posso creare una breve guided map tour o un video renderizzato nel browser per un cliente, un collega o uno stakeholder?
- Posso mantenere questa revisione leggera senza costruire un progetto GIS completo?

OrthoViewer si concentra su quel ciclo pratico di visualizzazione e revisione. È un visualizzatore GeoTIFF online veloce per file locali, un visualizzatore di ortofoto per grandi deliverable raster, un visualizzatore di mappe raster per QA rapida e un workspace web GIS leggero per annotazione e presentazione.

## Promessa principale del prodotto

**Gestione locale dei file.** Apri un file locale `.tif` o `.tiff` dal browser. Il prodotto è costruito attorno all'elaborazione locale nel browser piuttosto che richiedere un upload prima della visualizzazione.

**Navigazione in raster grandi.** Il visualizzatore usa tiled rendering, elaborazione GeoTIFF lato worker, cache warming e pan/zoom MapLibre così immagini massive possono essere esplorate con sensazione di mappa desktop.

**Azione dopo la visualizzazione.** OrthoViewer enfatizza annotazione di punti, linee e poligoni su immagini DOM, strumenti di misura pratici, export vettoriale GeoJSON, guided map tour ed export video locale.

## Funzionalità principali

### Aprire grandi file GeoTIFF e ortofoto nel browser

Trascina e rilascia un GeoTIFF o scegli un file locale dalla homepage. OrthoViewer analizza l'indice TIFF, rileva i livelli immagine sorgente e monta il raster in un workbench stile mappa. Puoi aprire un file per ispezione o selezionare due file `.tif` / `.tiff` allineati per entrare in modalità confronto.

### Navigazione raster tiled fluida

Dopo l'apertura, OrthoViewer lo presenta come mappa raster interattiva. Puoi eseguire pan, zoom e ispezionare l'immagine in un'interfaccia mappa familiare. Internamente, OrthoViewer usa un protocollo tile `geotiff://` personalizzato con rendering MapLibre, priorità tile del viewport visibile, cache warming in background e tile raster WebP generate nel browser.

### Confrontare due GeoTIFF allineati

OrthoViewer può aprire due file GeoTIFF locali contemporaneamente per confronto visivo quando i file includono metadati CRS e transform compatibili. La modalità confronto supporta telecamere mappa sincronizzate, layout affiancati sinistra/destra o sopra/sotto e confronto swipe trascinabile in direzione orizzontale o verticale.

È utile per rilievi prima/dopo, controlli progetto/costruito, voli drone ripetuti, immagini stagionali, avanzamento lavori e revisione qualità tra due deliverable raster. In modalità swipe, i keyframe del tour possono anche ricordare la posizione swipe così una presentazione guidata mostra lo stesso stato di confronto durante la riproduzione.

### Ispezionare metadati, overview e aspetto dell'immagine

Il workbench include una finestra metadati GeoTIFF per dimensione file, formato TIFF, layout di storage, dimensioni immagine, dimensione tile, compressione, GeoKeys, campi model transform, livelli sorgente, NoData e tag documento correlati dove disponibili. Una piccola overview map può mostrare l'extent completo del raster e il viewport corrente durante la navigazione.

Per ispezione visiva, il pannello miglioramento immagine fornisce preset e controlli manuali per contrasto, luminosità, saturazione e nitidezza. Queste regolazioni sono aiuti di visualizzazione lato browser; aiutano a revisionare ortofoto a basso contrasto, immagini di sito sbiadite o dettaglio raster denso senza modificare il file originale.

### Annotare e misurare punti, linee e aree poligonali su immagini DOM

OrthoViewer include un workspace dedicato di annotazione e misura DOM. DOM di solito significa **Digital Orthophoto Map** nei workflow di produzione geospaziale: un'ortofoto o ortomosaico corretto utilizzabile come riferimento raster tipo mappa.

- **Annotazioni punto** per posizioni, difetti, punti di controllo, note di campo o obiettivi di ispezione.
- **Annotazioni linea** per strade, confini, transect, tracciati di servizi, percorsi di accesso e controlli distanza.
- **Annotazioni poligono** per parcelle, zone lavoro, sezioni tetto, appezzamenti coltivati, regioni cut/fill o aree di interesse.

Il workflow è progettato per essere abbastanza veloce per revisione sul campo e QA rivolta al cliente: scegli strumento punto, linea o poligono, clicca sul raster DOM, etichetta il risultato e continua a disegnare. Le misure possono essere mostrate o nascoste e i dataset supportati possono usare modalità di misura geodesic o cartesian.

### Importare, sovrapporre ed esportare dati vettoriali GeoJSON

Dopo aver disegnato annotazioni punto, linea e poligono su un DOM, ortofoto o ortomosaico, puoi esportare il risultato come file vettoriale GeoJSON per software GIS, report, pipeline di automazione o issue tracking. Lo workspace annotazione standalone può anche importare feature GeoJSON, posizionarle sulla mappa quando il raster contiene i metadati di georeferenziazione richiesti, raggruppare annotazioni per tipo geometria, mostrare etichette e misure e riesportare il set aggiornato.

L'editor map tour supporta anche import GeoJSON overlay per confini progetto, feature note, aree lavoro pianificate o layer issue. Le feature overlay importate possono essere mostrate durante l'editing del tour e opzionalmente incluse nell'export GeoJSON annotazioni tour. Posizionamento ed export GeoJSON dipendono dal GeoTIFF che contiene le informazioni model transform e di riferimento coordinate richieste.

### Creare guided map tour ed esportare video

OrthoViewer include un editor map tour per viste mappa salvate attraverso un GeoTIFF. Aggiungi keyframe, rinomina stop, regola timing, aggiungi testo annotazione, scegli geometria callout punto/linea/poligono, ridimensiona caselle testo annotazione, scegli landscape 16:9 o portrait 9:16, configura branding intro/outro, anteprima riproduzione ed esporta tour JSON.

L'editor include un onboarding walkthrough, import/export per tour JSON, un rail keyframe riordinabile, preset configurabili di risoluzione e frame rate per export video e controlli comparison-aware quando due raster sono aperti. Nei workflow di confronto, mappe primaria e secondaria possono avere testo annotazione indipendente condividendo la stessa geometria punto, linea o poligono.

Quando il browser supporta le impostazioni di encoding video selezionate, OrthoViewer può renderizzare localmente i frame del tour ed esportare un video dalla sequenza guided map. È utile per aggiornamenti client, report progresso drone mapping, spiegazioni ispezione sito e clip presentazione da immagini raster geospaziali.

### Interfaccia localizzata

La piattaforma include un selettore lingua e stringhe interfaccia localizzate per inglese, cinese semplificato, giapponese, coreano, turco, tedesco, russo, francese, spagnolo, italiano, arabo e portoghese brasiliano. Il visualizzatore resta browser-local indipendentemente dalla lingua selezionata.

## Workflow tipici

1. **Revisione GeoTIFF rapida:** apri un GeoTIFF tiled o BigTIFF, esegui pan e zoom, usa pannelli metadati e overview, regola miglioramento immagine, poi apri strumenti annotazione o tour quando serve output condivisibile.
2. **Confronto due raster:** apri due GeoTIFF allineati, passa tra viste swipe e affiancate, confronta layout sinistra/destra o sopra/sotto e cattura stati confronto nei keyframe map tour.
3. **QA DOM / ortomosaico:** controlla cuciture, gap, aree sfocate, bordi, dettagli tetto, appezzamenti o copertura rilievo; aggiungi annotazioni punto, linea o poligono; mostra misure geodesic o cartesian; esporta GeoJSON.
4. **Confronto GeoJSON overlay:** importa confini progetto o feature note, confrontale con il raster ed esporta nuove annotazioni o dati annotazioni tour.
5. **Map tour e video per clienti:** salva keyframe, aggiungi testo annotazione esplicativo e geometria, anteprima riproduzione ed esporta video se il browser supporta le impostazioni selezionate.

## Concetti raster supportati

OrthoViewer è costruito per workflow GeoTIFF tiled locali, inclusi indicizzazione Classic TIFF e BigTIFF, scoperta livelli IFD e subIFD, accesso blocchi tiled TIFF, selezione overview da livelli piramide TIFF esistenti, parsing e decoding basato su worker, gestione cache browser e tipi compressione TIFF comuni dove il browser lo consente.

Nota compatibilità importante: OrthoViewer punta a file **tiled GeoTIFF**. Lo storage stripped TIFF non è supportato nel visualizzatore attuale, quindi i TIFF stripped vanno convertiti in tiled GeoTIFF prima dell'apertura.

Il confronto due file richiede inoltre metadati di georeferenziazione che possano posizionare il raster secondario nello spazio mappa primario. File con CRS mancante, CRS non supportato, metadati transform mancanti o sistemi di riferimento coordinate non corrispondenti non possono essere confrontati nel visualizzatore browser attuale.

## Documentazione, feedback e richieste funzionalità

Questo repository è usato come spazio documentazione, feedback prodotto e raccolta requisiti per la piattaforma OrthoViewer. Se trovi un problema, vuoi suggerire un miglioramento workflow, serve supporto per uno scenario GeoTIFF o DOM production specifico, o hai un'idea per una migliore esperienza annotazione, misura, GeoJSON o video tour, puoi aprire un issue.

Repository pubblico: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Report issue utili includono browser e sistema operativo, tipo raster coinvolto, workflow che stavi tentando di completare, screenshot o file campione quando condivisibili, e comportamento desiderato per annotazione, misura, export vettoriale, editing tour o export video.

## Provalo

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Porta un GeoTIFF tiled, BigTIFF, ortofoto o ortomosaico ed esploralo direttamente nel browser.

## Parole chiave

visualizzatore GeoTIFF, visualizzatore GeoTIFF online, visualizzatore GeoTIFF browser, visualizzatore TIF, visualizzatore ortofoto, visualizzatore ortomosaico, visualizzatore DOM, annotazione DOM, misura DOM, visualizzatore raster geospaziale, visualizzatore mappa raster, QA mappatura drone, ispezione ortofoto UAV, confronto GeoTIFF, confronto ortomosaico, confronto swipe, confronto raster affiancato, miglioramento immagine, metadati GeoTIFF, overview map, annotazione punto, annotazione linea, annotazione poligono, misura distanza, misura area, misura geodesic, misura cartesian, import GeoJSON, overlay GeoJSON, export vettoriale GeoJSON, annotazione web GIS, guided map tour, export video browser, GIS local-first.
