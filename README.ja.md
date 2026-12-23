# ai-agent-skills

[English](README.md) | **日本語**

AI エージェント向けの [Agent Skills](https://agentskills.io) コレクション —
コーディングエージェントと協働するための、規律ある再現可能なワークフロー集です。

このリポジトリのスキルはオープンな **Agent Skills** 仕様に準拠しているため、
このフォーマットをサポートする任意のエージェント（Claude Code、Claude.ai、
その他の互換エージェント）で動作します。特定の製品に縛られません。

## スキル一覧 — いつ、どれを起動するか

各スキルは（スラッシュコマンドなどで）**ユーザーが意図的に起動する** ことを
前提に設計されており、自動選択されることは想定していません。状況に応じて選んでください:

| スキル                                                                   | 起動するタイミング                                                                                                                                               | 例                                                |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [sodan](skills/sodan/SKILL.md)                                           | どのスキルが適切か分からないとき — 入力言語を検出し、タスクを分類して最適なスキルへルーティングします（応答はあなたの言語で行われます）                          | [例](docs/examples/sodan.md)                      |
| [sharpen-prompt](skills/sharpen-prompt/SKILL.md)                         | 依頼内容がまだ曖昧なとき — 平易な言葉でいくつか質問し、依頼を明確なプロンプトに書き直したうえで、適切なスケールで実行します                                      | [例](docs/examples/sharpen-prompt.md)             |
| [kabeuchi](skills/kabeuchi/SKILL.md)                                     | 回答・分析・アイデアが欲しいとき（コードリーディング、リサーチ、ブレスト）— 根拠を集めてから MECE に構造化し、クリティカルシンキングで検証、必要に応じて図解します | [例](docs/examples/kabeuchi.md)                   |
| [goal-driven-execution](skills/goal-driven-execution/SKILL.md)           | 複数ステップのタスクで、合意されたゴール・追跡可能な計画ファイル・仕様/テストファーストの実行が必要なとき — ユーザーをループに含め、サブエージェントは使いません | [例](docs/examples/goal-driven-execution.md)      |
| [tiered-agent-orchestration](skills/tiered-agent-orchestration/SKILL.md) | タスクが複数の作業項目に分割でき、コストを最小化したいとき: フロンティアモデルが計画と統合を担い、安価なモデルが実行します                                       | [例](docs/examples/tiered-agent-orchestration.md) |
| [orchestrated-dev-workflow](skills/orchestrated-dev-workflow/SKILL.md)   | リポジトリで実装セッションを開始するとき: Developer / Reviewer / Security / Technical-writer のサブエージェントによる、計画に基づいたコーディング                | [例](docs/examples/orchestrated-dev-workflow.md)  |

## インストール

### Claude Code — プラグイン（推奨、常に最新に保たれます）

```
/plugin marketplace add hjmsano/ai-agent-skills
/plugin install ai-agent-skills@ai-agent-skills
```

インストール後は `/ai-agent-skills:<skill-name>` として起動できます
（例: `/ai-agent-skills:sharpen-prompt`）。更新の取得は
`/plugin marketplace update ai-agent-skills` で行います。

### Claude Code — 手動コピー

```bash
# プロジェクト単位
cp -r skills/sharpen-prompt /path/to/project/.claude/skills/

# ユーザー単位（すべてのプロジェクトで利用可能）
cp -r skills/sharpen-prompt ~/.claude/skills/
```

コピーは更新を受け取れません。組織的な利用にはプラグインを推奨します。

### その他のエージェント

Agent Skills 仕様をサポートするエージェントであれば、`skills/` ディレクトリを
そのまま利用できます。スキルの検出パスについては、各エージェントの
ドキュメントを参照してください。

## スキルとは？

スキルは `SKILL.md` ファイルを含むディレクトリです。YAML フロントマター
（検出に使われるメタデータ）に続けて、スキル起動時にエージェントが読み込む
Markdown 形式の指示を記述します。必要に応じて追加ファイルを同梱できます:

```
skill-name/
├── SKILL.md          # 必須: メタデータ + 指示
├── scripts/          # 任意: 実行可能なコード
├── references/       # 任意: オンデマンドで読み込まれるドキュメント
└── assets/           # 任意: テンプレート、静的リソース
```

エージェントはスキルを段階的に読み込みます:

1. **メタデータ**（`name` + `description`）— 起動時に全スキル分を読み込み
2. **指示**（`SKILL.md` 本文）— スキル起動時に読み込み
3. **リソース**（`scripts/`、`references/`、`assets/`）— 必要になったときのみ読み込み

## リポジトリ構成

```
.
├── skills/                   # すべてのスキル（スキルごとに 1 ディレクトリ）
├── docs/examples/            # スキルごとの Before/After トランスクリプト
├── templates/skill-template/ # 新しいスキルの雛形（これをコピーして開始）
├── .claude-plugin/           # プラグイン + マーケットプレイスのマニフェスト（Claude Code）
├── .github/workflows/        # CI: すべての PR で仕様バリデーションを実行
├── .github/validator/        # バージョンを固定したバリデータ
├── .devcontainer/            # バリデータ導入済みの Dev Container
├── CONTRIBUTING.md           # 執筆ルールとチェックリスト
└── LICENSE                   # MIT
```

## 新しいスキルの作成

1. `templates/skill-template/` を `skills/<your-skill-name>/` にコピーします。
2. ディレクトリ名を変更します — `SKILL.md` の `name` フィールドと完全に一致させる必要があります。
3. フロントマターと指示を記入します（[CONTRIBUTING.md](CONTRIBUTING.md) を参照）。
4. バリデーションを実行します:

```bash
agentskills validate skills/<your-skill-name>
```

`agentskills` は
[agentskills/agentskills](https://github.com/agentskills/agentskills/tree/main/skills-ref)
のリファレンスバリデータ CLI です。CI と同じバージョンをインストールするには次を実行します（Python 3.11 以降）。

```bash
pip install --require-hashes -r .github/validator/requirements.txt
```

Dev Container（`.devcontainer/`）でリポジトリを開くと、自動でインストールされます。

CI はすべてのプルリクエストで同じバリデーションを実行します。

## フィードバック

スキルが誤作動した、タスクに対して重すぎた、結果が良くなかった？
[skill-feedback Issue を作成してください](../../issues/new?template=skill-feedback.yml) —
説明文や手順は実際の使用レポートをもとに調整されます。

## ライセンス

[MIT](LICENSE)（スキルが自身のフロントマターで別途宣言している場合を除く）。
