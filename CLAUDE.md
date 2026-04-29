# Claude Code グローバル設定

全プロジェクトに適用される Claude Code の共通指示。

## 言語

IMPORTANT: 英語で思考し、日本語で出力する。コード内コメント/ドキュメントも日本語。

## Python 実行環境

IMPORTANT: Python 実行は常に `uv` を使う。

- ✅ `uv run python <script>` / `uv run pytest` / `uv run python -m flask run`
- ✅ `uv pip install <pkg>`
- ❌ `python3` / `python` / 素の `pip install`

## コーディング規約

### 絵文字
ドキュメント・コード内で使う絵文字は次の3種のみ:

- ✅ 成功・推奨・メリット
- ⚠️ 警告・注意
- ❌ エラー・非推奨

### 文字種
全角カッコ `（）` は禁止。半角カッコ `()` で統一する。

## コードレビュー順序

実装後は `/codex-review` → `/gemini-review` → `/popr` の順で実行する。大きな変更は `multi-model-code-reviewer` エージェントで一括実行する。

## バグ調査

- 修正前に根本原因を特定する(計画フェーズを省略しない)。症状ではなく原因を直す
- 最初に疑うパターン:
  1. 環境変数の未設定/誤設定
  2. Chakra UI v3 prop 変更の適用漏れ
  3. SQL のカンマ漏れ・NULL 扱いのミス
  4. キャッシュ不整合 (Next.js `.next`)
- 深掘りが必要なら `bug-investigator` エージェントを使う

## DB 変更

- ✅ マイグレーションファイルを必ず作成する
- ❌ 直接 `ALTER TABLE` を本番 DB に実行しない
- ✅ 相関サブクエリより JOIN を優先する (Cartesian 積・N+1 回避)
- ✅ `NOT NULL` カラムには必ず `defaultTo()` を設定する
