<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="Agent Skills Hunter：一串藍色鑰匙，其中一把是珊瑚色" width="100%">
</p>

# Agent Skills Hunter

[English](./README.md) · [简体中文](./README.zh-CN.md) · **繁體中文** · [日本語](./README.ja.md) · [한국어](./README.ko.md) · [Español](./README.es.md)

**47 個 Agent 技能，收在一個儲存庫裡，每個 IDE 單獨開關。**

多數技能合集收的是連結，這裡收的是技能本身：47 個資料夾，各有自己的 `SKILL.md`、腳本和參考資料，再配一個小巧的命令列工具，接到十種程式 Agent 上。

<p align="center">
  <img src="./assets/figure-periodic-table-zh-tw.svg" alt="技能週期表：47 個技能分 11 組，設計 7、開發 6、規劃 5、品質 5、Obsidian 5、整合 5、智慧體 4、文件 3、Vercel 3、Git 2、SEO 2。其中 13 個帶有 scripts 目錄。" width="100%">
</p>

## 只打開用得上的

用不到的技能，也會佔用 Agent 的閱讀量。`skillctl` 先把全部技能接好，再由你按 IDE 逐個關掉。

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

關掉之後，用 `status` 查看還開著多少：

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

技能以連結方式接入，沒有複製，所以 `update` 一次，所有 IDE 同時更新，各自的開關保持不變。

命令列支援：Amp、Antigravity、Claude Code、Codex、Copilot、Cursor、Gemini CLI、iFlow、OpenCode、Windsurf。

<details>
<summary>其他安裝方式</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## 從遇到的情況開始選

| 情況 | 用這個 | 它會做什麼 |
|---|---|---|
| 一個解釋不清的 bug | [`systematic-debugging`](./quality/systematic-debugging/) | 先找根因，再動程式碼 |
| 一個還很模糊的大功能 | [`brainstorming`](./planning/brainstorming/) | 先把意圖和設計談清楚 |
| 一次對話做不完的工作 | [`planning-with-files`](./planning/planning-with-files/) | 把計畫、發現和進度寫進檔案 |
| Agent 總是過早說「完成了」 | [`verification-before-completion`](./quality/verification-before-completion/) | 先給證據，再下結論 |
| 想讓 Agent 呼叫某個 API | [`mcp-builder`](./dev/mcp-builder/) | 為它做一個 MCP 服務 |
| 介面看起來千篇一律 | [`frontend-design`](./creative/frontend-design/) | 先定下一個明確的視覺方向 |

## 全部 47 個技能

點開一組，查看每個技能和它附帶的內容。

<details>
<summary><strong>創意與設計</strong> · 7</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[algorithmic-art](./creative/algorithmic-art/)** | 使用 p5.js 建立生成式藝術 | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | 使用設計理念建立精美的視覺藝術作品 | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | 建構卓越設計品質的生產級前端介面 | |
| **[brand-guidelines](./creative/brand-guidelines/)** | 套用官方品牌色彩和字型 | |
| **[theme-factory](./creative/theme-factory/)** | 10+ 預設主題或即時生成自訂主題 | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | 建立為 Slack 最佳化的動畫 GIF | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | 終極 UI/UX 設計智慧：50+ 樣式、97 配色方案、57 字型配對 | `scripts` `references` |

</details>

<details>
<summary><strong>文件技能</strong> · 3</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | 文件和提案協作撰寫的結構化工作流程 | |
| **[internal-comms](./docs/internal-comms/)** | 撰寫內部通訊：狀態報告、簡報、FAQ、事故報告 | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | 產生雙語 GitHub 發布文件（英文 + 中文） | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Obsidian 知識管理</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | 智慧筆記助手，支援 `/daily`、`/capture`、`/review` 指令 | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | 建立 Obsidian Bases (.base 檔案)：檢視、篩選器、公式、摘要 | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | 完整的 Obsidian 風格 Markdown 指南 | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | 將程式碼專案轉換為 Obsidian 知識庫 | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | 建立 JSON Canvas 檔案（.canvas） | |

</details>

<details>
<summary><strong>開發與技術</strong> · 6</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[mcp-builder](./dev/mcp-builder/)** | 建立高品質的 MCP 伺服器 | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | 使用 Playwright 測試本機 Web 應用程式 | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | 使用 React、Tailwind 和 shadcn/ui 建構複合 HTML 製品 | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | 建立有效的 AI Agent 技能擴充指南 | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | 自動化 GitHub 儲存庫建立和 Vercel 部署 | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | 為 Next.js 加入多語言支援和 SEO 設定 | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO 與效能</strong> · 2</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | Google 官方 SEO 指南 | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | 修復 PageSpeed/Lighthouse 無障礙問題 | |

</details>

<details>
<summary><strong>計劃與工作流程</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[planning-with-files](./planning/planning-with-files/)** | Manus 風格的檔案規劃 | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | 在撰寫程式碼前建立結構化計劃 | |
| **[executing-plans](./planning/executing-plans/)** | 帶審查檢查點的實施計劃執行 | |
| **[brainstorming](./planning/brainstorming/)** | 實作前探索使用者意圖、需求和設計 | |
| **[chat-compactor](./planning/chat-compactor/)** | 產生工作階段摘要以實現 AI Agent 跨工作階段連續性 | |

</details>

<details>
<summary><strong>除錯與品質</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[systematic-debugging](./quality/systematic-debugging/)** | 系統化除錯：修復前先做根因分析 | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | TDD 工作流程：先寫測試，再寫實作 | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | 宣告完成前驗證工作是否真正完成 | |
| **[receiving-code-review](./quality/receiving-code-review/)** | 以技術嚴謹性處理程式碼審查回饋 | |
| **[requesting-code-review](./quality/requesting-code-review/)** | 為已完成的工作要求全面的程式碼審查 | `templates` |

</details>

<details>
<summary><strong>Agent 編排</strong> · 4</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | 將 2+ 個獨立任務分派給並行子 Agent | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | 使用專門的子 Agent 執行計劃中的每個任務 | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | 確定如何在對話中尋找和使用技能 | |
| **[writing-skills](./agent/writing-skills/)** | 在部署前建立、編輯和驗證技能 | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git 與開發工作流程</strong> · 2</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | 為功能開發建立隔離的 git worktree | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | 引導完成：合併、PR 或清理選項 | |

</details>

<details>
<summary><strong>整合與自動化</strong> · 5</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[notebooklm](./integration/notebooklm/)** | 透過瀏覽器自動化查詢 Google NotebookLM | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | 將 Markdown 文章發布到 X（Twitter）Articles | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | 跨專案自動同步 Agents.md 等檔案 | `scripts` |
| **[daily-news](./integration/daily-news/)** | 每日資訊日報產生器：三階段工作流程（擷取元資料→產生摘要→輸出日報） | `scripts` `references` |
| **[web-access](./integration/web-access/)** | 讓 AI Agent 真正能上網：智慧通道選擇（WebSearch→WebFetch→瀏覽器 CDP） | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel 官方</strong> · 3</summary>

| 技能 | 描述 | 包含 |
|------|------|------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | 一鍵部署任何專案到 Vercel，無需認證 | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | Vercel 工程團隊出品的 45 條 React/Next.js 效能規則 | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | 審查 UI 程式碼是否符合 Web 介面準則 | |

</details>

## 參考資料

<details>
<summary><strong>官方技能參考</strong></summary>

#### Anthropic (Claude)

| 技能 | 描述 | 來源 |
|------|------|------|
| docx | 建立、編輯、分析 Word 文件 | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | 試算表操作：公式、圖表、資料轉換 | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | 讀取、產生和調整投影片 | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | 從 PDF 擷取文字、表格、中繼資料 | [anthropics/skills](https://github.com/anthropics/skills) |

#### HuggingFace

| 技能 | 描述 | 來源 |
|------|------|------|
| hf_dataset_creator | 建立結構化訓練資料集的提示、範本和腳本 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | 編排評估任務、產生報告和對應指標 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | 包含指導、輔助腳本和成本估算器的全面訓練技能 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | 在 Hugging Face Hub 上發布和管理研究論文的工具 | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>社群技能與合集</strong></summary>

| 儲存庫 | 描述 |
|--------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方合集 |
| [openai/skills](https://github.com/openai/skills) | OpenAI Codex 官方技能目錄 |
| [huggingface/skills](https://github.com/huggingface/skills) | HuggingFace 技能 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 技能連結和資源精選清單 |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | npm 風格的技能 CLI |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+ 經驗證的 Claude 技能 |

</details>

<details>
<summary><strong>IDE/Agent 設定</strong></summary>

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

| IDE | 預設技能路徑 | 符號連結指令 |
|-----|------------|------------|
| **Cursor** | `~/.cursor/skills/` | `mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills` |
| **Claude Code** | `~/.claude/skills/` | `mkdir -p ~/.claude && ln -sf ~/.agents/skills ~/.claude/skills` |
| **GitHub Copilot** | `~/.copilot/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **Codex (OpenAI)** | `~/.codex/skills/` | `mkdir -p ~/.codex && ln -sf ~/.agents/skills ~/.codex/skills` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `mkdir -p ~/.codeium/windsurf && ln -sf ~/.agents/skills ~/.codeium/windsurf/skills` |

</details>

<details>
<summary><strong>官方教學與指南</strong></summary>

- [在 Claude 中使用 Skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [如何建立自訂 Skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Claude Code Skills 文件](https://code.claude.com/docs/en/skills)
- [關於 Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHub
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [MCP 官方文件](https://modelcontextprotocol.io/)

</details>

<details>
<summary><strong>常見問題</strong></summary>

#### 什麼是 Agent Skills？

Agent Skills 是教 AI 助手如何完成特定任務的指令檔案。它們按需載入，所以 AI 保持快速和專注。

#### 這個合集和其他技能合集有什麼不同？

大多數合集是**連結目錄**。這個合集包含 **47 完整技能實作**，附帶腳本、範本和參考文件。

#### Agent Skills 和微調有什麼區別？

微調永久改變 AI 的思維方式（昂貴且難以更新）。Agent Skills 只是指令檔案，可以隨時更新、替換或分享。

#### Agent Skills 和 MCP 有什麼區別？

互為補充：
- **Agent Skills** = 教 AI *如何*做某事
- **MCP** = 幫助 AI *存取*事物

#### 可以同時在多個 IDE 中使用嗎？

可以！使用 `install.sh` 腳本同時為所有 IDE 設定技能。

</details>

<details>
<summary><strong>參考資料</strong></summary>

- [Anthropic: 在 Claude 中使用 Skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Claude Code Skills 文件](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: 關於 Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Model Context Protocol 文件](https://modelcontextprotocol.io/)

</details>

## 如何保持整齊

CI 會讀取每個 `SKILL.md`，檢查名稱和描述；技能沒有登記進[目錄](./CATALOG.md)，檢查就不會通過。

<details>
<summary><strong>參與貢獻</strong></summary>

我們歡迎貢獻！請查看 **[CONTRIBUTING.md](CONTRIBUTING.md)** 了解完整指南。

</details>

## 來源與授權

各技能沿用原作者的授權條款，來源見[英文說明](./README.md#sources-and-licenses)。`docx`、`pdf`、`pptx`、`xlsx` 因授權限制未收錄，請從 [anthropics/skills](https://github.com/anthropics/skills) 取得。

MIT: `skillctl`, `install.sh`, `CATALOG.md`. [LICENSE](LICENSE)
