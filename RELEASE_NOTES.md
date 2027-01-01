# HyperDiffR v1.0.2

PDFDiffの起動用ファイルを見つけやすくしました。展開直後の `PdfDiffViewer` フォルダーは27項目から3項目になりました。

- `PdfDiffViewer.exe` でPDFDiffを起動します。
- `Manual.md` に操作方法をまとめています。
- `runtime` フォルダーには比較に必要なファイルが入っています。移動するときは `PdfDiffViewer` フォルダーごと移してください。

保存したJSONをコマンドで再比較する場合は、`.\engine` を `.\runtime\engine` に変更してください。画面からの比較手順は変わりません。

## 更新する方へ

旧版に上書きすると、PDFDiffの古いDLLやフォルダーが残ります。新しいフォルダーに展開してください。設定や履歴を引き継ぐには、アプリを終了し、新版の初回起動前に旧版の `UserData` フォルダーをコピーします。コピー元とコピー先は、いずれも同じアプリのEXEがあるフォルダーです。

## ダウンロード

ExcelDiff、WordDiff、PDFDiffの3アプリを同梱しています。

Windows x64と.NET 10 Desktop Runtime x64が必要です。

**[HyperDiffRをダウンロード](https://github.com/mezon-web/HyperDiffR-Releases/releases/download/v1.0.2/HyperDiffR.v1.0.2.7z)**　｜　v1.0.2・Windows x64・7z・約36.4 MB

[使い方と必要環境](https://github.com/mezon-web/HyperDiffR-Releases#readme)　｜　[SHA-256](https://github.com/mezon-web/HyperDiffR-Releases/releases/download/v1.0.2/HyperDiffR.v1.0.2.7z.sha256)
