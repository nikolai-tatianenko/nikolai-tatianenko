<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f172a,100:6366f1&text=Nikolai%20Tatianenko&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Engineering%20Leader%20%C2%B7%20Hands-on%20Architect%20%C2%B7%20AI-Driven%20Engineering%20Transformation&descAlignY=58&descSize=18" alt="header" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&pause=1200&color=6366F1&center=true&vCenter=true&width=620&lines=Engineering+Leader+%7C+Hands-on+Architect;AI+Adoption+%26+Engineering+Transformation;Multi-agent+systems%2C+RAG%2C+MCP;18%2B+years%2C+12%2B+in+engineering+leadership" alt="Typing SVG" /></a>

📍 San Diego &nbsp;·&nbsp; [LinkedIn](#)

</div>

---

### 🚀 Featured projects

#### 🚦 QualityGate

**[QualityGate](https://github.com/nikolai-tatianenko/quality-gates)** runs the checks a project already has (lint, types, tests, Lighthouse, scanners) and turns them into **one PASS / BLOCK decision** with findings you can act on and evidence you can inspect. The same declared checks run locally, in Git hooks, in CI and from an AI coding agent over MCP, so a person and an agent get the same verdict.

**Why I built it:** lint, tests and scanners are scattered across scripts, CI jobs and agent prompts, and a green pipeline can hide a tool that crashed, timed out or never ran. QualityGate makes failures explicit: a broken tool, a missing report or a timeout can never turn into a pass.

| | |
|---|---|
| 🔌 **Interfaces** | CLI · MCP server for agents (Claude Code demo included) · React dashboard · static HTML report |
| 🧩 **Plugins** | Command gates, report parsers (JUnit, NUnit, Playwright, ESLint, axe-core, Unity) and ecosystem detectors for Node, Python, Unity, Playwright and Maestro |
| ⚙️ **Setup** | `qualitygate setup` reads a repo (including pnpm monorepos) and proposes gates; slow or browser-bound ones are listed as "found but not enabled" |
| ⚡ **Speed** | Parallel gates with dependencies, `--only`, `--changed` and an input-hash cache |
| 🛡️ **Trust** | Exit-code contract (PASS, BLOCK, error, timeout, interrupted), a step registry that says how many checks actually ran, read-only shared dashboards, a documented threat model |
| 🔁 **CI** | GitHub, GitLab and Bitbucket templates, commit status, sticky PR comment, Slack alerts, SARIF export for code scanning |
| ✅ **Quality** | TypeScript strict · ~200 tests · 100% line coverage · tried on a real pnpm monorepo with Vitest and Playwright |

**Check → read the cause → fix → check again.** In progress: run history and trends, dependency and secret scanner parsers, a live terminal view, plugin signing; desktop (Tauri) and Chrome extension clients are planned. MIT licensed.

[Repository](https://github.com/nikolai-tatianenko/quality-gates) · [Quickstart](https://github.com/nikolai-tatianenko/quality-gates#try-it-locally) · [Roadmap](https://github.com/nikolai-tatianenko/quality-gates/blob/main/docs/QUALITYGATE_DETAILED_ROADMAP.md)

#### 🧵 Context Loom (AI Plugin Toolkit)

**[Context Loom](https://github.com/nikolai-tatianenko/ai-plugin-toolkit)** is a local-first CLI and TypeScript toolkit that gives AI-assisted projects a memory you can check. It turns conversations and project docs into facts, decisions and requirements, each linked to the exact quote it came from, and connects delivery checklists to evidence from the current build. You see what is known, what is still open and what is actually verified.

**Why I built it:** when you build with AI assistants, the important decisions live in chats and decay fast. Two weeks later nobody knows if "use PostgreSQL" was a decision or one assistant's suggestion, and a closed ticket or an emulator run gets reported as "release ready". Loom keeps proposals and decisions apart, and a requirement passes only with real evidence for the current build.

| | |
|---|---|
| 🧠 **Memory** | Facts and decisions linked to the exact source quote; invented sources or quotes are rejected; proposal vs decision; corrections keep history; `loom forget` removes everything derived from a source |
| 🎯 **Context** | Bounded, project-scoped context for people and agents (`--max-chars`), never crosses projects; MCP interface for coding agents |
| ✅ **Acceptance** | Topic packs (mobile, web, open source, AI feature) become criteria; evidence from manual checks, JUnit, CI and review; emulator evidence never passes a physical-device criterion; a new build makes old passes stale; waivers show as waived, never as passed |
| 🔁 **Task sync** | Beads and Task Master adapters; `preview` writes nothing, `sync` is idempotent and crash-safe, remote edits are kept |
| 🔀 **Model routing** | Policy router for Claude and Ollama: restricted projects never reach remote providers, hard timeouts, budget checks, fully local mode |
| 🧩 **Architecture** | pnpm monorepo of ~20 packages (core, memory, retrieval, router, acceptance, task-sync, SQLite storage, MCP interface), every guarantee mapped to a test |

**Ingest → extract with quotes → decide → verify with evidence.** Status: 0.4.0 release candidate, feature-complete; next are real runs against Beads, Task Master and live models. MIT licensed.

[Repository](https://github.com/nikolai-tatianenko/ai-plugin-toolkit) · [Quickstart](https://github.com/nikolai-tatianenko/ai-plugin-toolkit/blob/main/docs/quickstart.md) · [Is it ready?](https://github.com/nikolai-tatianenko/ai-plugin-toolkit#is-it-ready)

#### ⚡ Realtime examples

**[Realtime examples](https://github.com/nikolai-tatianenko/realtime-examples)** is a multi-user whiteboard and document where conflicts are handled and shown, not hidden, plus a collaborative table and chat, in one Nx monorepo: typed WebSocket contracts, Node servers, Vite and Next.js clients, and end-to-end tests that drive several real browsers at once.

**Why I built it:** "many writers, one state" is the core problem of every collaborative app, and most demos hide the hard part. Here the same problem is solved three ways on purpose (CRDT, last-write-wins, validate-and-broadcast), and each trade-off is pinned by a test and written down in an ADR. When someone has to lose, the user is told.

| | |
|---|---|
| 🔀 **Patterns** | CRDT with Yjs (document, whiteboard) · server-ordered last-write-wins (table) · validate, store, broadcast over Socket.IO (chat) |
| 👥 **Collaboration UX** | Live locks with the editor's name, "someone deleted a shape you were editing" with Restore, offline edits merge on reconnect, undo reverts only your own changes |
| 🛡️ **Server safety** | zod contracts checked on every inbound frame, size and count caps, origin allow-lists, crash-safe snapshots |
| 🧪 **Testing** | 764 unit and integration tests in 12 Nx projects, servers tested over real sockets · 31 Playwright tests with 2–3 real browser windows · coverage thresholds fail the build |
| ♿ **Accessibility** | axe in light and dark mode, keyboard selection, 3:1 contrast test for every shape and guest colour |
| ⚙️ **Tooling** | Nx affected + local cache, module boundaries enforced by lint, one `pnpm verify`, commitlint, dependency age policy, ADRs with a "cost / revisit when" column |

**Next.js 16 · Vite 8 · React 19 · Tiptap · Yjs · Socket.IO · Playwright.** A hub app shows which demos are live and opens one demo in 2–4 windows side by side. A 91-row resolution log records each problem, the fix and the test that stops it coming back. Not done yet: a measured load test with 2,000 shapes, follow mode.

[Repository](https://github.com/nikolai-tatianenko/realtime-examples) · [Try it in two minutes](https://github.com/nikolai-tatianenko/realtime-examples#try-it-in-two-minutes) · [What is not done](https://github.com/nikolai-tatianenko/realtime-examples#what-is-not-done)

---

### 👋 About

Engineering leader with 18+ years in software engineering and 12+ in leadership. I combine enterprise engineering foundations with startup speed and ownership, and I stay hands-on as an architect.

- 🏗️ **Architect:** modular TypeScript monorepos, microservices and microfrontends, design systems, provider-independent AI platforms
- 🤖 **AI adoption:** tool evaluation and rollout, hands-on training, workflow redesign, AI engineering standards and safeguards
- 🧠 **Agentic systems:** multi-agent orchestration, RAG, MCP, internal developer plugins, observability and evals for AI
- 👥 **Leadership:** engineering strategy, hiring, coaching technical leads, growing engineers into leaders, delivery and production reliability
- ⚙️ **Engineering practice:** CI/CD, automated testing, developer experience, reusable platform foundations

---

### 🧰 Tech stack

<div align="center">

**Languages**<br>
<img src="https://skillicons.dev/icons?i=ts,js,python,c,cs,html,css&perline=7" /><br><br>
**Frontend & Build**<br>
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,webpack,tailwind,graphql,apollo&perline=7" /><br><br>
**Mobile**<br>
<img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white" />
<img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" /><br>
<img src="https://skillicons.dev/icons?i=swift,kotlin,androidstudio&perline=3" /><br><br>
**Desktop & Games**<br>
<img src="https://skillicons.dev/icons?i=electron,tauri,unity,cs&perline=4" /><br><br>
**Backend & Data**<br>
<img src="https://skillicons.dev/icons?i=nodejs,nestjs,postgres,sqlite,mongodb,redis&perline=6" /><br><br>
**Cloud & DevOps**<br>
<img src="https://skillicons.dev/icons?i=aws,gcp,docker,kubernetes,terraform,githubactions,gitlab,git,github&perline=9" /><br><br>
**AI Platforms & Models**<br>
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white" />
<img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /><br><br>
**AI & Tooling**<br>
<img src="https://skillicons.dev/icons?i=tensorflow,figma,vercel&perline=3" />

</div>

---

### 📦 Open source

| Repo | Stack |
|---|---|
| [Quality Gates](https://github.com/nikolai-tatianenko/quality-gates) | TypeScript · Node.js · CLI · MCP · React · CI/CD |
| [ai-plugin-toolkit](https://github.com/nikolai-tatianenko/ai-plugin-toolkit) | TypeScript · CLI · MCP · SQLite · Claude · Ollama |
| [microfrontends-examples](https://github.com/nikolai-tatianenko/microfrontends-examples) | Microfrontends |
| [realtime-examples](https://github.com/nikolai-tatianenko/realtime-examples) | Nx · WebSockets · Yjs · Socket.IO · Next.js · Playwright
| [nosql_presentation](https://github.com/nikolai-tatianenko/nosql_presentation) | NoSQL |

---

<div align="center">


<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:6366f1,100:0f172a&section=footer" />

</div>
