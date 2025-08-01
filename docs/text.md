# 大容量ファイル共有サーバー 詳細設計書

## 1. システムアーキテクチャ詳細設計

### 1.1 技術スタック構成
```
[フロントエンド]
├── Vanilla JavaScript + TypeScript
├── LitElement (Web Components)
├── Vite (ビルドツール)
└── Tailwind CSS (スタイリング)

[バックエンド]
├── Node.js + TypeScript
├── Hono (Web Framework)
├── Drizzle ORM
├── SQLite (データベース)
└── Server-Sent Events (リアルタイム通信)

[インフラストラクチャ]
├── Nginx (リバースプロキシ)
├── Docker (コンテナ化)
└── ローカルファイルシステム
```

### 1.2 プロジェクト構造設計

```
project-root/
├── frontend/                   # フロントエンド
│   ├── src/
│   │   ├── components/         # LitElement コンポーネント
│   │   │   ├── file-upload.ts        # アップロードコンポーネント
│   │   │   ├── file-list.ts          # ファイル一覧コンポーネント
│   │   │   ├── file-preview.ts       # プレビューコンポーネント
│   │   │   ├── storage-info.ts       # ストレージ情報コンポーネント
│   │   │   ├── notification.ts       # 通知コンポーネント
│   │   │   ├── login-component.ts    # ログインコンポーネント
│   │   │   └── admin-panel.ts        # 管理パネルコンポーネント
│   │   ├── services/          # API通信・状態管理
│   │   │   ├── api-service.ts         # APIクライアント
│   │   │   ├── sse-service.ts         # Server-Sent Events管理
│   │   │   ├── upload-service.ts      # アップロード制御
│   │   │   ├── auth-service.ts        # 認証管理
│   │   │   └── cache-service.ts       # クライアントキャッシュ
│   │   ├── types/             # TypeScript型定義
│   │   │   ├── api.ts                 # API型定義
│   │   │   ├── file.ts                # ファイル関連型
│   │   │   ├── user.ts                # ユーザー型
│   │   │   ├── auth.ts                # 認証関連型
│   │   │   └── system.ts              # システム型
│   │   ├── utils/             # ユーティリティ
│   │   │   ├── file-validator.ts      # ファイル検証
│   │   │   ├── format-utils.ts        # フォーマット関数
│   │   │   ├── error-handler.ts       # エラーハンドリング
│   │   │   └── logger.ts              # クライアントログ
│   │   └── main.ts            # エントリーポイント
│   ├── public/
│   │   ├── index.html
│   │   └── manifest.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── tsconfig.json
├── backend/                    # バックエンド
│   ├── src/
│   │   ├── controllers/       # APIコントローラー
│   │   │   ├── auth.ts                # 認証API
│   │   │   ├── upload.ts              # アップロードAPI
│   │   │   ├── files.ts               # ファイル操作API
│   │   │   ├── admin.ts               # 管理API
│   │   │   ├── sse.ts                 # Server-Sent Events
│   │   │   └── health.ts              # ヘルスチェック
│   │   ├── services/          # ビジネスロジック
│   │   │   ├── file-service.ts        # ファイル操作サービス
│   │   │   ├── upload-service.ts      # アップロード管理
│   │   │   ├── auth-service.ts        # 認証サービス（discord-oauth2利用）
│   │   │   ├── storage-service.ts     # ストレージ管理
│   │   │   ├── notification-service.ts # 通知サービス
│   │   │   └── monitoring-service.ts  # 監視サービス
│   │   ├── models/            # Drizzleスキーマ
│   │   │   ├── schema.ts              # データベーススキーマ
│   │   │   ├── relations.ts           # リレーション定義
│   │   │   └── types.ts               # DB型定義
│   │   ├── middleware/        # ミドルウェア
│   │   │   ├── auth.ts                # 認証ミドルウェア
│   │   │   ├── validation.ts          # バリデーション
│   │   │   ├── rate-limit.ts          # レート制限
│   │   │   ├── security.ts            # セキュリティヘッダー
│   │   │   ├── audit-log.ts           # 監査ログ
│   │   │   └── error-handler.ts       # エラーハンドリング
│   │   ├── utils/             # ユーティリティ
│   │   │   ├── file-utils.ts          # ファイル操作
│   │   │   ├── crypto-utils.ts        # 暗号化処理
│   │   │   ├── validation-schemas.ts  # バリデーションスキーマ
│   │   │   ├── constants.ts           # 定数定義
│   │   │   └── logger.ts              # サーバーログ
│   │   ├── database/          # データベース関連
│   │   │   ├── connection.ts          # DB接続設定
│   │   │   ├── migrations/            # マイグレーション
│   │   │   └── seeds/                 # 初期データ
│   │   ├── config/            # 設定ファイル
│   │   │   ├── app.ts                 # アプリケーション設定
│   │   │   ├── database.ts            # データベース設定
│   │   │   ├── auth.ts                # 認証設定
│   │   │   └── discord.ts             # Discord OAuth2設定
│   │   └── app.ts             # Honoアプリケーション
│   ├── uploads/               # ファイル保存領域
│   ├── temp/                  # 一時ファイル領域
│   ├── logs/                  # ログファイル
│   ├── database.sqlite        # SQLiteデータベース
│   ├── package.json
│   ├── tsconfig.json
│   └── drizzle.config.ts
├── nginx/                      # Nginx設定
│   ├── nginx.conf
│   ├── ssl/
│   └── logs/
├── monitoring/                 # 監視設定
│   ├── prometheus.yml
│   ├── grafana/
│   │   ├── dashboards/
│   │   └── datasources/
│   └── alert-rules.yml
├── docker/                     # Docker関連
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   └── .dockerignore
├── scripts/                    # 運用スクリプト
│   ├── setup.sh
│   ├── backup.sh
│   ├── deploy.sh
│   └── health-check.sh
├── docs/                       # ドキュメント
│   ├── api.md
│   ├── deployment.md
│   └── troubleshooting.md
├── tests/                      # テストファイル
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── .env.example
├── .gitignore
├── README.md
└── package.json
```

## 2. データベース設計

### 2.1 テーブル設計

#### users テーブル
| カラム名 | 型 | 制約 | 概要 |
|----------|----|----- |------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | ユーザーID |
| discord_id | VARCHAR(20) | UNIQUE, NOT NULL | Discord ユーザーID |
| username | VARCHAR(100) | NOT NULL | ユーザー名 |
| avatar_url | TEXT | NULLABLE | アバター画像URL |
| role | ENUM | DEFAULT 'user' | ユーザー役割 |
| is_active | BOOLEAN | DEFAULT TRUE | アクティブ状態 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 更新日時 |

#### files テーブル
| カラム名 | 型 | 制約 | 概要 |
|----------|----|----- |------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | ファイルID |
| filename | VARCHAR(255) | NOT NULL | システム内ファイル名 |
| original_name | VARCHAR(255) | NOT NULL | 元ファイル名 |
| file_path | TEXT | NOT NULL | ファイルパス |
| file_size | BIGINT | NOT NULL | ファイルサイズ |
| mime_type | VARCHAR(100) | NULLABLE | MIMEタイプ |
| uploaded_by | INTEGER | FK to users.id | アップロードユーザー |
| directory_path | TEXT | DEFAULT '/' | ディレクトリパス |
| upload_completed | BOOLEAN | DEFAULT FALSE | アップロード完了状態 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 更新日時 |

#### upload_sessions テーブル
| カラム名 | 型 | 制約 | 概要 |
|----------|----|----- |------|
| upload_id | VARCHAR(36) | PRIMARY KEY | アップロードセッションID |
| user_id | INTEGER | FK to users.id | ユーザーID |
| filename | VARCHAR(255) | NOT NULL | ファイル名 |
| total_size | BIGINT | NOT NULL | 総ファイルサイズ |
| chunk_size | INTEGER | NOT NULL | チャンクサイズ |
| uploaded_chunks | TEXT | NULLABLE | アップロード済みチャンク情報 |
| status | ENUM | DEFAULT 'active' | セッション状態 |
| temp_dir | TEXT | NOT NULL | 一時保存ディレクトリ |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 作成日時 |
| expires_at | TIMESTAMP | NOT NULL | 有効期限 |

#### system_settings テーブル
| カラム名 | 型 | 制約 | 概要 |
|----------|----|----- |------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | 設定ID |
| setting_key | VARCHAR(100) | UNIQUE, NOT NULL | 設定キー |
| setting_value | TEXT | NOT NULL | 設定値（JSON） |
| description | TEXT | NULLABLE | 設定説明 |
| updated_by | INTEGER | FK to users.id | 更新者 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 更新日時 |

#### audit_logs テーブル
| カラム名 | 型 | 制約 | 概要 |
|----------|----|----- |------|
| id | INTEGER | PRIMARY KEY, AUTO_INCREMENT | ログID |
| user_id | INTEGER | FK to users.id, NULLABLE | ユーザーID |
| action | VARCHAR(100) | NOT NULL | アクション |
| resource | VARCHAR(100) | NOT NULL | リソース |
| resource_id | VARCHAR(100) | NULLABLE | リソースID |
| details | TEXT | NULLABLE | 詳細情報（JSON） |
| ip_address | VARCHAR(45) | NOT NULL | IPアドレス |
| user_agent | TEXT | NULLABLE | ユーザーエージェント |
| success | BOOLEAN | NOT NULL | 成功可否 |
| error | TEXT | NULLABLE | エラー内容 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 作成日時 |

### 2.2 インデックス設計
- users.discord_id (UNIQUE)
- files.uploaded_by
- files.directory_path  
- files.created_at
- upload_sessions.user_id
- upload_sessions.status
- upload_sessions.expires_at
- audit_logs.user_id
- audit_logs.action
- audit_logs.created_at

## 3. API設計

### 3.1 認証API（discord-oauth2利用）
| エンドポイント | メソッド | 概要 | 実装内容 |
|---------------|----------|------|----------|
| `/api/auth/discord` | GET | Discord OAuth開始 | discord-oauth2によるauthorizeURL生成、リダイレクト |
| `/api/auth/callback` | GET | OAuth コールバック | 認証コード処理、tokenRequest、getUser、JWT発行 |
| `/api/auth/refresh` | POST | トークンリフレッシュ | JWTの再発行 |
| `/api/auth/logout` | POST | ログアウト | セッション無効化、discord-oauth2 revokeToken |
| `/api/auth/verify` | GET | トークン検証 | Nginx auth_request用JWT検証 |

### 3.2 アップロード関連API
| エンドポイント | メソッド | 概要 | 実装内容 |
|---------------|----------|------|----------|
| `/api/upload/init` | POST | アップロード初期化 | 容量チェック、セッション作成 |
| `/api/upload/chunk` | POST | チャンクアップロード | チャンクファイル保存、進捗更新 |
| `/api/upload/direct` | POST | 直接アップロード | 小容量ファイル一括処理 |
| `/api/upload/status/:id` | GET | アップロード状態取得 | セッション状態、進捗情報 |
| `/api/upload/complete` | POST | アップロード完了 | チャンクマージ、DB登録 |
| `/api/upload/cancel/:id` | DELETE | アップロードキャンセル | セッション削除、クリーンアップ |

### 3.3 ファイル操作API
| エンドポイント | メソッド | 概要 | 実装内容 |
|---------------|----------|------|----------|
| `/api/files` | GET | ファイル一覧取得 | 検索、ソート、ページング |
| `/api/files/:id` | GET | ファイル情報取得 | メタデータ取得 |
| `/api/files/:id/download` | GET | ファイルダウンロード | Range Request対応 |
| `/api/files/:id/preview` | GET | プレビュー生成 | サムネイル、プレビュー |
| `/api/files/:id` | DELETE | ファイル削除 | 権限チェック、物理削除 |
| `/api/files/:id/rename` | PUT | ファイル名変更 | バリデーション、重複チェック |

### 3.4 システム管理API
| エンドポイント | メソッド | 概要 | 実装内容 |
|---------------|----------|------|----------|
| `/api/admin/settings` | GET/PUT | システム設定取得・更新 | 設定値管理 |
| `/api/admin/storage` | GET | ストレージ容量情報 | 使用量、空き容量算出 |
| `/api/admin/users` | GET/PUT | ユーザー管理 | 一覧、権限変更 |
| `/api/admin/logs` | GET | 監査ログ取得 | フィルタリング、ページング |
| `/api/admin/metrics` | GET | システムメトリクス | Prometheus形式 |

### 3.5 Server-Sent Events API
| エンドポイント | メソッド | 概要 | 実装内容 |
|---------------|----------|------|----------|
| `/api/sse/events` | GET | SSE接続開始 | 接続管理、イベント配信 |

#### SSEイベント種類
- `upload_started`: アップロード開始通知
- `upload_progress`: アップロード進捗通知  
- `upload_completed`: アップロード完了通知
- `storage_warning`: 容量警告通知
- `system_notification`: システム通知
- `connection`: 接続確認
- `ping`: 接続維持

## 4. フロントエンド設計

### 4.1 LitElementコンポーネント設計

#### file-upload.ts
**役割**: ファイルアップロード機能
**主要機能**:
- ドラッグ&ドロップ対応
- アップロード進捗表示
- チャンク分割処理
- エラーハンドリング
- キャンセル機能

#### file-list.ts
**役割**: ファイル一覧表示・管理
**主要機能**:
- グリッド/リスト表示切り替え
- 検索・ソート機能
- ページング
- ファイル操作（削除、ダウンロード）
- プレビュー表示

#### file-preview.ts
**役割**: ファイルプレビュー
**主要機能**:
- 画像プレビュー
- 動画プレーヤー
- PDF表示
- テキストファイル表示

#### storage-info.ts
**役割**: ストレージ使用量表示
**主要機能**:
- 使用量グラフ表示
- 警告表示
- リアルタイム更新

#### notification.ts
**役割**: 通知システム
**主要機能**:
- トースト通知
- アラート表示
- SSEイベント処理

#### login-component.ts
**役割**: ログイン画面・認証UI
**主要機能**:
- Discord認証ボタン表示
- 認証状態表示
- エラーメッセージ表示
- OAuth認証開始
- 認証完了後の自動遷移

#### admin-panel.ts
**役割**: 管理パネル
**主要機能**:
- システム設定画面
- ユーザー管理
- ログ表示
- メトリクス表示

### 4.2 サービス層設計

#### api-service.ts
**役割**: APIクライアント
**主要機能**:
- HTTP通信管理
- 認証ヘッダー付与
- エラーハンドリング
- レスポンス型変換

#### sse-service.ts
**役割**: Server-Sent Events管理
**主要機能**:
- SSE接続管理
- イベントリスナー登録
- 自動再接続
- イベント配信

#### upload-service.ts
**役割**: アップロード制御
**主要機能**:
- チャンク分割計算
- 並列アップロード制御
- 進捗管理
- レジューム処理

#### auth-service.ts
**役割**: 認証状態管理
**主要機能**:
- ログイン状態管理
- JWTトークン管理
- Discord認証開始処理
- 認証コールバック処理
- 自動リフレッシュ
- 権限チェック

## 5. バックエンド設計

### 5.1 コントローラー設計

#### auth.ts
**役割**: 認証処理（discord-oauth2利用）
**主要機能**:
- discord-oauth2インスタンス初期化
- OAuth2認証フロー制御
- tokenRequest実行
- getUser実行
- JWT発行・検証
- セッション管理
- エラーハンドリング

#### upload.ts  
**役割**: アップロード処理
**主要機能**:
- アップロード初期化
- チャンク受信・保存
- 進捗管理
- ファイルマージ

#### files.ts
**役割**: ファイル操作
**主要機能**:
- ファイル一覧取得
- Range Request対応ダウンロード
- ファイル削除・変更
- プレビュー生成

#### sse.ts
**役割**: Server-Sent Events
**主要機能**:
- クライアント接続管理
- イベントブロードキャスト
- 接続状態監視
- 定期ping送信

### 5.2 サービス層設計

#### file-service.ts
**役割**: ファイル操作ビジネスロジック
**主要機能**:
- ファイルCRUD操作
- メタデータ管理
- ファイル検索・ソート
- 権限チェック

#### upload-service.ts
**役割**: アップロード管理
**主要機能**:
- セッション管理
- チャンク処理
- ファイルマージ
- 一時ファイル削除

#### storage-service.ts
**役割**: ストレージ管理
**主要機能**:
- 容量計算
- 使用量監視
- 警告判定
- クリーンアップ

#### monitoring-service.ts
**役割**: 監視・メトリクス
**主要機能**:
- メトリクス収集
- アラート判定
- パフォーマンス監視
- ログ出力

### 5.3 ミドルウェア設計

#### auth.ts
**役割**: 認証ミドルウェア
**主要機能**:
- JWT検証
- 権限チェック
- ユーザー情報設定

#### validation.ts
**役割**: 入力検証
**主要機能**:
- リクエストバリデーション
- スキーマ検証
- サニタイゼーション

#### rate-limit.ts
**役割**: レート制限
**主要機能**:
- API呼び出し頻度制限
- IP単位制限
- ユーザー単位制限

#### security.ts
**役割**: セキュリティ
**主要機能**:
- セキュリティヘッダー設定
- CORS処理
- CSRF対策

## 6. セキュリティ設計

### 6.1 認証・認可（discord-oauth2利用）
- **認証方式**: Discord OAuth2 + JWT（discord-oauth2ライブラリ使用）
- **OAuth2ライブラリ**: discord-oauth2 v2.11.0以上
- **トークン有効期限**: 7日間（自動延長）
- **権限レベル**: admin, moderator, user, readonly
- **セッション管理**: メモリベース + DB永続化
- **トークン無効化**: ログアウト時にrevokeToken実行

### 6.2 入力検証
- **ファイル名検証**: 危険文字除去、長さ制限
- **ファイルサイズ検証**: 1TB上限
- **MIMEタイプ検証**: 許可リスト方式
- **APIパラメータ検証**: Zodスキーマ

### 6.3 アクセス制御
- **ファイルアクセス**: 認証済みユーザーのみ
- **管理機能**: 管理者権限必須
- **ファイル削除**: 所有者または管理者のみ
- **システム設定**: システム管理者のみ

### 6.4 セキュリティ対策
- **SQLインジェクション**: ORM利用、パラメータ化
- **XSS**: 出力エスケープ、CSP設定
- **CSRF**: トークン検証
- **レート制限**: IP・ユーザー単位制限

## 7. パフォーマンス設計

### 7.1 アップロード最適化
- **チャンク分割**: 設定可能サイズ（デフォルト100MB）
- **並列処理**: 最大3並列アップロード
- **レジューム**: 中断チャンクのみ再送
- **進捗管理**: リアルタイム更新

### 7.2 ダウンロード最適化
- **Range Request**: 分割ダウンロード対応
- **Nginx配信**: 静的ファイル高速配信
- **キャッシュ**: ETag、Last-Modified対応
- **並列制限**: ユーザー単位制限

### 7.3 データベース最適化
- **インデックス**: 検索・ソート用インデックス
- **ページング**: LIMIT/OFFSET
- **接続プール**: 接続数制御
- **クエリ最適化**: N+1問題回避

### 7.4 フロントエンド最適化
- **仮想スクロール**: 大量ファイル表示
- **レイジーローディング**: 画像遅延読み込み
- **キャッシュ**: ブラウザキャッシュ活用
- **バンドル最適化**: コード分割

## 8. 監視・運用設計

### 8.1 ヘルスチェック
- **エンドポイント**: `/api/health`
- **チェック項目**: DB接続、ファイルシステム、メモリ、ディスク
- **レスポンス**: healthy/degraded/unhealthy
- **監視間隔**: 30秒

### 8.2 メトリクス収集
- **形式**: Prometheus互換
- **収集項目**: 
  - HTTP リクエスト数・レスポンス時間
  - アップロード・ダウンロード数・サイズ
  - エラー率
  - ストレージ使用量
  - アクティブセッション数

### 8.3 ログ設計
- **構造化ログ**: JSON形式
- **レベル**: ERROR, WARN, INFO, DEBUG
- **ローテーション**: 日次、圧縮保存
- **保存期間**: エラーログ3ヶ月、アクセスログ1ヶ月

### 8.4 アラート設計
- **ストレージ使用量**: 85%で警告、95%で緊急
- **メモリ使用量**: 80%で警告
- **エラー率**: 10%超過で警告
- **サービス停止**: 1分以上で緊急

## 9. デプロイメント設計

### 9.1 Docker構成
- **マルチステージビルド**: 依存関係、ビルド、実行
- **非rootユーザー**: セキュリティ向上
- **ヘルスチェック**: コンテナ状態監視
- **リソース制限**: CPU・メモリ制限

### 9.2 Nginx設定
- **リバースプロキシ**: アプリケーション振り分け
- **SSL終端**: TLS 1.2以上
- **静的ファイル配信**: 高速配信
- **レート制限**: DDoS対策

### 9.3 ボリューム設計
- **uploads**: ファイル保存領域
- **temp**: 一時ファイル領域
- **database**: SQLiteファイル
- **logs**: ログファイル

## 10. テスト設計

### 10.1 ユニットテスト
- **対象**: サービス層、ユーティリティ
- **フレームワーク**: Vitest
- **カバレッジ**: 80%以上

### 10.2 統合テスト
- **対象**: APIエンドポイント
- **テストケース**: 正常系、異常系、境界値
- **データベース**: テスト用DB利用

### 10.3 E2Eテスト
- **対象**: 主要ユースケース
- **フレームワーク**: Playwright
- **シナリオ**: アップロード、ダウンロード、管理操作

### 10.4 負荷テスト
- **対象**: アップロード、ダウンロード、同時接続
- **ツール**: k6
- **指標**: スループット、レスポンス時間、エラー率

## 11. Discord OAuth2 詳細設計（discord-oauth2利用）

### 11.1 ライブラリ設定

#### パッケージ依存関係
**ファイル**: `backend/package.json`
```json
{
  "dependencies": {
    "discord-oauth2": "^2.11.0",
    "@types/node": "latest"
  }
}
```

#### Discord OAuth2設定ファイル
**ファイル**: `backend/src/config/discord.ts`
**役割**: discord-oauth2インスタンスの初期化と設定
**主要機能**:
- DiscordOAuth2クラスのインスタンス作成
- 環境変数からのクライアント情報設定
- スコープ設定（identify）
- リダイレクトURI設定
- エラーハンドリング設定

### 11.2 実装設計詳細

#### 認証フロー設計
**従来設計**: 手動fetch → **新設計**: discord-oauth2メソッド利用

**Phase 1: 認証開始**
- 従来: Discord認証URL手動構築
- 新設計: `discord.generateAuthUrl()`利用

**Phase 2: コールバック処理**  
- 従来: `fetch()`でトークン取得→ユーザー情報取得
- 新設計: `discord.tokenRequest()` → `discord.getUser()`

**Phase 3: ログアウト処理**
- 従来: ローカルトークン削除のみ
- 新設計: `discord.revokeToken()` + ローカル削除

#### エラーハンドリング強化
**discord-oauth2固有エラー**:
- `DiscordOAuth2Error`: ライブラリ固有エラー
- `DiscordAPIError`: Discord API通信エラー  
- `TokenError`: トークン関連エラー
- `UserError`: ユーザー情報取得エラー

### 11.3 設定項目詳細

#### 環境変数
```
DISCORD_CLIENT_ID=your_discord_application_client_id
DISCORD_CLIENT_SECRET=your_discord_application_client_secret
DISCORD_REDIRECT_URI=https://your-domain.com/api/auth/callback
DISCORD_SCOPE=identify
```

#### discord-oauth2インスタンス設定
**設定項目**:
- **clientId**: Discord Application ID
- **clientSecret**: Discord Application Secret
- **redirectUri**: OAuth認証後のリダイレクト先
- **scopes**: 要求する権限スコープ（identify）
- **credentials**: Base64エンコード方式の選択

### 11.4 型定義強化

#### Discord関連型定義
**ファイル**: `frontend/src/types/auth.ts`
**追加内容**:
```typescript
// Discord OAuth2レスポンス型
interface DiscordTokenResponse {
  access_token: string;
  token_type: string;
  expires_in: number;
  refresh_token?: string;
  scope: string;
}

// Discord ユーザー情報型
interface DiscordUser {
  id: string;
  username: string;
  discriminator: string;
  avatar: string | null;
  verified?: boolean;
  email?: string;
  flags?: number;
  banner?: string | null;
  accent_color?: number | null;
}

// 認証エラー型
interface AuthError {
  error: string;
  error_description?: string;
  error_uri?: string;
}
```

### 11.5 セキュリティ強化

#### OAuth2セキュリティ対策
- **State パラメータ**: CSRF攻撃防止
- **PKCEサポート**: 追加セキュリティ層（必要に応じて）
- **スコープ最小化**: identifyのみ要求
- **トークン暗号化**: JWTペイロード暗号化

#### トークンライフサイクル管理
- **アクセストークン**: Discord APIアクセス用（短期間）
- **リフレッシュトークン**: 長期間認証維持（未使用）
- **JWTトークン**: アプリケーション内認証（7日間）

### 11.6 監視・ログ強化

#### Discord API通信ログ
**ログ項目**:
- OAuth2認証開始ログ
- トークン取得成功/失敗ログ
- ユーザー情報取得ログ
- API レート制限ログ
- トークン無効化ログ

#### メトリクス追加
**監視対象**:
- Discord認証成功率
- Discord API応答時間
- 認証エラー種別統計
- トークンリフレッシュ頻度

### 11.7 開発・テスト対応

#### 開発環境設定
- **ローカル開発**: ngrok等でHTTPS対応
- **Discord Application**: 開発用アプリケーション作成
- **テスト用認証**: モックDiscordレスポンス

#### テストケース追加
**追加テスト**:
- discord-oauth2メソッドのユニットテスト
- OAuth2フロー統合テスト
- エラーレスポンステスト
- レート制限テスト

### 11.8 パフォーマンス最適化

#### 接続プール管理
- **HTTPクライアント**: 再利用可能なHTTP接続
- **レート制限**: Discord API制限準拠
- **キャッシュ**: ユーザー情報短期間キャッシュ

#### 非同期処理最適化
- **Promise利用**: discord-oauth2の非同期メソッド
- **エラー伝播**: 適切なエラーハンドリング
- **タイムアウト設定**: API通信タイムアウト

### 11.9 移行・運用計画

#### 従来実装からの移行
**Phase 1**: discord-oauth2導入
**Phase 2**: 手動実装から段階的移行
**Phase 3**: エラーハンドリング強化
**Phase 4**: 監視・ログ強化

#### 運用監視項目
- Discord API可用性監視
- 認証成功率監視
- ライブラリバージョン管理
- セキュリティアップデート対応

---

**Discord OAuth2実装方針**: discord-oauth2ライブラリによる安全で保守性の高い認証システム
**セキュリティレベル**: OAuth2標準準拠 + 追加セキュリティ対策
**運用性**: 包括的な監視・ログ・アラート体制