<p align="center">
  <img src="./assets/readme-cover.webp" alt="Agent Skills Hunter: a ring of blue keys with one in coral" width="100%">
</p>

# Agent Skills Hunter

[English](./README.md) · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · **한국어** · [Español](./README.es.md)

**에이전트 스킬 47개를 한 저장소에. IDE마다 하나씩 켜고 끕니다.**

대부분의 스킬 모음은 링크 목록입니다. 이곳에는 스킬 자체가 있습니다. `SKILL.md`, 스크립트, 참고 자료를 갖춘 폴더 47개와, 이를 코딩 에이전트 10종에 연결하는 작은 CLI입니다.

<p align="center">
  <img src="./assets/figure-periodic-table-ko.svg" alt="스킬 주기율표. 스킬 47개를 11개 그룹으로 분류: 디자인 7, 개발 6, 계획 5, 품질 5, Obsidian 5, 연동 5, 에이전트 4, 문서 3, Vercel 3, Git 2, SEO 2. 13개에 scripts 폴더가 있습니다." width="100%">
</p>

## 필요한 것만 켜기

쓰지 않는 스킬의 설명도 에이전트는 읽어야 합니다. `skillctl`은 먼저 모든 스킬을 연결하고, IDE별로 하나씩 끌 수 있게 합니다.

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

그다음 `status`로 켜진 개수를 확인합니다.

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

스킬은 복사가 아니라 링크로 연결되므로 `update` 한 번이면 모든 IDE에 반영되고, 각각의 선택은 그대로 유지됩니다.

CLI 지원 대상: Amp, Antigravity, Claude Code, Codex, Copilot, Cursor, Gemini CLI, iFlow, OpenCode, Windsurf.

<details>
<summary>다른 설치 방법</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## 상황에서 고르기

| 상황 | 사용할 스킬 | 하는 일 |
|---|---|---|
| 원인을 알 수 없는 버그 | [`systematic-debugging`](./quality/systematic-debugging/) | 코드를 고치기 전에 근본 원인을 찾습니다 |
| 아직 모호한 큰 기능 | [`brainstorming`](./planning/brainstorming/) | 의도와 설계를 먼저 정합니다 |
| 한 세션에 끝나지 않는 작업 | [`planning-with-files`](./planning/planning-with-files/) | 계획, 발견, 진행 상황을 파일에 남깁니다 |
| 너무 일찍 "완료"라고 하는 에이전트 | [`verification-before-completion`](./quality/verification-before-completion/) | 주장보다 증거를 먼저 요구합니다 |
| 에이전트가 써야 할 API | [`mcp-builder`](./dev/mcp-builder/) | MCP 서버를 만듭니다 |
| 어디서 본 듯한 화면 | [`frontend-design`](./creative/frontend-design/) | 뚜렷한 시각적 방향을 정합니다 |

## 스킬 47개 전체

그룹을 열면 각 스킬과 함께 제공되는 파일을 볼 수 있습니다.

<details>
<summary><strong>크리에이티브 & 디자인</strong> · 7</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[algorithmic-art](./creative/algorithmic-art/)** | p5.js를 사용한 제너러티브 아트 제작 | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | 디자인 철학을 활용한 .png 및 .pdf 비주얼 아트 제작 | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | 뛰어난 디자인 품질의 프로덕션급 프런트엔드 인터페이스 구축 | |
| **[brand-guidelines](./creative/brand-guidelines/)** | 공식 브랜드 색상과 타이포그래피 적용 | |
| **[theme-factory](./creative/theme-factory/)** | 10+ 프리셋 테마 또는 커스텀 테마 즉시 생성 | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | Slack에 최적화된 애니메이션 GIF 제작 | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | 궁극의 UI/UX 디자인 인텔리전스: 50+ 스타일, 97 색상 팔레트, 57 폰트 페어링 | `scripts` `references` |

</details>

<details>
<summary><strong>문서 스킬</strong> · 3</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | 문서 및 제안서 공동 작성 구조화 워크플로 | |
| **[internal-comms](./docs/internal-comms/)** | 내부 커뮤니케이션 작성: 상태 보고서, 뉴스레터, FAQ, 인시던트 보고서 | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | 이중 언어 GitHub 릴리스 문서 생성 (영어 + 중국어) | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Obsidian 지식 관리</strong> · 5</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | `/daily`, `/capture`, `/review` 명령 지원 스마트 노트 어시스턴트 | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | Obsidian Bases (.base 파일) 생성: 뷰, 필터, 수식, 요약 | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | Obsidian 플레이버 마크다운 완전 가이드 | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | 코드 프로젝트를 Obsidian 지식 베이스로 변환 | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | JSON Canvas 파일(.canvas) 생성: 노드, 엣지, 그룹, 플로차트, 마인드맵 | |

</details>

<details>
<summary><strong>개발 & 기술</strong> · 6</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[mcp-builder](./dev/mcp-builder/)** | 고품질 MCP(Model Context Protocol) 서버 제작 | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | Playwright를 사용한 로컬 웹 앱 테스트 | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | React, Tailwind, shadcn/ui를 사용한 복합 HTML 아티팩트 구축 | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | 효과적인 AI Agent 스킬 생성 가이드 | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | GitHub 저장소 생성 및 Vercel 배포 자동화 | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | Next.js에 다국어 지원 및 SEO 설정 추가 | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO & 성능</strong> · 2</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | Google 공식 SEO 가이드: 검색 최적화, 크롤링, 인덱싱 모범 사례 | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | PageSpeed/Lighthouse 접근성 오류 수정으로 SEO 최적화 | |

</details>

<details>
<summary><strong>계획 & 워크플로</strong> · 5</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[planning-with-files](./planning/planning-with-files/)** | Manus 스타일 파일 기반 계획: task_plan.md, findings.md, progress.md | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | 코딩 전 다단계 작업의 구조화 계획 작성 | |
| **[executing-plans](./planning/executing-plans/)** | 리뷰 체크포인트가 포함된 구현 계획 실행 | |
| **[brainstorming](./planning/brainstorming/)** | 구현 전 사용자 의도, 요구사항, 설계 탐색 | |
| **[chat-compactor](./planning/chat-compactor/)** | AI 에이전트의 세션 간 연속성을 위한 세션 요약 생성 | |

</details>

<details>
<summary><strong>디버깅 & 품질</strong> · 5</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[systematic-debugging](./quality/systematic-debugging/)** | 체계적 디버깅: 수정 전 근본 원인 분석 | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | TDD 워크플로: 테스트 먼저, 구현 나중에 | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | 완료 선언 전 작업 검증 | |
| **[receiving-code-review](./quality/receiving-code-review/)** | 코드 리뷰 피드백의 기술적 엄밀한 처리 | |
| **[requesting-code-review](./quality/requesting-code-review/)** | 완료된 작업에 대한 포괄적 코드 리뷰 요청 | `templates` |

</details>

<details>
<summary><strong>Agent 오케스트레이션</strong> · 4</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | 2+ 독립 작업을 병렬 서브에이전트에 디스패치 | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | 전문 서브에이전트로 계획 실행 | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | 대화에서 스킬을 찾고 사용하는 방법 확립 | |
| **[writing-skills](./agent/writing-skills/)** | 배포 전 스킬 생성, 편집, 검증 | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git & 개발 워크플로</strong> · 2</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | 기능 개발을 위한 격리된 git worktree 생성 | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | 완료 가이드: 병합, PR, 정리 옵션 | |

</details>

<details>
<summary><strong>통합 & 자동화</strong> · 5</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[notebooklm](./integration/notebooklm/)** | 브라우저 자동화를 통한 Google NotebookLM 쿼리 | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | Markdown 기사를 X(Twitter) Articles에 게시 | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | 프로젝트 간 Agents.md 등 파일 자동 동기화 | `scripts` |
| **[daily-news](./integration/daily-news/)** | 3단계 일일 뉴스 리포트 생성기: 메타데이터 수집→요약 생성→리포트 출력. 커스텀 소스 지원 | `scripts` `references` |
| **[web-access](./integration/web-access/)** | AI 에이전트에게 진정한 웹 브라우징 능력 부여: WebSearch→WebFetch→브라우저 CDP 모드 스마트 채널 선택 | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel 공식</strong> · 3</summary>

| 스킬 | 설명 | 포함 |
|------|------|------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | Vercel에 원클릭 배포, 인증 불필요 | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | Vercel 엔지니어링팀의 45가지 React/Next.js 성능 규칙 | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | 웹 인터페이스 가이드라인 준수를 위한 UI 코드 리뷰 | |

</details>

## 참고 자료

<details>
<summary><strong>공식 스킬 레퍼런스</strong></summary>

#### Anthropic (Claude)

| 스킬 | 설명 | 소스 |
|------|------|------|
| docx | Word 문서 생성/편집/분석, 변경 추적 지원 | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | 스프레드시트 조작: 수식, 차트, 데이터 변환 | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | 슬라이드 읽기/생성/조정 | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | PDF에서 텍스트, 테이블, 메타데이터 추출 | [anthropics/skills](https://github.com/anthropics/skills) |

#### HuggingFace

| 스킬 | 설명 | 소스 |
|------|------|------|
| hf_dataset_creator | 구조화된 훈련 데이터셋 생성용 프롬프트, 템플릿, 스크립트 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | 평가 작업 오케스트레이션, 보고서 생성, 메트릭 매핑 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | 가이드, 헬퍼 스크립트, 비용 추정기 포함 포괄적 훈련 스킬 | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | Hugging Face Hub에서 연구 논문 출판 및 관리 도구 | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>커뮤니티 스킬 & 컬렉션</strong></summary>

| 저장소 | 설명 |
|--------|------|
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 공식 컬렉션 |
| [openai/skills](https://github.com/openai/skills) | OpenAI Codex 공식 스킬 카탈로그 |
| [huggingface/skills](https://github.com/huggingface/skills) | HuggingFace 스킬 |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | 스킬 링크 & 리소스 큐레이션 목록 |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | npm 스타일 스킬 CLI |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+ 검증된 Claude 스킬 |

</details>

<details>
<summary><strong>IDE/Agent 설정</strong></summary>

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

| IDE | 기본 스킬 경로 | 심볼릭 링크 명령 |
|-----|--------------|----------------|
| **Cursor** | `~/.cursor/skills/` | `mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills` |
| **Claude Code** | `~/.claude/skills/` | `mkdir -p ~/.claude && ln -sf ~/.agents/skills ~/.claude/skills` |
| **GitHub Copilot** | `~/.copilot/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **Codex (OpenAI)** | `~/.codex/skills/` | `mkdir -p ~/.codex && ln -sf ~/.agents/skills ~/.codex/skills` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `mkdir -p ~/.codeium/windsurf && ln -sf ~/.agents/skills ~/.codeium/windsurf/skills` |

</details>

<details>
<summary><strong>공식 튜토리얼 & 가이드</strong></summary>

- [Claude에서 Skills 사용하기](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [커스텀 Skills 만들기](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Claude Code Skills 문서](https://code.claude.com/docs/en/skills)
- [Agent Skills에 대하여](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHub
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [MCP 공식 문서](https://modelcontextprotocol.io/)

</details>

<details>
<summary><strong>FAQ</strong></summary>

#### Agent Skills란 무엇인가요?

AI 어시스턴트에게 특정 작업 수행 방법을 가르치는 지시 파일입니다. 필요할 때만 로드되어 AI가 빠르고 집중력 있게 유지됩니다.

#### 이 컬렉션은 다른 스킬 컬렉션과 어떻게 다른가요?

대부분의 컬렉션은 **링크 디렉토리**입니다. 이 컬렉션은 스크립트, 템플릿, 레퍼런스 문서를 포함한 **47 완전한 스킬 구현**을 제공합니다.

#### Agent Skills와 파인튜닝의 차이점은?

파인튜닝은 AI의 사고를 영구적으로 변경합니다(비용이 많이 들고 업데이트가 어려움). Agent Skills는 단순한 지시 파일로, AI 자체를 변경하지 않고 언제든 업데이트, 교환, 공유할 수 있습니다.

#### Agent Skills와 MCP의 차이점은?

상호 보완적입니다:
- **Agent Skills** = AI에게 *방법*을 가르침 (워크플로, 모범 사례)
- **MCP** = AI가 *접근*하도록 도움 (API, 데이터베이스, 외부 도구)

#### 여러 IDE에서 동시에 사용할 수 있나요?

네! `install.sh` 스크립트를 사용하면 모든 IDE에 동시에 스킬을 설정할 수 있습니다.

</details>

<details>
<summary><strong>참고 자료</strong></summary>

- [Anthropic: Claude에서 Skills 사용하기](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Claude Code Skills 문서](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: Agent Skills에 대하여](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Model Context Protocol 문서](https://modelcontextprotocol.io/)

</details>

## 정돈을 유지하는 방법

CI가 모든 `SKILL.md`의 이름과 설명을 확인하고, [카탈로그](./CATALOG.md)에 없는 스킬이 있으면 실패합니다.

<details>
<summary><strong>기여하기</strong></summary>

기여를 환영합니다! **[CONTRIBUTING.md](CONTRIBUTING.md)**에서 전체 가이드라인을 확인하세요.

</details>

## 출처와 라이선스

각 스킬에는 원저자의 라이선스가 적용됩니다. 자세한 내용은 [영어 문서](./README.md#sources-and-licenses)를 참고하세요. `docx`, `pdf`, `pptx`, `xlsx`는 라이선스 제한으로 포함하지 않았으며 [anthropics/skills](https://github.com/anthropics/skills)에서 받을 수 있습니다.

MIT: `skillctl`, `install.sh`, `CATALOG.md`. [LICENSE](LICENSE)
