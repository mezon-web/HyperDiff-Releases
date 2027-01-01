# HyperDiffR　<sub><sup>[👏 Web拍手を送る](https://script.google.com/macros/s/AKfycbwu87NOfI1D063CgzvcfWmPQ9T2pOKdOXh_JVX5nop_zGRQxTA-IVnkT5i3uCxl1rCQSg/exec?app=SHlwZXJEaWZmUg)</sup></sub>

新旧のPDF・Excel・Wordファイルを左右に並べて、本文や表の変更箇所を確認できるWindows用の比較ツールです。

**[HyperDiffRをダウンロード](https://github.com/mezon-web/HyperDiffR-Releases/releases/download/v1.0.3/HyperDiffR.v1.0.3.7z)**　｜　v1.0.3・Windows x64・7z・約36.7 MB

[更新内容](https://github.com/mezon-web/HyperDiffR-Releases/releases/tag/v1.0.3)　｜　[変更履歴](CHANGELOG.md)　｜　[過去の配布ファイル](https://github.com/mezon-web/HyperDiffR-Releases/releases)　｜　[SHA-256](https://github.com/mezon-web/HyperDiffR-Releases/releases/download/v1.0.3/HyperDiffR.v1.0.3.7z.sha256)

## 更新する方へ

新しいフォルダーに展開してください。v1.0.1以前のフォルダーに上書きすると、PDFDiffの古いDLLやフォルダーが残ります。設定や履歴を引き継ぐには、アプリを終了し、新版の初回起動前に旧版の `UserData` フォルダーをコピーします。コピー元とコピー先は、いずれも同じアプリのEXEがあるフォルダーです。

## 使い方

1. 書き込み可能な新しいフォルダーに7zの中身をすべて展開し、ファイル形式に対応するアプリを起動します。
2. 「比較元」に旧版、「比較先」に新版を指定して「比較」を押します。ドラッグ＆ドロップでも指定できます。
3. 差分一覧で項目を選ぶと、左右の該当箇所に移動します。表示する差分や強調方法は「表示オプション」で変更できます。

| アプリ | 対応形式 | 実行ファイル |
| --- | --- | --- |
| PDFDiff | PDF（スキャンを含む） | `PdfDiffViewer/PdfDiffViewer.exe` |
| ExcelDiff | xlsx、xlsm、xls | `ExcelDiffViewer/ExcelDiffViewer.exe` |
| WordDiff | docx、docm、dotx、dotm | `WordDiffViewer/WordDiffViewer.exe` |

## PDFDiff

PDFDiffを移動するときは、`runtime` を含めて `PdfDiffViewer` フォルダーごと移してください。

文字のコピーが許可された暗号化PDFも比較できます。閲覧パスワードが必要な場合は、「比較」を押してから入力してください。新旧で同じパスワードを使うときは「両方に同じパスワードを使用する」を選びます。

**保存時の注意**　Excelレポートや解析結果のJSONには、原本のパスワード保護が引き継がれません。保存先や共有先にご注意ください。

「環境設定…」の「解析情報」で、表の区切りを判断しにくかったページを確認できます。数値がどの列に入っているか、原本と照らし合わせてください。

図や写真は左右に並べるか、重ねて表示できます。原本上の文字をドラッグしてコピーできます。

![PDFの比較例。応答時間が200 msから150 msに変わった箇所と表の変更を確認](images/pdf.png)

スキャンした文書では「比較オプション」でOCR言語を選びます。本文と画像が混在するページで、画像の文字も読む場合は「画像内もOCR」をオンにします。

差分一覧に「OCR一致（要確認）」と表示されたら、その行を選び、原本の枠内にある数字や符号を見比べてください。読みが同じでも、文字の周囲に違いがあるか、原本画像の一致を確認できなかった箇所です。OCRの誤読や複雑な表の読み取りにより、差分が正しく表示されないことがあります。重要な変更は原本でも確認してください。

## ExcelDiff

セルの値や数式、行・列の追加と削除、書式の違いを確認できます。シート一覧から別のシートに移動できます。

![Excelの比較例。設定値の更新と削除・追加された行を左右で確認](images/excel.png)

## WordDiff

段落や表の変更箇所を確認できます。リンク先やフィールド命令も比較する場合は「比較オプション」で指定し、差分一覧をダブルクリックして「差分詳細」を開きます。

![Wordの比較例。再送条件の文言と通信パラメーターの変更を確認](images/word.png)

## 動作環境

- Windows x64、[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)
- Wordの文書表示と画像付きレポートには [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/ja-jp/microsoft-edge/webview2/) が必要です。
- スキャンした文字を読み取るには、対象言語のWindows OCRが必要です。
- Microsoft OfficeとPythonを別途インストールする必要はありません。

各アプリの「?」から操作ガイドを開けます。設定や履歴は各EXEの隣の `UserData` に保存されます。

---

[DoclingM + PDFDiff Classic](https://github.com/mezon-web/DoclingM-PDFDiff-Classic-Releases#readme)　｜　[旧HyperDiff v0.25.3](https://github.com/mezon-web/HyperDiffR-Releases/releases/tag/v0.25.3)　｜　[Pdf2Excel 単独プレビュー版](PDF2EXCEL.md)

[Mezon-R 総合カタログ](https://github.com/mezon-web)　｜　開発・発行　Mezon-R　｜　© 2026 Mezon-R
