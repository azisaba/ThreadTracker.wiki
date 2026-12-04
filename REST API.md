# ThreadTracker REST API v1

ThreadTracker の REST API は、個人用 API トークンで認証します。API はトークンを発行したユーザーとして動作するため、そのユーザーがアクセスできるプロジェクトとチケットだけを扱えます。

## 用途から探す

| やりたいこと | 参照先 | 使用例 |
| --- | --- | --- |
| API に接続する認証情報を作る | [個人用 API トークン](#個人用apiトークン) | 読み取り専用トークンを発行して、スクリプトのシークレットに保存 |
| 閲覧できるプロジェクトや設定を取得する | [エンドポイント一覧](#エンドポイント一覧) | プロジェクト ID を取得し、ステータスやフィールドの ID を確認 |
| チケットを一覧・ページングする | [一覧とレスポンス](#一覧とレスポンス) | プロジェクトを指定して、25 件ずつチケットを取得 |
| チケットを作成・編集する | [チケットの作成と更新](#チケットの作成と更新) | 起票後にステータスを更新 |
| コメントを追加する | [チケットの作成と更新](#チケットの作成と更新) | 内部コメントを API から投稿 |
| 期限切れや権限不足などの応答を調べる | [エラー](#エラー) | HTTP ステータスと JSON の `error` を確認 |

## 個人用 API トークン

Web にログインし、画面右上の歯車メニューから **個人用 API トークン**を開きます。トークン名（1〜80 文字）を入力して発行してください。発行後、秘密のトークン文字列は一度だけ表示されます。表示されたらすぐにパスワードマネージャーやシークレット管理機能など安全な場所へ保存してください。紛失した場合は再表示できないため、新しいトークンを発行します。

- 既定では**読み取り専用**です。チケットを作成・編集したりコメントしたりする場合は、「チケットの作成・編集・コメントを許可」を選んで発行します。
- 有効期限は UTC で指定します。空欄の場合は発行から 90 日後です。指定できる期限は発行時点より後、最長 10 年以内です。
- 発行済みの有効なトークンは設定画面に名前、読み書き権限、有効期限が表示されます。「失効」を選ぶと、確認後にそのトークンを使えなくできます。期限切れのトークンは一覧に表示されません。
- トークン文字列はデータベースにハッシュ化して保存されます。公開リポジトリやログへ貼り付けず、漏えいが疑われる場合はすぐに失効してください。

API を提供する Worker には `DISCORD_BOT_TOKEN` が必要です。API リクエストごとに Discord の内部サーバーで発行者の所属とロールを確認します。内部サーバーに所属していないユーザーは API を利用できず、Discord の確認に失敗した場合は `503` になります。プロジェクトへのアクセス判定は Web と同じです。

## 認証

各 API リクエストに `Authorization: Bearer <トークン>` ヘッダーを付けます。JSON を送る書き込みリクエストでは `Content-Type: application/json` も指定してください。`BASE_URL` は ThreadTracker を公開している HTTPS の URL に置き換えます。

```sh
export BASE_URL=https://tracker.example.com
read -r -s TT_TOKEN
curl -fsS -H "Authorization: Bearer $TT_TOKEN" "$BASE_URL/api/v1/projects"
```

上の例では、入力したトークンを画面に表示せずに変数へ読み込み、アクセス可能なプロジェクト一覧を取得します。シェルの設定ファイルやソースコードにトークンを直接書かず、実行環境のシークレット管理機能を使ってください。

## エンドポイント一覧

| メソッド | パス | 内容 |
| --- | --- | --- |
| `GET` | `/api/v1/projects` | アクセス可能なプロジェクト一覧 |
| `GET` | `/api/v1/projects/{id}` | 指定プロジェクトの設定項目、カスタムフィールド、マイルストーン |
| `GET` | `/api/v1/tickets` | チケット一覧 |
| `POST` | `/api/v1/tickets` | チケットを作成 |
| `GET` | `/api/v1/tickets/{ref}` | チケットと操作履歴を取得 |
| `PATCH` | `/api/v1/tickets/{ref}` | チケットの項目を 1 つ更新 |
| `POST` | `/api/v1/tickets/{ref}/comments` | 内部コメントを追加 |

`{id}` はプロジェクトの内部 ID です。`{ref}` にはチケットの内部 ID または `DEV-123` のようなチケット番号を指定できます。プロジェクト詳細の `options` にはステータス、優先度、タグなどの選択肢が含まれ、`fields` と `milestones` にはカスタムフィールドとマイルストーンの定義が含まれます。

読み取り専用トークンで `GET` 以外のメソッドを呼び出すと `403` になります。書き込みトークンでも、プロジェクトやチケットの権限は発行ユーザーの現在の Discord 所属・ロールに基づいて判定されます。

## 一覧とレスポンス

チケット一覧では `project`、`limit`、`offset` をクエリパラメーターで指定できます。`project` はプロジェクト ID です。`limit` の既定値は 50、指定可能な範囲は 1〜100 です。`offset` の既定値は 0 で、0 以上の整数を指定します。取得結果は更新日時の降順です。レスポンスの `nextOffset` が `null` なら最終ページです。

```sh
curl -fsS -H "Authorization: Bearer $TT_TOKEN" \
  "$BASE_URL/api/v1/tickets?project=PROJECT_ID&limit=25&offset=0"
```

一覧レスポンスは `{"tickets":[...],"nextOffset":null}`、チケット詳細レスポンスは `{"ticket":{...},"activity":[...]}` の形式です。チケットオブジェクトの主な項目は `id`、`key`、`project`、`title`、`description`、`type`、`reporter`、`status`、`priority`、`due`、`milestone`、`assignees`、`tags`、`fields` です。`status`、`priority`、`milestone` は ID、`tags` はタグ ID の配列、`assignees` は Discord ユーザー ID の配列、`fields` はフィールド ID をキーとするオブジェクトです。

## チケットの作成と更新

チケット作成では `project` と `title` が必須です。`description` は省略でき、省略時は空文字になります。`type` も省略でき、省略時はプロジェクトの既定タイプが使われます。作成時の例：

```sh
curl -fsS -X POST "$BASE_URL/api/v1/tickets" \
  -H "Authorization: Bearer $TT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"project":"PROJECT_ID","title":"サンプル","description":"再現手順","type":"bug"}'
```

PATCH では `{ "key": "更新キー", "value": "値" }` を送り、項目を 1 つずつ更新します。コメント投稿では `body` にコメント本文を指定します。

```sh
curl -fsS -X PATCH "$BASE_URL/api/v1/tickets/DEV-123" \
  -H "Authorization: Bearer $TT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"key":"status","value":"open"}'

curl -fsS -X POST "$BASE_URL/api/v1/tickets/DEV-123/comments" \
  -H "Authorization: Bearer $TT_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"body":"確認しました"}'
```

| 更新キー | `value` の形式 |
| --- | --- |
| `title`、`description`、`type` | 文字列 |
| `status`、`priority` | 設定項目の ID または slug |
| `due` | 日付、または UTC オフセット付き ISO 8601 文字列。解除は空文字 |
| `milestone` | マイルストーン ID。解除は空文字 |
| `assignees` | Discord ユーザー ID のカンマ区切り文字列、または文字列配列。解除は空文字 |
| `tags` | タグ ID の文字列配列 |
| `fields` | 文字列または文字列配列。併せて `field` にカスタムフィールド ID を指定 |

チケットの作成・更新は作成または更新後のチケットを返します。コメント作成は `{"ok":true}` を返します。変更は Web と同じ処理を通るため、プロジェクトの連携設定に応じて Discord に反映されます。

## エラー

エラー時のレスポンスは JSON で、`error` フィールドにエラーの種類が入ります。入力内容の詳細がある場合は `message` も返ります。

| HTTP ステータス | 意味 |
| --- | --- |
| `400` | 入力やページング値が不正 |
| `401` | Bearer トークンがない、無効、または期限切れ |
| `403` | 読み取り専用トークンで書き込みを試みた |
| `404` | リソースが存在しない、または閲覧権限がない |
| `405` | そのリソースでは利用できない HTTP メソッド |
| `503` | Discord の所属・ロールを確認できない |
| `500` | サーバー内部エラー |
