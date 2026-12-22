# HyperDiff v0.25.0

DoclingMでPDFごとにヘッダやフッタの範囲を自動判定できるようになりました。PdfDiffViewerでは、改ページ位置が変わった表で同じ行を追いやすくしました。

**[HyperDiffをダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.0/HyperDiff.v0.25.0.7z)**　｜　v0.25.0・Windows x64・7z・約42.2 MB

[起動方法](https://github.com/mezon-web/HyperDiff-Releases#必要環境と起動)　｜　[製品紹介](https://github.com/mezon-web/HyperDiff-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.0/HyperDiff.v0.25.0.7z.sha256)

## 主な変更点

- DoclingMの新規設定と初期化時は、PDFの上下範囲を「文字＋画像」「自動判定（推奨）」で除外します。表紙・目次を除く最大48ページで、繰り返し現れるヘッダやフッタを調べます。既存の設定と登録済みのジョブは維持されます。
- メイン画面とPDF一括登録で、自動判定と手動指定を切り替えられます。判定範囲をプレビューで変更して適用すると手動指定になります。一括登録では自動判定はPDFごと、手動指定は全件共通です。
- PdfDiffViewerで、改ページ位置が変わった表の比較を改善しました。列見出しや行の説明から対応を確認できる場合に、同じ値が繰り返される欄が削除と追加に分かれるケースを減らしました。

## PDFを比較する方へ

旧版の設定を引き継いだ場合は、DoclingMの「PDF補正」で「文字＋画像」と「自動判定（推奨）」を選ぶと新しい初期設定と同じになります。必要な注記や図が除外されないか、プレビューで確認してください。

既存のJSONでも表の比較改善は利用できます。新しい除外設定を反映するには、新旧両方のPDFを同じ設定で再変換してください。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Wordの文書表示と画像付きレポートには [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) も必要です。DoclingMの初回セットアップとモデル取得にはインターネット接続が必要です。比較やレポート生成にMicrosoft Officeは不要です。

`HyperDiff.v0.25.0.7z` を [7-Zip](https://www.7-zip.org/) などで書き込み可能な新しいフォルダーにすべて展開し、ExcelDiffViewer、PdfDiffViewer、WordDiffViewer、DoclingMの各フォルダー内で `.exe` を起動してください。操作説明とPDF比較ワークフローも同梱しています。

## 旧版からの更新

v0.22.2以降は、4つのアプリがそれぞれのEXEの隣に `UserData` を作ります。設定・履歴・DoclingMの処理待ち一覧を引き継ぐには、全アプリを終了してから、各 `UserData` を対応する新版のEXEの隣にコピーしてください。

以前の `UserSettings` と `runtime/batch-queue.json` は読み込みも自動移行も行いません。元のファイルは残り、モデルの保存先は変わりません。

画像付きJSONをExcelに変換する [Pdf2Excelのプレビュー版](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/pdf2excel-v0.1.0) は別配布です。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
