# 工程表アプリ（個人）— Render Static Site デプロイ用

このフォルダの中身を、そのままGitHubリポジトリにアップロードしてRenderの**Static Site（無料プラン）**で公開できます。

## ファイル構成

- `index.html` … 工程表アプリ本体（元の `工程表アプリ_個人.html` をリネームしたもの。中身は同一）

## Render 設定（推奨値）

| 項目 | 値 |
|---|---|
| Service Type | **Static Site** |
| Branch | `main` |
| Root Directory | （空欄でOK） |
| Build Command | （空欄でOK） |
| Publish Directory | `.` （ドット1つ） |

ビルド処理は不要です。`index.html` をそのまま配信するだけで動きます。

## 注意

- データはブラウザのlocalStorageに保存されます。**端末・ブラウザごとにデータは別々**です。
- 公開URLを知っている人は誰でもアクセスできます。
