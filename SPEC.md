# SPEC: Passkey ToDo Board (Rails + React DnD)

## 0. 概要
Ruby on Rails と React を用いて、GitHub Issues のような UI を持つ ToDo 管理アプリを開発する。  
主な特徴は以下：
- React UI（ドラッグ&ドロップで並び替え可能）
- 認証は Passkey（WebAuthn）によるパスワードレスログインのみ
- DB: PostgreSQL
- デプロイ: Render
- 開発環境: Docker（AIが自律的に実行できるよう整備）

---

## 1. ゴール / 非ゴール

### 1.1 ゴール
- パスキーのみでユーザー登録・ログイン・ログアウトができる
- ToDo を作成・編集・完了・削除できる
- ToDo をドラッグ&ドロップで並び替えできる（順序が永続化される）
- Render にデプロイ可能な構成になっている
- Docker でローカル起動・DBマイグレーション・テスト実行ができる

### 1.2 非ゴール（今回スコープ外）
- SNSログイン（OAuth）やメール/パスワード認証
- チーム機能、共有、招待
- 複数ボード/カンバン（まずは単一リスト）
- 高度な権限管理
- リアルタイム同期（WebSocket等）

---

## 2. 画面 / UX要件

### 2.1 画面一覧
1) ログイン/登録画面（Passkey）
2) ToDo リスト画面（メイン）
3) アカウント画面（登録済みパスキー確認、ログアウト）※最小でOK

### 2.2 ToDo リスト画面要件
- ToDo は縦リスト表示
- 1件のToDoは以下を表示：
  - タイトル
  - 状態（Open / Done）
  - 作成日時（任意）
- 操作：
  - 追加（フォーム or モーダル）
  - 編集（タイトル変更）
  - 完了/未完了切替
  - 削除
  - ドラッグ&ドロップで並び替え（Drag handle推奨）
- 並び替え後は自動保存され、リロードしても順序が保持される
- Done / Open の表示順や分離有無は DESIGN.md で決定する


### 2.3 エラーハンドリング
- ネットワークエラー時はユーザーに通知（簡潔で良い）
- 認証エラーはログイン画面へ誘導

---

## 3. データ要件（DB）

### 3.1 エンティティ
- User
- Credential（WebAuthn Passkey）
- Todo

### 3.2 Todoのフィールド（最低限）
- user_id: 所有者
- title: string（必須）
- status: enum（open/done）
- position: 並び順（整数 or 小数など、設計で決める）
- timestamps

### 3.3 制約
- 本アプリは複数ユーザー前提とする
- 認証済みユーザーのみがアプリを利用できる
- Todo は必ず User に紐づく
- User は自分の Todo のみ参照・更新できる（認可必須）
- position は user 単位で整合性が取れること（並び替え時に破綻しない）

---

## 4. 認証要件（Passkey / WebAuthn）

### 4.1 前提
- パスワードレス（Passkeyのみ）
- WebAuthn を用いた登録（registration）と認証（authentication）を実装する

### 4.2 流れ（要件）
- 新規登録：
  1) 「パスキーを作成」ボタン
  2) WebAuthn registration challenge を取得
  3) ブラウザのWebAuthn APIで資格情報を作成
  4) 結果をサーバへ送信し検証、Credential を保存
  5) ログイン状態にする

- ログイン：
  1) 「パスキーでログイン」ボタン
  2) WebAuthn authentication challenge を取得
  3) ブラウザWebAuthn APIで署名を取得
  4) サーバで検証し、セッション確立

- ログアウト：
  - セッション破棄

### 4.3 セキュリティ要件（最低限）
- challenge は短命で一回限り（リプレイ対策）
- CSRF対策（cookieセッション前提）
- 認証成功時のみセッション発行
- 重要イベントはログ（ただし機密は記録しない）

---

## 5. API要件（Rails側）
- React から操作できる JSON API を提供する
- 例（最終設計で確定）：
  - POST /api/webauthn/registration/options
  - POST /api/webauthn/registration/verify
  - POST /api/webauthn/authentication/options
  - POST /api/webauthn/authentication/verify
  - POST /api/logout
  - GET  /api/todos
  - POST /api/todos
  - PATCH /api/todos/:id
  - DELETE /api/todos/:id
  - PATCH /api/todos/reorder （複数更新 or 1件更新）

- すべての Todo 系 API は認証必須とする


---

## 6. フロントエンド要件（React）
- Railsアプリ内に統合（Vite推奨）
- DnDは dnd-kit を第一候補（理由はDESIGN.mdに記述）
- 状態管理は軽量でよい（React state + fetch等）
- UIは GitHub Issues のリストを参考に、シンプルで良い

---

## X. 技術前提（確定事項）

- Ruby on Rails 8.1 を使用する
- Rails は非APIモード（full stack）で起動する
- フロントエンドは React + TypeScript
- React は Vite（vite-ruby）で Rails に統合する
- JSON API は `/api/*` 名前空間で提供する
- 認証は cookie セッションを使用する
- CSRF 対策は Rails 標準を利用する

---

## 7. 開発・運用要件（Docker / Render）

### 7.1 Docker（必須）
- docker compose で以下が起動できる：
  - web（Rails）
  - db（PostgreSQL）
- 初期セットアップ手順：
  - build / up
  - db:create db:migrate
  - (任意) seed

### 7.2 Render デプロイ
- 本番DBはRenderのPostgreSQLを利用（DATABASE_URL）
- Rails の本番設定（RAILS_ENV=production 等）に対応
- マイグレーション手順を明記する（Renderの仕組みに合わせる）

---

## 8. 品質要件
- 最小限のテストを用意（以下のどれか）
  - モデルバリデーション
  - 認可（自分のTodoしか触れない）
  - reorderの整合性
- README にローカル起動手順、主要コマンド、デプロイ手順を記載

---

## 9. 未確定事項（AIがDESIGNで提案してよい）
- UIの詳細（Done表示の見せ方、フィルタ有無）
- positionの方式（整数再採番 / 小数 / linked-list風など）
- WebAuthnのライブラリ採用（Ruby側、React側の扱い）
- Reactの配置（SPAにするか、Rails view併用か）
- Done / Open のフィルタリング UI（Phase2 以降）
- Discoverable Credential（username 省略ログイン）（Phase2 以降）

