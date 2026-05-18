[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer：面向正射影像、DOM、正射镶嵌图和栅格地图的浏览器 GeoTIFF 查看器

**OrthoViewer** 是一个本地优先的浏览器 GeoTIFF 查看器，适合需要快速打开、浏览、标注、测量并展示大体量地理栅格影像的用户，无需先启动复杂的桌面 GIS。

平台地址：[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

如果你处理无人机测绘成果、UAV 正射镶嵌图、航空影像、卫星影像、切片 GeoTIFF、BigTIFF 或本地正射影像档案，OrthoViewer 可以让你直接在浏览器中打开文件，将数据保留在本机，并快速完成查看、标注、测量和分享。

## 观看介绍视频

下面的视频介绍了 OrthoViewer 的核心流程：打开大体量栅格影像、在地图中浏览、添加标注和说明，并把影像内容转化为更容易审阅和分享的成果。

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

视频链接：[https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## OrthoViewer 解决什么问题

很多 GIS 工具很强大，但也很重。有时你并不需要完整的桌面 GIS 工程、远程瓦片服务或漫长的数据导入流程，只需要快速回答这些问题：

- 能否快速打开这个大型 GeoTIFF 或 BigTIFF？
- 这份 DOM 或正射镶嵌图是否完整、清晰、对齐良好？
- 能否在影像上标注点、线、面并完成距离或面积测量？
- 能否把标注结果导出为 GeoJSON 矢量文件？
- 能否快速制作一段面向客户或团队的地图导览视频？

OrthoViewer 专注于这个真实的查看与审阅闭环：它是一个在线 GeoTIFF viewer、正射影像 viewer、DOM 标注测量工具、栅格地图浏览器，也是一个轻量级 Web GIS 标注与展示工作台。

## 核心能力

**本地优先文件处理。** 通过浏览器打开本地 `.tif` 或 `.tiff` 文件，产品围绕本地浏览器处理设计，不要求先上传文件。

**大栅格流畅浏览。** OrthoViewer 使用切片渲染、Worker 侧 GeoTIFF 处理、缓存预热以及 MapLibre 平移缩放，让大体量影像拥有接近桌面地图工具的浏览体验。

**从查看到输出。** OrthoViewer 重点支持 DOM 影像上的点、线、面标注测量、GeoJSON 矢量导出、地图导览和本地视频导出。

## 主要功能

### 在浏览器中打开大型 GeoTIFF 和正射影像

拖拽 GeoTIFF 或从首页选择本地文件。OrthoViewer 会解析 TIFF 索引，识别源影像层级，并将栅格挂载到地图式工作台中。

### 流畅的切片栅格导航

文件打开后，OrthoViewer 会以交互式栅格地图的形式展示影像。你可以像使用地图一样平移、缩放和检查细节。底层使用 MapLibre、自定义 `geotiff://` 瓦片协议、可见视口优先加载、后台缓存预热和浏览器端 WebP 栅格瓦片生成。

### 在 DOM 影像上进行点、线、面标注测量

DOM 在地理生产流程中通常指 **Digital Orthophoto Map，数字正射影像图**。OrthoViewer 提供专门的 DOM 标注测量工作区，可在正射影像或正射镶嵌图上绘制矢量几何：

- **点标注**：缺陷、控制点、检查目标、现场备注或问题位置。
- **线标注**：道路、边界、断面线、管线、通道、距离测量。
- **面标注**：地块、施工区、屋顶区域、作物区、面积测量或关注区域。

工作流强调高效易用：选择点、线或面工具，在 DOM 栅格上点击，输入标签，然后继续绘制。标注可显示、隐藏、测量、按类型组织、删除或导出。支持的数据可使用测地或平面测量模式。

### 导出矢量标注文件

在 DOM、正射影像或正射镶嵌图上完成标注后，可以将点、线、面结果导出为 GeoJSON 矢量文件，用于 GIS 软件、报告、自动化流程或问题跟踪。GeoJSON 定位与导出依赖 GeoTIFF 中必要的模型变换和坐标参考信息。

### 创建地图导览并导出视频

OrthoViewer 内置地图导览编辑器，可以把 GeoTIFF 中的多个视图保存为关键帧。你可以添加关键帧、调整停留和移动时长、添加说明文字、选择点线面导览标注、设置 16:9 横屏或 9:16 竖屏、配置开场和结尾品牌信息、预览播放并导出 Tour JSON。

当浏览器支持所选编码设置时，OrthoViewer 可以在本地渲染导览帧并导出视频。它适合客户汇报、无人机测绘进度报告、现场检查说明和地理影像展示短片。

## 典型工作流

1. **快速 GeoTIFF 查看**：打开切片 GeoTIFF 或 BigTIFF，平移缩放，使用总览面板保持空间上下文。
2. **DOM / 正射镶嵌图 QA**：检查接缝、缺口、模糊区域、边界、屋顶、作物区或测区覆盖，添加点线面标注并导出 GeoJSON。
3. **GeoJSON 叠加对比**：导入项目边界或已知要素，与正射影像对比，然后导出新的标注或导览标注数据。
4. **客户友好型导览视频**：保存关键帧，添加说明文字和几何标注，预览播放，并在浏览器支持时导出视频。

## 支持的栅格概念

OrthoViewer 面向本地切片 GeoTIFF 工作流，支持 Classic TIFF 与 BigTIFF 索引、IFD 与 subIFD 层级发现、切片 TIFF 块访问、现有 TIFF 金字塔层级选择、Worker 侧解析解码和浏览器缓存管理，并在浏览器支持时处理常见 TIFF 压缩类型。

重要兼容性说明：OrthoViewer 当前目标是 **切片 GeoTIFF**。不支持 stripped TIFF 存储，打开前应将 stripped TIFF 转换为 tiled GeoTIFF。

## 文档、反馈与需求收集

本仓库将作为 OrthoViewer 平台的文档、产品反馈和需求收集空间。如果你发现问题、希望改进某个工作流、需要支持特定 GeoTIFF 或 DOM 生产场景，或对标注测量、GeoJSON、视频导览体验有建议，欢迎通过 issue 反馈。

公开仓库：[https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

有帮助的 issue 通常包括浏览器与操作系统、数据类型、想完成的工作流、可分享的截图或样例文件，以及你期望的标注测量、矢量导出、导览编辑或视频导出行为。

## 立即体验

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

带上一份切片 GeoTIFF、BigTIFF、正射影像或正射镶嵌图，在浏览器中直接探索。

## 关键词

GeoTIFF 查看器，在线 GeoTIFF 查看器，浏览器 GeoTIFF 查看器，TIF 查看器，正射影像查看器，正射镶嵌图查看器，DOM 查看器，DOM 标注，DOM 测量，地理空间栅格查看器，栅格地图查看器，无人机测绘质检，UAV 正射影像检查，点标注，线标注，面标注，距离测量，面积测量，GeoJSON 矢量导出，Web GIS 标注，地图导览，浏览器视频导出，本地优先 GIS。
