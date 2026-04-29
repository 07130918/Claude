---
name: create-pr
description: 作業ブランチの差分を確認してプルリクエストを作成。ブランチ名のプレフィックス([数字])を自動抽出してPRテンプレートに基づきタイトル・本文を日本語で生成する。`/create-pr` で呼び出される。
allowed-tools: Bash(git *), Bash(gh *), Read
---

# /create-pr

現在の作業ブランチとベースブランチの差分から、プロジェクトの PR テンプレートに沿った PR を日本語で作成する。

## 手順

1. `current_branch=$(git branch --show-current)`
2. ベースブランチ取得: `git symbolic-ref refs/remotes/origin/HEAD | sed 's@^refs/remotes/origin/@@'` (失敗時は `main`)
3. `git diff <base>...HEAD` で差分把握
4. `.github/pull_request_template.md` があれば Read で読み込み、フォーマットに従う
5. ブランチ名から数字 prefix を抽出 (`223/foo` → `[223]`)
6. `gh pr create --base <base> --title "[prefix] 作業内容" --body "<テンプレ準拠本文>"`

## ルール

- タイトル・本文は日本語
- PR 本文に「Created by Claude Code」等の自動署名を入れない
- ブランチ名に数字 prefix がない場合は省略
- `.github/pull_request_template.md` が無いプロジェクトは標準フォーマット (概要 / 変更内容 / 動作確認) で作成
- 変更内容を git diff で正確に把握してから記述する

## 関連

- 差分確認: `git-diff` skill
- 多段 PR 設計: `docs-driven-development` skill
