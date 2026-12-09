# HyperDiff v0.21.1

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 主な変更

- PDFDiffで、改ページや行の分かれ方が変わった段落の対応付けを改善しました。同じ段落で表記が変わった箇所は変更として表示します。
- PDFDiffで、改訂で表が分割・統合されたときも、周囲の説明や行から対応を確認できる略語や表セルを比較します。追加された行やセル構成の変更は差分として表示します。
- PDFDiffで、見出しが改訂された目次項目の参照先も、同じ項目と確認できれば比較します。
- 前回の公開版v0.20.2以降の更新として、DoclingMの解析ライブラリをDocling 2.157.0とDocling Parse 7.29.0に更新しました。PDFDiffでは、PDF上の文字位置から目次を、罫線と文字位置から表セルを復元して比較します。

## ダウンロードと起動

Assetsの `HyperDiff.v0.21.1.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
