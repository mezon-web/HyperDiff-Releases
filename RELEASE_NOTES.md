# HyperDiff v0.23.1

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 変更内容

- PdfDiffViewerで、改ページで分かれた同じ段落や、図の中の同じ位置にある文字が削除・追加として表示されるケースを減らしました。
- ページをまたぐ表で、改ページ位置が変わっても行と列を対応付けやすくしました。下付き数字の前に余分な空白が入った場合の差分も減らしました。

設定や履歴を引き継ぐ場合は、各アプリを終了してから、各EXEの隣にある「UserData」を新しいEXEの隣にコピーしてください。

## ダウンロードと起動

Assetsの `HyperDiff.v0.23.1.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
