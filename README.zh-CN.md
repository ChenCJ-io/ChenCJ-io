<h3 align="center">Hi there 👋 我是 CCJ</h3>

<p align="center">
  AI Agent 工程师 · 坐标厦门 · <a href="mailto:2503693261@qq.com">2503693261@qq.com</a> · <a href="./README.md">English</a>
</p>

---

- 🏗️ **主攻方向** — 意图路由与能力门禁、工具契约与版本治理、全链路可观测性、评测闭环与发版门禁
- 🧩 **Agent Harness** — agent loop、tool use、context engineering、Skill 与 MCP 生态；日常以 Claude Code / Codex 为主力 coding agent
- 🔍 **关注点** — Agent 上线后的行为稳定性：模型 / 提示词 / 工具 / 上下文变更下的回归可验证性
- 🌱 **[AgentRig](https://github.com/ChenCJ-io/agentrig)** — MCP 原生的 Agent 回归评测与发布门禁基础设施
- 🔌 **[Codex Capacity Guard](https://github.com/ChenCJ-io/codex-capacity-guard)** — 容量错误后在同一会话、同一模型续跑的 Codex 插件，不做模型降级
- 🛡️ **[ModelTrace Guard Autoswitch](https://github.com/ChenCJ-io/modeltrace-guard-autoswitch)** — 配合 CCSwitch 使用的 Codex 插件，后台指纹检测渠道背后的模型一致性，异常即停并经确认后在同一会话切卡

---

#### 🌱 开源贡献

<!-- oss-intro:start -->
**34 个已合入上游的 PR**，集中在契约防御、执行可靠性、可观测关联、增量数据一致性。
<!-- oss-intro:end -->

<!-- oss-table:start -->
- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** · 112k★ · **4 merged**<br><sub>入队发送前恢复缺失 worktree · 轮次结束后幂等重放 steer · MCP 重试契约</sub>
- **[elie222/rakazo](https://github.com/elie222/rakazo)** · 13k★ · **9 merged**<br><sub>无沙箱工具与提示词能力门禁 · OpenRouter 自定义模型上下文默认配额 · 同图重绘原地去重</sub>
- **[modelscope/evalscope](https://github.com/modelscope/evalscope)** · 3.9k★ · **7 merged**<br><sub>tool-call 参数 schema 校验 · 沙箱 stdin 隔离 · 失败落 agent trace</sub>
- **[latitude-dev/latitude-llm](https://github.com/latitude-dev/latitude-llm)** · 4.8k★ · **3 merged**<br><sub>派发回执关联真正启动的 run · MCP input schema · 模型计价前缀回退的版本边界</sub>
- **[juejin-cn/juejin-usage](https://github.com/juejin-cn/juejin-usage)** · 168★ · **11 merged**<br><sub>增量同步的项目归属、时段汇总与重复计数 · 缓存计价 · CI 双平台矩阵</sub>
- **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)** · 57k★ · **1 PR 评审中**<br><sub>域名过滤下非 HTTP 与畸形已有页面的 fail-closed 隔离</sub>
- **[agno-agi/agno](https://github.com/agno-agi/agno)** · 44k★ · **9 PR + 8 issue 评审中**<br><sub>生产中定位的 session_state 漂移 · tool_call 参数消毒 · offload 结果有界读取</sub>
- **[harbor-framework/harbor](https://github.com/harbor-framework/harbor)** · 8.4k★ · **1 PR 评审中**<br><sub>多步续跑 trial 下载容器日志时保留宿主机 agent 日志</sub>
<!-- oss-table:end -->

<sub>计数为上游已 merge 的 PR，不含自有仓库；自动更新于 <!-- oss-asof:start -->2026-12-26<!-- oss-asof:end -->。</sub>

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
