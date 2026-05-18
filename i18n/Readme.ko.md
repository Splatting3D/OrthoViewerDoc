[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: 정사영상, DOM, 정사모자이크, 래스터 지도를 위한 브라우저 GeoTIFF 뷰어

**OrthoViewer**는 대용량 지리공간 래스터 영상을 브라우저에서 열고, 탐색하고, 주석을 달고, 측정하고, 공유할 수 있는 로컬 우선 GeoTIFF 뷰어입니다. 무거운 데스크톱 GIS를 실행하지 않고도 빠르게 검토할 수 있습니다.

플랫폼: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

드론 매핑 산출물, UAV 정사모자이크, 항공영상, 위성영상, 타일 GeoTIFF, BigTIFF, 로컬 정사영상 자료를 다룬다면 OrthoViewer로 파일을 로컬에 둔 채 브라우저에서 바로 확인할 수 있습니다.

## 소개 영상

아래 영상은 대용량 래스터를 열고, 지도를 탐색하고, 주석을 추가하고, 검토와 공유에 적합한 결과로 만드는 과정을 보여줍니다.

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

영상 링크: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## OrthoViewer가 필요한 이유

강력한 GIS 도구는 많지만 단순 확인 작업에는 과할 때가 많습니다. OrthoViewer는 다음과 같은 질문에 빠르게 답하기 위해 만들어졌습니다.

- 큰 GeoTIFF 또는 BigTIFF를 빠르게 열 수 있는가?
- DOM 또는 정사모자이크가 정렬되고 깨끗하며 완전한가?
- 점, 선, 폴리곤을 그려 거리와 면적을 측정할 수 있는가?
- 주석 결과를 GeoJSON 벡터 파일로 내보낼 수 있는가?
- 고객이나 팀을 위한 짧은 지도 투어 또는 브라우저 렌더링 영상을 만들 수 있는가?

OrthoViewer는 온라인 GeoTIFF viewer, orthophoto viewer, DOM annotation and measurement tool, raster map viewer, 가벼운 Web GIS 작업공간입니다.

## 핵심 가치

**로컬 우선 파일 처리.** 브라우저에서 로컬 `.tif` 또는 `.tiff` 파일을 엽니다. 먼저 서버에 업로드하는 흐름을 전제로 하지 않습니다.

**대용량 래스터 탐색.** 타일 렌더링, Worker 기반 GeoTIFF 처리, 캐시 워밍, MapLibre 팬/줌으로 큰 영상을 지도처럼 탐색합니다.

**보기에서 결과물까지.** DOM 영상 위 점/선/폴리곤 주석 측정, GeoJSON 벡터 내보내기, 지도 투어, 로컬 영상 내보내기를 강조합니다.

## 주요 기능

### 브라우저에서 대용량 GeoTIFF와 정사영상 열기

GeoTIFF를 드래그 앤 드롭하거나 홈에서 로컬 파일을 선택합니다. OrthoViewer는 TIFF 인덱스를 파싱하고 소스 이미지 레벨을 감지해 래스터를 지도형 작업공간에 표시합니다.

### 부드러운 타일 래스터 탐색

파일을 열면 OrthoViewer는 인터랙티브 래스터 지도로 표시합니다. 사용자 정의 `geotiff://` 타일 프로토콜, MapLibre 렌더링, 보이는 뷰포트 우선 로딩, 백그라운드 캐시 워밍, 브라우저 생성 WebP 타일을 사용합니다.

### DOM 영상 위 점, 선, 폴리곤 주석과 측정

DOM은 지리공간 제작에서 보통 **Digital Orthophoto Map**을 의미합니다. OrthoViewer는 DOM, 정사영상, 정사모자이크 위에 직접 벡터 도형을 그릴 수 있습니다.

- **점 주석**: 결함, 검사 대상, 기준점, 현장 메모.
- **선 주석**: 도로, 경계, 단면, 통로, 거리 측정.
- **폴리곤 주석**: 구역, 작업 범위, 지붕면, 농경지, 면적 측정.

점/선/폴리곤 도구를 선택하고 DOM 래스터를 클릭한 뒤 라벨을 입력하면 계속 그릴 수 있습니다. 주석은 표시, 숨김, 측정, 정리, 삭제, 내보내기가 가능합니다.

### 벡터 파일로 내보내기

주석 결과는 GeoJSON 벡터 파일로 내보낼 수 있습니다. GIS 소프트웨어, 보고서, 자동화 파이프라인, 이슈 추적에 사용할 수 있습니다. 정확한 배치와 내보내기는 GeoTIFF의 모델 변환 및 좌표 참조 정보에 의존합니다.

### 지도 투어와 영상 내보내기

지도 투어 편집기에서 현재 뷰를 키프레임으로 저장하고, 정지 시간과 이동 시간, 주석 텍스트, 점/선/폴리곤 콜아웃, 16:9 또는 9:16 방향, 인트로/아웃트로 브랜딩을 설정할 수 있습니다. 미리보기 후 Tour JSON을 가져오거나 내보낼 수 있습니다.

브라우저가 선택한 인코딩 설정을 지원하면 OrthoViewer는 투어 프레임을 로컬에서 렌더링하고 영상을 내보냅니다. 고객 업데이트, 드론 매핑 진행 보고, 현장 설명, 지리영상 프레젠테이션에 유용합니다.

## 일반적인 워크플로

1. **빠른 GeoTIFF 검토**: 타일 GeoTIFF 또는 BigTIFF를 열고 팬/줌 후 필요하면 주석 또는 투어 도구를 엽니다.
2. **DOM / 정사모자이크 QA**: 이음새, 누락, 흐림, 경계, 지붕, 경작지, 조사 범위를 확인하고 점/선/폴리곤을 추가해 GeoJSON을 내보냅니다.
3. **GeoJSON 오버레이 비교**: 프로젝트 경계나 기존 피처를 가져와 래스터와 비교하고 새 주석을 내보냅니다.
4. **고객용 지도 투어 영상**: 키프레임, 설명, 도형을 추가하고 재생을 확인한 뒤 영상을 내보냅니다.

## 지원하는 래스터 개념

OrthoViewer는 로컬 타일 GeoTIFF 워크플로를 대상으로 합니다. Classic TIFF와 BigTIFF 인덱싱, IFD/subIFD 레벨 감지, 타일 TIFF 블록 접근, 기존 피라미드 레벨 선택, Worker 기반 파싱/디코딩, 브라우저 캐시 관리, 브라우저가 지원하는 TIFF 압축 형식을 다룹니다.

중요: 현재 대상은 **타일 GeoTIFF**입니다. stripped TIFF 저장 방식은 지원하지 않으므로 열기 전에 tiled GeoTIFF로 변환해야 합니다.

## 문서, 피드백, 기능 요청

이 저장소는 OrthoViewer 플랫폼의 문서, 제품 피드백, 요구사항 수집 공간입니다. 문제, 워크플로 개선, 특정 GeoTIFF 또는 DOM 제작 시나리오, 주석 측정, GeoJSON, 영상 투어 관련 제안은 issue로 남겨 주세요.

공개 저장소: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

유용한 issue에는 브라우저와 운영체제, 래스터 유형, 수행하려던 워크플로, 공유 가능한 스크린샷이나 샘플 파일, 원하는 주석 측정, 벡터 내보내기, 투어 편집 또는 영상 내보내기 동작을 포함해 주세요.

## 사용해 보기

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

타일 GeoTIFF, BigTIFF, 정사영상 또는 정사모자이크 파일을 준비해 브라우저에서 직접 탐색해 보세요.

## 키워드

GeoTIFF 뷰어, 온라인 GeoTIFF 뷰어, 브라우저 GeoTIFF 뷰어, TIF 뷰어, 정사영상 뷰어, 정사모자이크 뷰어, DOM 뷰어, DOM 주석, DOM 측정, 지리공간 래스터 뷰어, 래스터 지도 뷰어, 드론 매핑 QA, UAV 정사영상 검사, 점 주석, 선 주석, 폴리곤 주석, 거리 측정, 면적 측정, GeoJSON 벡터 내보내기, Web GIS 주석, 가이드 지도 투어, 브라우저 영상 내보내기, 로컬 우선 GIS.
