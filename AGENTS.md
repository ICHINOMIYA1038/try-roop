# Try Loop（try-roop）

15 分の LIVE レッスンのアプリ。Flutter + Firebase + RevenueCat、紹介サイトと管理画面は `site/`（Next.js の静的書き出し）。
台帳は `~/ledger/apps/try-roop.md`（経営者の計画と優先度・禁止事項・課金の ID・進行中）。**先に読む。** リポジトリは公開なので、外に出せない事を書かない。

## 動かす・検査する
- `task deps` → `task run`（見本のデータで動く）。本物の Firebase につなぐのは `task run:prod`。RevenueCat の鍵は `.env`（git に入らない。置き場は台帳 `bws-map.tsv` の TRY_ROOP）
- 検査：`task analyze && task test`。サイトは `task web:install && task web:build`

## 本番に出す
- 手順と運営の操作は `docs/deploy.md`、ストアの文言は `docs/store-listing.md`
- アプリの審査への提出、課金商品・価格の変更、Firestore のルールと本番データの変更は、そのつどオーナーに確かめる
- サイトは Firebase Hosting（try-roop.web.app）と Cloudflare Workers（try-roop.com）の 2 か所。両方に出す

## してはいけないこと
- `workers-astro/` から `wrangler deploy` しない。Worker の名前と道が `site/wrangler.jsonc` と同じ（`try-roop-web`）なので、try-roop.com が 2026-05 の古いサイトに置き換わる
- `node tool/seed.js` を試しに流さない。本番の Firestore に直接書き、同じ ID の動画・講座・お知らせは管理画面で直した分ごと上書きする
- 個人のメールアドレス・鍵を、文書やコードに新しく書かない
