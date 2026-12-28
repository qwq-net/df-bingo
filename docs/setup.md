# セットアップガイド

開発には Node.js と npm が必要です。Node.js は最新の LTS を推奨します。

## コマンド

| コマンド | 内容 |
|---|---|
| `npm install` | 依存関係のインストール |
| `npm run dev` | 開発サーバーの起動 |
| `npm run build` | 型チェックと本番用のビルド |
| `npm run preview` | ビルド結果をローカルで確認 |
| `npm run lint` | Lint の実行 |

## 構成

| 場所 | 内容 |
|---|---|
| `src/` | 画面とゲームの処理。React と TypeScript で実装 |
| `public/` | アイコンなどの静的ファイル |
| `worker/` | ビルド結果を配信する Cloudflare Workers の処理 |
| `docs/` | ドキュメント |
