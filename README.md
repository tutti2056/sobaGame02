# そば検定クイズ

そばの知識を4択で学べるクイズアプリです（全129問・10ジャンル・1ステージ10問）。
`index.html` 1ファイルだけで動きます。サーバーやデータベースは不要です。

## GitHub Pages で公開する
1. GitHub で新しいリポジトリを作る（例：`soba-quiz`、公開範囲は Public）
2. 「uploading an existing file」から、このフォルダの中身（index.html・questions.json・README.md）をアップロードして「Commit changes」
3. Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `/(root)` にして Save
4. 数分後に表示される URL（https://ユーザー名.github.io/soba-quiz/）を開いて確認

## ファイル
- `index.html` … アプリ本体（問題データも中に入っています）
- `questions.json` … 問題データの控え（問題・選択肢・解説・出典）。アプリはこのファイルを読みません

## 問題を直すとき
問題データは `index.html` の中に埋め込まれています。
修正したい問題があれば、問題IDと直したい内容を伝えてもらえれば、更新版の `index.html` を作り直します。
差し替えは、リポジトリで「Add file → Upload files」から同じ名前で上書きアップロードするだけです。

## 記録について
ベスト記録と出題済みの問題は、遊んだ人のブラウザの中（LocalStorage）にだけ保存されます。
