[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: браузерный GeoTIFF-viewer для ортофото, DOM, ортомозаик и растровых карт

**OrthoViewer** — локально ориентированный браузерный просмотрщик GeoTIFF для больших геопространственных растров. Он помогает открывать, просматривать, аннотировать, измерять и демонстрировать данные без запуска тяжелого настольного GIS.

Платформа: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Если вы работаете с результатами drone mapping, UAV orthomosaic, аэрофотосъемкой, спутниковыми сценами, tiled GeoTIFF, BigTIFF или локальными архивами ортофото, OrthoViewer позволяет открыть файл прямо в браузере и оставить данные на вашей машине.

## Вводное видео

Видео показывает основной workflow: открыть большой растр, перемещаться по карте, добавить контекст и превратить изображение в материал для проверки или обмена.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Ссылка: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## Зачем нужен OrthoViewer

Многие GIS-инструменты мощные, но слишком тяжелые для быстрой проверки растра. OrthoViewer помогает ответить на практические вопросы:

- Можно ли быстро открыть большой GeoTIFF или BigTIFF?
- Чистая ли эта DOM или ортомозаика, нет ли пропусков и размытия?
- Можно ли поставить точки, линии и полигоны, измерить длину и площадь?
- Можно ли экспортировать аннотации как GeoJSON-вектор?
- Можно ли создать короткий map tour или видео для клиента и команды?

OrthoViewer подходит как online GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer и легкая Web GIS рабочая область.

## Основные принципы

**Локальная работа с файлами.** Вы открываете локальный `.tif` или `.tiff` в браузере. Рабочий процесс не требует предварительной загрузки на сервер.

**Навигация по большим растрам.** Tiled rendering, Worker-обработка GeoTIFF, cache warming и MapLibre pan/zoom дают ощущение карты даже для больших изображений.

**От просмотра к результату.** OrthoViewer делает акцент на аннотациях точками, линиями и полигонами на DOM, измерениях, GeoJSON export, guided map tours и локальном video export.

## Возможности

### Открытие больших GeoTIFF и ортофото в браузере

Перетащите GeoTIFF или выберите локальный файл. OrthoViewer читает TIFF index, определяет уровни изображения и отображает растр в картографической рабочей области.

### Плавная tiled raster навигация

После открытия файл отображается как интерактивная raster map. OrthoViewer использует custom `geotiff://` tile protocol, MapLibre rendering, приоритет видимого viewport, background cache warming и WebP tiles, создаваемые в браузере.

### Аннотации и измерения точек, линий и полигонов на DOM

DOM в геопространственном производстве обычно означает **Digital Orthophoto Map**. OrthoViewer позволяет рисовать векторную геометрию прямо на DOM, ортофото или ортомозаике.

- **Точки**: дефекты, контрольные точки, полевые заметки, цели проверки.
- **Линии**: дороги, границы, профили, трассы, измерение расстояния.
- **Полигоны**: участки, рабочие зоны, крыши, поля, измерение площади.

Выберите инструмент, кликните по DOM-растру, добавьте подпись и продолжайте. Аннотации можно показывать, скрывать, измерять, удалять, группировать и экспортировать.

### Экспорт векторных файлов

Результаты можно экспортировать как GeoJSON vector file для GIS, отчетов, автоматизации или issue tracking. Корректное размещение зависит от model transform и coordinate reference information внутри GeoTIFF.

### Map tours и экспорт видео

Редактор map tour сохраняет виды карты как keyframes. Можно задавать названия, время остановки и движения, annotation text, point/line/polygon callouts, 16:9 или 9:16, intro/outro branding, import/export Tour JSON.

Если браузер поддерживает выбранные настройки кодирования, OrthoViewer локально рендерит кадры тура и экспортирует видео. Это полезно для клиентских обновлений, drone mapping reports, объяснения инспекций и презентаций.

## Типовые сценарии

1. **Быстрый GeoTIFF review**: открыть tiled GeoTIFF или BigTIFF, перемещаться и масштабировать, затем открыть annotation или tour tools.
2. **DOM / orthomosaic QA**: проверить швы, пропуски, размытие, границы, крыши, поля и покрытие; добавить точки, линии, полигоны; экспортировать GeoJSON.
3. **Сравнение GeoJSON overlay**: импортировать границы или известные объекты, сравнить с растровой основой и экспортировать новые аннотации.
4. **Клиентский tour video**: сохранить keyframes, добавить пояснения и геометрию, проверить playback и экспортировать видео.

## Поддерживаемые raster concepts

OrthoViewer рассчитан на локальные tiled GeoTIFF workflows: Classic TIFF и BigTIFF indexing, IFD/subIFD level discovery, tiled TIFF block access, выбор существующих pyramid levels, Worker parsing/decoding, browser cache management и TIFF compression formats, поддерживаемые браузером.

Важно: OrthoViewer ориентирован на **tiled GeoTIFF**. Stripped TIFF не поддерживается; перед открытием его нужно конвертировать в tiled GeoTIFF.

## Документация, feedback и feature requests

Этот репозиторий используется для документации, обратной связи и сбора требований по OrthoViewer. Проблемы, улучшения workflow, конкретные GeoTIFF или DOM сценарии, идеи по annotation measurement, GeoJSON или video tour можно отправлять через issue.

Публичный репозиторий: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

Полезный issue включает браузер и операционную систему, тип растра, нужный workflow, доступные screenshots или sample files, а также ожидаемое поведение для annotation measurement, vector export, tour editing или video export.

## Попробовать

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

Возьмите tiled GeoTIFF, BigTIFF, orthophoto или orthomosaic и изучите его прямо в браузере.

## Ключевые слова

просмотрщик GeoTIFF, онлайн просмотрщик GeoTIFF, браузерный просмотрщик GeoTIFF, просмотрщик TIF, просмотрщик ортофото, просмотрщик ортомозаик, просмотрщик DOM, аннотации DOM, измерения DOM, просмотрщик геопространственных растров, просмотрщик растровых карт, QA drone mapping, проверка UAV orthophoto, точечная аннотация, линейная аннотация, полигональная аннотация, измерение расстояния, измерение площади, экспорт GeoJSON vector, Web GIS аннотации, guided map tour, browser video export, local-first GIS.
