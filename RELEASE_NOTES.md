# HyperDiff v0.25.2

PdfDiffViewerで、表の途中に行が増えたり、改ページの位置が変わったりしたときに、同じ項目を追いやすくしました。

**[HyperDiffをダウンロード](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.2/HyperDiff.v0.25.2.7z)**　｜　v0.25.2・Windows x64・7z・約42.2 MB

[起動方法](https://github.com/mezon-web/HyperDiff-Releases#必要環境と起動)　｜　[製品紹介](https://github.com/mezon-web/HyperDiff-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/HyperDiff-Releases/releases/download/v0.25.2/HyperDiff.v0.25.2.7z.sha256)

## PDFの表を比較するときの変更点

- 行が挿入された表で、繰り返し現れる記号や値を別の行と誤って対応付けるケースを減らしました。
- 改ページの位置や見出しの折り返しが変わっても、前後の行や列の内容から同じ項目を特定できる場合は、削除と追加に分かれにくくなりました。
- 数値表で、行名と列見出しから同じ欄を特定できる場合は、改訂前後の値を「変更」として確認できます。別の期間の列に同じ数値があるために、値の変更が「同一」と表示されるケースも減らしました。

既存のJSONを新版のPdfDiffViewerで開き直すと、今回の比較方法が適用されます。対応する行や列を特定できない場合は、引き続き削除と追加に分かれて表示されることがあります。

## 動作環境と起動

[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0) が必要です。Wordの文書表示と画像付きレポートには [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) も必要です。DoclingMの初回セットアップとモデル取得にはインターネット接続が必要です。比較やレポート生成にMicrosoft Officeは不要です。

`HyperDiff.v0.25.2.7z` を [7-Zip](https://www.7-zip.org/) などで書き込み可能な新しいフォルダーにすべて展開し、ExcelDiffViewer、PdfDiffViewer、WordDiffViewer、DoclingMの各フォルダー内で `.exe` を起動してください。操作説明とPDF比較ワークフローも同梱しています。

## 旧版からの更新

v0.22.2以降は、4つのアプリがそれぞれのEXEの隣に `UserData` を作ります。設定・履歴・DoclingMの処理待ち一覧を引き継ぐには、全アプリを終了してから、各 `UserData` を対応する新版のEXEの隣にコピーしてください。

以前の `UserSettings` と `runtime/batch-queue.json` は読み込みも自動移行も行いません。元のファイルは残り、モデルの保存先は変わりません。

画像付きJSONをExcelに変換する [Pdf2Excelのプレビュー版](https://github.com/mezon-web/HyperDiff-Releases/releases/tag/pdf2excel-v0.1.0) は別配布です。

---

開発・発行　Mezon-R　｜　© 2026 Mezon-R
