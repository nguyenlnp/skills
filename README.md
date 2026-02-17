# Curated GitHub Repos for Claude Code / Agent Skills

A curated directory of GitHub repositories dedicated to Skills for Claude Code (and compatible agents). Ratings reflect GitHub stars as of February 2026.

---

## Official

| Repository | Stars | Description |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | ~71k | Anthropic's official Agent Skills repo. The canonical source for the SKILL.md spec, templates, and first-party skills (pdf, docx, pptx, xlsx, algorithmic-art, canvas-design, skill-creator, frontend-design, etc.). |

---

## Frameworks & Methodologies

| Repository | Stars | Description | Use Cases |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | ~53k | A complete agentic skills framework & software dev methodology by Jesse Vincent. Emphasizes brainstorming-first, TDD, YAGNI, and autonomous multi-hour agent sessions. | Spec-driven development, brainstorming, plan writing, plan execution, systematic debugging, verification before completion. Installs via Claude Code plugin system. |
| [levnikolaevich/claude-code-skills](https://github.com/levnikolaevich/claude-code-skills) | — | 102 production-ready skills automating the full Agile lifecycle: bootstrap → docs → epic/story decomposition → task execution → quality gates. Multi-model review (Codex, Gemini, Opus fallback). | Agile project management, automated code review pipelines, 28 audit skills (security, DRY/KISS/YAGNI, dependency CVEs, test quality). Pipeline: ln-700 → ln-100 → ln-200 → ln-400 → ln-500. |

---

## All-in-One Collections

| Repository | Stars | Description | Use Cases |
|---|---|---|---|
| [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | ~36k | Complete config collection from an Anthropic hackathon winner. 13 agents, 37 skills, 31 commands, hooks, rules, MCPs. Includes AgentShield security scanner (912 tests, 98% coverage). | Full dev workflow, security scanning, git-history-to-skills generation (`ecc.tools`), Opus deep analysis (red-team/blue-team/auditor pipeline). |
| [qdhenry/Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite) | ~860 | 148+ slash commands, 54 AI agents, and Skills organized by namespace (`/dev`, `/test`, `/security`, `/deploy`, `/performance`). | Code review, test generation, security auditing, bundle optimization, mutation testing, architecture analysis, GitHub-Linear sync. |
| [vincenthopf/My-Claude-Code](https://github.com/vincenthopf/My-Claude-Code) | — | Personal daily-driver collection of commands, files, and workflows. Practical and opinionated. | Real-world daily development workflows. |

---

## Awesome Lists & Directories

| Repository | Stars | Description | Highlights |
|---|---|---|---|
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | ~22k | The largest curated list covering skills, hooks, slash-commands, agent orchestrators, apps, and plugins. | Companion lists for [subagents](https://github.com/hesreallyhim/a-list-of-claude-code-agents) and [output styles](https://github.com/hesreallyhim/awesome-claude-code-output-styles-that-i-really-like). Visual directory at [awesomeclaude.ai](https://awesomeclaude.ai/awesome-claude-code). |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | ~35k | Practical skills for Claude.ai, Code, and API. Includes Composio integrations (500+ apps), LangSmith observability, and Playwright automation. | Document processing, AWS CDK, browser testing, 500+ app integrations (email, Slack, Linear, etc.). |
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | ~3.8k | Focused curation with strong FAQs and efficiency notes (~100 tokens metadata scan, <5k tokens per skill load). | Good starting point; links to obra/superpowers and other core resources. |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | ~7.1k | 300+ skills from official dev teams (Anthropic, Google Labs, Vercel, Stripe, Cloudflare, Trail of Bits, Sentry, Expo, Hugging Face) and community. Cross-agent compatible. | Works with Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf, OpenCode, Antigravity. Most contributed community repo. |
| [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) | — | Organized by category: Document, Dev & Code, Data & Analysis, Scientific, Writing, Security & Web Testing, Utility. | Features `claude-starter` (40 auto-activating skills, TOON format for 30-60% token savings). |
| [karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills) | — | 50+ verified skills with quick-start guide. | Good onboarding resource; links to obra/superpowers for instant setup. |
| [jqueryscript/awesome-claude-code](https://github.com/jqueryscript/awesome-claude-code) | — | Tools, skills, plugins, integrations, extensions, and frameworks directory with star ratings per entry. | Useful for comparing popularity across individual tools. |

---

## Starter Kits & Tooling

| Repository | Stars | Description | Use Cases |
|---|---|---|---|
| [angakh/claude-skills-starter](https://github.com/angakh/claude-skills-starter) | — | Fork-and-customize template with 12 essential slash commands. Dual-file architecture (markdown + bash scripts). | Quick onboarding, learning the skills format, customizable starter pack. |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | — | Real-world skill collection including subagents and custom commands. | Practical examples for building your own skills. |
| [alirezarezvani/claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) | — | Toolkit for building and deploying production-ready skills, agents, and commands at scale. Generates structured templates automatically. | Skill authoring, template generation, workflow automation at scale. |
| [wshobson/commands](https://github.com/wshobson/commands) | — | Production-ready slash commands with multi-agent orchestration. | Intelligent automation, development workflow orchestration. |

---

## Slash Command Collections

| Repository | Stars | Description | Use Cases |
|---|---|---|---|
| [danielrosehill/Claude-Slash-Commands](https://github.com/danielrosehill/Claude-Slash-Commands) | — | Personal slash command library. | Reference for writing your own commands. |
| [iannuttall/claude-sessions](https://github.com/iannuttall/claude-sessions) | — | Session tracking and documentation commands. | Dev session logging, context preservation across sessions. |

---

## Ecosystem: Superpowers Family

The [obra/superpowers](https://github.com/obra/superpowers) project has a full ecosystem of companion repos:

| Repository | Description |
|---|---|
| [obra/superpowers-skills](https://github.com/obra/superpowers-skills) | Community-editable skills for the superpowers plugin. |
| [obra/superpowers-marketplace](https://github.com/obra/superpowers-marketplace) | Curated plugin marketplace for Claude Code. |
| [obra/superpowers-lab](https://github.com/obra/superpowers-lab) | Experimental skills under active development. |
| [obra/superpowers-developing-for-claude-code](https://github.com/obra/superpowers-developing-for-claude-code) | Streamlined workflows for creating Claude Code plugins. |

---

## Marketplaces & Web Directories

| Platform | Link | Description |
|---|---|---|
| **SkillsMP** | [skillsmp.com](https://skillsmp.com) | 200k+ agent skills. Search, filter by category, quality indicators. Compatible with Claude Code, Codex CLI, ChatGPT. Independent community project. |
| **SkillHub** | [skillhub.club](https://www.skillhub.club/) | 7k+ AI-evaluated skills scored on Practicality, Clarity, Automation, Quality, and Impact. Compatible with Claude Code, Codex CLI, Gemini CLI, OpenCode. |
| **Awesome Claude** | [awesomeclaude.ai](https://awesomeclaude.ai/) | Visual directory for browsing awesome-claude-skills and awesome-claude-code collections. |
| **MCP Market** | [mcpmarket.com/tools/skills](https://mcpmarket.com/tools/skills) | Agent skills directory for Claude, ChatGPT & Codex. |

---

## Cross-Agent Compatibility Note

Since December 2025, the `SKILL.md` format is an open standard adopted by both Anthropic (Claude Code) and OpenAI (Codex CLI, ChatGPT). Skills from any of these repositories generally work across:

- **Claude Code** — `~/.claude/skills/` (personal) or `.claude/skills/` (project)
- **OpenAI Codex CLI** — `~/.codex/skills/`
- **Gemini CLI, Cursor, GitHub Copilot, Windsurf, OpenCode, Antigravity** — via the same SKILL.md standard

---

## How to Get Started

1. **Quickest path**: Install obra/superpowers via the plugin system:
   ```
   /plugin marketplace add obra/superpowers-marketplace
   /plugin install superpowers@superpowers-marketplace
   ```

2. **Browse & pick**: Visit [skillsmp.com](https://skillsmp.com) or [awesomeclaude.ai](https://awesomeclaude.ai) to find skills by category.

3. **Roll your own**: Use the [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) from `anthropics/skills` or the [claude-code-skill-factory](https://github.com/alirezarezvani/claude-code-skill-factory) to generate new skills from templates.