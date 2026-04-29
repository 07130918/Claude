# claude-config

[Claude Code](https://docs.claude.com/en/docs/claude-code) のグローバル設定 (`~/.claude`) のうち、再利用可能な部分のみを Git 管理するためのリポジトリ。

個人のセッション・履歴・キャッシュ・トークン等は **追跡対象外** であり、後述の `.gitignore` で明示的にホワイトリスト方式で除外している。

## 管理対象

| パス | 用途 |
| --- | --- |
| `CLAUDE.md` | 全プロジェクト共通の指示 (言語・実行環境・コーディング規約・レビュー順序など) |
| `agents/` | サブエージェント定義 (`bug-investigator`, `multi-model-code-reviewer`, `serena-dev`, `test-writer`) |
| `skills/` | スキル定義 (`SKILL.md` 群)。バグ調査・セキュリティ監査・フロントエンド設計・各種フレームワーク別パターンなど |

それ以外 (`sessions/`, `history.jsonl`, `projects/`, `todos/`, `telemetry/`, `settings*.json` 等) はリポジトリに含めない。

## ディレクトリ構成

```
.claude/
├── CLAUDE.md             # グローバル指示
├── agents/               # サブエージェント定義 (.md)
│   ├── bug-investigator.md
│   ├── multi-model-code-reviewer.md
│   ├── serena-dev.md
│   └── test-writer.md
└── skills/               # スキル定義
    ├── <skill-name>/
    │   ├── SKILL.md
    │   └── reference-*.md  # 補助ドキュメント (任意)
    └── ...
```

## セットアップ (新しいマシンで利用する場合)

`~/.claude` 配下に配置することで Claude Code から自動的に読み込まれる。

```bash
# 新規マシン: 既存の ~/.claude を退避してから clone
mv ~/.claude ~/.claude.bak 2>/dev/null || true
git clone https://github.com/<your-account>/claude-config.git ~/.claude

# 既存ファイル (sessions, settings.json 等) を退避先から戻す
cp -a ~/.claude.bak/sessions ~/.claude/ 2>/dev/null || true
cp ~/.claude.bak/settings*.json ~/.claude/ 2>/dev/null || true
```

`agents/` と `skills/` は配置するだけで Claude Code が認識する。`CLAUDE.md` は全プロジェクトに適用されるグローバル指示として読み込まれる。

## 編集の流れ

1. `agents/<name>.md` または `skills/<name>/SKILL.md` を編集
2. `CLAUDE.md` を更新する場合は全プロジェクト横断で影響することに留意
3. コミット前に追跡対象が増減していないか確認

```bash
git status                  # 想定外のファイルが上がっていないか確認
git diff --stat              # 変更規模の確認
git add -A && git commit -m "..."
```

## `.gitignore` の方針

ホワイトリスト方式を採用している。デフォルトで全てを無視し、明示的に許可したパスのみ追跡する。

```gitignore
/*
!/agents/
!/skills/
!/CLAUDE.md
!/README.md
!/.gitignore
!/LICENSE
```

これにより、Claude Code が後から自動生成するキャッシュやセッションファイルが誤ってコミットされる事故を防いでいる。

## ライセンス

特に指定がなければ MIT を想定 (必要に応じて `LICENSE` を追加)。
