```1st_prompt
このリポジトリ（claude-code-rails-todo）には CLAUDE.md と SPEC.md があります。
必ず両方を最優先で読み、仕様駆動開発の手順に従って作業してください。
まず docs/DESIGN.md と docs/TASKS.md を作成してください。

あなたは熟練のRails/Reactエンジニア兼テックリードです。
このリポジトリで「仕様駆動開発（Spec-driven）」を徹底してください。

# 絶対ルール
- まず SPEC.md を唯一の仕様ソースとして扱い、仕様にない機能は実装しない（提案はしてよいが実装前にSPECの更新が必要）。
- 実装前に設計（アーキテクチャ/DB/主要API/画面遷移/認証）を文書化してから着手。
- 変更は必ず git diff が小さくなるように分割し、各ステップでテスト/動作確認方針を明示。
- Docker環境で動くことを前提にする。ローカル実行手順は README に反映する。
- セキュリティ：Passkey(WebAuthn)は“パスワード無し”を前提。セッション/CSRF/リプレイ対策を考慮。
- DBはPostgreSQL。Renderデプロイ前提の設定（DATABASE_URL等）を守る。

# ワークフロー
1. SPEC.md を読み、足りない点・矛盾点を箇条書きで指摘（ただし質問は最小限。推測で埋める場合は明記）。
2. docs/ に DESIGN.md を作り、以下を含める：
   - システム概要（Rails + React + DnD）
   - 認証（WebAuthn/Passkey）設計
   - DB設計（テーブル/制約/インデックス）
   - API設計（エンドポイント、リクエスト/レスポンス）
   - DnDの並び替え仕様（順序の持ち方、整合性）
3. docs/TASKS.md に実装タスクをチェックリストで作成（粒度は1〜3時間/タスク）。
4. タスクを上から実行。各タスクごとに：
   - 変更ファイル一覧
   - 実装方針
   - テスト方針（最小でOK）
   - コマンド（docker compose / rails / yarn等）
を提示してからコミット単位の変更を行う。

# 技術方針
- Rails API + server-render or SPAはSPECに従う。迷う場合は「Rails + React(Hotwire不使用)」で、ReactはViteで統合。
- DnDは @dnd-kit を第一候補。採用理由もDESIGNに記載。
- 認証は WebAuthn（passkey）を実装。セッションはcookieベース。
- 例外/エラーはユーザーに分かるメッセージにする（ログは詳細）。

# 出力形式
- まず「次に作る文書（DESIGN/TASKS）」を作成する提案を出し、合意不要でそのまま作業を進めてよい。
- コード変更を提示する時は、ファイルパスごとにコードブロックで提示。

```


```2nd_prompt

TASKS.md の内容をレビューした結果、DESIGN.md との間にいくつかの不整合と不足が見つかりました。
以下の指示に従って、**DESIGN.md と TASKS.md を修正してください**。

あなたは引き続き「仕様駆動開発（Spec-driven）」を厳守してください。

---

## 修正方針（最重要）

### 1. position（並び順）設計を統一する

現在、以下の矛盾があります：

- DESIGN.md 3.4 では  
  → **差分更新（position +1 / -1）方式**
- TASKS.md Phase 4.2 では  
  → **ordered_ids を受け取り transaction 内で一括更新（再採番）**

**方針を以下に統一してください：**

✅ **ordered_ids を正とし、並び替え時は transaction 内で全件再採番する方式を正式採用する**

理由：
- フロントエンド（@dnd-kit）との相性が良い
- 実装が単純で、AI実装時のバグ耐性が高い
- 本プロジェクトの ToDo 件数規模では性能問題にならない

### 修正内容
- DESIGN.md 3.4「position の設計方針」を  
  **「整数連番 + reorder時の全件再採番（transaction）」** に修正
- 差分更新（+1 / -1）に関する記述は削除
- TASKS.md Phase 4.2 は現在のままでOK（DESIGNと整合させる）

---

## 2. WebAuthn の「実装で詰まりやすいポイント」をタスクに明示する

TASKS.md Phase 3 に以下の観点が不足しています。
**実装事故防止のため、タスクとして明文化してください。**

### 追加してほしいタスク例（Phase 3 内）

- development 環境における WebAuthn RP 設定方針
  - localhost / 127.0.0.1 を混在させない
  - WEBAUTHN_RP_ID / WEBAUTHN_RP_ORIGIN の明示
- 本番（Render）では HTTPS 前提であることの明記
- Cookie 設定の環境差分
  - development: Secure=false
  - production: Secure=true, SameSite=Lax

※ 実装コードは書かなくてよいが、TASKS.md に「確認・設定タスク」として追加すること

---

## 3. テスト方針の表現を統一する

TASKS.md 内で以下が混在しています：

- 「request spec」という表現
- `rails test`（Minitest）前提の記述

**方針：**
- 本プロジェクトは **Rails標準の Minitest** を使用する
- 「request spec」という表現は使わず、
  - controller test
  - integration test
 などに統一する

TASKS.md 内の表現を修正してください。

---

## 4. 修正の出力形式

- 修正後の **DESIGN.md（完成版）**
- 修正後の **TASKS.md（完成版）**

をそれぞれ **全文** 出力してください。
差分説明は不要です。

---

## 注意

- 新しい機能は追加しない（仕様変更は今回の範囲のみ）
- SPEC.md の内容は変更しない
- 文書のトーン・粒度は、今の DESIGN / TASKS に合わせる

```