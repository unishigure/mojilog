# MojiLog - 開発者向けガイドライン

> [!note]
> このドキュメントは開発者向けの詳細なガイドラインです。\
> プロジェクトの概要は [README.md](../README.md) を参照してください。\
> 詳細な仕様・セットアップ手順は本ドキュメントに集約します。

## 詳細

- [仕様](./instructions/specification.instructions.md)
- [データモデル](./instructions/data-model.instructions.md)
- [API Routes](./instructions/api.instructions.md)
- [テスト](./instructions/test.instructions.md)

## 技術スタック

- **フレームワーク**: Next.js 16 (App Router)
- **ランタイム**: Bun 1.3
- **言語**: TypeScript
- **スタイリング**: Tailwind CSS 4
- **リンター/フォーマッター**: Biome
- **データベース**: PostgreSQL 18
- **ORM**: Drizzle ORM

## ドキュメントの更新

> [!important]
> この copilot-instructions.md と README.md は常に最新の状態に保つこと

以下の場合は必ずこのドキュメントも同時に更新してください：

- 新しい機能を追加したとき
- 既存の機能を変更・削除したとき
- 技術スタックやアーキテクチャを変更したとき
- データモデルを変更したとき
- プロジェクト構造を変更したとき

このドキュメントはプロジェクトの単一の真実の情報源（Single Source of Truth）として機能します。

## コーディング規約

- TypeScriptの型定義を適切に使用する
- Biomeの設定に従ってコードをフォーマットする
- コンポーネントは小さく、再利用可能に保つ
- 命名規則: PascalCaseでコンポーネント、camelCaseで関数・変数
- 見出しはMarkdownで `####` で表現する（強調\*\*ではなく見出しレベルで階層を表す）

## コミット規約

- feat: 新機能の追加
- fix: バグ修正
- style: コードスタイルの変更
- refactor: リファクタリング
- docs: ドキュメントの更新
