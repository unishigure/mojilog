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
