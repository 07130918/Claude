---
name: git-diff
description: 現在のブランチとベースブランチ(develop/main)の差分を表示し、変更内容の日本語サマリーを生成する。変更ファイル一覧、統計、コミット履歴を含む。`/git-diff` で呼び出される。
allowed-tools: Bash(git *)
---

# /git-diff

現在のブランチとベースブランチ (`develop` 優先、無ければ `main`) の差分を表示し、日本語サマリーを生成する。

## 手順

1. `current_branch=$(git branch --show-current)`
2. `base_branch=$(git show-ref --verify --quiet refs/heads/develop && echo develop || echo main)`
3. 以下を順に表示
   - `git diff --name-status $base_branch...$current_branch` (変更ファイル)
   - `git diff --stat $base_branch...$current_branch` (統計)
   - `git log --oneline $base_branch..$current_branch` (コミット)
   - `git diff $base_branch...$current_branch --no-color` (本体)
4. 日本語サマリーを以下のセクションで作成
   - 主な変更点の概要
   - 追加された機能
   - 修正された内容
   - 削除された内容 (該当時のみ)

## 関連

- レビュー: `codex-review` / `gemini-review` skill
- PR 作成: `create-pr` skill
