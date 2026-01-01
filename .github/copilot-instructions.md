# MojiLog - 開発者向けガイドライン

> [!note]
> このドキュメントは開発者向けの詳細なガイドラインです。\
> プロジェクトの概要は [README.md](../README.md) を参照してください。\
> 詳細な仕様・セットアップ手順は本ドキュメントに集約します。

## 仕様

### 投稿（Post）ドメイン

- 本サービスは単一オーナー専用の個人ミニブログであり、投稿はすべてオーナーのみが作成・更新する
- 投稿の visibility は `public` / `limited` の 2 種類
  - `public`: タイムラインに表示される
  - `limited`: タイムラインに表示されず、直接 URL を知っている閲覧者のみがアクセス可能
- 投稿のコメント許可フラグ（`allowComments`）はオーナーが制御可能
  - `true` の場合、閲覧者が匿名でコメント送信可能
  - スパム対策として入力バリデーション・レートリミットを適用

### リアクション（Reaction）ドメイン

- 閲覧者はログイン不要で提供済みの定義済み絵文字から自由にリアクションを送信できる
- リアクション API はパブリックだが、以下の対策でスパムを抑制
  - emoji のバリデーション（許可リスト確認）
  - レートリミット・指紋ハッシュ（`clientFingerprint`）によるクールダウン
  - しきい値以上で 429 を返す

### コメント（Comment）ドメイン

- 閲覧者が匿名でコメント送信可能（`allowComments: true` の投稿のみ）
- スパム対策として以下を適用
  - テキスト長チェック
  - `clientFingerprint` によるクライアント識別
  - IP / `clientFingerprint` ごとのレートリミット

### 認証・セキュリティ

- 認証が必要な操作（投稿の作成・更新・削除）は `OWNER_API_KEY` などのサーバー側シークレットで保護
- オーナー向けの投稿・管理画面（`/owner`）を提供
  - 初回ログイン: `OWNER_DASHBOARD_ID` / `OWNER_DASHBOARD_PASSWORD` で認証後、パスキー登録フロー（WebAuthn）へ遷移
  - 2 回目以降: 登録済みパスキーによる生体/デバイス認証のみ許可
  - 環境変数のクレデンシャルはバックアップ手段として利用
- 認証済みセッションは HTTP-only Cookie などサーバーサイドで付与し、App Router の middleware で `/owner` をガード
- 投稿 API では `OWNER_API_KEY` を要求し、管理画面からの API 呼び出し時はヘッダー `x-owner-token` で送信
- すべてのシークレットは `.env.local`/`.env.production` にのみ定義し、クライアントへリークさせない

## 技術スタック

- **フレームワーク**: Next.js 16 (App Router)
- **ランタイム**: Bun
- **言語**: TypeScript
- **スタイリング**: Tailwind CSS 4
- **リンター/フォーマッター**: Biome
- **データベース**: PostgreSQL
- **ORM**: Drizzle ORM

## データモデル

### Post（投稿）

| カラム名      | 型                    | 説明                                                               |
| ------------- | --------------------- | ------------------------------------------------------------------ |
| id            | string                | 投稿ID（主キー）                                                   |
| content       | string                | 投稿の本文（短文）                                                 |
| detail        | string \| null        | 詳細テキスト（長文。UI では必要に応じて展開）                      |
| allowComments | boolean               | コメント許可フラグ（true の場合、閲覧者が匿名でコメント送信可能）  |
| createdAt     | Date                  | 作成日時                                                           |
| updatedAt     | Date                  | 更新日時                                                           |
| visibility    | "public" \| "limited" | 公開範囲（public: タイムライン表示、limited: URL直接アクセスのみ） |

### Reaction（リアクション）

| カラム名          | 型             | 説明                                                     |
| ----------------- | -------------- | -------------------------------------------------------- |
| id                | string         | リアクションID（主キー）                                 |
| postId            | string         | 投稿ID（外部キー）                                       |
| emoji             | string         | 絵文字コード（Emoji マスタの `code` を参照）             |
| clientFingerprint | string \| null | クライアント識別子（IP ハッシュや Cookie、スパム検知用） |
| createdAt         | Date           | 作成日時                                                 |

### Emoji（リアクションマスタ）

| カラム名  | 型             | 説明                                                                 |
| --------- | -------------- | -------------------------------------------------------------------- |
| code      | string         | 絵文字コード（主キー、例: "😊" / ":sparkles:"）                      |
| label     | string         | UI 表示名                                                            |
| category  | string \| null | カテゴリ（例: "positive"、"mood" など任意分類）                      |
| tags      | string[]       | タグ（emoji のニュアンスを表す補助キーワード。部分一致検索の対象）   |
| isActive  | boolean        | 有効フラグ（false の場合はクライアントへ配信せずリアクションも無効） |
| createdAt | Date           | 作成日時                                                             |
| updatedAt | Date           | 更新日時                                                             |

### Comment（コメント）

| カラム名          | 型             | 説明                                                     |
| ----------------- | -------------- | -------------------------------------------------------- |
| id                | string         | コメントID（主キー）                                     |
| postId            | string         | 投稿ID（外部キー）                                       |
| text              | string         | コメントの本文                                           |
| clientFingerprint | string \| null | クライアント識別子（IP ハッシュや Cookie、スパム検知用） |
| createdAt         | Date           | 作成日時                                                 |

## API Routes

| Route                       | Method       | 用途                                                                                         | 認可                                |
| --------------------------- | ------------ | -------------------------------------------------------------------------------------------- | ----------------------------------- |
| `/api/posts`                | GET          | タイムライン用の公開ポスト（`public` のみ）一覧を取得（`content` のみ返却）                  | 公開                                |
| `/api/posts`                | POST         | 新規ポスト作成                                                                               | サーバー内で `OWNER_API_KEY` を検証 |
| `/api/posts/[id]`           | GET          | Post 詳細を取得。`content` + `detail` を返す。`limited` も含むが ID/URL を知っている閲覧のみ | 公開                                |
| `/api/posts/[id]`           | PATCH/DELETE | 既存ポストの更新・削除                                                                       | `OWNER_API_KEY` 必須                |
| `/api/posts/[id]/reactions` | POST         | 閲覧者がリアクション送信（emoji バリデーション + レートリミット）                            | 公開                                |
| `/api/posts/[id]/reactions` | GET          | リアクション集計を取得                                                                       | 公開                                |
| `/api/posts/[id]/comments`  | POST         | 閲覧者がコメント送信（`allowComments: true` の投稿のみ。テキスト検証 + レートリミット）      | 公開                                |
| `/api/posts/[id]/comments`  | GET          | コメント一覧を取得（`allowComments: true` の投稿のみ）                                       | 公開                                |

- Owner 向けエンドポイントは App Router の Route Handlers 内で `verifyOwnerRequest()` を共通化し、ヘッダー `x-owner-token` を検証する
- タイムライン API は必ず `public` のみを返却し、`limited` は `/api/posts/[id]`（および対応するページ）でのみ参照可能とする
- `content` は常時表示する短文、`detail` は「もっと見る」操作や個別ページで展開する前提で API も分離する
- リアクションに使用できる emoji は Emoji マスタで管理し、`isActive` なコードのみクライアントへ配信・受け付ける
- Emoji マスタの検索 UI/API は label / category / tags に対して部分一致検索をサポートし、フロントの絵文字選択時にフィルタリングできるようにする
- リアクション POST は emoji の許可リスト、各 IP / `clientFingerprint` ごとのクールダウン、しきい値以上で 429 を返す
- コメント POST は `allowComments: true` の投稿に限定し、テキストの長さチェック・スパム検知用の `clientFingerprint` をサポート、各 IP / `clientFingerprint` ごとのレートリミットを適用
- 投稿・リアクション・コメント取得は将来的に SWR 等でポーリングする前提で ETag/Cache-Control を適切に設定する

## 運用 & ガイドライン

### コーディング・ドキュメント規約

#### コーディング規約

- TypeScriptの型定義を適切に使用する
- Biomeの設定に従ってコードをフォーマットする
- コンポーネントは小さく、再利用可能に保つ
- 命名規則: PascalCaseでコンポーネント、camelCaseで関数・変数
- 見出しはMarkdownで `####` で表現する（強調\*\*ではなく見出しレベルで階層を表す）

#### コミット規約

- feat: 新機能の追加
- fix: バグ修正
- style: コードスタイルの変更
- refactor: リファクタリング
- docs: ドキュメントの更新

#### ドキュメントの更新

> [!important]
> この copilot-instructions.md と README.md は常に最新の状態に保つこと

以下の場合は必ずこのドキュメントも同時に更新してください：

- 新しい機能を追加したとき
- 既存の機能を変更・削除したとき
- 技術スタックやアーキテクチャを変更したとき
- データモデルを変更したとき
- プロジェクト構造を変更したとき

このドキュメントはプロジェクトの単一の真実の情報源（Single Source of Truth）として機能します。

### テスト

#### バックエンド

- **テストランナー**: `bun test`
- **対象**: API Routes、ビジネスロジック、データベースアクセス

#### フロントエンド

- **テストランナー**: Playwright
- **対象**: UIの統合テスト、ユーザーフロー、デプロイメント後の動作確認

## 今後の展望

- 投稿スケジューリング（オーナー専用）
- コメント・リアクションの簡易モデレーションツール
- 画像添付機能
- タグ・カテゴリ機能
- 検索機能
- 通知機能（閲覧者向けは RSS 等で対応予定）
