# ACP Cloud Runtime（ai-cloud-code）交接说明

- 交接日期：2026-08-16
- 仓库：`ai-cloud-code`（本地路径 `~/Desktop/Projects/Works/Wan/ai-cloud-code`）
- 定位：把任何 ACP（Agent Client Protocol）编程智能体（Pi / Claude Code / Codex）封装成可远程调用的云端 HTTP/SSE 服务，npm 包 `acp-cloud-runtime`，自带会话管理、流式输出、权限管控和 Web UI。

## 1. 现状速览

| 项 | 内容 |
|---|---|
| 做什么 | 将 stdio 运行的 ACP 编程智能体封装为有状态 HTTP 服务：会话管理（并发多 agent）、SSE 实时事件流、4 种权限委托模式、内存/文件会话存储、开箱即用 Web UI |
| 核心产物 | npm 库 `acp-cloud-runtime`（`src/`，Hono HTTP 层 + CloudRuntime）；可独立运行的示例服务 `examples/server.ts`；Docker 镜像（内置 pi-acp / claude-agent-acp / codex-acp） |
| 代码入口 | `node --import tsx examples/server.ts`（本地起服务，端口 3000）；`npm test`（vitest）；`docker compose up -d`（容器化部署） |
| 当前状态 | 冻结（原型/研究阶段）：最近一次提交 2026-03-31，之后无活动；`tasks/todo.md` 中官方 SkillsBench 集成的架构设计仍未落地 |
| 最近活动 | git log 最新提交 `dd5873c`（2026-03-31，"docs: add Chinese README with architecture and API reference"）；共 103 commits |

## 2. 目录结构

```
ai-cloud-code/
├── src/                      # 库核心（TypeScript，npm 包主体）
│   ├── index.ts              # 库导出入口（CloudRuntime / createServer / SessionStore）
│   ├── runtime.ts            # CloudRuntime 中央调度器，并发会话与准入控制
│   ├── session-controller.ts # 每会话状态机：run 生命周期 + 事件缓冲
│   ├── agent-pool.ts         # ACP 子进程管理（stdio 连接）
│   ├── event-hub.ts          # 内存事件队列，缓冲/回放供 SSE
│   ├── permission.ts         # 权限控制，4 种委托模式
│   ├── server.ts             # Hono HTTP 层：路由、Bearer 认证、SSE 端点
│   ├── events.ts / types.ts  # 事件与类型定义
│   └── stores/               # 会话持久化：memory.ts / file.ts / interface.ts / filters.ts
├── examples/                 # 可运行示例 + Web UI
│   ├── server.ts             # 独立运行入口（HTTP + Web UI，Docker CMD 同款）
│   ├── basic-usage.ts        # SDK 最小示例（用 mock agent）
│   ├── pi-agent.ts           # 用真实 pi-acp 的 SDK 示例
│   ├── index.html / acp-client.js / acp-components.js  # Web UI：框架无关 ACP 客户端 + Lit 组件（33.9KB）
│   └── claude-agent-sdk/     # Claude Agent SDK 对照实验（agent-runtime-docker/ + run.sh）
├── config/                   # agent 配置文件（Docker 挂载/打入镜像）
│   ├── pi/settings.json      # Pi 配置（defaultProvider=openrouter, 模型 kimi-k2.5）
│   ├── codex/config.toml     # Codex 配置（OpenRouter provider，打进镜像 ~/.codex）
│   └── claude/skills/        # Claude Code skills 目录
├── tests/                    # vitest 测试（server/runtime/session-controller/agent-pool/…）
│   └── helpers/mock-agent.ts # mock ACP agent（示例与测试共用）
├── scripts/                  # Python 辅助脚本（非运行时）
│   ├── prep_and_prompt.py / gen_prompt.py   # prompt 生成
│   └── review_via_acp.py     # 通过 ACP 自动做 review
├── docs/                     # 架构/部署/调研文档（architecture.md、deployment.md、deepagents-architecture-deep-dive.md、mvp-plan-refined.md、faq.md）
├── workspace/                # 智能体工作目录（含 .pi/.claude/.codex skills + AGENTS.md）
├── skillsbench-internal/     # 内部 SkillsBench 基准集成实验（bench/ runners/ tasks/ skills/ docker-compose.yml，uv 管理）
├── repos/skillsbench/        # 官方 SkillsBench 上游 clone（分析用）
├── experiments/              # 调研产物：agentscope/agno/openai-agents skills 对比、ARCHITECTURE.html、TEST_REPORT.md
├── tasks/                    # todo.md（研究任务与遗留记录）、lessons.md（经验教训）
├── test-pi-acp.ts            # 根目录 ACP 协议冒烟脚本（pi-acp → 发 prompt）
├── Dockerfile                # node:lts-bookworm，装 4 个 ACP agent + dev 工具
├── docker-compose.yml        # 一键部署（env 注入 + workspace/config 卷挂载）
├── package.json              # acp-cloud-runtime 包定义（node >=22, ESM）
├── tsconfig.json / vitest.config.ts
└── .env / .env.example       # 密钥与配置（.env 不入库）
```

## 3. 代码入口

```bash
# 1. 本地起 HTTP 服务 + Web UI（默认 http://localhost:3000，需先 npm install）
node --import tsx examples/server.ts
#    ↑ 来自 examples/server.ts；依赖全局安装的 pi-acp / claude-agent-acp / codex-acp

# 2. SDK 最小示例（无需真实 agent，用 tests/helpers/mock-agent.ts）
node --import tsx examples/basic-usage.ts

# 3. SDK + 真实 Pi agent 示例（需 OPENROUTER_API_KEY）
node --import tsx examples/pi-agent.ts

# 4. ACP 协议冒烟脚本：spawn pi-acp 直接走 @agentclientprotocol/sdk 发 prompt
node --import tsx test-pi-acp.ts

# 5. 测试 / 构建 / 类型检查（package.json scripts）
npm test            # vitest run
npm run build       # tsc → dist/（npm 包发布用）
npm run typecheck   # tsc --noEmit

# 6. Docker 部署（docker-compose.yml：env 注入 + workspace/config/pi 挂载）
docker compose up -d
docker compose logs -f
#    单镜像方式：docker build -t acp-cloud-runtime . && docker run -p 3000:3000 …
#    （Dockerfile CMD 即 node --import tsx examples/server.ts）

# 7. 调研辅助脚本（非运行时，Python）
python3 scripts/prep_and_prompt.py   # 生成 prompt
python3 scripts/review_via_acp.py    # 经 ACP 自动 review
```

## 4. 关键文件作用

| 文件（真实路径） | 作用 | 备注（在用/废弃/存档） |
|---|---|---|
| `src/runtime.ts` | `CloudRuntime` 中央调度器：管理并发会话、准入控制、createSession/promptSession/cancelRun/respondToPermission/shutdown | 在用，库核心 |
| `src/session-controller.ts` | 每会话状态机（ready/busy/terminated），run 生命周期与事件缓冲 | 在用 |
| `src/agent-pool.ts` | ACP 子进程池：通过 stdio 建立 ACP/JSON-RPC 连接 | 在用 |
| `src/server.ts` | Hono HTTP 层：路由、Bearer 认证、SSE 端点、zod 校验 | 在用 |
| `src/stores/memory.ts` / `src/stores/file.ts` | 会话持久化后端（MemorySessionStore 默认 / FileSessionStore） | 在用，可自定义实现 `SessionStore` 接口 |
| `src/index.ts` | npm 包导出入口（库 API 面） | 在用 |
| `examples/server.ts` | 独立运行入口：注册 pi/claude/codex/mock 四个 agent + 静态 Web UI | 在用，Docker CMD 同款 |
| `examples/acp-components.js` | Web UI 组件库（Lit，含 SSE 全链路、markdown 渲染、权限弹窗） | 在用，`examples/index.html` 引用 |
| `examples/acp-client.js` | 框架无关 ACP API 客户端（含 fetch 版 `AcpEventSource` 解决 SSE 带 Header 问题） | 在用 |
| `config/codex/config.toml` | Codex 配置：model_provider=openrouter、model=moonshotai/kimi-k2.5 | 在用，Docker 打入镜像 `~/.codex/` |
| `config/pi/settings.json` | Pi 配置：openrouter + kimi-k2.5 + 暗色主题 | 在用，Docker 挂载到 `~/.pi/agent/` |
| `Dockerfile` | node:lts-bookworm + dev 工具 + 全局装 4 个 ACP agent + 非 root `agent` 用户 + HEALTHCHECK | 在用 |
| `docker-compose.yml` | 服务编排：env 注入（OpenRouter/MiniMax/Anthropic/API_KEY）、workspace 与 config/pi 卷挂载 | 在用 |
| `tests/helpers/mock-agent.ts` | mock ACP agent（node 实现），examples 与测试共用 | 在用 |
| `test-pi-acp.ts` | ACP 协议级冒烟测试（不经 HTTP，直接 SDK spawn pi-acp） | 在用，根目录 |
| `tasks/todo.md` | 研究任务清单 + 各阶段 Review Result（含已知遗留问题） | 存档（记录型） |
| `scripts/review_via_acp.py` | 通过 ACP 自动 review 的辅助脚本 | 辅助工具 |
| `workspace/AGENTS.md` | workspace 内三个生成类 skill 说明（Seedance 图 / Mureka 音乐 / Gemini 视频分析） | 在用（示例工作目录） |

## 5. 运行依赖与环境

- **运行时**：Node.js >= 22（package.json `engines`）、ESM（`"type": "module"`）、TypeScript（`tsx` 直跑，无需构建）。
- **npm 依赖**（package.json）：`@agentclientprotocol/sdk` ^0.17.0（ACP 协议）、`hono` + `@hono/node-server`（HTTP/SSE）、`tsx`、`zod`；dev：`typescript`、`vitest`、`@types/node`。
- **外部智能体二进制**（需全局安装，Dockerfile 已内置）：`pi-acp`、`@mariozechner/pi-coding-agent`、`@zed-industries/claude-agent-acp`、`@zed-industries/codex-acp`（+ linux-arm64 变体）。
- **密钥（.env / .env.example）**：`OPENROUTER_API_KEY`（Pi/Codex 走 OpenRouter）、`ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_BASE_URL`（Claude agent）、`ANTHROPIC_DEFAULT_HAIKU/SONNET/OPUS_MODEL`（默认全指向 `moonshotai/kimi-k2.5`）、`API_KEY`（HTTP Bearer 认证，可选）、`PORT`（默认 3000）。本地 `.env` 中已配置 `OPENROUTER_API_KEY`、`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`。
- **Docker Compose 额外环境**：`MINIMAX_API_KEY`、`MINIMAX_CN_API_KEY`（中国区 minimaxi.com）；`WORKSPACE_HOST`、`PI_CONFIG_HOST` 控制宿主机挂载路径（默认 `./workspace`、`./config/pi`）。
- **外部服务**：OpenRouter（统一模型通道，默认模型 `moonshotai/kimi-k2.5`）；workspace skills 依赖 Seedance / Mureka / Gemini（各自 `scripts/.env`，见 `workspace/AGENTS.md`）。
- **测试**：`vitest`（`vitest.config.ts`），无需外部服务（mock agent）。

## 6. 已知坑与遗留项

- **Web UI 认证首屏流程有 bug**（来自 `tasks/todo.md` "Review Commit 166bd7c"）：启用 `API_KEY` 后，页面加载后再输入 API key 不会重新触发 config/agent 引导，而启动链路失败时会自动 `newSession()` —— 首屏流程仍破损，未修复。
- **浏览器 `EventSource` 不支持自定义 Header**：前端带 token 需用项目自带的 `AcpEventSource`（fetch 实现）或在查询参数传 token（README.zh-CN.md 明确提示）。
- **默认 `MemorySessionStore` 会话重启即丢**：要持久化需显式 `FileSessionStore('./data/sessions')`（README.md）。
- **Docker 构建的 codex 配置是"打进镜像"的**（`config/codex/config.toml` → `~/.codex`），改配置需重新构建镜像；而 Pi 配置走卷挂载（`config/pi` → `~/.pi/agent`），热更新。
- **Dockerfile 依赖 `npm ci --omit=dev` 失败时静默回退 `npm install --omit=dev`**：两条路径产物可能不一致。
- **`tasks/todo.md` 遗留任务**：官方 SkillsBench 优先的 skills 集成架构设计仍为 Pending（未写入 `docs/plans/`）；`skillsbench-internal` 处于实验状态。
- 其余未发现更多坑（README / 代码注释未见其他警示）。

