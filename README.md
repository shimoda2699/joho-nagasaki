# joho-nagasaki — 情報Ⅰ 授業用Webアプリ集（長崎県 情報部会）

長崎県の情報部会の先生方が各校の情報Ⅰの授業で使えるWebアプリのリンク集です。

## 構成
- `index.html` … トップページ（第1章〜第4章の単元とアプリへのリンク）
- `programming/pyodide_ide.html` … Python IDE（提出フォーム機能を除いた部会配布版）
- `revo-simulator/` … リボ払いシミュレータ（Nagasaki-highSchoolカード版）
- `gazo/` … ドット絵→動画（作成校の提出フォルダへのボタンを外した部会版）

部会向けに改変した上の3本以外のアプリは、元の公開場所（shimoda2699.github.io の各リポジトリ）にリンクしています。

## アプリの追加
`index.html` 内の `CHAPTERS` の該当単元の `apps` に `{ label: "ボタン名", url: "URL" }` を追加してください。
第4章は `units: []` のため「準備中」と表示されます。

## 使い方説明・授業スライド
- `manuals/` … 各アプリの使い方説明（Word）
- `slides/` … 単元ごとの授業スライド（PowerPoint、1時限50分×時数。複数時限の単元は時限ごとにセクション分け）
- index.html の単元データに `doc: "名前"` を付けると、`manuals/名前.docx` と `slides/名前.pptx` のダウンロードボタンが表示されます。
- 「モデル化とシミュレーション」のスライドは `slides/12_simulation.pptx` という名前で置いてください（同梱していません）。
