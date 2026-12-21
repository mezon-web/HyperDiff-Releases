# HyperDiff v0.24.0

Excelで行や列の挿入と値の変更が重なっても、同じ品番の行を追いやすくしました。大きな表の比較も高速化しました。

**[HyperDiffをダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.24.0/HyperDiff.v0.24.0.7z)**　｜　v0.24.0・Windows x64・7z・約42.2 MB

[起動方法](https://github.com/mezon-web/HyperDiff-Releases#必要環境と起動)　｜　[製品紹介](https://github.com/mezon-web/HyperDiff-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.24.0/HyperDiff.v0.24.0.7z.sha256)

## 主な変更点

- ExcelDiffViewerで、行や列の挿入と値の改訂が重なった表でも、品番や型番、列見出しを使って同じ項目を追いやすくしました。
- ExcelDiffViewerで、大きな表や空行の多いシートの比較を高速化しました。離れたセルの変更に伴い、間の空行まで大量の追加・削除と判定されるケースを減らしました。
- ExcelDiffViewerで、移動した可能性が高い行や列は、削除と追加の詳細に「移動候補」と相手の位置を表示します。行や列の順序を保つため、削除と追加の件数には引き続き含まれます。

![備品発注表の変更箇所をExcelDiffViewerで比較した例](https://raw.githubusercontent.com/mezon-web/HyperDiff-Releases/v0.24.0/images/excel.png)

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Wordの文書表示と画像付きレポートには [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) も必要です。DoclingMの初回セットアップとモデル取得にはインターネット接続が必要です。比較やレポート生成にMicrosoft Officeは不要です。

`HyperDiff.v0.24.0.7z` を [7-Zip](https://www.7-zip.org/) などで書き込み可能な新しいフォルダーにすべて展開し、ExcelDiffViewer、PdfDiffViewer、WordDiffViewer、DoclingMの各フォルダー内で `.exe` を起動してください。操作説明とPDF比較ワークフローも同梱しています。

## 旧版からの更新

v0.22.2以降は、4つのアプリがそれぞれのEXEの隣に `UserData` を作ります。設定・履歴・DoclingMの処理待ち一覧を引き継ぐには、全アプリを終了してから、各 `UserData` を対応する新版のEXEの隣にコピーしてください。

以前の `UserSettings` と `runtime/batch-queue.json` は読み込みも自動移行も行いません。元のファイルは残り、モデルの保存先は変わりません。

画像付きJSONをExcelに変換する [Pdf2Excelのプレビュー版](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/pdf2excel-v0.1.0) は別配布です。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
