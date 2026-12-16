# HyperDiff v0.23.2

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 変更内容

- DoclingMの変換環境をDocling 2.159.1に更新しました。作成済みのJSONは自動更新されません。新しい変換結果で比較するには、新旧両方のPDFを同じ環境で再変換してください。
- PdfDiffViewerで、節番号と題名が別々に読み取られた場合や、複数行の表題がひとつにまとめられた場合に、同じ見出しが変更や削除・追加として表示されるケースを減らしました。

設定や履歴を引き継ぐ場合は、各アプリを終了してから、各EXEの隣にある「UserData」を新しいEXEの隣にコピーしてください。

## ダウンロードと起動

Assetsの `HyperDiff.v0.23.2.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
