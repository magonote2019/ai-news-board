# AI新着ボード

スマホのホーム画面から開く、AI情報の一覧ページ。題名だけが並び、押すと詳しく見えて、採用／保留／不採用を押せる。

## 毎日の更新

`data.json` を差し替えるだけ。形式は `updated_at`（ISO日時）と `items`（id / date / verdict / stars / category / title / summary / source / url）。

## 判定の受け口

Googleフォーム「AI新着 判定」へ送る設計。`index.html` の `RELAY` に entry ID を入れると送信が有効になる。未設定の間は端末内（localStorage）記録のみ。

## デザイン

`~/workspace/design-md-prototype/DESIGN.md`（Kou Pages）の朱色基調。色はDESIGN.mdの値だけを使う。
