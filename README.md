# app-wordpress

ブログとデータベースをコンテナで動かすためのリポジトリです。
ブログ本体のファイルとデータベースを指定した保存先へ置けます。

## 使い方

```bash
cp .env.example .env.local
vim .env.local
python3 scripts/init-secrets.py
./scripts/init-data-dirs.sh
docker compose --env-file .env.local up -d
```

保存先を設定してから新規DBの認証情報を生成します。単体で導入する場合は、
先に `PROXY_NETWORK_NAME` で指定した外部 Docker ネットワークを用意します。
親インストーラで導入する場合は、リバースプロキシのネットワーク作成手順を使用します。

ブラウザで開く画面:

- ブログ画面: `http://localhost:8080`

## PHPのセキュリティ更新

2026年10月22日、CVE-2026-109618とCVE-2026-109619への対応として、
PHP 8.3.36を含む公式の `wordpress:php8.3-apache` イメージを指定しました。
`compose.yaml` のダイジェストは、実際に修正版PHPを確認したイメージに固定しています。
既存環境へ適用する場合は、ブログのファイルとDBをバックアップしてから実行します。

```bash
docker compose --env-file .env.local pull wordpress
docker compose --env-file .env.local up -d --no-deps wordpress
docker compose --env-file .env.local exec wordpress php -v
```

適用後は公開サイトと管理画面へのアクセスも確認してください。
今後の更新では、新しいイメージのPHPバージョンを確認したうえで、
`compose.yaml` のダイジェストを更新して再作成します。
ダイジェストを固定しているため、`pull` だけでは新しい修正は取り込まれません。

## 変更する値

`.env.example` は公開用の見本です。実際の値は `.env.local` に書きます。

- `HOST_DATA_DIR`: ブログ本体とデータベースを置く場所です。
- `WORDPRESS_DB_PASSWORD`: WordPress の接続パスワードです。Compose が同じ値を MariaDB の `MYSQL_PASSWORD` に渡します。
- `MYSQL_ROOT_PASSWORD`: データベース管理者のパスワードです。必ず変更します。
- `APP_BIND_ADDRESS` と `DB_BIND_ADDRESS`: 既定の `127.0.0.1` のまま使い、
  ブログとデータベースをホスト外部へ直接公開しません。
- `APP_PORT` と `DB_PORT`: 他サービスと重なるときだけ変えます。
- `APP_WORDPRESS__...`: 親リポジトリからまとめて設定するときに使います。

## データ

公開リポジトリに上げるもの:

- `compose.yaml`
- `.env.example`
- `scripts/`
- `README.md`

公開リポジトリに上げないもの:

- `.env.local`
- `data/html/`
- `data/db_data/`

既存環境から移す場合は、旧 `wp` ディレクトリを `HOST_DATA_DIR` に指定します。

## 既存データベースの移行

稼働中のデータベース用ディレクトリをそのままコピーすると壊れることがあります。
ブログの`html`はファイルコピーで移せますが、データベースはダンプで移す方が安全です。

```bash
(
  umask 077
  docker compose --env-file .env.local exec -T db sh -c \
    'exec mariadb-dump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --quick --routines --triggers --events --databases "$MYSQL_DATABASE"' \
    > wordpress.sql
)
```

移行先の `.env.local` の DB 名をダンプ元とそろえ、空の移行先へ取り込みます。

```bash
./scripts/restore-db-dump.sh --dump /path/to/wordpress.sql
```

`--reset-db-data` は既存のDB保存先を消して入れ直す場合のオプションです。

## 認証情報の安全な初期設定

新規導入では `python3 scripts/init-secrets.py` を実行すると、固有のパスワードを `.env.local` に生成します。値は表示せず、ファイル権限を所有者の読み書きに限定します。`python3 scripts/init-secrets.py --check` で空欄・既知の初期値を検査できます。Compose は `docker compose --env-file .env.local up -d` で起動してください。

既存DBがある場合、初期値の自動変更は拒否します。バックアップ後、DB内の認証情報とアプリの接続設定を整合させて変更してください。環境変数の変更だけでは既存DBのパスワードは変わりません。認証情報をGitやログへ保存しないでください。
