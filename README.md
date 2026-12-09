# 業務工数システム

従業員が日々の作業時間を記録し、班や職場ごとの工数を集計する Web アプリです。工数の入力・グラフ表示、従業員や工数区分の管理、データのバックアップ・復元ができます。

画面は React・TypeScript・Vite、API は Django REST Framework、データベースは PostgreSQL を使用します。

## ローカル開発

Windows PowerShell での手順です。Python 3.12、Node.js 22.12 以上の 22 系、PostgreSQL（ポート `5432`）を用意してください。

### 1. Django を起動する

リポジトリ直下で、Python の仮想環境を作成し、依存パッケージをインストールします。

```powershell
python -m venv ..\.venv-hozen-kosu
$backendPython = '..\.venv-hozen-kosu\Scripts\python.exe'
& $backendPython -m pip install -r requirements.txt
```

PostgreSQL に開発用データベースを作成し、接続ユーザーがそのデータベースを所有するようにします。リポジトリ直下に `.env` を作り、接続先とローカル用の秘密値を設定します。

```dotenv
SECRET_KEY=replace-with-a-local-secret-key
DEBUG=True
DB_NAME=hozen_kosu_dev
DB_USER=hozen_kosu_dev
DB_PASSWORD=replace-with-the-local-db-password
DB_HOST=localhost
HELP_PATH=replace-with-a-local-help-password
```

`HELP_PATH` はヘルプ画面で初期データを作成する際に使うパスワードです。`.env` は Git の管理対象外です。

同じ PowerShell でマイグレーションを適用し、開発サーバーを起動します。

```powershell
& $backendPython manage.py migrate
& $backendPython manage.py runserver
```

### 2. React を起動する

リポジトリ直下で別の PowerShell を開き、次を実行します。

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

ブラウザーで `http://localhost:5173` を開きます。Vite は `/api/` へのリクエストを `http://localhost:8000` の Django に中継します。

新規の空の開発用データベースを使う場合は、ログイン画面に表示される `?` からヘルプ画面を開きます。`HELP_PATH` の値で認証し、人員データ・工数区分定義・設定データを初期化すると、従業員番号 `12345` でログインできます。初期化は選んだ種類の既存データを全件置き換えるため、空の開発用データベースで実行してください。

## テストとビルド

バックエンドのテストは、リポジトリ直下で実行します。テスト用設定はメモリ上の SQLite を使います。

```powershell
$env:SECRET_KEY = 'test-only-not-a-secret'
$env:DEBUG = 'False'
$env:HELP_PATH = 'test-only'
& ..\.venv-hozen-kosu\Scripts\python.exe manage.py test kosu --settings=hozen_another.test_settings
```

テスト用の環境変数は、その PowerShell 内で `.env` より優先されます。通常の開発サーバーは別の PowerShell から起動してください。

フロントエンドのテストとビルドは `frontend/` で実行します。

```powershell
npm.cmd run test:run
npm.cmd run build
```

ビルドの出力先は `frontend/build/` です。GitHub Actions は `master` 向けのプルリクエストでテストとビルドを実行し、`master` へのプッシュではテスト成功後にビルドと静的ファイルの収集を行い、Azure App Service にデプロイします。 [.github のワークフロー](.github/workflows/master_hozen-kosu-react.yml)

## 主なディレクトリ

| パス | 役割 |
| --- | --- |
| [`frontend/`](frontend/) | React の画面、API クライアント、Vitest のテスト |
| [`kosu/`](kosu/) | 工数管理の API、データモデル、マイグレーション、バックエンドのテスト |
| [`hozen_another/`](hozen_another/) | Django のプロジェクト設定と URL ルーティング |
| `docs/` | 以前の引き継ぎ資料と PDF 生成ツールの置き場。現在は Git の管理対象外で、アプリの起動・ビルド・デプロイには不要 |

以前の引き継ぎ資料の目次は、`git show ec2cedc:docs/README.md` で確認できます。
