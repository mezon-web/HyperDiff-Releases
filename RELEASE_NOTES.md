# HyperDiff v0.24.0

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 変更内容

- ExcelDiffViewerで、行や列の挿入と値の改訂が重なった表でも、品番や型番、列見出しを使って同じ項目を追いやすくしました。
- ExcelDiffViewerで、大きな表や空行の多いシートの比較を高速化しました。離れたセルの変更に伴い、間の空行まで大量の追加・削除と判定されるケースを減らしました。
- ExcelDiffViewerで、移動した可能性が高い行や列は、削除と追加の詳細に「移動候補」と相手の位置を表示します。行や列の順序を保つため、削除と追加の件数には引き続き含まれます。

設定や履歴を引き継ぐ場合は、各アプリを終了してから、各EXEの隣にある「UserData」を新しいEXEの隣にコピーしてください。

## ダウンロードと起動

Assetsの `HyperDiff.v0.24.0.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
