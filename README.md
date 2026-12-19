<h3 align="center">Hi there 👋 I'm CCJ</h3>

<p align="center">
  AI Agent Engineer · Xiamen, China · <a href="mailto:2503693261@qq.com">2503693261@qq.com</a> · <a href="./README.zh-CN.md">中文</a>
</p>

---

- 🏗️ **Focus areas** — intent routing & capability gating, tool contracts & version governance, end-to-end observability, evaluation loops & release gating
- 🧩 **Agent harness** — agent loop, tool use, context engineering, skills and the MCP ecosystem; Claude Code / Codex are my daily drivers
- 🔍 **What I work on** — post-deployment behavioral stability: verifiable regression under model / prompt / tool / context change
- 🌱 **[AgentRig](https://github.com/ChenCJ-io/agentrig)** — MCP-native infrastructure for agent regression evaluation and release gating
- 🔌 **[Codex Capacity Guard](https://github.com/ChenCJ-io/codex-capacity-guard)** — resumes after a capacity error in the same conversation with the same model, never falling back to another one
- 🛡️ **[ModelTrace Guard Autoswitch](https://github.com/ChenCJ-io/modeltrace-guard-autoswitch)** — Codex plugin that fingerprints the backing model behind CCSwitch routes, pauses on mismatch, and switches the same session only with consent

---

#### 🌱 Open source

<!-- oss-intro:start -->
**34 merged upstream PRs**, clustered around contract defense, execution reliability, correlatable observability, and incremental-data consistency.
<!-- oss-intro:end -->

<!-- oss-table:start -->
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** · 105k★ · **4 merged**<br><sub>worktree restore before queued sends · idempotent steer replay after turn completion · MCP retry contract</sub>
- **[elie222/rakazo](https://github.com/elie222/rakazo)** · 12k★ · **9 merged**<br><sub>sandboxless tool & prompt gating · OpenRouter custom-model context defaults · in-place chart deduplication</sub>
- **[modelscope/evalscope](https://github.com/modelscope/evalscope)** · 3.8k★ · **7 merged**<br><sub>tool-call argument schema validation · sandbox stdin isolation · failures recorded on the agent trace</sub>
- **[latitude-dev/latitude-llm](https://github.com/latitude-dev/latitude-llm)** · 4.8k★ · **3 merged**<br><sub>linking a dispatch record to the run it actually started · MCP input schemas · version-bounded model-pricing fallback</sub>
- **[juejin-cn/juejin-usage](https://github.com/juejin-cn/juejin-usage)** · 167★ · **11 merged**<br><sub>project attribution, bucket aggregation, and double counting across incremental sync · cache pricing · dual-platform CI</sub>
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** · 56k★ · **1 PR in review**<br><sub>fail-closed domain filtering for non-HTTP and malformed existing pages</sub>
- **[agno-agi/agno](https://github.com/agno-agi/agno)** · 44k★ · **9 PRs + 8 issues in review**<br><sub>found in production: `session_state` drift · tool-call argument sanitizing · bounded reads from offloaded results</sub>
- **[harbor-framework/harbor](https://github.com/harbor-framework/harbor)** · 8.2k★ · **1 PR in review**<br><sub>preserve host-written agent logs on resumed multi-step trials</sub>
<!-- oss-table:end -->

<sub>Counts are PRs merged upstream, excluding my own repos; auto-updated <!-- oss-asof:start -->2026-12-19<!-- oss-asof:end -->.</sub>

---

#### 🧰 Languages & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Agno](https://img.shields.io/badge/Agno-1B1B1F?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-5B5BD6?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-101014?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
