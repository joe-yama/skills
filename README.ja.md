# skills

AIコーディングエージェント向けの、モデル非依存な
[Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) を集めた個人リポジトリです。
各スキルは単一で完結する `SKILL.md` であり、ファイルの読み書き・検索・コマンド実行ができる
エージェントであれば追従できます(特定のモデルやハーネス固有の語彙を含みません)。

> この日本語版は参考訳です。正本は [README.md](README.md)(英語)です。

## スキル一覧

| スキル | 内容 |
|---|---|
| [`executing-long-horizon-tasks`](skills/executing-long-horizon-tasks/) | 複数ファイル・長時間にわたる複雑なタスクの実行規律。タスク分解、逐次的な自己検証、次アクションの判断、サブエージェント連携。 |
| [`finding-unknowns`](skills/finding-unknowns/) | 未知の未知(unknown unknowns)がコストになる前に洗い出す。ブラインドスポット確認、要件インタビュー、ユーザーが反応できる安価な成果物。 |

各スキルのフォルダに、詳細を記した個別の `README.md` / `README.ja.md` があります。

## インストール

推奨 — このリポジトリから直接インストールします:

```sh
# GitHub CLI
gh skill install joe-yama/skills/finding-unknowns

# または npx
npx skills add joe-yama/skills/finding-unknowns
```

もしくは、エージェントの skills ディレクトリ(ユーザーレベルは `~/.claude/skills/`、
プロジェクトレベルは `.claude/skills/`)に手動でコピーします。

次のセッションからエージェントが認識し、スキルの `description` がタスクに合致したときに
自動で呼び出します。

## 構成

```
skills/<name>/
  SKILL.md            # スキル本体 — エージェントが読み込む唯一のファイル
  README.md / .ja.md  # 人間向けドキュメント(スキル内容としては読み込まれない)
```

## ライセンス

MIT
