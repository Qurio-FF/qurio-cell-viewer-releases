# Qurio Cell Viewer

**Free Windows viewer for large CSV, TSV, LOG, and TXT files, with log analysis**

[English](#english) | [日本語](#日本語)

---

<a id="english"></a>

## English

Qurio Cell Viewer is a free, read-only Windows application for viewing large CSV, TSV, LOG, and TXT files in a spreadsheet-like interface.

Open the part of a large log you need, filter and count errors, and compare events across files in time order.

**[Download Qurio Cell Viewer v1.0.2 for Windows x64](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases/download/v1.0.2/QurioCellViewer-Setup-1.0.2.exe)**

[Release details](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases/tag/v1.0.2) · [All releases](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases) · [Product page](https://www.quriotechnos.com/en/software.html?productId=qurio-cell-viewer) · [User guide](https://www.quriotechnos.com/en/software/qurio-cell-viewer/manual.html)

### What's New in v1.0.2

- You can now delete saved log column-split presets.
- For unsplit logs, right-click the column header and choose **Count Whole Lines…** to count occurrences of each distinct log line.

### Log Analysis

1. **Open the part you need.** Open the first or last lines, both ends, or a range starting at a specific line in a LOG or TXT file. Split timestamps, levels, and messages into columns and save your layout as a preset.
2. **Filter and investigate.** Combine log levels, message keywords, and a time range. Save filters for reuse, tally values by column or time interval, and export matching rows to CSV or TSV. Pin rows you want to revisit.
3. **Compare logs in time order.** View events from multiple LOG and TXT files in one timeline. Select a source row number to read the original line.

[See the log analysis workflow](https://www.quriotechnos.com/en/software.html?productId=qurio-cell-viewer#log-analysis) · [Download sample logs for comparing files (ZIP)](https://www.quriotechnos.com/downloads/qurio-cell-log-timeline-samples.zip)

### Key Features

#### 1. View Extremely Large Files

Qurio Cell Viewer is designed to handle very large files.

**Real-file opening and display tests:**

| File type | File size | Rows |
|---|---:|---:|
| CSV | Approx. 546 GB | 8.1 billion |
| LOG (video) | 500 GB | 3,669,950,004 |
| LOG (screenshot) | 500 GB | Approx. 5.7 billion |
| CSV (screenshot below) | 124 GB | 2 billion |

These figures represent actual file-opening and display tests, not virtual row expansion. Search and column-splitting features were also tested using files of other sizes.

#### 2. Search Large Files

- Search for text in cells
- Regular expression, whole-word, and case-sensitive search options
- Search within a specified row range
- Navigate between search results

#### 3. Split Structured LOG / TXT Files into Columns

Make structured logs easier to read by splitting their contents into columns.

- Split using specified text delimiters
- Split using fixed character lengths
- Show or hide columns
- Adjust column widths

#### 4. Read Long and Multiline Cell Contents

Select a cell to view its contents in the dedicated lower pane.

- Display long text without relying on narrow grid columns
- View multiline text with line numbers
- Enable or disable text wrapping
- Inspect cell information and text position
- Auto-format JSON, HTML, and XML for easier reading

### Additional Features

- Horizontal and vertical split views
- Row and column freezing
- Adjustable display zoom and font settings
- Japanese and English user interfaces
- CSV / TSV file splitting and merging
- Follow the tail of a LOG or TXT file as it grows
- Share column and time-based tallies by email using a configured SMTP server
- Print preview and printing

### Supported Operating Systems

Qurio Cell Viewer supports Windows 11 (64-bit, x64). The viewer is read-only and does not automatically change Windows file associations.

Support for macOS and Linux will be considered based on user demand.

### Virtual File Tests — 10 TB CSV and 16 TB / 20 TB Logs

**10 TB virtual CSV (78.125 billion rows).** Qurio Cell Viewer opened a generated CSV with a logical size of 10 TB (10,000,000,000,000 bytes) on a virtual drive and displayed a cell from the final row in the lower pane. The first open, including indexing, took about 4 hours and 35 minutes. The demo shows the CSV reopening with the saved index.

**16 TB virtual log (125 billion lines).** Initial indexing took about two hours, and the log reopened in a few seconds with the saved index. The demo shows a cell from the final line in the lower pane.

**20 TB virtual log (156.25 billion lines).** Qurio Cell Viewer opened a generated log with a logical size of 20 TB (20,000,000,000,000 bytes) and displayed a cell from the final line in the lower pane. Initial indexing took approximately 2 hours and 40 minutes.

| Test file | Final row or line | Demo | Screenshot |
| --- | ---: | --- | --- |
| 10 TB virtual CSV | 78,125,000,000 | [Watch the demo](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-10tb-csv-second-load.mp4) | [View screenshot](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-10tb-en.png) |
| 16 TB virtual log | 125,000,000,000 | [Watch the demo](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-16tb-log-second-load.mp4) | [View screenshot](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-16tb-en.png) |
| 20 TB virtual log | 156,250,000,000 | [Watch the demo](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-20tb-log-second-load.mp4) | [View screenshot](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-20tb-en.png) |

### 500 GB LOG / Approx. 5.7 Billion Rows — Final Row and Long Text (Different File from the Video)

![500GB LOG / 5.7 Billion Rows — Last Row & Long Text](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-500gb-en.png)

### Reopening 500 GB-Class Files

| Test file | Rows | Demo |
|---|---:|---|
| Approx. 546 GB CSV | 8.1 billion | [▶ Watch the CSV demo](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-500gb-csv-second-load.mp4) |
| 500 GB LOG | 3,669,950,004 | [▶ Watch the LOG demo](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-500gb-log-second-load.mp4) |

The videos reuse an existing index to reopen each file and show a cell in the final row. The first load of each file took about 1 hour and 10 minutes, including index creation.

### Watch the Basic Demos

Click an image to watch the MP4 demonstration on our official website.

| ▶ CSV / TSV Demo | ▶ LOG / TXT Demo |
|:---:|:---:|
| [![Watch CSV / TSV Demo](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-2b-en.png)](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_CSV_Demo.mp4) | [![Watch LOG / TXT Demo](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-search-en.png)](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_LOG_Demo.mp4) |
| [▶ Play CSV / TSV video](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_CSV_Demo.mp4) | [▶ Play LOG / TXT video](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_LOG_Demo.mp4) |

### Screenshots and Demos

**124GB CSV / 2 Billion Rows — Last Row & Cell View**

![124GB CSV / 2 Billion Rows — Last Row & Cell View](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-2b-en.png)

**Searching a 56-million-row LOG file**

![Searching a 56-million-row LOG file](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-search-en.png)

**Searching 50 Million CSV Rows — About 25 Million Matches**

![Searching 50 Million CSV Rows — About 25 Million Matches](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-search-50m-en.png)

**Viewing Multiline HTML Text in a TSV Cell**

![Viewing Multiline HTML Text in a TSV Cell](https://www.quriotechnos.com/images/software/qurio-cell-viewer-tsv-html-en.png)


### Official Website

[Qurio Cell Viewer — English](https://www.quriotechnos.com/en/software.html?productId=qurio-cell-viewer)

---

<a id="日本語"></a>

## 日本語

**Qurio Cell Viewer — 大容量CSV・TSV・LOG・TXT対応の無料ビューア**

Qurio Cell Viewerは、巨大なCSV・TSV・LOG・TXTファイルを表計算ソフト感覚で閲覧できるWindows向け無料ビューアです。

巨大ログの必要な範囲を開き、エラーの絞り込み・集計から、複数ログの時系列比較まで行えます。

**[Qurio Cell Viewer v1.0.2を無料ダウンロード（Windows x64）](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases/download/v1.0.2/QurioCellViewer-Setup-1.0.2.exe)**

[リリース詳細](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases/tag/v1.0.2) · [過去のリリース](https://github.com/Qurio-FF/qurio-cell-viewer-releases/releases) · [製品ページ](https://www.quriotechnos.com/ja/software.html?productId=qurio-cell-viewer) · [操作マニュアル](https://www.quriotechnos.com/ja/software/qurio-cell-viewer/manual.html)

### v1.0.2の変更点

- 保存済みのログ列分割プリセットを削除できるようになりました。
- 分割していないログも、列見出しを右クリックして **「1列のまま集計…」** を選ぶと、各行の全文が同じものをまとめて数えられます。

### ログ解析

1. **必要な範囲を開く。** LOG／TXTの先頭・末尾・両端・指定行から必要な部分を読み込みます。日時・レベル・本文などを列に分け、列分割の設定をプリセットに保存できます。
2. **絞り込んで調べる。** ログレベル、本文のキーワード、日時範囲を組み合わせ、調査条件を保存・再利用できます。列別・時間帯別に集計し、一致した行はCSV／TSVに出力できます。気になる行はピン留めして後から確認できます。
3. **複数ログを時刻順に見比べる。** 別々のLOG／TXTを一つの時系列に並べ、元の行番号からログの原文を確認できます。

[ログ解析の流れを見る](https://www.quriotechnos.com/ja/software.html?productId=qurio-cell-viewer#log-analysis) · [複数ログの時系列比較用サンプル（ZIP）](https://www.quriotechnos.com/downloads/qurio-cell-log-timeline-samples.zip)

### 主な特徴

#### 1. 巨大なファイルを閲覧

実ファイルを使用した表示検証実績：

| ファイル形式 | サイズ | 行数 |
|---|---:|---:|
| CSV | 約546 GB | 81億行 |
| LOG（デモ動画） | 500 GB | 3,669,950,004行 |
| LOG（画面イメージ） | 500 GB | 約57億行 |
| CSV（下の画面イメージ） | 124 GB | 20億行 |

これらは仮想拡張ではなく、実ファイルの読み込み・表示検証結果です。検索や列分割などの操作は、別のファイルサイズ・行数でも検証しています。

#### 2. 大容量ファイルの検索

- セル内の文字列検索
- 正規表現・単語単位・大文字小文字の区別
- 行範囲を指定した検索
- 検索結果間の移動

#### 3. LOG / TXTを規則性に応じて列分割

- 指定した文字列を区切りとして分割
- 固定文字数で分割
- 列の表示・非表示
- 列幅の調整

#### 4. 横長・改行を含むセルも見やすく表示

- 選択セルの内容を下ペインに表示
- 長文・複数行テキストの閲覧
- 行番号表示と折り返し切り替え
- 文字数や位置情報の確認
- JSON・HTML・XMLの自動整形

### その他の機能

- 上下・左右の画面分割
- 先頭行・先頭列の固定
- 表示倍率・フォント設定
- 日本語・英語の画面表示
- CSV / TSVのファイル分割・結合
- 追記されるLOG／TXTの末尾を追尾
- 会社のSMTPを設定して列集計・時間帯別集計の結果をメール共有
- 印刷プレビュー・印刷

### 対応OS

Qurio Cell ViewerはWindows 11（64bit・x64）に対応しています。閲覧専用で、Windowsの既定アプリの関連付けは自動変更しません。

macOS・Linuxへの対応は、ご要望に応じて検討します。

### 仮想ファイルの検証 — 10 TB相当のCSVと16 TB・20 TB相当のLOG

**10 TB相当の仮想CSV（781億2,500万行）** では、仮想ドライブ上で生成した論理サイズ10 TB（10,000,000,000,000バイト）のCSVを開き、最終行のセルを下ペインに表示できることを確認しました。索引作成を含む初回読み込みは約4時間35分でした。動画では、作成済みの索引を使った再オープンをご覧いただけます。

**16 TB相当の仮想LOG（1,250億行）** は、初回の索引作成に約2時間かかり、作成済みの索引を使うと数秒で再オープンできました。動画では最終行のセルを下ペインで確認できます。

**20 TB相当の仮想LOG（1,562億5,000万行）** では、論理サイズ20 TB（20,000,000,000,000バイト）の生成ログを開き、最終行のセルを下ペインに表示できることを確認しました。初回の索引作成は約2時間40分でした。

| テストファイル | 最終行 | 動画 | 画面 |
| --- | ---: | --- | --- |
| 10 TB相当の仮想CSV | 78,125,000,000行目 | [動画を見る](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-10tb-csv-second-load.mp4) | [画像を見る](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-10tb-ja.png) |
| 16 TB相当の仮想LOG | 125,000,000,000行目 | [動画を見る](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-16tb-log-second-load.mp4) | [画像を見る](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-16tb-ja.png) |
| 20 TB相当の仮想LOG | 156,250,000,000行目 | [動画を見る](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-20tb-log-second-load.mp4) | [画像を見る](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-20tb-ja.png) |

### 500GB級・約57億行のLOG（デモ動画とは別のテストファイル）— 最終行と長文表示

![500GB・約57億行のLOG — 最終行と長文表示](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-500gb-ja.png)

### 500GB級ファイルを再オープン

| テストファイル | 行数 | デモ動画 |
|---|---:|---|
| 約546 GBのCSV | 81億行 | [▶ CSVの実演を見る](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-500gb-csv-second-load.mp4) |
| 500 GBのLOG | 3,669,950,004行 | [▶ LOGの実演を見る](https://www.quriotechnos.com/videos/qurio-cell-viewer/qurio-cell-viewer-500gb-log-second-load.mp4) |

動画では作成済みの索引を使って各ファイルを開き、最終行のセルを表示します。初回の読み込みは、索引作成を含めてどちらも約1時間10分でした。

### 基本操作の動画を見る

画像をクリックすると、公式サイトのMP4動画が開きます。

| ▶ CSV / TSV 操作デモ | ▶ LOG / TXT 操作デモ |
|:---:|:---:|
| [![CSV / TSV 操作デモを見る](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-2b-ja.png)](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_CSV_Demo.mp4) | [![LOG / TXT 操作デモを見る](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-search-ja.png)](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_LOG_Demo.mp4) |
| [▶ CSV / TSV 動画を再生](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_CSV_Demo.mp4) | [▶ LOG / TXT 動画を再生](https://www.quriotechnos.com/videos/qurio-cell-viewer/Qurio_Cell_Viewer_LOG_Demo.mp4) |

### スクリーンショット・操作動画

**124GB・20億行のCSV — 最終行のセル表示**

![124GB・20億行のCSV — 最終行のセル表示](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-2b-ja.png)

**約5,615万行のLOGファイルを検索**

![約5,615万行のLOGファイルを検索](https://www.quriotechnos.com/images/software/qurio-cell-viewer-log-search-ja.png)

**5,000万行のCSVを検索 — 約2,500万件の検索結果**

![5,000万行のCSVを検索 — 約2,500万件の検索結果](https://www.quriotechnos.com/images/software/qurio-cell-viewer-csv-search-50m-ja.png)

**TSVセル内の複数行JSONテキストを閲覧**

![TSVセル内の複数行JSONテキストを閲覧](https://www.quriotechnos.com/images/software/qurio-cell-viewer-tsv-json-ja.png)


### 公式サイト

[Qurio Cell Viewer — 日本語](https://www.quriotechnos.com/ja/software.html?productId=qurio-cell-viewer)

---

© Qurio Technos
