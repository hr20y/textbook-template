# Textbook Template

Gemini（構成・執筆）、ユーザー（レビュー・コミット）、Codex（図表生成・整合性チェック・HTMLビルド）の3者で教科書を共同開発するためのテンプレートリポジトリです。

## 新しい教科書を始める手順

1. GitHub 上でこのリポジトリの **「Use this template」＞「Create a new repository」** をクリックし、新しいリポジトリ（例：`textbook-linear-algebra`）を作成する。
2. 作成したリポジトリを Gemini の GitHub 連携機能でインポートする。
3. Gemini に対して、`GUIDELINE.md` に従って **Phase 1（スコープ定義）** から開始するよう指示する。

## 基本的な開発サイクル

| ステップ | 担当 | やること |
|---|---|---|
| **1. スコープ・シラバス確定** | Gemini + ユーザー | `SYLLABUS.md`・`_quarto.yml`・`MASTER_INDEX.md`・`index.md` を作成してコミットする。 |
| **2. 節の執筆（Phase 3）** | Gemini + ユーザー | 最新リポジトリを再インポートし、前提確認を経て1節＝1ファイルで執筆。本文と `MASTER_INDEX.md` 更新をコミットする。 |
| **3. 図表生成・検証・ビルド** | Codex | ローカルで `git pull` 後、`AGENTS.md` に従って図表生成・機械的整合性チェック・`quarto render` を実行する。 |
| **4. 確認・フィードバック** | ユーザー | `_book/index.html` で仕上がりを確認し、修正があれば Gemini または Codex に指示する。 |

## 運用上の注意

* **原本保護:** 本文 `.md` は Gemini とユーザーのみが編集し、Codex は図表生成と検証・ビルドに徹します。
* **再インポート:** Gemini の GitHub 連携はインポート時点のスナップショットを参照するため、コミット後に次の節へ進む際は新しいチャットまたは再インポートで最新状態を読み込んでください。
* **ビルド環境（Codex 側）:** Quarto CLI および Python（`matplotlib` / `numpy` 等）が必要です。詳細は `AGENTS.md` を参照してください。