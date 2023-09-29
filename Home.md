Welcome to the nexnove wiki!

```
src/
|-- Console/                   # コンソールコマンドの格納ディレクトリ
|   |-- Commands/              #  カスタムArtisanコマンド
|
|-- Exceptions/                # カスタム例外クラス
|
|-- Http/                      # HTTPトランスポート層のクラス
|   |-- Controllers/           # コントローラクラス
|   |-- Middleware/            # ミドルウェアクラス
|   |-- Requests/              # リクエストバリデーションクラス
|
|-- Models/                    # Eloquentモデル
|
|-- Providers/                 # サービスプロバイダ
|
|-- Traits/                    # トレイト
|
|-- Helpers/                   # ヘルパー関数やユーティリティ
|
|-- Facades/                   # カスタムファサード
|
|-- Contracts/                 # インターフェースや契約
|
|-- Services/                  # ビジネスロジックやサービスクラス
|
|
|-- public/                     # 公開用ディレクトリ
|   |-- vendor/                 # パブリッシュされた各テンプレート・プラグインのアセット
|       |-- templates/
|           |-- template-name/
|       |-- plugins/
|           |-- plugin-name/
|
|-- templates/                  # ユーザー作成のテンプレート
|   |-- template-name/          # 個別テンプレートディレクトリ
|       |-- assets/             # テンプレート固有のアセット
|       |-- views/              # テンプレートのビューファイル
|
|-- plugins/                    # ユーザー作成のプラグイン
|   |-- plugin-name/            # 個別プラグインディレクトリ
|       |-- assets/             # プラグイン固有のアセット
|       |-- src/                # プラグインのソースコード
|
|-- storage/                    # ストレージディレクトリ (ログ、キャッシュなど)
|-- bootstrap/                  # フレームワークの初期化スクリプト
|-- config/                     # 設定ファイル
|-- database/
|   |-- migrations/
|   |-- seeds/
|-- routes/                     # ルート定義
|-- vendor/                     # Composer依存関係
|-- .env                        # 環境設定
|-- artisan                    # Artisanコマンドラインユーティリティ
|-- composer.json               # Composer依存関係ファイル
|-- ... (その他のファイル)
|
|-- PackageName.php        # パッケージのメインクラス（もしあれば）
```
