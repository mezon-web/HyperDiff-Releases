# HyperDiff v0.22.2

PDF・Word・Excelの差分確認と文書変換を行うWindows x64向けアプリセットです。

## 変更内容

ExcelDiffViewer・WordDiffViewer・PdfDiffViewer・DoclingMは、各EXEの隣にある `UserData` に設定と履歴を保存します。DoclingMの処理待ち一覧もここに保存します。

書き込み可能な場所に展開してください。旧版の `UserSettings` と `runtime/batch-queue.json` は読み込み・移行・削除せず、初期状態で起動します。モデルの保存先は変わりません。今後の更新時に設定を引き継ぐには、各アプリを終了し、それぞれの `UserData` を対応する新しいEXEの隣にコピーしてください。

## ダウンロードと起動

Assetsの `HyperDiff.v0.22.2.7z` を取得し、フォルダーごと展開して各アプリの `.exe` を起動してください。ExcelDiffViewer・PdfDiffViewer・WordDiffViewer・DoclingMを同梱しています。

Windows x64と.NET 10 Windows Desktop Runtime x64が必要です。Wordの文書表示・画像付きレポートにはWebView2 Runtimeも必要です。DoclingMの初回セットアップ・モデル取得にはインターネット接続が必要です。比較とレポート生成にMicrosoft Officeのインストールは必要ありません。

操作説明とPDF比較ワークフローは配布ファイルに同梱しています。アーカイブの整合性は添付の `.sha256` で確認できます。
