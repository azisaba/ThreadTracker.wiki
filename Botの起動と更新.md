# Bot の起動と更新

ThreadTracker の Discord Bot は Web Worker とは別のプロセスで動かします。このページでは、リポジトリの Docker Compose 設定を使って Bot を起動し、更新する方法を説明します。

## 用途から探す

| やりたいこと | 操作 | 例 |
| --- | --- | --- |
| Bot を初めて起動する、またはコード更新後にイメージを作り直す | Compose でビルドして起動 | `docker compose up -d --build bot` |
| Bot の起動状況やエラーを確認する | Compose のログを見る | `docker compose logs -f bot` |

## 起動に必要な設定

リポジトリのルートで Compose を実行します。`.env` に次の値を設定してください。Compose は `DISCORD_BOT_TOKEN`、`DISCORD_GUILD_ID`、`APP_URL`、`BOT_API_TOKEN` を必須とし、`DISCORD_EXTERNAL_GUILD_IDS` は省略できます。

| 変数 | 用途 |
| --- | --- |
| `DISCORD_BOT_TOKEN` | Discord Bot の認証トークン |
| `DISCORD_GUILD_ID` | 内部 Discord サーバー ID。複数ある場合はカンマ区切りで指定します |
| `DISCORD_EXTERNAL_GUILD_IDS` | Bot の利用を許可する外部サーバー ID。複数ある場合はカンマまたは空白で区切ります |
| `APP_URL` | デプロイ済み Web Worker の URL |
| `BOT_API_TOKEN` | Worker の Bot API に接続するトークン。Worker 側と同じ値を設定します |

`.env.example` をコピーして `.env` を作成し、実際のトークンや ID を入力します。`APP_URL` には Bot コンテナから到達できる Worker の URL を指定してください。`BOT_API_TOKEN` は Worker 側と同じ値にします。トークンは公開しないでください。

複数の内部サーバーを使う場合は、Worker と Bot の両方に同じ `DISCORD_GUILD_ID` を設定します。たとえば `DISCORD_GUILD_ID=111111111111111111,222222222222222222` のようにカンマで区切ります。各 ID は Discord サーバー ID（17〜20 桁）にしてください。単一 ID の設定も引き続き使えます。Bot を各内部サーバーに参加させると、スラッシュコマンドが登録されます。

Web と Bot は、設定された全内部サーバーでユーザーの所属とロールを確認します。ユーザーはそのうち少なくとも 1 つに所属していれば利用でき、所属している内部サーバーのロールを合わせてプロジェクトの管理者ロール・運用ロールと照合します。管理者ロールはプロジェクト設定とチケットを編集でき、運用ロールはチケットを起票・編集できます。同じプロジェクトを複数サーバーから運用する場合は、各サーバーにある必要なロールの ID をプロジェクト設定に登録してください。追加のサーバーでも Bot コマンドを許可する場合は `DISCORD_EXTERNAL_GUILD_IDS` に ID を設定します。

```sh
cp .env.example .env
```

## Bot を起動・更新する

```sh
docker compose up -d --build bot
```

初回は Bot イメージをビルドして起動します。コードを更新した後も同じコマンドを使うと、イメージを再ビルドして Bot を起動します。リポジトリのルートで実行してください。Docker のビルドコンテキストには `package.json`、各ワークスペースの `package.json`、`pnpm-lock.yaml`、`pnpm-workspace.yaml` が必要です。

現行の Dockerfile は Node.js 24 のイメージ内で Corepack を有効にして pnpm を使い、`pnpm ci --prod -F @threadtracker/discord-bot -F @threadtracker/core -F @threadtracker/db` を実行します。Bot 本体に加えて、Bot が利用する `@threadtracker/core` と `@threadtracker/db` も本番依存関係としてインストールします。ホスト側で pnpm を実行したり、依存関係を事前にインストールしたりする必要はありません。

使用例：`.env` の必須値を設定した後、リポジトリのルートでコマンドを実行します。更新後の Bot が起動したか確認するには、次のログ確認に進みます。

## ログを確認する

```sh
docker compose logs -f bot
```

Bot の起動時や Discord API 接続時の出力を追いかけます。ログ表示を終了するときは `Ctrl+C` を押します。Compose で起動した Bot コンテナは `restart: unless-stopped` の設定で、明示的に停止するまで再起動対象になります。

## 関連ページ

- [Home](Home) — Wiki の用途別入口
- [Discordコマンド](Discordコマンド) — 起動した Bot で利用するスラッシュコマンド
- [使い方・機能一覧](使い方・機能一覧) — Web と Discord の機能
