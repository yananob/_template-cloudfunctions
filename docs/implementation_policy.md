# 実装方針ガイドライン

このドキュメントは、本プロジェクト（Cloud Functions + Firestore + PHP）の設計思想、環境変数の運用、および主要な実装パターンをまとめたものです。新しい機能の追加や、同様の構成で新しいプロジェクトを開始する際の指針として利用してください。

---

## 1. アーキテクチャ概要

本アプリケーションは、Google Cloud Functions を基盤としたサーバーレスアーキテクチャを採用しています。

- **ランタイム**: PHP 8.4 以上
- **データベース**: Google Cloud Firestore (Native Mode)
- **ビュー**: BladeOne を使用してテンプレートを描画します。
- **エントリポイント (`index.php`)**:
  - `main_http`: HTTPリクエストを処理します。
  - `main_event`: Pub/Sub などのイベントを処理します。

---

## 2. 環境変数の管理

環境変数は、アプリケーションの挙動を環境（開発・テスト・本番）ごとに切り替えるために重要です。

アプリケーションで使用する環境変数は動作に必要なものなので、値を使用する前に値が設定されているかは検証するようにします。値が設定されていない場合は例外を発生させ、エラーを検知できるようにします。

### 主要な環境変数

| 変数名 | 説明 | 備考 |
| :--- | :--- | :--- |
| `APP_ENV` | 実行環境の指定。`production`, `test`, `development` のいずれか。 | デフォルト値はなしにする（設定の問題が分かりやすくなるよう）|
| `GEMINI_API_KEY_XXXX` | Gemini API のシークレットキー。 | GCP Secret Manager に登録し、`XXXX` はサービスごとに変える |
| `K_SERVICE` | Cloud Functions のサービス名。 | URLの組み立てなどに使用 |
| `LINE_TOKENS_N_TARGETS` | LINE 送信用トークンと送信先IDのマッピング（JSON形式）。 | 複数環境/複数Botのルーティング管理用 |

### 環境変数の取得方法

原則として直接 `getenv()` を呼び出すのではなく、`src/AppConfig.php` 等を介して取得します。これにより、デフォルト値の設定や環境ごとのロジック変更を抽象化します。

Gemini API を使用するサービスでは、GCP Secret Manager に `GEMINI_API_KEY_XXXX` という名前でAPIキーを登録し、Cloud Functions のデプロイ設定 (`secrets_config`) で同名のシークレット環境変数として公開します。ローカル開発では `tests/secrets.sh` にサービス別のシークレット名を追加して取得します。GitHub Secrets やソースコードにAPIキーを保存しないでください。`AppConfig::getGeminiApiKey('XXXX')` で取得し、キーが未設定の場合は例外として扱います。`XXXX` はサービスごとに異なる識別子にします。

Gemini のモデルは `gemini-3.5-flash-lite` を使用します。デバッグ時にリクエスト内容を確認できるよう、送信するリクエスト本文を Monolog でログに出力してください。認証ヘッダーやAPIキーはログに含めず、本文に個人情報や機密情報が含まれる場合のログ取扱いにも注意してください。

### LINE 送信設定 (`LINE_TOKENS_N_TARGETS`) の詳細

`LINE_TOKENS_N_TARGETS` 環境変数には、以下のように `tokens`（チャネルアクセストークン）と `target_ids`（送信先ID）をそれぞれマップにしたJSON文字列が定義されています。

```json
{
  "tokens": {
    "oml": "LINE_CHANNEL_ACCESS_TOKEN_FOR_OML_BOT",
    "nobu": "LINE_CHANNEL_ACCESS_TOKEN_FOR_NOBU_BOT"
  },
  "target_ids": {
    "oml": "LINE_TARGET_GROUP_OR_USER_ID_FOR_OML",
    "nobu": "LINE_TARGET_GROUP_OR_USER_ID_FOR_NOBU"
  }
}
```

---

## 3. Firestore の初期化

Firestore へのアクセスには、Application Default Credentials (ADC) や GCP 環境のデフォルト認証を使用します。

### ライブラリの初期化例

`FirestoreClient` の生成処理は一箇所にまとめ、各処理から個別に生成しないでください。初期化時は `transport` に `rest` を指定します。ローカル環境の場合のみ、`gcloud config get-value project` で取得したプロジェクトIDを `projectId` として同じコンストラクター設定に追加します。

```php
$firestoreConfig = [
    'transport' => 'rest',
];

if (AppConfig::isLocal()) {
    $firestoreConfig['projectId'] = AppConfig::getFirestoreProjectId();
}

$firestore = new FirestoreClient($firestoreConfig);
```

---

## 4. コーディング規約とルール

- **日付操作**: 必ず `Carbon\Carbon` を使用してください。
- **命名規則**:
  - PHP/JavaScript の変数・メソッド名は `camelCase`。
  - クラス名は `PascalCase`。
- **CSS**: Tailwind CSS をデフォルトとして使用してください。
- **外部API**: 一時的な障害に備え、外部APIの呼び出しは指数バックオフでリトライしてください。リトライ回数と待機時間に上限を設け、再試行可能なエラーを対象とし、操作の冪等性やAPIの再試行指示に注意してください。
- **環境の識別**:
  - テスト環境では、本番環境と区別しやすくするため、画面上部に現在のベースパスとリクエストパスをオーバーレイで表示します。
- **デプロイとシークレット**:
  デプロイは GitHub Actions (`.github/workflows/deploy-*.yaml`) で自動化します。Gemini API キーなどの機密情報は GCP Secret Manager に保存し、デプロイ設定で Cloud Functions にシークレット環境変数として公開します。GitHub Secrets はデプロイに必要な認証情報のみに使用し、アプリケーションのAPIキーを複製して保存しないでください。
- 処理状況が分かるように、適宜ログを出力する。ログ出力には monolog を使う。

---

## 5. UI/UX

- ユーザーの操作に対して、適切なフィードバックをし、システムが反応していることをユーザーに知らせます。
  - 例えばボタンが押されたことに反応した動きを見せたり、処理に時間がかかる場合は処理中の表示をしたりする。

---

## 6. テストコードの方針

テストコードを記載する際は、以下の指針に従ってください。

- **古典派（Classical School）の考え方**:
  - モックの使用は最小限にとどめます。
  - ユニットテストにおいても、依存先を含めた実際のクラスの組み合わせでテストすることを優先します。
- **振る舞いのテスト**:
  - 内部の実装詳細ではなく、外部から見た振る舞い（Behavior）をテストできるようにします。
