# DESIGN.md - Passkey ToDo Board 設計書

## 1. システム概要

### 1.1 アーキテクチャ

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              React SPA (Vite)                         │  │
│  │  - @dnd-kit (Drag & Drop)                             │  │
│  │  - @simplewebauthn/browser (WebAuthn)                 │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ JSON API (fetch) + CSRF Token
                              ▼
┌─────────────────────────────────────────────────────────────┐
│               Rails 8.1 (Full Stack Mode)                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Views                                                │  │
│  │  - application.html.erb (React mount point)           │  │
│  │  - Vite assets served via vite_ruby                   │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  API Controllers (/api/*)                             │  │
│  │  - Api::WebauthnController (認証)                     │  │
│  │  - Api::TodosController (CRUD + reorder)              │  │
│  │  - Api::SessionsController (logout, me)               │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  webauthn gem (サーバー側検証)                         │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    PostgreSQL                               │
│  - users / credentials / todos                              │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 技術スタック

| レイヤー | 技術 | バージョン |
|----------|------|------------|
| Backend | Ruby on Rails (**Full Stack**) | **8.1** |
| Frontend | React + TypeScript | React 18+ |
| Build | Vite (**vite_ruby** gem) | 5+ |
| DnD | @dnd-kit/core, @dnd-kit/sortable | 6+ |
| WebAuthn (Server) | webauthn gem | 3+ |
| WebAuthn (Client) | @simplewebauthn/browser | 9+ |
| DB | PostgreSQL | 15+ |
| Container | Docker / docker-compose | - |
| Deploy | Render | - |

### 1.3 Rails Full Stack + React 統合方式

```
app/
├── controllers/
│   ├── application_controller.rb
│   ├── home_controller.rb           # React SPA を返す
│   └── api/
│       ├── base_controller.rb       # API 共通処理
│       ├── webauthn_controller.rb
│       ├── sessions_controller.rb
│       └── todos_controller.rb
├── views/
│   └── home/
│       └── index.html.erb           # React mount point
├── javascript/                       # Vite entrypoint
│   ├── entrypoints/
│   │   └── application.tsx
│   └── src/
│       ├── App.tsx
│       └── ...
```

**ルーティング方針:**
- `GET /` → `home#index` → React SPA（唯一の入口）
- `/api/*` → JSON API（HTTPメソッドに応じて各アクション）
- 画面遷移は URL ではなく UI タブで切り替える（単一URL）

### 1.4 @dnd-kit 採用理由

1. **モダンなAPI設計**: React 18+ に対応し、Concurrent Mode でも安定動作
2. **アクセシビリティ**: キーボード操作、スクリーンリーダー対応が組み込み済み
3. **パフォーマンス**: 仮想化対応、大量アイテムでも高速
4. **カスタマイズ性**: センサー、コリジョン検出、アニメーションを細かく制御可能
5. **メンテナンス状況**: アクティブに開発継続中

---

## 2. 認証設計（WebAuthn / Passkey）

### 2.1 概要

- パスワードレス認証のみ（Passkey）
- セッションは Cookie ベース（Rails session）
- challenge はサーバー側で生成し、セッションに一時保存
- **challenge の有効期限**: 5分（session に `expires_at` を併記し、verify 時に検証）
- **challenge のワンタイム性**: verify 後に session から削除
- CSRF対策は Rails 標準（`authenticity_token`）を使用

### 2.2 challenge の有効期限管理

```ruby
# options 発行時
session[:webauthn_challenge] = challenge
session[:webauthn_challenge_expires_at] = 5.minutes.from_now

# verify 時
if session[:webauthn_challenge_expires_at].nil? ||
   Time.current > session[:webauthn_challenge_expires_at]
  # challenge をクリアして期限切れエラーを返す
  session.delete(:webauthn_challenge)
  session.delete(:webauthn_challenge_expires_at)
  return render json: { error: "Challenge expired" }, status: :unprocessable_entity
end

# 検証処理...

# verify 完了後（成功・失敗問わず）challenge を削除してワンタイム化
session.delete(:webauthn_challenge)
session.delete(:webauthn_challenge_expires_at)
```

※ 失敗時も challenge を削除する（再試行は options からやり直し）

### 2.3 新規登録フロー

```
┌────────┐                    ┌────────┐                    ┌────────┐
│ Browser│                    │  Rails │                    │   DB   │
└───┬────┘                    └───┬────┘                    └───┬────┘
    │                             │                             │
    │ 1. POST /api/webauthn/      │                             │
    │    registration/options     │                             │
    │    {username}               │                             │
    │ ─────────────────────────►  │                             │
    │                             │ 2. Generate challenge       │
    │                             │    Store in session         │
    │                             │    (with expires_at)        │
    │                             │    Create/find user         │
    │   3. Return options         │ ◄────────────────────────── │
    │ ◄─────────────────────────  │                             │
    │                             │                             │
    │ 4. navigator.credentials    │                             │
    │    .create(options)         │                             │
    │                             │                             │
    │ 5. POST /api/webauthn/      │                             │
    │    registration/verify      │                             │
    │    {attestation}            │                             │
    │ ─────────────────────────►  │                             │
    │                             │ 6. Check expires_at         │
    │                             │    Verify attestation       │
    │                             │    Delete challenge (※)    │
    │                             │ ─────────────────────────►  │
    │                             │    Save credential          │
    │   7. Success + session      │ ◄────────────────────────── │
    │ ◄─────────────────────────  │                             │
```

※ verify 後に challenge を session から削除（ワンタイム化）

### 2.4 ログインフロー

```
┌────────┐                    ┌────────┐                    ┌────────┐
│ Browser│                    │  Rails │                    │   DB   │
└───┬────┘                    └───┬────┘                    └───┬────┘
    │                             │                             │
    │ 1. POST /api/webauthn/      │                             │
    │    authentication/options   │                             │
    │    {username}               │                             │
    │ ─────────────────────────►  │                             │
    │                             │ 2. Generate challenge       │
    │                             │    Store in session         │
    │                             │    (with expires_at)        │
    │                             │    Find user's credentials  │
    │   3. Return options         │ ◄────────────────────────── │
    │ ◄─────────────────────────  │                             │
    │                             │                             │
    │ 4. navigator.credentials    │                             │
    │    .get(options)            │                             │
    │                             │                             │
    │ 5. POST /api/webauthn/      │                             │
    │    authentication/verify    │                             │
    │    {assertion}              │                             │
    │ ─────────────────────────►  │                             │
    │                             │ 6. Check expires_at         │
    │                             │    Verify assertion         │
    │                             │    Delete challenge (※)    │
    │                             │    Update sign_count        │
    │                             │ ─────────────────────────►  │
    │   7. Success + session      │ ◄────────────────────────── │
    │ ◄─────────────────────────  │                             │
```

※ verify 後に challenge を session から削除（ワンタイム化）

### 2.5 セキュリティ対策

| 脅威 | 対策 |
|------|------|
| リプレイ攻撃 | challenge を一回限り使用（verify 後に session から削除）+ 5分で失効（expires_at で検証） |
| CSRF | Rails 標準の authenticity_token |
| セッションハイジャック | Secure Cookie, HttpOnly, SameSite=Lax, HTTPS必須(本番) |
| 認証情報の漏洩 | Credential の秘密鍵はデバイス保管（サーバーには公開鍵のみ） |

### 2.6 環境別設定

| 設定項目 | development | production |
|----------|-------------|------------|
| WEBAUTHN_RP_ID | `localhost` | 本番ドメイン |
| WEBAUTHN_RP_ORIGIN | `http://localhost:3000` | `https://本番ドメイン` |
| Cookie Secure | false | true |
| Cookie SameSite | Lax | Lax |

**注意:**
- development 環境では `localhost` と `127.0.0.1` を混在させない
- 本番環境は HTTPS 必須（WebAuthn の仕様上）

### 2.7 Phase2 以降（今回スコープ外）

- Discoverable Credential（username 省略ログイン）
- Phase1 では `residentKey: "preferred"` を使用（Phase2 で "required" に変更可能）

---

## 3. DB設計

### 3.1 ER図

```
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│    users      │       │  credentials  │       │    todos      │
├───────────────┤       ├───────────────┤       ├───────────────┤
│ id (PK)       │◄──┐   │ id (PK)       │       │ id (PK)       │
│ username      │   │   │ user_id (FK)  │───────│ user_id (FK)  │──┐
│ webauthn_id   │   │   │ external_id   │       │ title         │  │
│ created_at    │   │   │ public_key    │       │ status        │  │
│ updated_at    │   └───│ sign_count    │       │ position      │  │
                        │ created_at    │       │ created_at    │  │
                        │ updated_at    │       │ updated_at    │  │
                        └───────────────┘       └───────────────┘  │
                                                        │          │
                                                        └──────────┘
```

### 3.2 テーブル定義

#### users
| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | bigint | PK | |
| username | string(255) | NOT NULL, UNIQUE | 表示名（WebAuthn識別用） |
| webauthn_id | string(255) | NOT NULL, UNIQUE | WebAuthn user.id (Base64) |
| created_at | datetime | NOT NULL | |
| updated_at | datetime | NOT NULL | |

#### credentials
| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | bigint | PK | |
| user_id | bigint | FK, NOT NULL | users.id |
| external_id | string(255) | NOT NULL, UNIQUE | credential.id (Base64) |
| public_key | text | NOT NULL | 公開鍵 (CBOR/Base64) |
| sign_count | bigint | NOT NULL, DEFAULT 0 | 署名カウンタ（リプレイ検出） |
| created_at | datetime | NOT NULL | |
| updated_at | datetime | NOT NULL | |

#### todos
| カラム | 型 | 制約 | 説明 |
|--------|-----|------|------|
| id | bigint | PK | |
| user_id | bigint | FK, NOT NULL | users.id |
| title | string(255) | NOT NULL | ToDo タイトル |
| status | integer | NOT NULL, DEFAULT 0 | 0: open, 1: done (enum) |
| position | integer | NOT NULL | 並び順（1始まり、ユーザー単位で連番） |
| created_at | datetime | NOT NULL | |
| updated_at | datetime | NOT NULL | |

### 3.3 インデックス

```ruby
# users
add_index :users, :username, unique: true
add_index :users, :webauthn_id, unique: true

# credentials
add_index :credentials, :user_id
add_index :credentials, :external_id, unique: true

# todos
add_index :todos, :user_id
add_index :todos, [:user_id, :position]
```

### 3.4 position の設計方針

**採用方式: 整数連番 + reorder時の全件再採番（transaction）**

理由:
1. フロントエンド（@dnd-kit）との相性が良い（ordered_ids を直接渡せる）
2. 実装が単純で、バグ耐性が高い
3. 本プロジェクトの ToDo 件数規模では性能問題にならない
4. トランザクション内で処理するため整合性が保証される

動作:
- 新規作成時: `MAX(position) + 1`
- 並び替え時: `ordered_ids` を受け取り、配列順に position = 1, 2, 3... と再採番
- 削除時: 特に再採番不要（歯抜けOK）

---

## 4. API設計

### 4.1 共通仕様

- **Base Path**: `/api`
- **Content-Type**: `application/json`
- **CSRF対策**: Rails 標準の authenticity_token を使用
  - `<meta name="csrf-token">` から取得し、リクエストヘッダに `X-CSRF-Token` として付与
  - CSRF トークン不正時は JSON で 403 Forbidden を返す

### 4.2 認証 API

#### POST /api/webauthn/registration/options
新規登録用の WebAuthn オプションを取得

**Request:**
```json
{
  "username": "alice"
}
```

**Response (200):**
```json
{
  "challenge": "base64url...",
  "rp": { "id": "example.com", "name": "Passkey Todo" },
  "user": { "id": "base64url...", "name": "alice", "displayName": "alice" },
  "pubKeyCredParams": [...],
  "timeout": 60000,
  "authenticatorSelection": {
    "residentKey": "preferred",
    "userVerification": "required"
  }
}
```

※ Phase1 では `residentKey: "preferred"` を使用（Discoverable Credential は Phase2 以降）

#### POST /api/webauthn/registration/verify
登録を検証し、Credential を保存

**Request:**
```json
{
  "id": "base64url...",
  "rawId": "base64url...",
  "response": {
    "attestationObject": "base64url...",
    "clientDataJSON": "base64url..."
  },
  "type": "public-key"
}
```

**Response (200):**
```json
{
  "status": "ok",
  "user": { "id": 1, "username": "alice" }
}
```

**Response (422) - challenge 期限切れ:**
```json
{
  "error": "Challenge expired"
}
```

#### POST /api/webauthn/authentication/options
ログイン用の WebAuthn オプションを取得

**Request:**
```json
{
  "username": "alice"
}
```

**Response (200):**
```json
{
  "challenge": "base64url...",
  "timeout": 60000,
  "rpId": "example.com",
  "allowCredentials": [
    { "id": "base64url...", "type": "public-key" }
  ],
  "userVerification": "required"
}
```

#### POST /api/webauthn/authentication/verify
認証を検証し、セッションを確立

**Request:**
```json
{
  "id": "base64url...",
  "rawId": "base64url...",
  "response": {
    "authenticatorData": "base64url...",
    "clientDataJSON": "base64url...",
    "signature": "base64url..."
  },
  "type": "public-key"
}
```

**Response (200):**
```json
{
  "status": "ok",
  "user": { "id": 1, "username": "alice" }
}
```

**Response (422) - challenge 期限切れ:**
```json
{
  "error": "Challenge expired"
}
```

#### POST /api/logout
ログアウト（セッション破棄）

**Response (200):**
```json
{ "status": "ok" }
```

#### GET /api/me
現在のログインユーザー情報を取得

**Response (200):**
```json
{
  "user": { "id": 1, "username": "alice" }
}
```

**Response (401):**
```json
{ "error": "Unauthorized" }
```

### 4.3 ToDo API

すべてのエンドポイントは認証必須（401 Unauthorized を返す）

#### GET /api/todos
自分の ToDo 一覧を取得（position 昇順）

**Response (200):**
```json
{
  "todos": [
    { "id": 1, "title": "Buy milk", "status": "open", "position": 1, "created_at": "..." },
    { "id": 2, "title": "Read book", "status": "done", "position": 2, "created_at": "..." }
  ]
}
```

#### POST /api/todos
ToDo を作成

**Request:**
```json
{
  "todo": { "title": "New task" }
}
```

**Response (201):**
```json
{
  "todo": { "id": 3, "title": "New task", "status": "open", "position": 3, "created_at": "..." }
}
```

#### PATCH /api/todos/:id
ToDo を更新（タイトル変更、状態変更）

**Request:**
```json
{
  "todo": { "title": "Updated title", "status": "done" }
}
```

**Response (200):**
```json
{
  "todo": { "id": 1, "title": "Updated title", "status": "done", "position": 1, "created_at": "..." }
}
```

#### DELETE /api/todos/:id
ToDo を削除

**Response (200):**
```json
{ "status": "ok" }
```

#### PATCH /api/todos/reorder
並び替え（position 更新）

**Request:**
```json
{
  "ordered_ids": [3, 1, 2]
}
```
※ 配列の順序が新しい position の順序を表す

**入力検証:**
- ordered_ids に重複がないこと
- ordered_ids の件数が DB 上の自分の todos と同数であること
- ordered_ids の全 ID が自分の todo であること
- 欠落・余計な ID がないこと（完全一致）
- 実装指針: `ordered_ids.uniq.sort == current_user.todos.pluck(:id).sort` を満たすこと

**Response (200):**
```json
{
  "todos": [
    { "id": 3, "position": 1, ... },
    { "id": 1, "position": 2, ... },
    { "id": 2, "position": 3, ... }
  ]
}
```

**Response (400) - 検証エラー:**
```json
{
  "error": "Invalid ordered_ids"
}
```

### 4.4 エラーレスポンス

```json
{
  "error": "エラーメッセージ",
  "details": { ... }  // 開発時のみ
}
```

| HTTP Status | 用途 |
|-------------|------|
| 400 | Bad Request（バリデーションエラー、reorder検証エラー） |
| 401 | Unauthorized（未認証） |
| 403 | Forbidden（CSRF トークン不正、認可エラー） |
| 404 | Not Found |
| 422 | Unprocessable Entity（WebAuthn検証失敗、challenge期限切れ） |
| 500 | Internal Server Error |

---

## 5. フロントエンド設計

### 5.1 ディレクトリ構成（Vite + Rails）

```
app/javascript/
├── entrypoints/
│   └── application.tsx          # Vite entrypoint
└── src/
    ├── App.tsx
    ├── api/
    │   ├── client.ts            # fetch wrapper (CSRF対応)
    │   ├── auth.ts              # WebAuthn API
    │   └── todos.ts             # ToDo API
    ├── components/
    │   ├── auth/
    │   │   ├── LoginForm.tsx
    │   │   └── RegisterForm.tsx
    │   ├── todo/
    │   │   ├── TodoList.tsx
    │   │   ├── TodoItem.tsx
    │   │   ├── TodoForm.tsx
    │   │   └── DragHandle.tsx
    │   ├── account/
    │   │   └── AccountTab.tsx
    │   └── common/
    │       ├── Layout.tsx
    │       ├── TabNavigation.tsx
    │       └── ErrorMessage.tsx
    ├── hooks/
    │   ├── useAuth.ts
    │   └── useTodos.ts
    └── types/
        └── index.ts
```

### 5.2 画面構成（単一URL）

| URL | 状態 | 表示 |
|-----|------|------|
| `/` | 未認証 | ログイン / 登録画面 |
| `/` | 認証済み | メイン画面（タブ切り替え） |

- 認証済みメイン画面には以下のタブを持つ：
  - `[Todo]`：ToDo リスト
  - `[Account]`：アカウント情報 / ログアウト
- URLは常に `/` のみ
- クライアントサイドルーティングは使用しない
- タブ状態は初期実装では保持しない（リロード時は Todo タブ）


### 5.3 状態管理

- **認証状態**: `useAuth` hook（React Context で提供）
- **ToDo 一覧**: `useTodos` hook（ローカル state + API fetch）
- **グローバル状態ライブラリ**: 不使用（シンプルさ優先）

### 5.4 CSRF Token 取得

```typescript
// api/client.ts
function getCsrfToken(): string {
  const meta = document.querySelector('meta[name="csrf-token"]');
  return meta?.getAttribute('content') || '';
}

export async function apiRequest(url: string, options: RequestInit = {}) {
  return fetch(url, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': getCsrfToken(),
      ...options.headers,
    },
    credentials: 'same-origin',
  });
}
```

### 5.5 DnD 実装方針

```tsx
// TodoList.tsx の概要
import { DndContext, closestCenter } from '@dnd-kit/core';
import { SortableContext, verticalListSortingStrategy } from '@dnd-kit/sortable';

function TodoList({ todos, onReorder }) {
  const handleDragEnd = (event) => {
    const { active, over } = event;
    if (active.id !== over.id) {
      // 新しい順序を計算して API 呼び出し
      onReorder(newOrderedIds);
    }
  };

  return (
    <DndContext collisionDetection={closestCenter} onDragEnd={handleDragEnd}>
      <SortableContext items={todos} strategy={verticalListSortingStrategy}>
        {todos.map(todo => <TodoItem key={todo.id} todo={todo} />)}
      </SortableContext>
    </DndContext>
  );
}
```

### 5.6 Done/Open の表示

- 同一リストに混在表示
- Done 状態: タイトルに取り消し線 + 薄い背景色
- **フィルタ機能は Phase2 以降**（今回は実装しない）

---

## 6. Docker / デプロイ設計

### 6.1 docker-compose.yml 概要

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db
    environment:
      - DATABASE_URL=postgres://postgres:password@db:5432/passkey_todo_development
      - RAILS_ENV=development
    volumes:
      - .:/app
      - bundle:/usr/local/bundle
      - node_modules:/app/node_modules

  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
  bundle:
  node_modules:
```

### 6.2 Dockerfile（概要）

```dockerfile
FROM ruby:3.3

# Node.js インストール
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs

# Yarn インストール
RUN npm install -g yarn

WORKDIR /app

COPY Gemfile Gemfile.lock ./
RUN bundle install

COPY package.json yarn.lock ./
RUN yarn install

COPY . .

CMD ["./bin/dev"]
```

### 6.3 Render デプロイ

- **Web Service**: Dockerfile ベース
- **Database**: Render PostgreSQL
- **環境変数**:
  - `DATABASE_URL` (Render が自動設定)
  - `RAILS_MASTER_KEY` (手動設定)
  - `RAILS_ENV=production`
  - `WEBAUTHN_RP_ID` (本番ドメイン)
  - `WEBAUTHN_RP_ORIGIN` (本番URL)

### 6.4 マイグレーション

Render の Build Command:
```bash
bundle install && yarn install && bundle exec rails db:migrate && yarn build
```

---

## 7. セキュリティチェックリスト

- [ ] HTTPS 必須（本番）
- [ ] CSRF トークン検証（Rails 標準）
- [ ] CSRF 検証失敗時に JSON で 403 を返す
- [ ] Cookie: Secure, HttpOnly, SameSite=Lax
- [ ] WebAuthn challenge の一回使用制限（verify 後に session から削除）
- [ ] WebAuthn challenge の有効期限検証（expires_at）
- [ ] ToDo の認可チェック（自分のリソースのみ）
- [ ] reorder API の入力検証（重複なし、件数一致、全ID所有確認）
- [ ] SQL インジェクション対策（ActiveRecord 使用）
- [ ] XSS 対策（React の自動エスケープ）
- [ ] 認証失敗理由の過剰露出を避ける

---

## 8. 未決定事項・今後の検討（Phase2 以降）

1. **Done / Open のフィルタリング UI**
2. **Discoverable Credential（username 省略ログイン）** - `residentKey: "required"` に変更
3. **パスキー追加/削除機能**: アカウント画面での管理
4. **ToDo の詳細欄（description）**: 必要になったら追加
5. **締め切り（due date）**: 非ゴールのため今回は実装しない
6. **レート制限**: 本番で必要に応じて追加
