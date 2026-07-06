# CIF Viewer

[English](#english) | [日本語](#japanese)

---

<a id="english"></a>
## English

**CIF Viewer** is a browser-based crystal structure viewer and report generator for CIF files.

It allows users to load one or more `.cif` files, inspect crystal structure information, visualize the structure in 3D, measure geometrical parameters, and export useful files for reports or computational workflows.

## Features

- Open CIF files by drag and drop or file selection
- Parse crystallographic information from CIF files
- Display unit-cell parameters and refinement information
- Show atomic coordinates, bond lengths, and bond angles
- Interactive 3D molecular and crystal structure visualization
- Multiple 3D display styles:
  - Stick
  - Ball-and-stick
  - Sphere
  - Space-filling
  - Thermal ellipsoid
- Molecular and packing views
- Unit-cell and axis views
- Atom labels and hydrogen visibility controls
- Measurement tools for:
  - Distances
  - Angles
  - Dihedral angles
  - Plane-to-plane angles
- Short-contact and hydrogen-bond visualization
- Bond-length and angle plotting
- CheckCIF support
- Export options:
  - Word report `.docx`
  - Excel table `.xlsx`
  - XYZ coordinates
  - Gaussian input file
  - 3D view images
- Dark and light themes
- Japanese and English interface
- Single-file HTML application

## Demo / Usage

Use this tool in either of the following ways.

### 1. Use the online version

Open the GitHub Pages site for this repository.

```text
https://<your-github-username>.github.io/<repository-name>/
```

Replace the URL above with the actual GitHub Pages URL of this project.

### 2. Use the local HTML file

Download `index.html` from this repository and open it directly in a web browser.

## How to Use

1. Open the web page or `index.html`.
2. Drag and drop one or more `.cif` files into the drop zone.
3. Inspect the parsed crystal data, atomic coordinates, bond lengths, and bond angles.
4. Use the 3D viewer to rotate, zoom, change display style, and inspect packing.
5. Use the measurement tools when needed.
6. Export reports, tables, coordinate files, Gaussian input files, or images.

## Requirements

An internet connection is required when using the HTML file as provided, because the application loads several external JavaScript libraries from CDNs.

Main libraries used:

- jQuery
- 3Dmol.js
- PptxGenJS
- docx
- ExcelJS

No installation is required.

## File Structure

```text
.
└── index.html
```

## Notes

- This tool is intended for quick inspection and visualization of CIF files.
- CIF parsing may depend on how the CIF file is formatted.
- Exported Gaussian input files should be checked before use in actual calculations.
- CheckCIF-related outputs should be interpreted together with the official CheckCIF report.

## License

This project is licensed under the MIT License.

This project uses external JavaScript libraries. Please refer to each library for its license and terms.

---

<a id="japanese"></a>
## 日本語

**CIF Viewer** は，CIF ファイルをブラウザ上で表示・解析するための結晶構造ビューア兼レポート生成ツールです．

`.cif` ファイルを読み込み，結晶情報，格子定数，原子座標，結合長，結合角などを確認できます．また，3D 構造表示，測定，図表作成，レポート出力にも対応しています．

## 機能

- CIF ファイルのドラッグ＆ドロップ読み込み
- 複数 CIF ファイルの読み込み
- 結晶情報の自動抽出
- 格子定数，空間群，精密化指標などの表示
- 原子座標，結合長，結合角の表示
- インタラクティブな 3D 結晶構造表示
- 複数の 3D 表示形式
  - Stick
  - Ball-and-stick
  - Sphere
  - Space-filling
  - 熱振動楕円体
- 分子表示とパッキング表示
- 単位格子・軸方向の表示
- 原子ラベル，水素原子表示の切り替え
- 測定機能
  - 結合長
  - 結合角
  - 二面角
  - 平面間角度
- 水素結合・短接触の表示
- 結合長・結合角のプロット
- CheckCIF 補助機能
- 各種エクスポート
  - Word レポート `.docx`
  - Excel 表 `.xlsx`
  - XYZ 座標
  - Gaussian input file
  - 3D 表示画像
- ダークモード・ライトモード
- 日本語・英語 UI 切り替え
- 単一 HTML ファイルで動作

## デモ・使い方

このツールは，以下のどちらかの方法で使用できます．

### 1. オンライン版を使う

このリポジトリの GitHub Pages にアクセスしてください．

```text
https://<your-github-username>.github.io/<repository-name>/
```

上記の URL は，実際の GitHub Pages の URL に置き換えてください．

### 2. HTML ファイルをローカルで開く

このリポジトリから `index.html` をダウンロードし，Web ブラウザで直接開いてください．

## 基本的な使い方

1. Web ページまたは `index.html` を開きます．
2. `.cif` ファイルをドロップゾーンにドラッグ＆ドロップします．
3. 読み込まれた結晶情報，原子座標，結合長，結合角を確認します．
4. 3D ビューアで構造を回転，拡大縮小し，表示形式やパッキングを切り替えます．
5. 必要に応じて測定機能を使用します．
6. レポート，表，座標ファイル，Gaussian input file，画像などを出力します．

## 必要環境

この HTML ファイルは，外部 JavaScript ライブラリを CDN から読み込むため，使用時にはインターネット接続が必要です．

主な使用ライブラリ：

- jQuery
- 3Dmol.js
- PptxGenJS
- docx
- ExcelJS

追加のインストール作業は不要です．

## ファイル構成

```text
.
└── index.html
```

## 注意事項

- このツールは，CIF ファイルの簡易確認，構造表示，レポート作成補助を目的としています．
- CIF の記述形式によっては，一部の情報が正しく読み込まれない場合があります．
- 出力された Gaussian input file は，実際の計算に使用する前に必ず内容を確認してください．
- CheckCIF 関連の表示は，公式 CheckCIF レポートと併せて確認してください．

## ライセンス

本プロジェクトは MIT License の下で公開されています．

本プロジェクトでは外部 JavaScript ライブラリを使用しています．各ライブラリのライセンスと利用条件も確認してください．
