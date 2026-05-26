[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: visualizador GeoTIFF rápido no navegador para ortofotos, ortomosaicos e mapas raster

**OrthoViewer** é um visualizador GeoTIFF local-first baseado no navegador, feito para quem precisa abrir, inspecionar, anotar, medir e apresentar imagens raster geoespaciais grandes sem iniciar um pacote GIS desktop pesado.

Abra a plataforma aqui: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Se você trabalha com entregáveis de mapeamento com drones, ortomosaicos UAV, imagens de levantamento aéreo, cenas de satélite, arquivos GeoTIFF tiled, rasters BigTIFF ou arquivos locais de ortofotos, o OrthoViewer oferece uma forma direta de visualizar o arquivo no navegador, manter os dados na sua máquina e passar rapidamente da inspeção à comunicação.

## Assista ao vídeo de introdução

O vídeo curto abaixo apresenta o fluxo de trabalho do OrthoViewer: abrir um raster grande, mover-se pelo mapa, adicionar contexto útil e transformar uma imagem geoespacial em algo mais fácil de revisar e compartilhar.

[![Assista ao vídeo de introdução do OrthoViewer](https://img.youtube.com/vi/GVZg_SMNAHM/maxresdefault.jpg)](https://www.youtube.com/watch?v=GVZg_SMNAHM)

Link direto do vídeo: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Por que o OrthoViewer existe

Muitos fluxos de trabalho GIS são poderosos, mas pesados. Às vezes você não precisa de um projeto GIS desktop completo, de um servidor de tiles remoto ou de um processo de importação longo. Você só precisa responder perguntas como:

- Posso abrir rapidamente este arquivo GeoTIFF ou BigTIFF grande?
- Este ortomosaico está alinhado, completo e visualmente limpo?
- Posso marcar um ponto, traçar uma linha, delimitar uma área e exportar o resultado como GeoJSON?
- Posso criar uma guided map tour curta ou um vídeo renderizado no navegador para um cliente, colega ou stakeholder?
- Posso manter esta revisão leve sem construir um projeto GIS completo?

O OrthoViewer foca nesse ciclo prático de visualização e revisão. É um visualizador GeoTIFF online rápido para arquivos locais, um visualizador de ortofotos para entregáveis raster grandes, um visualizador de mapas raster para QA rápida e um workspace web GIS leve para anotação e apresentação.

## Promessa principal do produto

**Manipulação local de arquivos.** Você abre um arquivo local `.tif` ou `.tiff` no navegador. O produto é construído em torno do processamento local no navegador, em vez de exigir upload antes da visualização.

**Navegação em rasters grandes.** O visualizador usa tiled rendering, processamento GeoTIFF no worker, cache warming e pan/zoom com MapLibre para que imagens massivas possam ser exploradas com sensação de mapa desktop.

**Ação após a visualização.** O OrthoViewer enfatiza anotação de pontos, linhas e polígonos em imagens DOM, ferramentas de medição práticas, exportação vetorial GeoJSON, guided map tours e exportação de vídeo local.

## Principais recursos

### Abrir arquivos GeoTIFF e ortofoto grandes no navegador

Arraste e solte um GeoTIFF ou escolha um arquivo local na página inicial. O OrthoViewer analisa o índice TIFF, detecta níveis de imagem de origem e monta o raster em um workbench estilo mapa. Você pode abrir um arquivo para inspeção ou selecionar dois arquivos `.tif` / `.tiff` alinhados para entrar no modo comparação.

### Navegação raster tiled fluida

Após abrir um arquivo, o OrthoViewer o apresenta como um mapa raster interativo. Você pode mover, dar zoom e inspecionar a imagem em uma interface de mapa familiar. Internamente, o OrthoViewer usa um protocolo de tiles `geotiff://` personalizado com renderização MapLibre, prioridade de tiles do viewport visível, cache warming em segundo plano e tiles raster WebP gerados no navegador.

### Comparar dois GeoTIFF alinhados

O OrthoViewer pode abrir dois arquivos GeoTIFF locais ao mesmo tempo para comparação visual quando os arquivos incluem metadados CRS e transform compatíveis. O modo comparação suporta câmeras de mapa sincronizadas, layouts lado a lado esquerda/direita ou superior/inferior e comparação swipe arrastável em direções horizontal ou vertical.

Isso é útil para levantamentos antes/depois, verificações projeto vs construído, voos repetidos de drones, imagens sazonais, progresso de construção e revisão de qualidade entre dois entregáveis raster. No modo swipe, keyframes do tour também podem lembrar a posição swipe para que uma apresentação guiada mostre o mesmo estado de comparação durante a reprodução.

### Inspecionar metadados, overview e aparência da imagem

O workbench inclui um diálogo de metadados GeoTIFF para tamanho do arquivo, formato TIFF, layout de armazenamento, dimensões da imagem, tamanho de tile, compressão, GeoKeys, campos model transform, níveis de origem, NoData e tags de documento relacionadas quando disponíveis. Um pequeno overview map pode mostrar a extensão completa do raster e o viewport atual enquanto você navega.

Para inspeção visual, o painel de melhoria de imagem fornece presets e controles manuais de contraste, brilho, saturação e nitidez. Esses ajustes são auxílios de visualização no navegador; ajudam a revisar ortofotos de baixo contraste, imagens de site desbotadas ou detalhe raster denso sem alterar o arquivo original.

### Anotar e medir pontos, linhas e áreas poligonais em imagens DOM

O OrthoViewer inclui um workspace dedicado de anotação e medição DOM. DOM geralmente significa **Digital Orthophoto Map** em fluxos de produção geoespacial: uma ortofoto ou ortomosaico corrigido utilizável como referência raster tipo mapa.

- **Anotações de ponto** para locais, defeitos, pontos de controle, notas de campo ou alvos de inspeção.
- **Anotações de linha** para estradas, limites, transectos, traçados de utilidades, rotas de acesso e verificações de distância.
- **Anotações poligonais** para parcelas, zonas de trabalho, seções de telhado, talhões agrícolas, regiões cut/fill ou áreas de interesse.

O fluxo é projetado para ser rápido o suficiente para revisão de campo e QA voltada ao cliente: escolha ferramenta de ponto, linha ou polígono, clique no raster DOM, rotule o resultado e continue desenhando. Medições podem ser mostradas ou ocultadas, e conjuntos de dados compatíveis podem usar modos de medição geodesic ou cartesian.

### Importar, sobrepor e exportar dados vetoriais GeoJSON

Após desenhar anotações de ponto, linha e polígono em um DOM, ortofoto ou ortomosaico, você pode exportar o resultado como arquivo vetorial GeoJSON para software GIS, relatórios, pipelines de automação ou rastreamento de issues. O workspace de anotação standalone também pode importar features GeoJSON, colocá-las no mapa quando o raster contém os metadados de georreferenciamento necessários, agrupar anotações por tipo de geometria, mostrar rótulos e medições e reexportar o conjunto atualizado.

O editor de map tour também suporta importação GeoJSON overlay para limites de projeto, features conhecidas, áreas de trabalho planejadas ou camadas de issues. Features overlay importadas podem ser mostradas durante a edição do tour e opcionalmente incluídas ao exportar GeoJSON de anotações do tour. Colocação e exportação GeoJSON dependem do GeoTIFF conter as informações model transform e de referência de coordenadas necessárias.

### Criar guided map tours e exportar vídeos

O OrthoViewer inclui um editor de map tour para visualizações de mapa salvas através de um GeoTIFF. Adicione keyframes, renomeie paradas, ajuste timing, adicione texto de anotação, escolha geometria callout ponto/linha/polígono, redimensione caixas de texto de anotação, escolha paisagem 16:9 ou retrato 9:16, configure branding intro/outro, visualize a reprodução e exporte tour JSON.

O editor inclui um onboarding walkthrough, importação/exportação de tour JSON, um rail de keyframes reordenável, presets configuráveis de resolução e taxa de quadros para exportação de vídeo e controles conscientes de comparação quando dois rasters estão abertos. Em fluxos de comparação, mapas primário e secundário podem ter texto de anotação independente compartilhando a mesma geometria de ponto, linha ou polígono.

Quando o navegador suporta as configurações de codificação de vídeo selecionadas, o OrthoViewer pode renderizar frames do tour localmente e exportar um vídeo a partir da sequência guided map. Isso é útil para atualizações a clientes, relatórios de progresso de drone mapping, explicações de inspeção de site e clipes de apresentação a partir de imagens raster geoespaciais.

### Interface localizada

A plataforma inclui um seletor de idioma e strings de interface localizadas para inglês, chinês simplificado, japonês, coreano, turco, alemão, russo, francês, espanhol, italiano, árabe e português brasileiro. O visualizador permanece local no navegador independentemente do idioma selecionado.

## Fluxos de trabalho típicos

1. **Revisão GeoTIFF rápida:** abra um GeoTIFF tiled ou BigTIFF, mova e dê zoom, use painéis de metadados e overview, ajuste melhoria de imagem e abra ferramentas de anotação ou tour quando precisar de saída compartilhável.
2. **Comparação de dois rasters:** abra dois GeoTIFF alinhados, alterne entre visualizações swipe e lado a lado, compare layouts esquerda/direita ou superior/inferior e capture estados de comparação em keyframes de map tour.
3. **QA DOM / ortomosaico:** verifique costuras, lacunas, áreas borradas, bordas, detalhes de telhado, talhões ou cobertura de levantamento; adicione anotações de ponto, linha ou polígono; mostre medições geodesic ou cartesian; exporte GeoJSON.
4. **Comparação GeoJSON overlay:** importe limites de projeto ou features conhecidas, compare-as com o raster e exporte novas anotações ou dados de anotações do tour.
5. **Map tour e vídeo voltados ao cliente:** salve keyframes, adicione texto explicativo de anotação e geometria, visualize a reprodução e exporte vídeo se seu navegador suportar as configurações selecionadas.

## Conceitos raster suportados

O OrthoViewer é construído para fluxos GeoTIFF tiled locais, incluindo indexação Classic TIFF e BigTIFF, descoberta de níveis IFD e subIFD, acesso a blocos tiled TIFF, seleção de overview a partir de níveis de pirâmide TIFF existentes, parsing e decoding baseado em worker, gerenciamento de cache do navegador e tipos de compressão TIFF comuns quando o navegador permite.

Nota de compatibilidade importante: o OrthoViewer visa arquivos **tiled GeoTIFF**. Armazenamento stripped TIFF não é suportado no visualizador atual, então TIFFs stripped devem ser convertidos para tiled GeoTIFF antes de abrir.

A comparação de dois arquivos exige adicionalmente metadados de georreferenciamento que possam colocar o raster secundário no espaço do mapa primário. Arquivos com CRS ausente, CRS não suportado, metadados transform ausentes ou sistemas de referência de coordenadas incompatíveis não podem ser comparados no visualizador de navegador atual.

## Documentação, feedback e solicitações de recursos

Este repositório é usado como espaço de documentação, feedback do produto e coleta de requisitos para a plataforma OrthoViewer. Se você encontrar um problema, quiser sugerir uma melhoria de fluxo, precisar de suporte para um cenário GeoTIFF ou DOM production específico, ou tiver uma ideia para uma melhor experiência de anotação, medição, GeoJSON ou video tour, você pode abrir um issue.

Repositório público: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Relatórios de issue úteis incluem navegador e sistema operacional, tipo de raster envolvido, fluxo que você tentava completar, capturas de tela ou arquivos de amostra quando compartilháveis, e o comportamento desejado para anotação, medição, exportação vetorial, edição de tour ou exportação de vídeo.

## Experimente

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Traga um GeoTIFF tiled, BigTIFF, ortofoto ou ortomosaico e explore-o diretamente no seu navegador.

## Palavras-chave

visualizador GeoTIFF, visualizador GeoTIFF online, visualizador GeoTIFF navegador, visualizador TIF, visualizador ortofoto, visualizador ortomosaico, visualizador DOM, anotação DOM, medição DOM, visualizador raster geoespacial, visualizador mapa raster, QA mapeamento drones, inspeção ortofoto UAV, comparação GeoTIFF, comparação ortomosaico, comparação swipe, comparação raster lado a lado, melhoria de imagem, metadados GeoTIFF, overview map, anotação ponto, anotação linha, anotação polígono, medição de distância, medição de área, medição geodesic, medição cartesian, importação GeoJSON, overlay GeoJSON, exportação vetorial GeoJSON, anotação web GIS, guided map tour, exportação vídeo navegador, GIS local-first.
