# 大容量ファイル共有サーバー

Discord認証を利用した1TB級大容量ファイル共有システム

## 技術スタック

- **フロントエンド**: Vanilla JS + TypeScript + LitElement
- **バックエンド**: Node.js + Hono + Drizzle ORM + SQLite
- **認証**: Discord OAuth2 (discord-oauth2ライブラリ使用)
- **リアルタイム通信**: Server-Sent Events (SSE)
- **インフラ**: Docker + Nginx

## 主要機能

- 1TB級大容量ファイルのアップロード・ダウンロード
- チャンク分割アップロード・レジューム機能
- Discord OAuth2認証
- リアルタイム進捗表示
- 権限管理・監査ログ
- ストレージ監視・アラート

## 開発開始手順

1. リポジトリクローン
2. 環境設定（.env.example → .env）
3. Discord Application作成・設定
4. 依存関係インストール
5. 開発サーバー起動

## ライセンス

このプロジェクトは BSD 3-Clause ライセンスの下で公開されています。
詳細は [LICENSE](LICENSE) ファイルを参照してください。

## 著作権

Copyright (c) 2025, leCielEtoile
All rights reserved.
