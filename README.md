<p align="center">
  <img src="./assets/readme-cover.webp" alt="Agent Skills Hunter: a ring of blue keys with one in coral" width="100%">
</p>

# Agent Skills Hunter

**English** · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**47 agent skills in one repository. Switch each one on or off, per IDE.**

Most skill lists are lists of links. This one holds the skills themselves: 47 folders with their `SKILL.md`, scripts and references, plus a small CLI that connects them to ten coding agents.

<p align="center">
  <img src="./assets/figure-periodic-table.svg" alt="Periodic table of the 47 skills in 11 groups: design 7, build 6, plan 5, quality 5, Obsidian 5, connect 5, agents 4, docs 3, Vercel 3, Git 2 and SEO 2. Thirteen skills include a scripts folder." width="100%">
</p>

## Turn on only what you need

A skill the agent never needs is one more description for it to read. `skillctl` starts with everything linked, then lets you take skills away one IDE at a time.

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

After that, `status` reports what is live:

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

Each skill is linked, not copied, so `update` refreshes every IDE at once. Your other IDEs keep their own selection.

Supported by the CLI: Amp, Antigravity, Claude Code, Codex, Copilot, Cursor, Gemini CLI, iFlow, OpenCode and Windsurf.

<details>
<summary>Other ways to install</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## Start with a situation

| You have | Use | What it does |
|---|---|---|
| A bug you cannot explain | [`systematic-debugging`](./quality/systematic-debugging/) | find the root cause before touching the code |
| A large feature, still vague | [`brainstorming`](./planning/brainstorming/) | settle intent and design first |
| Work that outlives one session | [`planning-with-files`](./planning/planning-with-files/) | keep the plan, findings and progress on disk |
| An agent that says "done" too early | [`verification-before-completion`](./quality/verification-before-completion/) | ask for evidence before the claim |
| An API your agent should reach | [`mcp-builder`](./dev/mcp-builder/) | build an MCP server for it |
| An interface that looks generic | [`frontend-design`](./creative/frontend-design/) | commit to one clear visual direction |

## All 47 skills

Open a group to see each skill and what comes with it.

<details>
<summary><strong>Creative & Design</strong> · 7</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[algorithmic-art](./creative/algorithmic-art/)** | Create generative art using p5.js with seeded randomness and interactive parameter exploration | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | Create beautiful visual art in .png and .pdf documents using design philosophy | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | Build distinctive, production-grade frontend interfaces with exceptional design quality | |
| **[brand-guidelines](./creative/brand-guidelines/)** | Apply official brand colors and typography to artifacts | |
| **[theme-factory](./creative/theme-factory/)** | Style artifacts with 10+ pre-set themes or generate custom themes on-the-fly | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | Create animated GIFs optimized for Slack with proper constraints | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | UI/UX design reference: 50+ styles, 97 color palettes, 57 font pairings, 99 UX guidelines. Supports 10 tech stacks | `scripts` `references` |

</details>

<details>
<summary><strong>Document Skills</strong> · 3</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | Structured workflow for co-authoring documentation and proposals | |
| **[internal-comms](./docs/internal-comms/)** | Write internal communications: status reports, newsletters, FAQs, incident reports | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | Generate bilingual GitHub release documentation (English + Chinese) | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Obsidian Knowledge Management</strong> · 5</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | Smart note assistant with `/daily`, `/capture`, `/review` commands. Deep MCP integration | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | Create Obsidian Bases (.base files) with views, filters, formulas, and summaries | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | Complete Obsidian Flavored Markdown guide: wikilinks, embeds, callouts, properties, Mermaid, LaTeX | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | Convert code projects to Obsidian knowledge bases. Auto-generate API docs, architecture, module docs | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | Create JSON Canvas files (.canvas) for Obsidian: nodes, edges, groups, flowcharts, mind maps | |

</details>

<details>
<summary><strong>Development & Technical</strong> · 6</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[mcp-builder](./dev/mcp-builder/)** | Create high-quality MCP (Model Context Protocol) servers for LLM integrations | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | Test local web applications using Playwright with screenshots and logs | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | Build complex HTML artifacts with React, Tailwind, and shadcn/ui | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | Guide for creating effective skills that extend AI agent capabilities | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | Automate GitHub repository creation and Vercel deployment | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | Add multi-language support to Next.js with proper SEO configuration | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO & Performance</strong> · 2</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | Official Google SEO guide: search optimization, crawling, indexing best practices | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | Fix PageSpeed/Lighthouse accessibility errors for SEO optimization | |

</details>

<details>
<summary><strong>Planning & Workflow</strong> · 5</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[planning-with-files](./planning/planning-with-files/)** | Manus-style file-based planning with task_plan.md, findings.md, progress.md | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | Create structured plans for multi-step tasks before coding | |
| **[executing-plans](./planning/executing-plans/)** | Execute written implementation plans with review checkpoints | |
| **[brainstorming](./planning/brainstorming/)** | Explore user intent, requirements and design before implementation | |
| **[chat-compactor](./planning/chat-compactor/)** | Generate session summaries for AI agent continuity across sessions | |

</details>

<details>
<summary><strong>Debugging & Quality</strong> · 5</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[systematic-debugging](./quality/systematic-debugging/)** | Systematic approach to debugging: root cause analysis before fixes | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | TDD workflow: write tests first, then implementation | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | Verify work is complete before claiming success | |
| **[receiving-code-review](./quality/receiving-code-review/)** | Handle code review feedback with technical rigor | |
| **[requesting-code-review](./quality/requesting-code-review/)** | Request thorough code reviews for completed work | `templates` |

</details>

<details>
<summary><strong>Agent Orchestration</strong> · 4</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | Dispatch 2+ independent tasks to parallel subagents | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | Execute plans with specialized subagents for each task | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | Establish how to find and use skills in conversations | |
| **[writing-skills](./agent/writing-skills/)** | Create, edit, and verify skills before deployment | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git & Development Workflow</strong> · 2</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | Create isolated git worktrees for feature development | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | Guide completion: merge, PR, or cleanup options | |

</details>

<details>
<summary><strong>Integration & Automation</strong> · 5</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[notebooklm](./integration/notebooklm/)** | Query Google NotebookLM for source-grounded answers via browser automation | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | Publish Markdown articles to X (Twitter) Articles with proper formatting | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | Auto-sync Agents.md, claude.md, gemini.md files across projects | `scripts` |
| **[daily-news](./integration/daily-news/)** | Three-phase daily news report generator: fetch metadata, generate summaries, output reports. Custom sources supported | `scripts` `references` |
| **[web-access](./integration/web-access/)** | Enable AI agents to truly browse the web: smart channel selection from WebSearch to WebFetch to browser CDP mode | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel Official</strong> · 3</summary>

| Skill | Description | Includes |
|-------|-------------|----------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | Deploy any project to Vercel instantly. No auth required — returns preview URL | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | 45 performance rules for React/Next.js from Vercel Engineering | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | Review UI code for Web Interface Guidelines compliance. Accessibility, UX audit | |

</details>

## Reference

<details>
<summary><strong>Official Skills References</strong></summary>

These are official skill implementations from AI platform providers:

#### Anthropic (Claude)

| Skill | Description | Source |
|-------|-------------|--------|
| docx | Create, edit, analyze Word documents with tracked changes | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | Spreadsheet manipulation: formulas, charts, data transformations | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | Read, generate, and adjust slides, layouts, templates | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | Extract text, tables, metadata from PDFs | [anthropics/skills](https://github.com/anthropics/skills) |

#### OpenAI (Codex)

| Skill Scope | Location | Suggested Use |
|-------------|----------|---------------|
| REPO | `$CWD/.codex/skills` | Skills relevant to a working folder |
| USER | `~/.codex/skills` | Personal skills for any repository |
| ADMIN | `/etc/codex/skills` | SDK scripts, automation skills |
| SYSTEM | Bundled with Codex | Built-in skills like skill-creator |

#### HuggingFace

| Skill | Description | Source |
|-------|-------------|--------|
| hf_dataset_creator | Prompts, templates, and scripts for creating structured training datasets | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | Orchestrating evaluation jobs, generating reports, and mapping metrics | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | Comprehensive training skill with guidance, helper scripts, cost estimators | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | Tools for publishing and managing research papers on Hugging Face Hub | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>Community Skills & Collections</strong></summary>

Verified community-maintained skills and collections worth exploring:

| Repository | Description |
|------------|-------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Official Anthropic collection (document editing, data analysis) |
| [openai/skills](https://github.com/openai/skills) | Official OpenAI Codex skills catalog |
| [huggingface/skills](https://github.com/huggingface/skills) | HuggingFace skills (compatible with Claude, Codex, Gemini) |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | Curated list of skill links and resources |
| [skillcreatorai/Ai-Agent-Skills](https://github.com/skillcreatorai/Ai-Agent-Skills) | SkillCreator.ai collection with CLI installer |
| [agentskill.sh](https://agentskill.sh) | 44k+ skills directory with security scanning |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | npm-like CLI for skills — aggregates 177+ skills from 24 providers |
| [gotalab/skillport](https://github.com/gotalab/skillport) | Skills distribution via CLI or MCP |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+ verified skills for Claude Code and Claude.ai |
| [transloadit/skills](https://github.com/transloadit/skills) | Media processing: video encoding, image manipulation, OCR |
| [vostride/agent-qa](https://github.com/vostride/agent-qa/tree/main/skills) | Skills for authoring, triaging, and debugging natural-language web/mobile tests |

</details>

<details>
<summary><strong>IDE/Agent Configuration</strong></summary>

#### Quick Setup (All IDEs)

```bash
# Clone the collection
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

#### Supported IDEs & Configuration Paths

| IDE | Default Skill Path | Symlink Command |
|-----|-------------------|-----------------|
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

#### All-in-One Setup Script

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

echo "Skills configured for all IDEs!"
```

</details>

<details>
<summary><strong>Official Tutorials and Guides</strong></summary>

#### Claude & Anthropic

- [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude) — Official quick start guide
- [How to Create Custom Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills) — Step-by-step authoring
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) — Official reference

#### GitHub Copilot & VS Code

- [About Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHub documentation
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) — VS Code integration

#### OpenAI Codex

- [Codex Skills Documentation](https://developers.openai.com/codex/skills) — Official reference

#### Model Context Protocol (MCP)

- [MCP Official Documentation](https://modelcontextprotocol.io/) — The open standard
- [Build Your First MCP Server](https://modelcontextprotocol.io/docs/first-server) — Python/TypeScript guide
- [MCP Server Examples](https://github.com/modelcontextprotocol/servers) — Official server implementations

</details>

<details>
<summary><strong>FAQ</strong></summary>

#### What are Agent Skills?

Agent Skills are instruction files that teach AI assistants how to do specific tasks. Think of them as "how-to guides" that the AI reads and follows. They only load when needed, so the AI stays fast and focused.

#### How is this different from other skill collections?

Most collections are **link directories** — they list links to external repositories. This collection contains **47 complete skills** with scripts, templates, and reference documentation. Clone once and you have everything ready to use.

#### How are Agent Skills different from fine-tuning?

Fine-tuning permanently changes how an AI thinks (expensive and hard to update). Agent Skills are just instruction files — you can update, swap, or share them anytime without touching the AI itself.

#### What's the difference between Agent Skills and MCP?

They complement each other:
- **Agent Skills** = teach the AI *how* to do something (workflows, best practices)
- **MCP** = help the AI *access* things (APIs, databases, external tools)

#### Which AI tools support Agent Skills?

Currently supported: **Claude** (Claude.ai and Claude Code), **GitHub Copilot**, **VS Code**, **Codex** (OpenAI), **Antigravity** (Google), **Gemini CLI**, **Kiro**, **Cursor**, **Windsurf**, **OpenCode**, and **Amp**. The list is growing.

#### Do Agent Skills run code?

No. Skills are text instructions — the AI reads and follows them like a recipe. Some skills *include* helper scripts that the AI *can* execute, but the skill itself is just instructions.

#### How do I create my own skill?

1. Create a folder with a `SKILL.md` file containing a name and description
2. Write clear, step-by-step instructions
3. Optionally add scripts, templates, or references
4. Place it in your IDE's skill directory
5. Full guide: [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)

#### Can I use these skills with multiple IDEs at the same time?

Yes. Use the `install.sh` script or the all-in-one setup script above to configure skills for all your IDEs simultaneously. Skills are just files — they work across any compatible agent.

</details>

<details>
<summary><strong>References</strong></summary>

- [Anthropic: Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Anthropic: Creating Custom Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: About Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Google Antigravity Skills](https://antigravity.google/docs/skills)
- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)

</details>

## How it stays in order

CI reads every `SKILL.md`, checks its name and description, and fails if a skill is missing from the [catalog](./CATALOG.md).

<details>
<summary><strong>Contributing</strong></summary>

We welcome contributions! See **[CONTRIBUTING.md](CONTRIBUTING.md)** for full guidelines.

Quick summary:

1. Fork this repository
2. Create a skill folder with `SKILL.md` (and optional scripts/templates)
3. Add your skill to the correct category in README
4. Submit a Pull Request

Quality requirements:
- `SKILL.md` must include valid frontmatter (`name`, `description`)
- Clear, actionable instructions
- No promotional or marketing language
- Under 500 lines for optimal performance
- Scripts must be tested

</details>

## Sources and licenses

The `skillctl` CLI, installer and catalog are released under the [MIT License](LICENSE). Individual skills keep the terms of their original authors. The main upstream sources are:

| Source | Skills here |
|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Document, creative and developer skills such as `mcp-builder` and `doc-coauthoring` |
| [obra/superpowers](https://github.com/obra/superpowers) | Planning, debugging and agent workflow skills such as `systematic-debugging` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | The skills under `vercel/` |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` |

**Not included:** Anthropic's `docx`, `pdf`, `pptx` and `xlsx` skills. [Their license](https://github.com/anthropics/skills/blob/main/skills/docx/LICENSE.txt) does not allow redistribution, so get them from the official repository.

If you wrote one of these skills and want the credit corrected, please open an issue.
