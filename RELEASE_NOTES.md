# HyperDiff v0.25.3

PdfDiffViewerで、表や画像を多く含む大きな文書の比較を高速化し、メモリ使用量を抑えました。

**[HyperDiffをダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.3/HyperDiff.v0.25.3.7z)**　｜　v0.25.3・Windows x64・7z・約42.3 MB

[起動方法](https://github.com/mezon-web/HyperDiff-Releases#必要環境と起動)　｜　[製品紹介](https://github.com/mezon-web/HyperDiff-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.3/HyperDiff.v0.25.3.7z.sha256)

## PDFの比較

本文や表の対応付け、差分の判定基準、操作方法は従来どおりです。DoclingMで変換済みのJSONをそのまま開いて比較できます。再変換や設定の変更は不要です。

比較時間やメモリ使用量の変化は、文書の構成やお使いのPCによって異なります。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Wordの文書表示と画像付きレポートには [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) も必要です。DoclingMの初回セットアップとモデル取得にはインターネット接続が必要です。比較やレポート生成にMicrosoft Officeは不要です。

`HyperDiff.v0.25.3.7z` を [7-Zip](https://www.7-zip.org/) などで書き込み可能な新しいフォルダーにすべて展開し、ExcelDiffViewer、PdfDiffViewer、WordDiffViewer、DoclingMの各フォルダー内で `.exe` を起動してください。操作説明とPDF比較ワークフローも同梱しています。

## 旧版からの更新

v0.22.2以降は、4つのアプリがそれぞれのEXEの隣に `UserData` を作ります。設定・履歴・DoclingMの処理待ち一覧を引き継ぐには、全アプリを終了してから、各 `UserData` を対応する新版のEXEの隣にコピーしてください。

以前の `UserSettings` と `runtime/batch-queue.json` は読み込みも自動移行も行いません。元のファイルは残り、モデルの保存先は変わりません。

画像付きJSONをExcelに変換する [Pdf2Excelのプレビュー版](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/pdf2excel-v0.1.0) は別配布です。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
