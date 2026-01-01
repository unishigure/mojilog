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
| `/api/owner/posts`          | GET          | オーナー管理画面用の全投稿一覧を取得（`visibility` に関わらず `public` と `limited` の両方）  | `OWNER_API_KEY` 必須                |

- Owner 向けエンドポイントは App Router の Route Handlers 内で `verifyOwnerRequest()` を共通化し、ヘッダー `x-owner-token` を検証する
- タイムライン API は必ず `public` のみを返却し、`limited` は `/api/posts/[id]`（および対応するページ）でのみ参照可能とする
- `content` は常時表示する短文、`detail` は「もっと見る」操作や個別ページで展開する前提で API も分離する
- リアクションに使用できる emoji は Emoji マスタで管理し、`isActive` なコードのみクライアントへ配信・受け付ける
- Emoji マスタの検索 UI/API は label / category / tags に対して部分一致検索をサポートし、フロントの絵文字選択時にフィルタリングできるようにする
- リアクション POST は emoji の許可リスト、各 IP / `clientFingerprint` ごとのクールダウン、しきい値以上で 429 を返す
- コメント POST は `allowComments: true` の投稿に限定し、テキストの長さチェック・スパム検知用の `clientFingerprint` をサポート、各 IP / `clientFingerprint` ごとのレートリミットを適用
- 投稿・リアクション・コメント取得は将来的に SWR 等でポーリングする前提で ETag/Cache-Control を適切に設定する
