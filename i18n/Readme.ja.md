[English](../Readme.md) | [简体中文](Readme.zh-CN.md) | [日本語](Readme.ja.md) | [한국어](Readme.ko.md) | [Türkçe](Readme.tr.md) | [Deutsch](Readme.de.md) | [Русский](Readme.ru.md) | [Français](Readme.fr.md) | [Español](Readme.es.md) | [Italiano](Readme.it.md) | [العربية](Readme.ar.md) | [Português (Brasil)](Readme.pt-BR.md)

# OrthoViewer: オルソ画像、DOM、オルソモザイク、ラスターマップ向けブラウザ GeoTIFF ビューア

**OrthoViewer** は、巨大な地理空間ラスターデータをブラウザで開き、閲覧し、注釈を付け、計測し、共有するためのローカルファーストな GeoTIFF ビューアです。重いデスクトップ GIS を起動せずに、現場確認やレビューをすばやく進められます。

プラットフォーム: [https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

ドローン測量成果、UAV オルソモザイク、航空写真、衛星画像、タイル化 GeoTIFF、BigTIFF、ローカルのオルソ画像を扱う場合、OrthoViewer はファイルをローカルに保ったままブラウザで直接確認できるワークフローを提供します。

## 紹介動画

この動画では、大きなラスターデータを開き、地図上を移動し、注釈を加え、レビューや共有に使える成果へ変える流れを紹介します。

<iframe width="100%" height="420" src="https://www.youtube.com/embed/GVZg_SMNAHM" title="OrthoViewer introduction video" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

動画リンク: [https://www.youtube.com/watch?v=GVZg_SMNAHM](https://www.youtube.com/watch?v=GVZg_SMNAHM)

## OrthoViewer が必要な理由

多くの GIS ワークフローは強力ですが、確認だけには重すぎることがあります。OrthoViewer は次のような作業に集中します。

- 大きな GeoTIFF または BigTIFF をすばやく開く。
- DOM やオルソモザイクの欠け、ぼけ、つなぎ目、範囲を確認する。
- 点、線、ポリゴンで注釈し、距離や面積を計測する。
- 注釈結果を GeoJSON ベクターファイルとして書き出す。
- クライアントやチーム向けに短い地図ツアーや動画を作成する。

OrthoViewer はオンライン GeoTIFF viewer、orthophoto viewer、DOM annotation and measurement tool、raster map viewer、軽量 Web GIS ワークスペースとして使えます。

## 主な特徴

**ローカルファースト。** ブラウザからローカルの `.tif` / `.tiff` ファイルを開きます。最初にサーバーへアップロードする前提ではありません。

**大規模ラスターナビゲーション。** タイル描画、Worker 側 GeoTIFF 処理、キャッシュウォーミング、MapLibre のパン・ズームにより、大きな画像を地図のように操作できます。

**見るだけで終わらない。** DOM 画像上での点・線・面の注釈計測、GeoJSON ベクター書き出し、地図ツアー、ローカル動画書き出しを重視しています。

## 機能

### ブラウザで大きな GeoTIFF とオルソ画像を開く

GeoTIFF をドラッグ&ドロップするか、ホーム画面からローカルファイルを選択します。OrthoViewer は TIFF インデックスを解析し、画像レベルを検出し、ラスタを地図型ワークベンチに表示します。

### タイル化ラスタのスムーズな閲覧

ファイルを開くと、OrthoViewer はインタラクティブなラスターマップとして表示します。カスタム `geotiff://` タイルプロトコル、MapLibre 描画、表示中ビューポート優先ロード、バックグラウンドキャッシュ、ブラウザ生成 WebP タイルによって、静的画像プレビューよりも地図ビューアに近い操作感を実現します。

### DOM 画像上の点・線・面注釈と計測

DOM は地理空間制作では通常 **Digital Orthophoto Map** を意味します。OrthoViewer では、その DOM、オルソ画像、オルソモザイク上に直接ベクター形状を描けます。

- **点注釈**: 欠陥、検査対象、基準点、現場メモ。
- **線注釈**: 道路、境界、断面、導線、距離計測。
- **ポリゴン注釈**: 区画、作業範囲、屋根面、圃場、面積計測。

点・線・面ツールを選び、DOM ラスタ上をクリックし、ラベルを入力して続けて描くだけです。注釈は表示、非表示、計測、削除、整理、エクスポートが可能です。

### ベクターファイルとして書き出し

注釈結果は GeoJSON ベクターファイルとして書き出せます。GIS ソフト、報告書、自動処理、課題管理に渡せます。正しい配置と書き出しには、GeoTIFF に必要なモデル変換と座標参照情報が含まれている必要があります。

### 地図ツアーと動画書き出し

地図ツアーエディタでは、現在の地図ビューをキーフレームとして保存し、停止時間、移動時間、注釈テキスト、点・線・面のコールアウト、16:9 または 9:16、イントロとアウトロのブランディングを設定できます。プレビュー後、Tour JSON を読み書きできます。

ブラウザが選択したエンコード設定をサポートする場合、OrthoViewer はツアーフレームをローカルでレンダリングし、動画を書き出せます。クライアント更新、ドローン測量の進捗報告、現場説明、地理空間画像のプレゼンに役立ちます。

## 典型的なワークフロー

1. **GeoTIFF のクイックレビュー**: タイル化 GeoTIFF または BigTIFF を開き、パン・ズームし、必要に応じて注釈やツアーツールを使います。
2. **DOM / オルソモザイク QA**: つなぎ目、欠け、ぼけ、境界、屋根、圃場、測量範囲を確認し、点・線・面を追加して GeoJSON を書き出します。
3. **GeoJSON オーバーレイ比較**: 境界や既知フィーチャを取り込み、ラスタと比較して、新しい注釈やツアー注釈を出力します。
4. **クライアント向けツアー動画**: キーフレーム、説明、ジオメトリを追加し、再生を確認して動画を書き出します。

## 対応ラスタ概念

OrthoViewer はローカルのタイル化 GeoTIFF ワークフロー向けです。Classic TIFF / BigTIFF インデックス、IFD / subIFD レベル検出、タイルブロックアクセス、既存ピラミッドレベル選択、Worker 側解析とデコード、ブラウザキャッシュ管理、ブラウザ対応範囲の TIFF 圧縮形式を扱います。

重要: 現在の対象は **タイル化 GeoTIFF** です。stripped TIFF ストレージは未対応のため、開く前に tiled GeoTIFF へ変換してください。

## ドキュメント、フィードバック、要望

このリポジトリは OrthoViewer プラットフォームのドキュメント、製品フィードバック、要件収集の場です。不具合、ワークフロー改善、特定の GeoTIFF / DOM 制作シナリオ、注釈計測、GeoJSON、動画ツアーに関する要望は issue で歓迎します。

公開リポジトリ: [https://github.com/Splatting3D/OrthoViewerDoc](https://github.com/Splatting3D/OrthoViewerDoc)

有用な issue には、ブラウザと OS、データ種別、実行したいワークフロー、共有可能なスクリーンショットやサンプル、期待する注釈計測・ベクター出力・ツアー編集・動画出力の動作を含めてください。

## 試す

[https://orthoviewer.splatting3d.com/](https://orthoviewer.splatting3d.com/)

タイル化 GeoTIFF、BigTIFF、オルソ画像、またはオルソモザイクを用意して、ブラウザで直接探索してください。

## キーワード

GeoTIFF ビューア、オンライン GeoTIFF ビューア、ブラウザ GeoTIFF ビューア、TIF ビューア、オルソ画像ビューア、オルソモザイクビューア、DOM ビューア、DOM 注釈、DOM 計測、地理空間ラスタービューア、ラスターマップビューア、ドローンマッピング QA、UAV オルソ画像検査、点注釈、線注釈、ポリゴン注釈、距離計測、面積計測、GeoJSON ベクター出力、Web GIS 注釈、ガイド付き地図ツアー、ブラウザ動画出力、ローカルファースト GIS。
