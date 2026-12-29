<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="Agent Skills Hunter：一串蓝色钥匙，其中一把是珊瑚色" width="100%">
</p>

# Agent Skills Hunter

[English](./README.md) · **简体中文** · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**47 个 Agent 技能，收在一个仓库里，每个 IDE 单独开关。**

多数技能合集收的是链接，这里收的是技能本身：47 个文件夹，各有自己的 `SKILL.md`、脚本和参考资料，再配一个小巧的命令行工具，接到十种编程 Agent 上。

<p align="center">
  <img src="./assets/figure-periodic-table-zh.svg" alt="技能周期表：47 个技能分 11 组，设计 7、开发 6、规划 5、质量 5、Obsidian 5、集成 5、智能体 4、文档 3、Vercel 3、Git 2、SEO 2。其中 13 个带有 scripts 目录。" width="100%">
</p>

## 只打开用得上的

用不到的技能，也会占用 Agent 的阅读量。`skillctl` 先把全部技能接好，再由你按 IDE 逐个关掉。

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

关掉之后，用 `status` 查看还开着多少：

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

技能以链接方式接入，没有复制，所以 `update` 一次，所有 IDE 同时更新，各自的开关保持不变。

命令行支持：Amp、Antigravity、Claude Code、Codex、Copilot、Cursor、Gemini CLI、iFlow、OpenCode、Windsurf。

<details>
<summary>其他安装方式</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## 从遇到的情况开始选

| 情况 | 用这个 | 它会做什么 |
|---|---|---|
| 一个解释不清的 bug | [`systematic-debugging`](./quality/systematic-debugging/) | 先找根因，再动代码 |
| 一个还很模糊的大功能 | [`brainstorming`](./planning/brainstorming/) | 先把意图和设计谈清楚 |
| 一次会话做不完的工作 | [`planning-with-files`](./planning/planning-with-files/) | 把计划、发现和进度写进文件 |
| Agent 总是过早说“完成了” | [`verification-before-completion`](./quality/verification-before-completion/) | 先给证据，再下结论 |
| 想让 Agent 调用某个 API | [`mcp-builder`](./dev/mcp-builder/) | 为它做一个 MCP 服务 |
| 界面看着千篇一律 | [`frontend-design`](./creative/frontend-design/) | 先定下一个明确的视觉方向 |

## 全部 47 个技能

点开一组，查看每个技能和它附带的内容。

<details>
<summary><strong>创意与设计</strong> · 7</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[algorithmic-art](./creative/algorithmic-art/)** | 使用 p5.js 创建生成式艺术，支持种子随机数和交互参数探索 | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | 使用设计理念创建精美的 .png 和 .pdf 可视化艺术作品 | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | 构建独特的生产级前端界面，卓越的设计品质 | |
| **[brand-guidelines](./creative/brand-guidelines/)** | 将官方品牌色彩和字体应用到制品中 | |
| **[theme-factory](./creative/theme-factory/)** | 使用 10+ 预设主题或即时生成自定义主题 | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | 创建为 Slack 优化的动画 GIF | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | 终极 UI/UX 设计智能：50+ 样式、97 配色方案、57 字体配对、99 UX 准则，支持 10 技术栈 | `scripts` `references` |

</details>

<details>
<summary><strong>文档技能</strong> · 3</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | 文档和提案协作编写的结构化工作流 | |
| **[internal-comms](./docs/internal-comms/)** | 编写内部通信：状态报告、简报、FAQ、事故报告 | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | 生成双语 GitHub 发布文档（英文 + 中文） | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Obsidian 知识管理</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | 智能笔记助手，支持 `/daily`、`/capture`、`/review` 命令，深度 MCP 集成 | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | 创建 Obsidian Bases (.base 文件)，支持视图、过滤器、公式和摘要 | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | 完整的 Obsidian 风格 Markdown 指南：wikilinks、嵌入、标注、属性、Mermaid、LaTeX | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | 将代码项目转换为 Obsidian 知识库，自动生成 API 文档、架构和模块文档 | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | 创建 JSON Canvas 文件（.canvas），支持节点、边、组、流程图、思维导图 | |

</details>

<details>
<summary><strong>开发与技术</strong> · 6</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[mcp-builder](./dev/mcp-builder/)** | 创建高质量的 MCP（模型上下文协议）服务器 | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | 使用 Playwright 测试本地 Web 应用，支持截图和日志 | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | 使用 React、Tailwind 和 shadcn/ui 构建复杂 HTML 制品 | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | 创建有效的 AI Agent 技能扩展指南 | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | 自动化 GitHub 仓库创建和 Vercel 部署 | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | 为 Next.js 添加多语言支持和 SEO 配置 | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO 与性能</strong> · 2</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | 谷歌官方 SEO 指南：搜索优化、爬取、索引最佳实践 | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | 修复 PageSpeed/Lighthouse 可访问性问题以优化 SEO | |

</details>

<details>
<summary><strong>计划与工作流</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[planning-with-files](./planning/planning-with-files/)** | Manus 风格的文件规划：task_plan.md、findings.md、progress.md | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | 在编码前创建多步骤任务的结构化计划 | |
| **[executing-plans](./planning/executing-plans/)** | 带审查检查点的实施计划执行 | |
| **[brainstorming](./planning/brainstorming/)** | 实施前探索用户意图、需求和设计 | |
| **[chat-compactor](./planning/chat-compactor/)** | 生成会话摘要以实现 AI Agent 跨会话连续性 | |

</details>

<details>
<summary><strong>调试与质量</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[systematic-debugging](./quality/systematic-debugging/)** | 系统化调试方法：修复前先做根因分析 | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | TDD 工作流：先写测试，再写实现 | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | 声明完成前验证工作是否真正完成 | |
| **[receiving-code-review](./quality/receiving-code-review/)** | 以技术严谨性处理代码审查反馈 | |
| **[requesting-code-review](./quality/requesting-code-review/)** | 为已完成的工作请求全面的代码审查 | `templates` |

</details>

<details>
<summary><strong>Agent 编排</strong> · 4</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | 将 2+ 个独立任务分派给并行子 Agent | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | 使用专门的子 Agent 执行计划中的每个任务 | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | 确定如何在对话中查找和使用技能 | |
| **[writing-skills](./agent/writing-skills/)** | 在部署前创建、编辑和验证技能 | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git 与开发工作流</strong> · 2</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | 为功能开发创建隔离的 git worktree | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | 引导完成：合并、PR 或清理选项 | |

</details>

<details>
<summary><strong>集成与自动化</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[notebooklm](./integration/notebooklm/)** | 通过浏览器自动化查询 Google NotebookLM | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | 将 Markdown 文章发布到 X（Twitter）Articles | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | 跨项目自动同步 Agents.md、claude.md、gemini.md 文件 | `scripts` |
| **[daily-news](./integration/daily-news/)** | 每日资讯日报生成器：三阶段工作流（获取元数据→生成摘要→输出日报），支持自定义信源 | `scripts` `references` |
| **[web-access](./integration/web-access/)** | 让 AI Agent 真正能上网：智能通道选择（WebSearch→WebFetch→浏览器 CDP），持久化登录态 | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel 官方</strong> · 3</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | 一键部署任何项目到 Vercel，无需认证，返回预览 URL | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | Vercel 工程团队出品的 45 条 React/Next.js 性能规则 | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | 审查 UI 代码是否符合 Web 界面准则，可访问性和 UX 审计 | |

</details>

## 参考资料

<details>
<summary><strong>官方技能参考</strong></summary>

这些是 AI 平台提供商的官方技能实现：

#### Anthropic (Claude)

| 技能 | 描述 | 来源 |
|------|------|------|
| docx | 创建、编辑、分析 Word 文档，支持修订 | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | 电子表格操作：公式、图表、数据转换 | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | 读取、生成和调整幻灯片、布局、模板 | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | 从 PDF 提取文本、表格、元数据 | [anthropics/skills](https://github.com/anthropics/skills) |

#### OpenAI (Codex)

| 技能范围 | 路径 | 建议用途 |
|---------|------|---------|
| REPO | `$CWD/.codex/skills` | 与工作目录相关的技能 |
| USER | `~/.codex/skills` | 适用于所有仓库的个人技能 |
| ADMIN | `/etc/codex/skills` | SDK 脚本、自动化技能 |
| SYSTEM | Codex 内置 | 内置技能如 skill-creator |

#### HuggingFace

| 技能 | 描述 | 来源 |
|------|------|------|
| hf_dataset_creator | 创建结构化训练数据集的提示、模板和脚本 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | 编排评估任务、生成报告和映射指标 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | 包含指导、辅助脚本和成本估算器的全面训练技能 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | 在 Hugging Face Hub 上发布和管理研究论文的工具 | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>社区技能与合集</strong></summary>

值得探索的经过验证的社区维护技能和合集：

| 仓库 | 描述 |
|------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方合集（文档编辑、数据分析） |
| [openai/skills](https://github.com/openai/skills) | OpenAI Codex 官方技能目录 |
| [huggingface/skills](https://github.com/huggingface/skills) | HuggingFace 技能（兼容 Claude、Codex、Gemini） |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 技能链接和资源精选列表 |
| [skillcreatorai/Ai-Agent-Skills](https://github.com/skillcreatorai/Ai-Agent-Skills) | SkillCreator.ai 合集，附带 CLI 安装器 |
| [agentskill.sh](https://agentskill.sh) | 44k+ 技能目录，带安全扫描 |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | npm 风格的技能 CLI — 聚合 24 个提供商的 177+ 技能 |
| [gotalab/skillport](https://github.com/gotalab/skillport) | 通过 CLI 或 MCP 分发技能 |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+ 经验证的 Claude Code 和 Claude.ai 技能 |
| [transloadit/skills](https://github.com/transloadit/skills) | 媒体处理：视频编码、图像处理、OCR |

</details>

<details>
<summary><strong>IDE/Agent 配置</strong></summary>

#### 快速配置（所有 IDE）

```bash
# 克隆合集
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

#### 支持的 IDE 与配置路径

| IDE | 默认技能路径 | 符号链接命令 |
|-----|------------|------------|
| **Cursor** | `~/.cursor/skills/` | `mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills` |
| **Claude Code** | `~/.claude/skills/` | `mkdir -p ~/.claude && ln -sf ~/.agents/skills ~/.claude/skills` |
| **GitHub Copilot** | `~/.copilot/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **VS Code** | `.github/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **Codex (OpenAI)** | `~/.codex/skills/` | `mkdir -p ~/.codex && ln -sf ~/.agents/skills ~/.codex/skills` |
| **Antigravity** | `~/.gemini/antigravity/skills/` | `mkdir -p ~/.gemini/antigravity && ln -sf ~/.agents/skills ~/.gemini/antigravity/skills` |
| **Gemini CLI** | `~/.gemini/skills/` | `mkdir -p ~/.gemini && ln -sf ~/.agents/skills ~/.gemini/skills` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `mkdir -p ~/.codeium/windsurf && ln -sf ~/.agents/skills ~/.codeium/windsurf/skills` |
| **OpenCode** | `~/.config/opencode/skill/` | `mkdir -p ~/.config/opencode && ln -sf ~/.agents/skills ~/.config/opencode/skill` |
| **Amp** | `~/.config/agents/skills/` | `mkdir -p ~/.config/agents && ln -sf ~/.agents/skills ~/.config/agents/skills` |
| **iFlow** | `~/.iflow/skills/` | `mkdir -p ~/.iflow && ln -sf ~/.agents/skills ~/.iflow/skills` |

#### 一键配置所有 IDE

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills

mkdir -p ~/.cursor ~/.claude ~/.copilot ~/.codex ~/.gemini ~/.gemini/antigravity \
         ~/.codeium/windsurf ~/.config/opencode ~/.config/agents ~/.iflow

ln -sf ~/.agents/skills ~/.cursor/skills
ln -sf ~/.agents/skills ~/.claude/skills
ln -sf ~/.agents/skills ~/.copilot/skills
ln -sf ~/.agents/skills ~/.codex/skills
ln -sf ~/.agents/skills ~/.gemini/skills
ln -sf ~/.agents/skills ~/.gemini/antigravity/skills
ln -sf ~/.agents/skills ~/.codeium/windsurf/skills
ln -sf ~/.agents/skills ~/.config/opencode/skill
ln -sf ~/.agents/skills ~/.config/agents/skills
ln -sf ~/.agents/skills ~/.iflow/skills

echo "所有 IDE 技能配置完成！"
```

</details>

<details>
<summary><strong>官方教程与指南</strong></summary>

#### Claude & Anthropic

- [在 Claude 中使用 Skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude) — 官方快速入门
- [如何创建自定义 Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills) — 分步创建指南
- [Claude Code Skills 文档](https://code.claude.com/docs/en/skills) — 官方参考

#### GitHub Copilot & VS Code

- [关于 Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHub 文档
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) — VS Code 集成

#### OpenAI Codex

- [Codex Skills 文档](https://developers.openai.com/codex/skills) — 官方参考

#### 模型上下文协议 (MCP)

- [MCP 官方文档](https://modelcontextprotocol.io/) — 开放标准
- [构建你的第一个 MCP Server](https://modelcontextprotocol.io/docs/first-server) — Python/TypeScript 指南
- [MCP Server 示例](https://github.com/modelcontextprotocol/servers) — 官方服务器实现

</details>

<details>
<summary><strong>常见问题</strong></summary>

#### 什么是 Agent Skills？

Agent Skills 是教 AI 助手如何完成特定任务的指令文件。把它们想象成 AI 阅读和遵循的"操作指南"。它们按需加载，所以 AI 保持快速和专注。

#### 这个合集和其他技能合集有什么不同？

大多数合集是**链接目录** — 它们列出指向外部仓库的链接。这个合集包含 **47 完整技能实现**，附带脚本、模板和参考文档。克隆一次就能获得所有可用的内容。

#### Agent Skills 和微调有什么区别？

微调永久改变 AI 的思维方式（昂贵且难以更新）。Agent Skills 只是指令文件 — 你可以随时更新、替换或分享，无需修改 AI 本身。

#### Agent Skills 和 MCP 有什么区别？

它们互为补充：
- **Agent Skills** = 教 AI *如何*做某事（工作流、最佳实践）
- **MCP** = 帮助 AI *访问*事物（API、数据库、外部工具）

#### 哪些 AI 工具支持 Agent Skills？

目前支持：**Claude**（Claude.ai 和 Claude Code）、**GitHub Copilot**、**VS Code**、**Codex**（OpenAI）、**Antigravity**（Google）、**Gemini CLI**、**Kiro**、**Cursor**、**Windsurf**、**OpenCode** 和 **Amp**。支持列表还在增长。

#### Agent Skills 会执行代码吗？

不会。Skills 是文本指令 — AI 像读食谱一样阅读并遵循。某些 Skills 包含 AI *可以*执行的辅助脚本，但 Skill 本身只是指令。

#### 如何创建自己的 Skill？

1. 创建包含 `SKILL.md` 的文件夹（含名称和描述）
2. 编写清晰、分步的指令
3. 可选地添加脚本、模板或参考文档
4. 放入你的 IDE 技能目录
5. 完整指南：[如何创建自定义 Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)

#### 可以同时在多个 IDE 中使用这些技能吗？

可以！使用 `install.sh` 脚本或上面的一键配置脚本，同时为所有 IDE 配置技能。Skills 只是文件 — 它们可以在任何兼容的 Agent 中使用。

</details>

<details>
<summary><strong>参考资料</strong></summary>

- [Anthropic: 在 Claude 中使用 Skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Anthropic: 创建自定义 Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: 关于 Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Google Antigravity Skills](https://antigravity.google/docs/skills)
- [模型上下文协议文档](https://modelcontextprotocol.io/)

</details>

## 如何保持整齐

CI 会读取每个 `SKILL.md`，检查名称和描述；技能没有登记进[目录](./CATALOG.md)，检查就不会通过。

<details>
<summary><strong>参与贡献</strong></summary>

我们欢迎贡献！请查看 **[CONTRIBUTING.md](CONTRIBUTING.md)** 了解完整指南。

快速摘要：

1. Fork 本仓库
2. 创建包含 `SKILL.md` 的技能文件夹（以及可选的脚本/模板）
3. 将技能添加到 README 中正确的分类
4. 提交 Pull Request

质量要求：
- `SKILL.md` 必须包含有效的 frontmatter（`name`、`description`）
- 指令清晰、可操作
- 不含推广或营销语言
- 500 行以内以获得最佳性能
- 脚本必须经过测试

</details>

## 来源与许可

各技能沿用原作者的许可条款，来源见[英文说明](./README.md#sources-and-licenses)。`docx`、`pdf`、`pptx`、`xlsx` 因许可限制未收录，请从 [anthropics/skills](https://github.com/anthropics/skills) 获取。

MIT: `skillctl`, `install.sh`, `CATALOG.md`. [LICENSE](LICENSE)
