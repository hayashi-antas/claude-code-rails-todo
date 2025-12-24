# TASKS.md - 実装タスクチェックリスト

## 概要

このファイルは SPEC.md と DESIGN.md に基づいた実装タスクを管理します。
タスクは上から順に実行してください。

**テスト方針:** Rails 標準の Minitest を使用する

---

## Phase 1: プロジェクト基盤

### 1.1 Rails プロジェクト初期化
- [ ] Rails 8.1 プロジェクト作成（Full Stack モード、PostgreSQL）
- [ ] Dockerfile / docker-compose.yml 作成
- [ ] `.env.example` 作成
- [ ] 動作確認: `docker compose up` で Rails Welcome ページ表示

**変更ファイル:**
- `Dockerfile`
- `docker-compose.yml`
- `Gemfile`
- `.env.example`
- `config/database.yml`

**テスト方針:** `docker compose up` 後、`http://localhost:3000` でRails起動確認

---

### 1.2 Vite + React 統合
- [ ] vite_ruby gem 追加・設定
- [ ] React + TypeScript 設定
- [ ] エントリーポイント作成 (`app/javascript/entrypoints/application.tsx`)
- [ ] HomeController + View 作成（React mount point）
- [ ] ルーティング設定（`GET /` → `home#index`）
- [ ] 動作確認: "Hello React" 表示

**変更ファイル:**
- `Gemfile`
- `package.json`
- `vite.config.ts`
- `tsconfig.json`
- `app/javascript/entrypoints/application.tsx`
- `app/controllers/home_controller.rb`
- `app/views/home/index.html.erb`
- `app/views/layouts/application.html.erb`
- `config/routes.rb`

**テスト方針:** ブラウザで React コンポーネントが表示されることを確認

---

## Phase 2: データベース構築

### 2.1 User モデル作成
- [ ] マイグレーション作成（users テーブル）
- [ ] インデックス追加（username, webauthn_id）
- [ ] User モデル作成
- [ ] バリデーション追加

**変更ファイル:**
- `db/migrate/xxx_create_users.rb`
- `app/models/user.rb`

**コマンド:**
```bash
docker compose run web rails g model User username:string webauthn_id:string
docker compose run web rails db:migrate
```

**テスト方針:** `rails console` でモデルの CRUD 確認

---

### 2.2 Credential モデル作成
- [ ] マイグレーション作成（credentials テーブル）
- [ ] インデックス追加（user_id, external_id）
- [ ] Credential モデル作成
- [ ] User との関連付け（has_many / belongs_to）

**変更ファイル:**
- `db/migrate/xxx_create_credentials.rb`
- `app/models/credential.rb`
- `app/models/user.rb`（関連追加）

**コマンド:**
```bash
docker compose run web rails g model Credential user:references external_id:string public_key:text sign_count:bigint
docker compose run web rails db:migrate
```

---

### 2.3 Todo モデル作成
- [ ] マイグレーション作成（todos テーブル）
- [ ] インデックス追加（user_id, [user_id, position]）
- [ ] Todo モデル作成（enum status, バリデーション）
- [ ] User との関連付け
- [ ] position 自動設定ロジック（before_create コールバック）

**変更ファイル:**
- `db/migrate/xxx_create_todos.rb`
- `app/models/todo.rb`
- `app/models/user.rb`（関連追加）

**コマンド:**
```bash
docker compose run web rails g model Todo user:references title:string status:integer position:integer
docker compose run web rails db:migrate
```

**テスト方針:** モデルテストで position 自動採番を確認

---

## Phase 3: WebAuthn 認証

### 3.1 webauthn gem 設定
- [ ] webauthn gem 追加
- [ ] WebAuthn 設定ファイル作成（`config/initializers/webauthn.rb`）
- [ ] 環境変数設定（WEBAUTHN_RP_ID, WEBAUTHN_RP_ORIGIN）
- [ ] `.env.example` に環境変数を追記

**変更ファイル:**
- `Gemfile`
- `config/initializers/webauthn.rb`
- `.env.example`

---

### 3.2 WebAuthn 環境別設定の確認
- [ ] development 環境: RP_ID=`localhost`, RP_ORIGIN=`http://localhost:3000`
- [ ] `localhost` と `127.0.0.1` を混在させない設定を確認
- [ ] docker-compose.yml に環境変数を設定

**確認事項:**
- ブラウザのアドレスバーが `localhost:3000` であること
- `127.0.0.1:3000` でアクセスしないこと（WebAuthn が失敗する）

**変更ファイル:**
- `docker-compose.yml`
- `config/initializers/webauthn.rb`

---

### 3.3 Cookie 設定の環境差分対応
- [ ] development 環境: `Secure=false`
- [ ] production 環境: `Secure=true`, `SameSite=Lax`
- [ ] session_store 設定の確認

**変更ファイル:**
- `config/initializers/session_store.rb`（必要に応じて）
- `config/environments/development.rb`
- `config/environments/production.rb`

---

### 3.4 API ベースコントローラー作成
- [ ] `Api::BaseController` 作成
- [ ] 認証ヘルパーメソッド（`current_user`, `authenticate!`）
- [ ] CSRF対策設定（`protect_from_forgery with: :exception`）
- [ ] `InvalidAuthenticityToken` を rescue し、JSON で 403 を返す
- [ ] JSON エラーレスポンス形式

**変更ファイル:**
- `app/controllers/api/base_controller.rb`

---

### 3.5 登録 API 実装
- [ ] `Api::WebauthnController` 作成
- [ ] `POST /api/webauthn/registration/options` 実装
  - `residentKey: "preferred"` を使用（Phase1）
- [ ] `POST /api/webauthn/registration/verify` 実装
- [ ] ルーティング設定
- [ ] セッションへの challenge 保存（`expires_at` を併記、5分で失効）
- [ ] verify 時に `expires_at` を検証し、期限切れなら 422 を返す
- [ ] verify 完了後（成功・失敗問わず）session から challenge / expires_at を削除（ワンタイム化）
  - 失敗時も削除する（再試行は options からやり直し）

**変更ファイル:**
- `app/controllers/api/webauthn_controller.rb`
- `config/routes.rb`

**テスト方針:** curl / Postman で API 呼び出しテスト

---

### 3.6 認証 API 実装
- [ ] `POST /api/webauthn/authentication/options` 実装
- [ ] `POST /api/webauthn/authentication/verify` 実装
- [ ] セッションへの challenge 保存（`expires_at` を併記、5分で失効）
- [ ] verify 時に `expires_at` を検証し、期限切れなら 422 を返す
- [ ] verify 完了後（成功・失敗問わず）session から challenge / expires_at を削除（ワンタイム化）
  - 失敗時も削除する（再試行は options からやり直し）
- [ ] セッション確立ロジック（`session[:user_id]`）
- [ ] sign_count 更新

**変更ファイル:**
- `app/controllers/api/webauthn_controller.rb`

---

### 3.7 セッション API 実装
- [ ] `Api::SessionsController` 作成
- [ ] `GET /api/me` 実装
- [ ] `POST /api/logout` 実装
- [ ] ルーティング設定

**変更ファイル:**
- `app/controllers/api/sessions_controller.rb`
- `config/routes.rb`

---

## Phase 4: Todo API

### 4.1 Todo CRUD API
- [ ] `Api::TodosController` 作成
- [ ] `GET /api/todos` 実装（position 昇順）
- [ ] `POST /api/todos` 実装
- [ ] `PATCH /api/todos/:id` 実装
- [ ] `DELETE /api/todos/:id` 実装
- [ ] 認証チェック（`before_action :authenticate!`）
- [ ] 認可チェック（自分の Todo のみ操作可能）

**変更ファイル:**
- `app/controllers/api/todos_controller.rb`
- `config/routes.rb`

**テスト方針:** controller test で認証・認可を含むテスト

---

### 4.2 Reorder API
- [ ] `PATCH /api/todos/reorder` 実装
- [ ] ordered_ids を受け取り、transaction 内で全件再採番
- [ ] 入力検証を実装:
  - ordered_ids に重複がないこと
  - ordered_ids の件数が DB 上の自分の todos と同数であること
  - ordered_ids の全 ID が自分の todo であること
  - 欠落・余計な ID がないこと（完全一致）
  - 実装指針: `ordered_ids.uniq.sort == current_user.todos.pluck(:id).sort` を満たすこと
- [ ] 検証エラー時は 400 Bad Request を返す

**変更ファイル:**
- `app/controllers/api/todos_controller.rb`

**テスト方針:** controller test で reorder 後の position 順序、および検証エラーケースを確認

---

## Phase 5: React UI

### 5.1 プロジェクト構造・型定義
- [ ] ディレクトリ構造作成（`src/`, `components/`, `hooks/`, `api/`, `types/`）
- [ ] TypeScript 型定義（User, Todo, APIレスポンス）

**変更ファイル:**
- `app/javascript/src/types/index.ts`

---

### 5.2 API クライアント
- [ ] fetch wrapper 作成（CSRF Token 対応）
- [ ] 認証 API クライアント作成
- [ ] Todo API クライアント作成
- [ ] エラーハンドリング

**変更ファイル:**
- `app/javascript/src/api/client.ts`
- `app/javascript/src/api/auth.ts`
- `app/javascript/src/api/todos.ts`

---

### 5.3 認証 UI
- [ ] @simplewebauthn/browser インストール
- [ ] useAuth hook 作成
- [ ] AuthContext 作成
- [ ] LoginForm コンポーネント
- [ ] RegisterForm コンポーネント
- [ ] 認証状態に応じた画面切り替え

**変更ファイル:**
- `package.json`（@simplewebauthn/browser 追加）
- `app/javascript/src/hooks/useAuth.ts`
- `app/javascript/src/contexts/AuthContext.tsx`
- `app/javascript/src/components/auth/LoginForm.tsx`
- `app/javascript/src/components/auth/RegisterForm.tsx`
- `app/javascript/src/components/auth/AuthPage.tsx`

**テスト方針:** ブラウザで実際にパスキー登録・ログインを確認

---

### 5.4 Todo リスト UI
- [ ] useTodos hook 作成
- [ ] TodoList コンポーネント
- [ ] TodoItem コンポーネント（編集・完了切替・削除）
- [ ] TodoForm コンポーネント（追加用）

**変更ファイル:**
- `app/javascript/src/hooks/useTodos.ts`
- `app/javascript/src/components/todo/TodoList.tsx`
- `app/javascript/src/components/todo/TodoItem.tsx`
- `app/javascript/src/components/todo/TodoForm.tsx`

---

### 5.5 DnD 統合
- [ ] @dnd-kit インストール（core, sortable, utilities）
- [ ] DragHandle コンポーネント
- [ ] TodoList に DnD 統合
- [ ] reorder API 呼び出し
- [ ] 楽観的UI更新

**変更ファイル:**
- `package.json`（@dnd-kit/* 追加）
- `app/javascript/src/components/todo/TodoList.tsx`
- `app/javascript/src/components/todo/DragHandle.tsx`

**テスト方針:** ドラッグ&ドロップ後、リロードしても順序が保持されることを確認

---

### 5.6 タブ UI・メイン画面統合
- [ ] TabNavigation コンポーネント（Todo / Account 切り替え）
- [ ] AccountTab コンポーネント（ユーザー情報表示・ログアウト）
- [ ] MainPage コンポーネント（タブコンテナ）

**変更ファイル:**
- `app/javascript/src/components/common/TabNavigation.tsx`
- `app/javascript/src/components/account/AccountTab.tsx`
- `app/javascript/src/components/MainPage.tsx`

---

### 5.7 App 統合・共通コンポーネント
- [ ] App.tsx で認証状態に応じた画面切り替え
- [ ] Layout コンポーネント（ヘッダー等）
- [ ] ErrorMessage コンポーネント

**変更ファイル:**
- `app/javascript/src/App.tsx`
- `app/javascript/src/components/common/Layout.tsx`
- `app/javascript/src/components/common/ErrorMessage.tsx`

---

## Phase 6: 品質・デプロイ

### 6.1 テスト追加
- [ ] モデルバリデーションテスト（Todo）
- [ ] 認可テスト（自分の Todo のみ操作可能）
- [ ] reorder 整合性テスト
- [ ] reorder 入力検証テスト（重複、件数不一致、他ユーザーID混入）

**変更ファイル:**
- `test/models/todo_test.rb`
- `test/controllers/api/todos_controller_test.rb`

**コマンド:**
```bash
docker compose run web rails test
```

---

### 6.2 README 整備
- [ ] ローカル起動手順
- [ ] 主要コマンド一覧
- [ ] 環境変数説明
- [ ] デプロイ手順

**変更ファイル:**
- `README.md`

---

### 6.3 Render デプロイ準備
- [ ] 本番用 Dockerfile 調整（マルチステージビルド検討）
- [ ] render.yaml 作成（任意）
- [ ] 環境変数ドキュメント（WEBAUTHN_RP_ID, WEBAUTHN_RP_ORIGIN 等）
- [ ] 本番環境は HTTPS 必須であることを確認
- [ ] 動作確認

**変更ファイル:**
- `Dockerfile`
- `render.yaml`（任意）
- `README.md`

---

## 進捗サマリー

| Phase | 項目 | 状態 |
|-------|------|------|
| 1 | プロジェクト基盤 | ⬜ 未着手 |
| 2 | データベース構築 | ⬜ 未着手 |
| 3 | WebAuthn 認証 | ⬜ 未着手 |
| 4 | Todo API | ⬜ 未着手 |
| 5 | React UI | ⬜ 未着手 |
| 6 | 品質・デプロイ | ⬜ 未着手 |

---

## 注意事項

- 各タスクは SPEC.md の仕様に従って実装する
- 仕様にない機能を追加する場合は、先に SPEC.md を更新する
- 1コミット = 1意図を守る
- 巨大な差分は分割してコミットする
- タブUIは単一URL（`/`）で実装、クライアントサイドルーティングは使用しない
- テストは Rails 標準の Minitest を使用する
- challenge の有効期限は session に `expires_at` を併記して管理する
- challenge は verify 後に session から削除する（ワンタイム化）
- Phase1 では `residentKey: "preferred"` を使用する
