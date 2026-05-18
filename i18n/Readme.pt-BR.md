[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visualizador GeoTIFF no navegador para ortofotos, DOM, ortomosaicos e mapas raster

**OrthoViewer** é um visualizador GeoTIFF local-first para abrir, navegar, anotar, medir e apresentar grandes rasters geoespaciais diretamente no navegador, sem iniciar um GIS desktop pesado.

Plataforma: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Se você trabalha com entregáveis de mapeamento por drone, ortomosaicos UAV, imagens aéreas, cenas de satélite, tiled GeoTIFF, BigTIFF ou arquivos locais de ortofoto, o OrthoViewer permite manter o arquivo no seu computador e explorá-lo no navegador.

## Vídeo de introdução

O vídeo mostra o fluxo do OrthoViewer: abrir um raster grande, navegar pelo mapa, adicionar contexto e transformar a imagem em material útil para revisão e compartilhamento.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Link direto: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Por que OrthoViewer

Muitos fluxos GIS são poderosos, mas pesados demais para uma revisão rápida. O OrthoViewer ajuda a:

- abrir rapidamente um GeoTIFF ou BigTIFF grande;
- revisar um DOM ou ortomosaico quanto a alinhamento, falhas, desfoque e cobertura;
- desenhar pontos, linhas e polígonos e medir distância ou área;
- exportar anotações como arquivo vetorial GeoJSON;
- criar um tour de mapa ou vídeo para clientes e equipes.

OrthoViewer funciona como online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer e espaço Web GIS leve.

## Promessa central

**Arquivos locais primeiro.** Você abre um `.tif` ou `.tiff` local pelo navegador. O fluxo não depende de enviar o arquivo para um servidor antes da visualização.

**Navegação em rasters grandes.** Renderização tiled, processamento GeoTIFF em Worker, cache warming e pan/zoom MapLibre tornam imagens grandes navegáveis como mapas.

**Da visualização ao resultado.** OrthoViewer prioriza anotação e medição de pontos, linhas e polígonos em DOM, exportação vetorial GeoJSON, tours guiados e exportação local de vídeo.

## Recursos principais

### Abrir GeoTIFF e ortofotos grandes no navegador

Arraste um GeoTIFF ou escolha um arquivo local. O OrthoViewer lê o índice TIFF, detecta níveis da imagem e monta o raster em uma área de trabalho de mapa.

### Navegação tiled raster

Depois de abrir, o OrthoViewer mostra a imagem como mapa raster interativo. Ele usa protocolo `geotiff://`, MapLibre, prioridade para o viewport visível, cache em segundo plano e tiles WebP gerados no navegador.

### Anotação e medição em DOM

Em produção geoespacial, DOM geralmente significa **Digital Orthophoto Map**. O OrthoViewer permite desenhar geometria vetorial diretamente sobre DOM, ortofotos ou ortomosaicos.

- **Pontos**: defeitos, alvos, pontos de controle, notas de campo.
- **Linhas**: estradas, limites, transectos, corredores, medição de distância.
- **Polígonos**: parcelas, áreas de trabalho, telhados, talhões, medição de área.

O fluxo é rápido: escolha uma ferramenta, clique sobre o raster DOM, adicione um rótulo e continue desenhando. As anotações podem ser exibidas, ocultadas, medidas, organizadas, removidas e exportadas.

### Exportar arquivos vetoriais

Os resultados podem ser exportados como GeoJSON para GIS, relatórios, automações ou issue tracking. O posicionamento e a exportação corretos dependem da transformação do modelo e das informações de referência de coordenadas no GeoTIFF.

### Tours de mapa e exportação de vídeo

O editor de tours salva visualizações como keyframes. Você pode nomear paradas, ajustar tempos, adicionar texto, usar callouts de ponto/linha/polígono, escolher 16:9 ou 9:16, configurar branding de intro/outro e importar/exportar Tour JSON.

Quando o navegador suporta as configurações de codificação escolhidas, o OrthoViewer renderiza os frames localmente e exporta um vídeo. Isso é útil para atualizações de clientes, relatórios de drone mapping, explicações de inspeção e apresentações.

## Fluxos típicos

1. **Revisão rápida de GeoTIFF**: abra um tiled GeoTIFF ou BigTIFF, navegue e use anotações ou tour quando precisar de saída compartilhável.
2. **QA de DOM / ortomosaico**: revise costuras, falhas, desfoque, limites, telhados, lavouras e cobertura; adicione geometria; exporte GeoJSON.
3. **Comparação GeoJSON**: importe limites ou feições conhecidas, compare com o raster e exporte novas anotações.
4. **Vídeo de tour para cliente**: salve keyframes, adicione explicações e geometria, visualize a reprodução e exporte vídeo.

## Conceitos raster suportados

OrthoViewer foi criado para fluxos locais de tiled GeoTIFF: Classic TIFF e BigTIFF, níveis IFD/subIFD, acesso a blocos TIFF tiled, níveis de pirâmide existentes, parsing/decoding em Worker, cache do navegador e compressões TIFF suportadas pelo navegador.

Nota importante: OrthoViewer mira **tiled GeoTIFF**. Armazenamento stripped TIFF não é suportado; converta para tiled GeoTIFF antes de abrir.

## Documentação, feedback e solicitações

Este repositório é usado como espaço de documentação, feedback de produto e coleta de requisitos para o OrthoViewer. Problemas, melhorias de fluxo, cenários específicos de GeoTIFF ou DOM, ideias para annotation measurement, GeoJSON ou video tour são bem-vindos como issues.

Repositório público: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Um issue útil inclui navegador e sistema operacional, tipo de raster, workflow desejado, screenshots ou arquivos de exemplo compartilháveis e o comportamento esperado para annotation measurement, vector export, tour editing ou video export.

## Experimente

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Traga um tiled GeoTIFF, BigTIFF, orthophoto ou orthomosaic e explore diretamente no navegador.

## Palavras-chave

visualizador GeoTIFF, visualizador GeoTIFF online, visualizador GeoTIFF no navegador, visualizador TIF, visualizador de ortofoto, visualizador de ortomosaico, visualizador DOM, anotação DOM, medição DOM, visualizador raster geoespacial, visualizador de mapa raster, QA de mapeamento com drones, inspeção de ortofoto UAV, anotação de ponto, anotação de linha, anotação de polígono, medição de distância, medição de área, exportação vetorial GeoJSON, anotação Web GIS, tour guiado de mapa, exportação de vídeo no navegador, GIS local-first.
