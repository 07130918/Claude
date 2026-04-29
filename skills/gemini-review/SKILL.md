---
name: gemini-review
description: 現在のブランチの変更内容をGemini CLIでコードレビュー。アーキテクチャ・設計パターンの観点から多角的に分析し日本語で結果を提示する。`/gemini-review` または `/gr` で呼び出される。
allowed-tools: Bash(git *), Bash(gemini *)
---

# /gemini-review (/gr)

現在のブランチの差分を `gemini` CLI に流してレビューする。エイリアス: `/gr`。

## 手順

1. ベースブランチ判定 (`develop` 優先、無ければ `main`)
2. 変更ファイル数 = 0 なら中止、50,000 文字超なら警告
3. `git diff <base>...HEAD --no-color` を `gemini -p "<下記プロンプト>"` に pipe
4. 結果をそのまま表示

## レビュープロンプト

```
あなたは経験豊富なGoogle出身のシニアソフトウェアエンジニアです。
以下のgit diffを詳細にレビューし、日本語で包括的なコードレビューを提供してください。

レビュー観点:
1. バグの可能性: 潜在的なバグ、論理エラー、例外処理の不備
2. パフォーマンス: 性能上の問題、最適化の機会
3. 保守性: 可読性、構造、命名規則、重複コード
4. ベストプラクティス: 言語・フレームワーク固有の規約
5. セキュリティ: 脆弱性の可能性
6. 改善提案: 具体的で実装可能な改善案

出力形式:
- 各観点を明確に分けて記載
- 重要度を [高] / [中] / [低] のラベルで分類 (絵文字は使わない)
- ファイル名・行数を含めて指摘
- 改善案は実装例付き

以下がレビュー対象のdiffです:
```

## 前提

- `gemini` CLI が PATH 上にインストール済み (`gemini --help` で確認)
- 有効な Gemini API 認証情報

## 関連

- 多角レビュー: `multi-model-code-reviewer` agent
- バグ・実装視点: `codex-review` skill
- 普遍原則: `principle-of-programming-reviewer` skill
