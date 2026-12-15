# HyperDiff v0.23.0

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 変更内容

- PdfDiffViewerで、同じ行の別の列に値が移ったときや、2列の値が入れ替わったときに、変更を見落としにくくしました。
- 複数行にわたる表では、罫線と文字の位置を使って値と説明を分け、対応するセルを比較しやすくしました。
- DoclingMで表の列の読み取りを改善しました。作成済みのJSONは自動更新されません。新しい読み取り結果で比較するには、新旧両方のPDFを同じ環境で再変換してください。

設定や履歴を引き継ぐ場合は、各アプリを終了してから、各EXEの隣にある「UserData」を新しいEXEの隣にコピーしてください。

## ダウンロードと起動

Assetsの `HyperDiff.v0.23.0.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
