<p align="center">
  <img src="./assets/readme-cover.webp" alt="Agent Skills Hunter: a ring of blue keys with one in coral" width="100%">
</p>

# Agent Skills Hunter

[English](./README.md) · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md) · **Español**

**47 skills para agentes en un solo repositorio. Activa o desactiva cada uno, por IDE.**

La mayoría de las listas de skills son listas de enlaces. Aquí están los skills mismos: 47 carpetas con su `SKILL.md`, scripts y referencias, y una pequeña CLI que las conecta con diez agentes de programación.

<p align="center">
  <img src="./assets/figure-periodic-table-es.svg" alt="Tabla periódica de los 47 skills en 11 grupos: diseño 7, código 6, planes 5, calidad 5, Obsidian 5, conexión 5, agentes 4, textos 3, Vercel 3, Git 2 y SEO 2. Trece incluyen una carpeta de scripts." width="100%">
</p>

## Activa solo lo que necesitas

Un skill que no usas es una descripción más que el agente tiene que leer. `skillctl` empieza con todo conectado y te deja quitar skills en cada IDE.

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
cd ~/.agents/skills

./skillctl setup cursor
./skillctl disable cursor canvas-design
./skillctl search testing
./skillctl update
```

Después, `status` muestra cuántos siguen activos:

```text
$ ./skillctl status cursor

Skill Status by IDE

  cursor          46 / 47 enabled
```

Los skills se enlazan, no se copian: un solo `update` actualiza todos los IDE y cada uno conserva su selección.

Compatible con la CLI: Amp, Antigravity, Claude Code, Codex, Copilot, Cursor, Gemini CLI, iFlow, OpenCode y Windsurf.

<details>
<summary>Otras formas de instalar</summary>

```bash
# interactive
./install.sh

# by hand, one IDE
mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills
```

</details>

## Empieza por tu situación

| Tienes | Usa | Qué hace |
|---|---|---|
| Un error que no sabes explicar | [`systematic-debugging`](./quality/systematic-debugging/) | busca la causa raíz antes de tocar el código |
| Una función grande y aún difusa | [`brainstorming`](./planning/brainstorming/) | aclara primero la intención y el diseño |
| Trabajo que no cabe en una sesión | [`planning-with-files`](./planning/planning-with-files/) | guarda el plan, los hallazgos y el avance en archivos |
| Un agente que dice "listo" demasiado pronto | [`verification-before-completion`](./quality/verification-before-completion/) | pide pruebas antes de la afirmación |
| Una API que tu agente debe usar | [`mcp-builder`](./dev/mcp-builder/) | construye un servidor MCP |
| Una interfaz que parece genérica | [`frontend-design`](./creative/frontend-design/) | elige una dirección visual clara |

## Los 47 skills

Abre un grupo para ver cada skill y lo que incluye.

<details>
<summary><strong>Creativo y Diseño</strong> · 7</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[algorithmic-art](./creative/algorithmic-art/)** | Crear arte generativo usando p5.js | `scripts` `templates` |
| **[canvas-design](./creative/canvas-design/)** | Crear arte visual hermoso en .png y .pdf | `fonts` |
| **[frontend-design](./creative/frontend-design/)** | Construir interfaces frontend de nivel producción | |
| **[brand-guidelines](./creative/brand-guidelines/)** | Aplicar colores y tipografía oficial de marca | |
| **[theme-factory](./creative/theme-factory/)** | 10+ temas preestablecidos o temas personalizados al instante | `templates` |
| **[slack-gif-creator](./creative/slack-gif-creator/)** | Crear GIFs animados optimizados para Slack | `scripts` |
| **[ui-ux-pro-max](./creative/ui-ux-pro-max/)** | Inteligencia UI/UX definitiva: 50+ estilos, 97 paletas, 57 combinaciones de fuentes | `scripts` `references` |

</details>

<details>
<summary><strong>Skills de Documentos</strong> · 3</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[doc-coauthoring](./docs/doc-coauthoring/)** | Flujo de trabajo estructurado para coautoría de documentos | |
| **[internal-comms](./docs/internal-comms/)** | Comunicaciones internas: reportes, newsletters, FAQ, incidentes | `templates` |
| **[github-release-assistant](./docs/github-release-assistant/)** | Documentación de releases bilingüe (inglés + chino) | `scripts` `templates` `references` |

</details>

<details>
<summary><strong>Gestión de Conocimiento Obsidian</strong> · 5</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[obsidian-helper](./obsidian/obsidian-helper/)** | Asistente de notas inteligente con comandos `/daily`, `/capture`, `/review` | `scripts` `references` |
| **[obsidian-bases](./obsidian/obsidian-bases/)** | Crear Obsidian Bases (.base) con vistas, filtros, fórmulas | |
| **[obsidian-markdown](./obsidian/obsidian-markdown/)** | Guía completa de Obsidian Flavored Markdown | |
| **[project-to-obsidian](./obsidian/project-to-obsidian/)** | Convertir proyectos de código en bases de conocimiento Obsidian | `scripts` `templates` |
| **[json-canvas](./obsidian/json-canvas/)** | Crear archivos JSON Canvas (.canvas) | |

</details>

<details>
<summary><strong>Desarrollo y Técnico</strong> · 6</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[mcp-builder](./dev/mcp-builder/)** | Crear servidores MCP de alta calidad | `scripts` `templates` |
| **[webapp-testing](./dev/webapp-testing/)** | Probar aplicaciones web locales con Playwright | `scripts` |
| **[web-artifacts-builder](./dev/web-artifacts-builder/)** | Construir artefactos HTML con React, Tailwind, shadcn/ui | `scripts` |
| **[skill-creator](./dev/skill-creator/)** | Guía para crear skills efectivos de AI Agent | `scripts` `templates` |
| **[deploying-to-production](./dev/deploying-to-production/)** | Automatizar creación de repos GitHub y deploy en Vercel | |
| **[internationalizing-websites](./dev/internationalizing-websites/)** | Agregar soporte multiidioma a Next.js con configuración SEO | `scripts` `templates` |

</details>

<details>
<summary><strong>SEO y Rendimiento</strong> · 2</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[google-official-seo-guide](./seo/google-official-seo-guide/)** | Guía SEO oficial de Google | `references` |
| **[web-performance-seo](./seo/web-performance-seo/)** | Corregir errores de accesibilidad PageSpeed/Lighthouse | |

</details>

<details>
<summary><strong>Planificación y Flujo de Trabajo</strong> · 5</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[planning-with-files](./planning/planning-with-files/)** | Planificación basada en archivos estilo Manus | `scripts` `templates` |
| **[writing-plans](./planning/writing-plans/)** | Crear planes estructurados antes de codificar | |
| **[executing-plans](./planning/executing-plans/)** | Ejecutar planes con puntos de revisión | |
| **[brainstorming](./planning/brainstorming/)** | Explorar intención, requisitos y diseño antes de implementar | |
| **[chat-compactor](./planning/chat-compactor/)** | Generar resúmenes de sesión para continuidad del agente | |

</details>

<details>
<summary><strong>Depuración y Calidad</strong> · 5</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[systematic-debugging](./quality/systematic-debugging/)** | Depuración sistemática: análisis de causa raíz primero | `scripts` `references` |
| **[test-driven-development](./quality/test-driven-development/)** | Flujo TDD: pruebas primero, implementación después | `templates` |
| **[verification-before-completion](./quality/verification-before-completion/)** | Verificar antes de declarar completado | |
| **[receiving-code-review](./quality/receiving-code-review/)** | Manejar feedback de code review con rigor técnico | |
| **[requesting-code-review](./quality/requesting-code-review/)** | Solicitar revisiones de código exhaustivas | `templates` |

</details>

<details>
<summary><strong>Orquestación de Agentes</strong> · 4</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[dispatching-parallel-agents](./agent/dispatching-parallel-agents/)** | Despachar 2+ tareas independientes a subagentes paralelos | |
| **[subagent-driven-development](./agent/subagent-driven-development/)** | Ejecutar planes con subagentes especializados | `scripts` `templates` |
| **[using-superpowers](./agent/using-superpowers/)** | Establecer cómo encontrar y usar skills en conversaciones | |
| **[writing-skills](./agent/writing-skills/)** | Crear, editar y verificar skills antes del despliegue | `scripts` `templates` `examples` |

</details>

<details>
<summary><strong>Git y Flujo de Desarrollo</strong> · 2</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[using-git-worktrees](./git-workflow/using-git-worktrees/)** | Crear worktrees git aislados para desarrollo | |
| **[finishing-a-development-branch](./git-workflow/finishing-a-development-branch/)** | Guía de completado: merge, PR, o limpieza | |

</details>

<details>
<summary><strong>Integración y Automatización</strong> · 5</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[notebooklm](./integration/notebooklm/)** | Consultar Google NotebookLM mediante automatización del navegador | `scripts` |
| **[x-article-publisher](./integration/x-article-publisher/)** | Publicar artículos Markdown en X (Twitter) Articles | `scripts` |
| **[doc-sync-tool](./integration/doc-sync-tool/)** | Sincronizar automáticamente archivos entre proyectos | `scripts` |
| **[daily-news](./integration/daily-news/)** | Generador de informes diarios en tres fases: obtener metadatos, generar resúmenes, producir informes. Fuentes personalizables | `scripts` `references` |
| **[web-access](./integration/web-access/)** | Permitir a agentes IA navegar la web: selección inteligente de canal WebSearch→WebFetch→navegador CDP | `scripts` `references` |

</details>

<details>
<summary><strong>Vercel Oficial</strong> · 3</summary>

| Skill | Descripción | Incluye |
|-------|-------------|---------|
| **[vercel-deploy](./vercel/vercel-deploy/)** | Deploy un clic a Vercel, sin autenticación necesaria | `scripts` |
| **[vercel-react-best-practices](./vercel/vercel-react-best-practices/)** | 45 reglas de rendimiento React/Next.js del equipo de Vercel | `rules` |
| **[vercel-web-design-guidelines](./vercel/vercel-web-design-guidelines/)** | Revisión de UI para cumplimiento de Directrices de Interfaz Web | |

</details>

## Referencia

<details>
<summary><strong>Referencias oficiales de Skills</strong></summary>

#### Anthropic (Claude)

| Skill | Descripción | Fuente |
|-------|-------------|--------|
| docx | Crear, editar, analizar documentos Word | [anthropics/skills](https://github.com/anthropics/skills) |
| xlsx | Manipulación de hojas de cálculo | [anthropics/skills](https://github.com/anthropics/skills) |
| pptx | Leer, generar y ajustar presentaciones | [anthropics/skills](https://github.com/anthropics/skills) |
| pdf | Extraer texto, tablas, metadatos de PDFs | [anthropics/skills](https://github.com/anthropics/skills) |

#### HuggingFace

| Skill | Descripción | Fuente |
|-------|-------------|--------|
| hf_dataset_creator | Prompts, plantillas y scripts para crear datasets de entrenamiento | [huggingface/skills](https://github.com/huggingface/skills) |
| hf_model_evaluation | Orquestación de evaluación, generación de reportes | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-llm-trainer | Skill de entrenamiento integral con estimadores de costos | [huggingface/skills](https://github.com/huggingface/skills) |
| hf-paper-publisher | Herramientas para publicar papers en Hugging Face Hub | [huggingface/skills](https://github.com/huggingface/skills) |

</details>

<details>
<summary><strong>Skills y colecciones de la comunidad</strong></summary>

| Repositorio | Descripción |
|-------------|-------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Colección oficial de Anthropic |
| [openai/skills](https://github.com/openai/skills) | Catálogo oficial de skills Codex |
| [huggingface/skills](https://github.com/huggingface/skills) | Skills de HuggingFace |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | Lista curada de enlaces de skills |
| [dmgrok/agent_skills_directory](https://github.com/dmgrok/agent_skills_directory) | CLI estilo npm para skills |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | 50+ skills verificados para Claude |

</details>

<details>
<summary><strong>Configuración IDE/Agent</strong></summary>

```bash
git clone https://github.com/MavCui/Agent-Skills-Hunter.git ~/.agents/skills
```

| IDE | Ruta de Skills | Comando Symlink |
|-----|---------------|-----------------|
| **Cursor** | `~/.cursor/skills/` | `mkdir -p ~/.cursor && ln -sf ~/.agents/skills ~/.cursor/skills` |
| **Claude Code** | `~/.claude/skills/` | `mkdir -p ~/.claude && ln -sf ~/.agents/skills ~/.claude/skills` |
| **GitHub Copilot** | `~/.copilot/skills/` | `mkdir -p ~/.copilot && ln -sf ~/.agents/skills ~/.copilot/skills` |
| **Codex (OpenAI)** | `~/.codex/skills/` | `mkdir -p ~/.codex && ln -sf ~/.agents/skills ~/.codex/skills` |
| **Windsurf** | `~/.codeium/windsurf/skills/` | `mkdir -p ~/.codeium/windsurf && ln -sf ~/.agents/skills ~/.codeium/windsurf/skills` |

</details>

<details>
<summary><strong>Tutoriales y guías oficiales</strong></summary>

- [Usar Skills en Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Crear Skills personalizados](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Documentación Claude Code Skills](https://code.claude.com/docs/en/skills)
- [Sobre Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills) — GitHub
- [VS Code Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [Documentación MCP](https://modelcontextprotocol.io/)

</details>

<details>
<summary><strong>FAQ</strong></summary>

#### ¿Qué son los Agent Skills?

Son archivos de instrucciones que enseñan a asistentes de IA cómo realizar tareas específicas. Se cargan solo cuando se necesitan, manteniendo la IA rápida y enfocada.

#### ¿Cómo se diferencia esta colección de otras?

La mayoría son **directorios de enlaces**. Esta colección contiene **47 implementaciones completas** con scripts, plantillas y documentación de referencia.

#### ¿Cuál es la diferencia entre Agent Skills y fine-tuning?

El fine-tuning cambia permanentemente cómo piensa una IA (costoso y difícil de actualizar). Los Agent Skills son archivos de instrucciones que puedes actualizar, intercambiar o compartir sin modificar la IA.

#### ¿Cuál es la diferencia entre Agent Skills y MCP?

Son complementarios:
- **Agent Skills** = enseñan a la IA *cómo* hacer algo (flujos de trabajo, mejores prácticas)
- **MCP** = ayudan a la IA a *acceder* a cosas (APIs, bases de datos, herramientas externas)

#### ¿Puedo usarlos en varios IDEs simultáneamente?

¡Sí! Usa el script `install.sh` para configurar skills en todos tus IDEs a la vez.

</details>

<details>
<summary><strong>Referencias</strong></summary>

- [Anthropic: Usar Skills en Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [GitHub Copilot: Agent Skills](https://docs.github.com/copilot/concepts/agents/about-agent-skills)
- [OpenAI Codex Skills](https://developers.openai.com/codex/skills)
- [Model Context Protocol](https://modelcontextprotocol.io/)

</details>

## Cómo se mantiene en orden

La CI lee cada `SKILL.md`, comprueba su nombre y descripción, y falla si un skill no aparece en el [catálogo](./CATALOG.md).

<details>
<summary><strong>Contribuir</strong></summary>

¡Las contribuciones son bienvenidas! Consulta **[CONTRIBUTING.md](CONTRIBUTING.md)** para las directrices completas.

</details>

## Fuentes y licencias

Cada skill conserva la licencia de su autor original; consulta la [versión en inglés](./README.md#sources-and-licenses). `docx`, `pdf`, `pptx` y `xlsx` no se incluyen por restricciones de licencia. Puedes obtenerlas en [anthropics/skills](https://github.com/anthropics/skills).

MIT: `skillctl`, `install.sh`, `CATALOG.md`. [LICENSE](LICENSE)
