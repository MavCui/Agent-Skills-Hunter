<p align="center">
  <img src="./assets/readme-cover.webp" alt="Agent Skills Hunter: a ring of blue keys with one in coral" width="100%">
</p>

# Agent Skills Hunter

[English](./README.md) · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · **日本語** · [한국어](./README.ko.md) · [Español](./README.es.md)

**47 個のエージェントスキルを 1 つのリポジトリに。IDE ごとに個別にオン・オフ。**

スキル集の多くはリンク集です。ここにはスキルそのものがあります。`SKILL.md`、スクリプト、参考資料を備えた 47 のフォルダーと、それらを 10 種類のコーディングエージェントにつなぐ小さな CLI です。

<p align="center">
  <img src="./assets/figure-periodic-table-ja.svg" alt="スキル周期表。47 スキルを 11 グループに分類：デザイン 7、開発 6、計画 5、品質 5、Obsidian 5、連携 5、エージェント 4、文書 3、Vercel 3、Git 2、SEO 2。13 個に scripts フォルダーがあります。" width="100%">
</p>

## 必要なものだけ有効にする

使わないスキルの説明も、エージェントは読むことになります。`skillctl` はまず全スキルをつなぎ、そこから IDE ごとに外していけます。

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

その後、`status` で有効な数を確認できます。

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

スキルはコピーではなくリンクなので、`update` を 1 回実行すればすべての IDE に反映され、それぞれの選択は保たれます。

CLI の対応先：Amp、Antigravity、Claude Code、Codex、Copilot、Cursor、Gemini CLI、iFlow、OpenCode、Windsurf。

<details>
<summary>その他のインストール方法</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## 状況から選ぶ

| 状況 | 使うスキル | 内容 |
|---|---|---|
| 原因のわからないバグ | [`systematic-debugging`](./quality/systematic-debugging/) | コードを触る前に根本原因を探す |
| まだ曖昧な大きな機能 | [`brainstorming`](./planning/brainstorming/) | 意図と設計を先に固める |
| 1 回のセッションで終わらない作業 | [`planning-with-files`](./planning/planning-with-files/) | 計画、発見、進捗をファイルに残す |
| 「完了」と言うのが早すぎる | [`verification-before-completion`](./quality/verification-before-completion/) | 主張の前に証拠を求める |
| エージェントに使わせたい API | [`mcp-builder`](./dev/mcp-builder/) | MCP サーバーを作る |
| どこかで見たような画面 | [`frontend-design`](./creative/frontend-design/) | 明確なビジュアルの方向を決める |

## 47 スキル一覧

グループを開くと、各スキルと付属ファイルを確認できます。

<details>
<summary><strong>クリエイティブ＆デザイン</strong> · 7</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[algorithmic-art](./creative/algorithmic-art/)** | p5.jsを使用したジェネラティブアート作成 | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | デザイン哲学を用いた美しいビジュアルアート作成 | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | 卓越したデザイン品質のフロントエンドインターフェース構築 | |
| **[brand-guidelines](./creative/brand-guidelines/)** | 公式ブランドカラーとタイポグラフィの適用 | |
| **[theme-factory](./creative/theme-factory/)** | 10+プリセットテーマまたはカスタムテーマの生成 | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | Slack向けに最適化されたアニメーションGIF作成 | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | 究極のUI/UXデザインインテリジェンス：50+スタイル、97配色、57フォントペアリング | `scripts` `references` |

</details>

<details>
<summary><strong>ドキュメントスキル</strong> · 3</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | ドキュメントと提案書の共同執筆ワークフロー | |
| **[internal-comms](./docs/internal-comms/)** | 社内コミュニケーション：ステータスレポート、ニュースレター、FAQ、インシデントレポート | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | バイリンガルGitHubリリースドキュメント生成（英語+中国語） | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Obsidian ナレッジマネジメント</strong> · 5</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | `/daily`、`/capture`、`/review`コマンド対応のスマートノートアシスタント | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | Obsidian Bases（.baseファイル）の作成：ビュー、フィルター、数式、サマリー | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | Obsidianフレーバー Markdown完全ガイド | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | コードプロジェクトをObsidianナレッジベースに変換 | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | JSON Canvasファイル（.canvas）の作成 | |

</details>

<details>
<summary><strong>開発＆テクニカル</strong> · 6</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[mcp-builder](./dev/mcp-builder/)** | 高品質MCP（Model Context Protocol）サーバーの作成 | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | Playwrightを使用したWebアプリテスト | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | React、Tailwind、shadcn/uiを使用した複合HTMLアーティファクト構築 | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | 効果的なAI Agentスキル作成ガイド | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | GitHubリポジトリ作成とVercelデプロイの自動化 | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | Next.jsへの多言語サポートとSEO設定の追加 | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO＆パフォーマンス</strong> · 2</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | Google公式SEOガイド：検索最適化、クロール、インデックスのベストプラクティス | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | PageSpeed/Lighthouseアクセシビリティエラーの修正 | |

</details>

<details>
<summary><strong>プランニング＆ワークフロー</strong> · 5</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[planning-with-files](./planning/planning-with-files/)** | Manusスタイルのファイルベースプランニング | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | コーディング前の構造化プラン作成 | |
| **[executing-plans](./planning/executing-plans/)** | レビューチェックポイント付きプラン実行 | |
| **[brainstorming](./planning/brainstorming/)** | 実装前のユーザー意図・要件・設計の探索 | |
| **[chat-compactor](./planning/chat-compactor/)** | AIエージェントのセッション間継続性のためのサマリー生成 | |

</details>

<details>
<summary><strong>デバッグ＆品質</strong> · 5</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[systematic-debugging](./quality/systematic-debugging/)** | 体系的デバッグ：修正前の根本原因分析 | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | TDDワークフロー：テスト先行、実装後追い | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | 完了宣言前の作業検証 | |
| **[receiving-code-review](./quality/receiving-code-review/)** | コードレビューフィードバックの技術的厳密な処理 | |
| **[requesting-code-review](./quality/requesting-code-review/)** | 完了した作業の包括的コードレビュー依頼 | `templates` |

</details>

<details>
<summary><strong>Agent オーケストレーション</strong> · 4</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | 2+の独立タスクを並列サブエージェントにディスパッチ | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | 専門サブエージェントによるプラン実行 | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | 会話中のスキル検索・使用方法の確立 | |
| **[writing-skills](./agent/writing-skills/)** | デプロイ前のスキル作成・編集・検証 | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git＆開発ワークフロー</strong> · 2</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | 機能開発用の分離されたgit worktree作成 | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | 完了ガイド：マージ、PR、クリーンアップオプション | |

</details>

<details>
<summary><strong>インテグレーション＆自動化</strong> · 5</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[notebooklm](./integration/notebooklm/)** | ブラウザ自動化によるGoogle NotebookLMクエリ | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | Markdown記事をX（Twitter）Articlesに公開 | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | プロジェクト間でのAgents.md等の自動同期 | `scripts` |
| **[daily-news](./integration/daily-news/)** | 3段階の日刊ニュースレポート生成：メタデータ取得→要約生成→レポート出力。カスタムソース対応 | `scripts` `references` |
| **[web-access](./integration/web-access/)** | AIエージェントに真のWeb閲覧能力を：WebSearch→WebFetch→ブラウザCDPモードのスマートチャネル選択 | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel 公式</strong> · 3</summary>

| スキル | 説明 | 含む |
|--------|------|------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | Vercelへのワンクリックデプロイ、認証不要 | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | Vercelエンジニアリングチームによる45のReact/Next.jsパフォーマンスルール | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | Webインターフェースガイドライン準拠のUIコードレビュー | |

</details>

## リファレンス

<details>
<summary><strong>公式スキルリファレンス</strong></summary>

#### Anthropic (Claude)

| スキル | 説明 | ソース |
|--------|------|--------|
| docx | Word文書の作成・編集・分析、変更履歴対応 | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | スプレッドシート操作：数式、チャート、データ変換 | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | スライドの読取・生成・調整 | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | PDFからテキスト、テーブル、メタデータを抽出 | [anthropics/skills](https://github.com/anthropics/skills) |

#### OpenAI (Codex)

| スキルスコープ | パス | 推奨用途 |
|--------------|------|---------|
| REPO | `$CWD/.codex/skills` | 作業フォルダ関連のスキル |
| USER | `~/.codex/skills` | 全リポジトリ共通の個人スキル |
| ADMIN | `/etc/codex/skills` | SDKスクリプト、自動化スキル |
| SYSTEM | Codex内蔵 | skill-creator等の組み込みスキル |

#### HuggingFace

| スキル | 説明 | ソース |
|--------|------|--------|
| hf_dataset_creator | 構造化トレーニングデータセット作成用プロンプト・テンプレート・スクリプト | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | 評価ジョブのオーケストレーション、レポート生成、メトリクスマッピング | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | ガイダンス、ヘルパースクリプト、コスト見積もり付きの包括的トレーニングスキル | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | Hugging Face Hubでの研究論文の公開・管理ツール | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>コミュニティスキル＆コレクション</strong></summary>

| リポジトリ | 説明 |
|-----------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic公式コレクション |
| [openai/skills](https://github.com/openai/skills) | OpenAI Codex公式スキルカタログ |
| [huggingface/skills](https://github.com/huggingface/skills) | HuggingFaceスキル |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | スキルリンク＆リソースのキュレーションリスト |
| [skillcreatorai/Ai-Agent-Skills](https://github.com/skillcreatorai/Ai-Agent-Skills) | SkillCreator.aiコレクション |
| [agentskill.sh](https://agentskill.sh) | 44k+スキルディレクトリ |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | npm風スキルCLI |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+検証済みClaudeスキル |

</details>

<details>
<summary><strong>IDE/Agent 設定</strong></summary>

#### クイックセットアップ

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

#### 対応IDE＆設定パス

| IDE | デフォルトスキルパス | シンボリックリンクコマンド |
|-----|-------------------|----------------------|
| **Cursor** | `~/.cursor/skills/` | `mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills` |
| **Claude Code** | `~/.claude/skills/` | `mkdir -p ~/.claude && ln -sf ~/.agents/skills ~/.claude/skills` |
| **GitHub Copilot** | `~/.copilot/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **Codex (OpenAI)** | `~/.codex/skills/` | `mkdir -p ~/.codex && ln -sf ~/.agents/skills ~/.codex/skills` |
| **Antigravity** | `~/.gemini/antigravity/skills/` | `mkdir -p ~/.gemini/antigravity && ln -sf ~/.agents/skills ~/.gemini/antigravity/skills` |
| **Gemini CLI** | `~/.gemini/skills/` | `mkdir -p ~/.gemini && ln -sf ~/.agents/skills ~/.gemini/skills` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `mkdir -p ~/.codeium/windsurf && ln -sf ~/.agents/skills ~/.codeium/windsurf/skills` |
| **OpenCode** | `~/.config/opencode/skill/` | `mkdir -p ~/.config/opencode && ln -sf ~/.agents/skills ~/.config/opencode/skill` |
| **Amp** | `~/.config/agents/skills/` | `mkdir -p ~/.config/agents && ln -sf ~/.agents/skills ~/.config/agents/skills` |
| **iFlow** | `~/.iflow/skills/` | `mkdir -p ~/.iflow && ln -sf ~/.agents/skills ~/.iflow/skills` |

</details>

<details>
<summary><strong>公式チュートリアル＆ガイド</strong></summary>

#### Claude & Anthropic

- [ClaudeでSkillsを使う](https://support.claude.com/en/articles/12512180-using-skills-in-claude) — 公式クイックスタート
- [カスタムSkillsの作成方法](https://support.claude.com/en/articles/12512198-creating-custom-skills) — ステップバイステップガイド
- [Claude Code Skills ドキュメント](https://code.claude.com/docs/en/skills) — 公式リファレンス

#### GitHub Copilot & VS Code

- [Agent Skillsについて](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHubドキュメント
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) — VS Code統合

#### OpenAI Codex

- [Codex Skills ドキュメント](https://developers.openai.com/codex/skills) — 公式リファレンス

#### Model Context Protocol (MCP)

- [MCP公式ドキュメント](https://modelcontextprotocol.io/) — オープンスタンダード
- [最初のMCP Serverを構築](https://modelcontextprotocol.io/docs/first-server) — Python/TypeScriptガイド

</details>

<details>
<summary><strong>FAQ</strong></summary>

#### Agent Skills とは何ですか？

Agent SkillsはAIアシスタントに特定のタスクの実行方法を教える命令ファイルです。必要な時だけ読み込まれるため、AIは高速で集中力を保てます。

#### このコレクションは他のスキルコレクションとどう違いますか？

ほとんどのコレクションは外部リポジトリへのリンクを列挙する**リンクディレクトリ**です。このコレクションはスクリプト、テンプレート、リファレンスドキュメントを含む**51の完全なスキル実装**を収録しています。

#### Agent Skills とファインチューニングの違いは？

ファインチューニングはAIの思考を恒久的に変更します（高価で更新困難）。Agent Skillsは単なる命令ファイルで、AI自体を変更することなくいつでも更新・交換・共有できます。

#### Agent Skills と MCP の違いは？

相互補完的です：
- **Agent Skills** = AIに*やり方*を教える（ワークフロー、ベストプラクティス）
- **MCP** = AIが*アクセス*するのを助ける（API、データベース、外部ツール）

#### どのAIツールがAgent Skillsをサポートしていますか？

現在対応：**Claude**、**GitHub Copilot**、**VS Code**、**Codex**、**Antigravity**、**Gemini CLI**、**Kiro**、**Cursor**、**Windsurf**、**OpenCode**、**Amp**。

#### 複数のIDEで同時に使えますか？

はい！`install.sh` スクリプトを使用すると、すべてのIDEに同時にスキルを設定できます。

</details>

<details>
<summary><strong>参考資料</strong></summary>

- [Anthropic: ClaudeでSkillsを使う](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Anthropic: カスタムSkillsの作成](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Claude Code Skills ドキュメント](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: Agent Skillsについて](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Model Context Protocol ドキュメント](https://modelcontextprotocol.io/)

</details>

## 品質を保つ仕組み

CI がすべての `SKILL.md` の名前と説明を確認し、[カタログ](./CATALOG.md)に載っていないスキルがあれば失敗します。

<details>
<summary><strong>コントリビュート</strong></summary>

コントリビュートを歓迎します！完全なガイドラインは **[CONTRIBUTING.md](CONTRIBUTING.md)** をご覧ください。

</details>

## 出典とライセンス

各スキルには原作者のライセンスが適用されます。詳細は[英語版](./README.md#sources-and-licenses)をご覧ください。`docx`、`pdf`、`pptx`、`xlsx` はライセンス上の制限により収録していません。[anthropics/skills](https://github.com/anthropics/skills) から入手してください。

MIT: `skillctl`, `install.sh`, `CATALOG.md`. [LICENSE](LICENSE)
