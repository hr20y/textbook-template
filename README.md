# Textbook Template

Antigravity（Gemini）（構成・執筆）、ユーザー（レビュー・Git管理）、Codex（図表生成・整合性チェック・HTMLビルド）の3者で、ローカルリポジトリを共有しながら教科書を共同開発するためのテンプレートリポジトリです。

## 新しい教科書を始める手順

1. GitHub 上でこのリポジトリの **「Use this template」＞「Create a new repository」** から新しいリポジトリ（例：`textbook-linear-algebra`）を作成し、ワークスペースの該当分野フォルダ（`数学/<教科書名>` または `IT/<教科書名>`）に `git clone` する。
2. 親フォルダの `../../AGENTS.md` にある「現在メインで執筆中の教科書」枠（数学／IT）に新リポジトリを登録する。
3. 親ワークスペース（`C:/other/勉強用/教科書`）を開いた Antigravity で、**Phase 1（スコープ定義）** から開始するよう指示する（親 `AGENTS.md` がデフォルトで参照されるため、個別フォルダの手動接続は不要）。

## 基本的な開発サイクル

| ステップ | 担当 | やること |
|---|---|---|
| **1. スコープ・シラバス確定** | Antigravity + ユーザー | Antigravity が `SYLLABUS.md`・`_quarto.yml`・`MASTER_INDEX.md`・`index.md` を作成。ユーザーが確認し `git commit`。 |
| **2. 節の執筆（Phase 3）** | Antigravity + ユーザー | 前提確認のうえ、Antigravity が1節＝1ファイルで本文を作成し `MASTER_INDEX.md`・`SYLLABUS.md` を更新。ユーザーが差分確認し `git commit`。 |
| **3. 図表生成・検証・ビルド** | Codex | 同じローカルフォルダで `AGENTS.md` に従って図表生成・機械的整合性チェック・`quarto render` を実行。 |
| **4. 確認・コミット** | ユーザー | `_book/index.html` で仕上がりを確認し、生成された図表・スクリプトを `git commit` / `git push`（あわせて `SYLLABUS.md` の図表待ち節を `[x]` に更新）。 |

## 運用上の注意

* **権限分離:** 本文・設計ファイルは Antigravity、図表・スクリプト・ビルドは Codex と明確に編集範囲を分けます。
* **こまめなコミット:** AI にローカルファイルを直接編集させるため、1節・1作業ごとに必ず `git commit` してロールバック可能な状態を保ちます。
* **ビルド環境（Codex 側）:** Quarto CLI および Python（`matplotlib` / `numpy` 等）が必要です。詳細は `AGENTS.md` を参照してください。
* **親フォルダの `AGENTS.md`:** ワークスペース全体の構成、現在メインで執筆中の教科書一覧（数学／IT）、Antigravity の作業開始フロー、および共通 Git ルールは、二階層上の `../../AGENTS.md` で一元管理しています。
