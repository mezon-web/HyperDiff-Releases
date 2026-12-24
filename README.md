# HyperDiff　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=SHlwZXJEaWZm)　｜　絵文字だけでもうれしいです！</sup></sub>

PDF・Word・Excelの差分確認と文書変換を行う、Windows x64向けのアプリセットです。

**[HyperDiffをダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.0/HyperDiff.v0.25.0.7z)**　｜　v0.25.0・Windows x64・7z・約42.2 MB

<sup>[起動方法](#必要環境と起動)　｜　[更新内容](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/v0.25.0)　｜　[変更履歴](CHANGELOG.md)　｜　[リリース一覧](https://github.com/mezon-web/HyperDiff-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.0/HyperDiff.v0.25.0.7z.sha256)</sup>

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Wordの表示とDoclingMの初回準備には[追加の条件](#必要環境と起動)があります。

## Pdf2Excel（単独配布）

DoclingMで作成した画像付きJSONを、段落や図表ごとのExcelに変換する独立ツールです。HyperDiffのアーカイブには含まれません。

**[Pdf2Excelのプレビュー版をダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/pdf2excel-v0.1.0/Pdf2Excel-v0.1.0.zip)**　｜　v0.1.0・Windows x64・ZIP・約340 KB

<sup>[使い方](PDF2EXCEL.md)　｜　[更新内容](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/pdf2excel-v0.1.0)　｜　[変更履歴](PDF2EXCEL_CHANGELOG.md)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/pdf2excel-v0.1.0/Pdf2Excel-v0.1.0.zip.sha256)</sup>

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) と変換元の画像付きJSONが必要です。HyperDiff・DoclingM・Python・AIモデルのインストールは不要です。

## 画面イメージ

**PDFの比較**　架空の製品仕様書をテキストモードで比較した例です。削除したブロックは左に赤、追加したブロックは右に緑、変更した数値は左右にオレンジで表示されます。

![環境センサーの仕様書で、校正手順の削除、通信要件の追加、測定範囲・送信間隔・電池寿命の変更を示す比較画面](images/pdf.png)

**Excelの比較**　架空の備品発注表で、数量や単価が変わったセルを強調表示しています。右側の差分一覧から変更箇所をたどれます。

![備品発注表の変更セルと、セル番地を示す差分一覧](images/excel.png)

## 同梱アプリ

| アプリ | 用途 |
| --- | --- |
| ExcelDiffViewer | Excelブックのセル・シート構造を比較 |
| WordDiffViewer | Word文書の段落・表・図形・注釈などを比較 |
| PdfDiffViewer | DoclingMで変換したJSONからPDFの本文・表・画像・配置差分を確認 |
| DoclingM | PDFやOffice文書を解析し、JSON・Markdown・HTML・Textへ変換 |

## 必要環境と起動

- Windows x64
- [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)
- Wordの文書表示・画像付きレポートには[Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/)
- DoclingMの初回セットアップ・モデル取得にはインターネット接続

`HyperDiff.v0.25.0.7z` を [7-Zip](https://www.7-zip.org/) などで書き込み可能な新しいフォルダーにすべて展開してください。

最上位フォルダーは `HyperDiff v0.25.0`、その中のアプリフォルダーは `ExcelDiffViewer`、`PdfDiffViewer`、`WordDiffViewer`、`DoclingM` です。
各アプリフォルダー内の `.exe` を起動してください。
DoclingMは初回利用時に必要な依存ライブラリ・モデルを準備します。
v0.17.7以前から更新する場合は、初回に実行環境を再セットアップします。Windowsのパス長制限がある場合は、DoclingMの配置先の絶対パスを105文字以下にしてください。

詳しい操作は各アプリのヘルプと同梱マニュアルを参照してください。
PDF比較は、同梱の「PDF比較ワークフロー.html」を参照してください。
比較とレポート生成にMicrosoft Excel本体は必要ありません。

## 設定と更新

v0.22.2以降は、4つのアプリがそれぞれのEXEの隣に `UserData` を作ります。設定・履歴・DoclingMの処理待ち一覧を引き継ぐには、全アプリを終了してから、各 `UserData` を対応する新版のEXEの隣にコピーしてください。

以前の `UserSettings` と `runtime/batch-queue.json` は読み込みも自動移行も行いません。元のファイルは残り、モデルの保存先は変わりません。

## PDFの新旧比較をする方へ

DoclingMで「見出し階層を推定」を旧版・新版ともにOFFにして変換することをおすすめします。両方をONにしても、改ページや書式の違いで同じ本文や表が別の見出しに属し、削除と追加に分かれて表示される場合があります。

初期設定はOFFです。変換済みのJSONは自動では変わりません。変更後の設定を既存のJSONに反映するには、元の文書を再変換してください。

PDFの上下範囲は、初期設定では文書ごとに自動判定します。旧版の設定を引き継いだ場合は、DoclingMの「PDF補正」で「文字＋画像」と「自動判定（推奨）」を選ぶと新しい初期設定と同じになります。必要な注記や図が除外されないか、プレビューで確認してください。

## ダウンロードの整合性確認

Releaseに添付する `.sha256` と、以下のコマンドで得たハッシュ値を照合できます。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\HyperDiff.v0.25.0.7z'
```

## クレジット

開発・発行　Mezon-R　｜　© 2026 Mezon-R

---

**[Mezon-R 総合カタログ](https://github.com/mezon-web)**　ほかのゲームやWindowsアプリを画像付きで紹介しています。

<!-- 配布案内の更新手順: 実行用Assetは版番号付きのため、次回リリース公開時にREADME内のHyperDiff・Pdf2Excelそれぞれの版番号・直リンク・展開先名を新しいAssetに合わせて更新する。更新内容・過去バージョンへのリンクを残し、匿名のHEADリクエスト等で直リンクの到達先を確認する。GitHub Actionsは使用しない。 -->
