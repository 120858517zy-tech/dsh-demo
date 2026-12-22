# Hermes Agent 架构分析

> 分析对象：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)（★275k+，MIT 协议，v1.0.6，commit `0618a804`，2026-12-22 快照）。
> 依据：仓库自带开发者文档（`apps/docs/content/en/developer-guide/`）与源码交叉核对。
> 图表以 Mermaid 内嵌（GitHub 可直接渲染），预渲染 PNG 见 [`docs/images/`](./images/)。

---

## 1. 项目定位

Hermes Agent 是 Nous Research 开源的**自我改进（self-improving）通用 AI Agent**，口号是 "The agent that grows with you"。它与 OpenClaw、Claude Code 同属"个人 Agent Harness"这一代产品，但有三点显著差异：

| 差异点 | 说明 |
|---|---|
| **学习闭环** | 记忆（MEMORY.md/USER.md）+ 自主创建/自我改进技能（skills）+ 全文会话检索 + Curator 后台治理，形成"越用越强"的闭环 |
| **数据飞轮** | 会话轨迹以 ShareGPT 格式导出为训练数据（`trajectory_samples.jsonl`），反哺 Nous 自己的下一代工具调用模型——这是模型厂商做 Agent 产品的独有闭环 |
| **全平台驻留** | 一个核心（AIAgent）服务 CLI/TUI、Electron 桌面端、Web、25+ 即时通讯平台（Telegram/Discord/Slack/WhatsApp/飞书/微信/QQ…）、IDE（ACP：VS Code/Zed/JetBrains）、cron 定时任务与批量运行器 |

技术栈：Python 3.11–3.14（核心，`pyproject.toml` 依赖精确锁版本）+ TypeScript/Electron（桌面端 `apps/desktop`、TUI `ui-tui/`、Web `web/`）。测试规模约 7 万用例 / 9400 文件（官方文档口径）。

官方开发指南（`AGENTS.md`）开宗明义地给出三条设计铁律，可视为整个架构的"宪法"：

1. **一个核心服务所有端**（One core serves CLI, TUI, Desktop, web, ACP and messaging），扩展走插件与技能；
2. **会话内提示词缓存是神圣的**（Per-conversation prompt caching is sacred）——除上下文压缩外，禁止任何会话中途改写已缓存前缀的行为；
3. **核心是"细腰"，能力放在边缘**（The core is a narrow waist; capability lives at the edges）——每次 API 调用都会携带全部工具 schema，因此新增核心工具门槛极高，新能力优先做成 CLI 命令 + 技能、按需启用的工具或插件。

---

## 2. 总体架构

![Hermes 总体架构](./images/hermes-overall-architecture.png)

```mermaid
flowchart TB
    subgraph L1["① 接入层 —— 一个核心，多个端"]
        CLI["CLI / TUI<br/>cli.py · ui-tui/"]
        DESK["Desktop（Electron）<br/>apps/desktop"]
        WEBUI["Web 控制台 / Dashboard<br/>web/ · hermes serve"]
        GW["消息网关 Gateway<br/>gateway/run.py<br/>25+ IM 平台适配器"]
        ACP["ACP 适配器<br/>VS Code · Zed · JetBrains"]
        BATCH["批量运行器 / Python 库<br/>batch_runner.py"]
        CRON["Cron 调度器<br/>cron/"]
    end

    subgraph L2["② 核心层 —— AIAgent（run_agent.py 门面 + agent/*）"]
        LOOP["对话主循环<br/>agent/conversation_loop.py · turn_*.py<br/>可中断调用 · 重试降级 · 迭代预算"]
        PB["Prompt 构建<br/>system_prompt.py + prompt_builder.py<br/>stable → context → volatile 三层"]
        PR["Provider 运行时<br/>runtime_provider.py + providers/<br/>5 种 API 模式 · 34 内置供应商 + 插件 · 凭证池"]
        TD["工具调度<br/>tools/registry.py + calls.py<br/>60 内置工具 + MCP/插件动态 · 49 toolsets"]
        CTX["上下文管理<br/>context_compressor.py · prompt_caching.py<br/>双级压缩 · 前缀缓存"]
    end

    subgraph L3["③ 能力层 —— 工具与执行后端"]
        TERM["终端 ×8 环境（7 可选）<br/>local · docker · ssh · modal ·<br/>daytona · vercel_sandbox · device"]
        BROW["浏览器：本地 Chromium<br/>+ 3 云插件 + 目录插件<br/>CDP supervisor"]
        WEBT["Web 搜索 ×4 后端"]
        MCPT["MCP 动态工具<br/>tools/mcp/"]
        DELEG["子代理 delegate_task<br/>+ Kanban 多代理协作板"]
        MISC["文件 · 视觉 · 代码执行 · TTS/图像生成…"]
    end

    subgraph L4["④ 持久层 —— ~/.hermes/（按 agent profile 隔离）"]
        DB[("state.db（SQLite WAL）<br/>sessions · messages · FTS5+trigram<br/>runtime_epoch · worker 台账")]
        MEMF["MEMORY.md / USER.md<br/>（2200 / 1375 字符上限）"]
        SKILLF["skills/（+ .usage.json 遥测）"]
        JOBS["cron/jobs.json · kanban.db · pairing/"]
    end

    subgraph L5["⑤ 学习闭环 —— self-improving"]
        BGREV["后台评审<br/>每 10 轮 / 10 次工具迭代触发"]
        CUR["Curator 技能治理<br/>active→stale→archived"]
        TRAJ["Trajectories<br/>ShareGPT JSONL → 训练数据"]
    end

    PLUG["插件系统：用户目录 / 项目目录 / pip entry-point 三个发现源<br/>memory provider · context engine · 平台适配器 · 终端后端"]

    CLI --> LOOP
    DESK --> LOOP
    WEBUI --> LOOP
    GW --> LOOP
    ACP --> LOOP
    BATCH --> LOOP
    CRON --> LOOP
    LOOP --> PB
    LOOP --> PR
    LOOP --> TD
    LOOP --> CTX
    TD --> TERM
    TD --> BROW
    TD --> WEBT
    TD --> MCPT
    TD --> DELEG
    TD --> MISC
    LOOP -->|每轮持久化| DB
    PB -->|冻结快照| MEMF
    PB -->|技能索引| SKILLF
    LOOP -->|nudge| BGREV
    BGREV --> MEMF
    BGREV --> SKILLF
    CUR --> SKILLF
    DB --> TRAJ
    PLUG -.-> L2
    PLUG -.-> L3
    PLUG -.-> GW
```

分层要点：

- **接入层只做"翻译"**：把各端输入翻译成对 `AIAgent.run_conversation()` 的调用，平台差异全部留在入口，核心保持平台无关（design principle: *platform-agnostic core*）。
- **核心层是同步编排引擎**：`run_agent.py` 只是门面，真正的循环在 `agent/conversation_loop.py`，各轮次阶段（迭代准备、API 调用、API 错误、溢出、截断、恢复）拆在 `agent/turn_*.py`。
- **能力层全部走注册表模式**：工具在 import 时自注册到 `tools/registry.py`，可用性由 `check_fn` 门控（凭证、平台、配置），可选子系统（MCP、插件、记忆提供方）都是松耦合挂载而非硬依赖。
- **持久层以 `~/.hermes/` 为唯一事实来源**：多 agent（`hermes -p <name>`）各自拥有独立的 HERMES_HOME、配置、记忆、会话与网关 PID，可并行运行。

### 2.1 目录结构速览

```text
hermes-agent/
├── run_agent.py              # AIAgent 门面；循环在 agent/conversation_loop.py
├── cli.py                    # HermesCLI 门面；mixin 在 hermes_cli/cli_*_mixin.py
├── agent/                    # 核心内件：prompt_builder、context_compressor、
│                             #   prompt_caching、memory_manager、curator、
│                             #   background_review、subagents、trajectory…
├── tools/                    # 60 个内置工具（另含 MCP/插件动态工具）+ registry.py + mcp/ 客户端
├── approval/                 # 危险命令检测与审批门（gate.py、detection/patterns.py）
├── terminal_backends/        # 8 种终端环境（7 可选）+ 进程注册表 + 凭证/环境透传
├── browser/                  # 浏览器会话、Chromium 启动、CDP supervisor
├── gateway/                  # 消息网关：run.py、session.py、delivery.py、
│                             #   pairing.py、hooks.py、mirror.py、platforms/
├── plugins/platforms/        # 21 个内置平台插件（telegram/discord/slack/whatsapp…）
├── plugin-catalog/           # 目录插件清单（feishu/weixin/qqbot/dingtalk/wecom…）
├── persistence/              # 存储契约；persistence/sqlite/ 为会话/状态后端
├── cron/                     # 调度器（jobs.py、scheduler.py、delivery_queue.py）
├── skills/  optional-skills/ # 内置技能（12 类 43 个）与官方可选技能
├── acp_adapter/              # IDE 集成（Agent Client Protocol，stdio JSON-RPC）
├── apps/desktop              # Electron 桌面端；apps/docs 为文档站（Fumadocs）
├── ui-tui/  web/             # TypeScript TUI 与 Web 前端
├── pm/                       # 内建包管理器（uv 底座，hermes pm）
├── batch_runner.py           # 批量轨迹生成（训练数据）
└── evals/  tests/            # 评测与测试（~70k 用例）
```

---

## 3. 核心执行循环（AIAgent）

![Agent 主循环](./images/hermes-agent-loop.png)

```mermaid
flowchart TD
    U["用户消息"] --> H["追加到会话历史<br/>（OpenAI 风格消息格式）"]
    H --> SP["构建/复用缓存的系统提示词<br/>stable → context → volatile"]
    SP --> PRE{"预检：上下文占用 > 50%？"}
    PRE -->|是| COMP["先压缩：冲刷记忆 → 结构化摘要中段<br/>→ 保留尾部 → 生成子会话（lineage）"]
    PRE -->|否| CONV
    COMP --> CONV["按 API 模式转换消息<br/>chat_completions · codex_responses ·<br/>anthropic_messages · bedrock_converse ·<br/>codex_app_server"]
    CONV --> EPH["注入临时层（预算警告/上下文压力）<br/>+ Anthropic 缓存断点标记"]
    EPH --> CALL["可中断 API 调用<br/>（HTTP 在后台线程，主线程监听<br/>响应就绪 / 中断事件 / 超时）"]
    CALL -->|429 · 5xx · 401/403| FB["Fallback 链：按 fallback_providers 顺序切换<br/>401/403 先刷新凭证；辅助任务有独立降级链"]
    FB --> CALL
    CALL --> PARSE{"解析响应"}
    PARSE -->|tool_calls| AGENTLEVEL{"agent 级工具？<br/>todo · memory · session_search · delegate_task"}
    AGENTLEVEL -->|是| INTERCEPT["tool_executor 直接拦截处理<br/>（改 agent 状态，不进注册表）"]
    AGENTLEVEL -->|否| GATE{"审批门 approval/gate.py<br/>危险命令检测（去混淆后匹配）"}
    GATE -->|危险| ASK["approval_callback 征询用户<br/>CLI 内联提示 / Gateway 审批卡片<br/>无人值守默认拒绝，300s 超时关闭"]
    ASK -->|批准| EXEC
    GATE -->|放行| EXEC["执行工具：单调用→主线程<br/>多调用→线程池并发，结果按调用序回填<br/>每个结果完成即写入会话库"]
    INTERCEPT --> RESULT
    EXEC --> RESULT["追加 tool 结果到历史 + 触发<br/>pre/post_tool_call 插件钩子"]
    RESULT --> CONV
    PARSE -->|文本回复| PERSIST["持久化会话 · 按需冲刷记忆 ·<br/>保存轨迹（ShareGPT JSONL）"]
    PERSIST --> DONE["返回最终响应<br/>（回调驱动各端实时展示）"]
```

关键机制（`agent-loop.md` + 源码核对）：

- **五种 API 模式**统一收敛到 OpenAI 风格内部消息格式：`chat_completions`（OpenAI 兼容端点）、`codex_responses`（OpenAI Responses API）、`anthropic_messages`（经 `anthropic_adapter.py` 转换）、`bedrock_converse`（AWS Bedrock）、`codex_app_server`（stdio JSON-RPC）。模式解析顺序：显式构造参数 → 供应商特征 → base URL 启发式 → 默认 chat_completions。
- **严格的消息角色交替规则**：不允许连续两条 assistant/user 消息，只有 tool 结果可连续（并行工具），保证任何供应商都不会拒绝历史。
- **可中断性**：API 调用与工具执行都可被用户新消息或信号中途取消；被中断的 API 线程直接丢弃，不会把半截响应写入历史。
- **迭代预算**：默认无限（`agent.max_turns: null`）；子代理从 `delegation.max_iterations` 拿独立预算，父+子总量可超过父上限；到 100% 时停止并返回工作摘要。
- **回调面**：8 类回调（tool_progress、thinking、reasoning、clarify、step、stream_delta、tool_gen、status）把同一循环的实时进度适配到 CLI spinner、网关消息、ACP 状态等完全不同的 UI。

---

## 4. Prompt 与上下文工程

这是 Hermes 最具工程特色的部分，核心目标是**在多端、多会话、长驻运行下保住 provider 侧前缀缓存**。

### 4.1 三层系统提示词

系统提示词按 `stable → context → volatile` 三个层级拼装（`agent/system_prompt.py`）：

| 层级 | 内容 | 稳定性 |
|---|---|---|
| **stable** | 身份（`~/.hermes/SOUL.md`，缺省用内置 DEFAULT_AGENT_IDENTITY）、工具/模型使用指导、编码操作规范、平台提示（可被 `platform_hints` 配置 append/replace） | 跨会话字节级稳定 |
| **context** | 调用方 system_message、项目上下文文件、git 工作区快照、操作者指令 | 随项目变化 |
| **volatile** | 技能索引（`<available_skills>`）、MEMORY.md 快照、USER.md 快照、外部记忆提供方块、时间戳/会话/模型行、运行环境提示（host/home/cwd） | 会话开始时冻结 |

细节设计相当讲究：

- **项目上下文文件按优先级只取其一**：`.hermes.md`/`HERMES.md`（向上走到 git 根）→ `AGENTS.md` → `CLAUDE.md` → `.cursorrules`（兼容 Cursor/Claude Code 生态）。
- **所有注入文件先过安全扫描**（提示注入模式：不可见 Unicode、"ignore previous instructions"、凭证外带等），命中即替换为 `[BLOCKED:…]`；再做截断（上限随模型上下文窗口伸缩，2 万字符保底、50 万封顶，70/20 头尾保留）。用户自己的 SOUL.md 属"人工批准"信任级，只警告不拦截。
- **context 层内共享项目文件排在工作区快照之前**：同一项目在不同 git worktree 的会话能共享更长的缓存前缀。
- **临时信息绝不进缓存提示词**：预算警告、网关会话上下文、Honcho 后注入、插件 `pre_llm_call` 上下文，全部搭在"当轮 user 消息"这条一次性通道上。桌面端↔TUI 切换、技能索引变化也用同一 one-shot note 通道（`agent/surface_switch.py`、`agent/skills_index_delta.py`），缓存前缀不破。

### 4.2 Prompt Surface 作为受审查的"代码"

默认安装发出的系统提示词 + `tools[]` 数组被当作代码一样管理：`scripts/ci/prompt_surface.py render` 用生产装配代码渲染 9 个 surface（CLI×4 模型家族、代码工作区、Desktop、Telegram、Discord、cron），时钟/主机/网络/路径全部钉死后提交到 `tests/fixtures/prompt_surface/`；任何改动 surface 的 PR 必须同时提交重渲染快照，CI 在 PR 上贴出 token 增量、prompt hunk 与工具增删摘要，快照变更需要核心团队专门审批。**一行代码悄悄改写提示词的事故被制度化地挡住了**——这是很值得借鉴的实践。

### 4.3 双级上下文压缩

![上下文压缩](./images/hermes-context-compression.png)

```mermaid
flowchart LR
    subgraph GW["Gateway 会话卫生（安全网）"]
        A["消息到达、进入 agent 前检查<br/>阈值 85%（固定）<br/>gateway/run_turn_hygiene.py"]
    end
    subgraph AG["Agent ContextCompressor（主力）"]
        B["循环内预检<br/>阈值 50%（可配置，按模型覆盖）<br/>agent/context_compressor.py"]
        C["Phase 1 修剪旧工具结果（无 LLM，便宜）<br/>>200 字符的旧结果替换为占位符<br/>被修剪的技能留 SKILL_PRUNED 标记"]
        D["Phase 2 定边界：头部保护 +<br/>尾部按 token 预算保留（≤20% 窗口）<br/>tool_call/result 组永不拆散"]
        E["Phase 3 辅助 LLM 生成结构化摘要<br/>Goal / Constraints / Progress(Done·In Progress·Blocked)<br/>/ Key Decisions / Relevant Files / Next Steps"]
    end
    A -->|逃逸会话兜底| B
    B --> C --> D --> E
    E --> F["先冲刷记忆到磁盘，再生成子会话 ID<br/>（session lineage：parent_session_id 链）"]
```

- 压缩是**唯一被允许破坏缓存前缀的操作**；压缩前先冲刷记忆，防止数据丢失。
- 摘要由辅助 LLM（`auxiliary.*` 配置，有独立降级链）完成；文档明确警告：摘要模型上下文窗口必须 ≥ 主模型，否则退化为"静默丢弃中段"。
- 会话压缩产生"子会话"，`parent_session_id` 形成 lineage 链，检索时按 lineage 去重——历史不会因压缩而失联。

---

## 5. 工具系统与执行后端

### 5.1 注册表与工具集

- **自注册 + 显式发现**：`tools/registry.py`（约 1200 行）维护单例 `ToolRegistry`，每个工具是一个 `ToolEntry`（name、toolset、schema、handler、check_fn、超时、结果大小上限、scope 等）；38 个工具模块（`_TOOL_MODULES` 固定元组）在 import 时自注册，`scripts/check_tool_discovery.py` 在 CI 强制清单完整，之后 MCP 工具与插件工具动态并入。跨 toolset 的重名默认拒绝（插件覆盖需显式 `override` 授权）。
- **规模（源码核对）**：静态注册内置工具 **60 个**（43 个常规模块 + 15 个 `kanban_*` + 2 个 discord），另有 MCP/插件动态工具；`TOOLSETS` 共 **49 个静态 toolset**（33 个能力集：web、vision、terminal、browser、skills、memory、delegation、kanban、code_execution… + 16 个 `hermes-*` 平台 bundle，按端裁剪工具面）。官方文档口径"70+ 工具 / ~28 toolsets"应含动态工具与旧版本。
- **可用性门控**：每个工具带 `check_fn`（凭证/平台/配置检查），结果 TTL 缓存 + 在途去重 + 失败宽限窗；不可用的工具不进 `tools[]`——呼应"细腰"原则，控制每次请求的 schema 体积。
- **分发链路**：conversation_loop → `tools/calls.py::handle_function_call` → 4 个 agent 级工具（todo_list、memory、session_search、delegate_task）被 `agent/tool_executor.py` 提前拦截直接改 agent 状态 → 插件 pre/post 钩子 → `registry.dispatch()`（错误统一包装成 JSON 回给模型）。
- **文件工具**是唯一成包的内置族（`tools/builtin/files/`：read_file、write_file、patch、search_files，含 13 个辅助模块与自研 V4A patch 格式）。

### 5.2 终端后端：Agent 的"手"可以伸到任何地方

统一契约是 `terminal_backends/environment.py::BaseEnvironment`（抽象方法 `_run_bash()` + `cleanup()`；基类提供 shell 状态快照、CWD 跟踪、超时/中断、长驻进程 start/attach/stop、文件拉取）。**8 个具体实现**：Local、Docker、SSH、Modal、ManagedModal（经 Nous 工具网关托管的 Modal）、Daytona、VercelSandbox、Device（绑定用户电脑、永不回退）；配置面暴露 7 个可选项，未知名字落到插件注册表（`TerminalEnvironmentProvider` 契约，官方 Singularity/Apptainer 插件即走此路）。两个亮点：

- **Serverless 持久化**：Daytona/Modal 环境空闲时休眠、按需唤醒，两次会话之间几乎零成本——"跑在 5 美元 VPS 或 GPU 集群上"的口号由此支撑。
- **容器即安全边界**：docker 后端做了一整套加固（`--cap-drop ALL` 仅回加 DAC_OVERRIDE/CHOWN/FOWNER、`no-new-privileges`、`--pids-limit 256`、限额 tmpfs、空的环境变量透传白名单、`docker_network: false` 切断宿主回环）；在容器后端里危险命令逐条检测被跳过，因为容器本身就是边界。

### 5.3 Provider 运行时

供应商被建模为 `ProviderProfile`（`providers/base.py`）：api_mode（chat_completions / anthropic_messages / codex_responses）、认证类型（api_key、OAuth 设备码、外部 OAuth、外部进程、AWS SDK、插件自定义）、能力标志（视觉、提示缓存）与降级开关。**34 个内置供应商 id**（`hermes_cli/auth.py::PROVIDER_REGISTRY`，含 Nous Portal、OpenRouter、OpenAI/Codex、Anthropic、DeepSeek、Kimi、Qwen、MiniMax、xAI、Bedrock、Vertex 等）+ `plugins/model-providers/` 下 **36 个供应商插件目录**（48 个注册点），按 HERMES_HOME 分层注册、后注册覆盖，还有别名映射（google→gemini 等）。

`hermes_cli/runtime_provider.py::resolve_runtime_provider()` 是被 CLI、网关、cron、ACP、辅助调用共享的唯一解析器：把 `(provider, model)` 解析为 `(api_mode, api_key, base_url)`，优先级为显式请求 > config.yaml > 环境变量 > 默认；API key 按 base URL 作用域管理，支持凭证池轮换。降级链在主循环里原位换 client（`try_activate_fallback`），但**子代理不继承**降级配置。`/model` 一条命令切换且 CLI 与网关共用同一套逻辑（`model_switch.py`）。

供应商专属依赖不进核心 `dependencies`，而是走 extras 由内建包管理器 `hermes pm`（uv 底座）按需准备——缩小供应链爆炸半径（README 明确提到这是针对 PyPI "Mini Shai-Hulud" 蠕虫事件的加固，核心依赖全部精确锁版）。

### 5.4 浏览器 / MCP / 子代理 / Kanban

- **浏览器**：`BrowserProvider` ABC + 注册表；本地模式由 Hermes 直接拉起 Chromium（`browser/launcher.py`，含复用与孤儿回收），云端有 3 个内置插件（browser-use、browserbase、firecrawl，自动探测按 browser-use→browserbase 顺序）+ 可安装的 camofox 目录插件（官方文档口径共 5 种后端）。常驻 **CDP supervisor**（每任务一条 WebSocket）处理原生 JS 对话框与 OOPIF iframe，对话框策略 must_respond（300s 超时）/auto_dismiss/auto_accept，配套 `browser_dialog` 工具。
- **MCP**：`tools/mcp/`（manager 1200+ 行，connection/transport/handlers/auth/elicitation/policy）读取 config.yaml 的 `mcp_servers:`（`${VAR}` 插值），按条目推断 stdio 或 http 传输，支持按服务器 `lazy` 延迟连接；stdio 拉起前做 OSV 漏洞预检、可疑服务器预过滤。发现的工具注册进动态 toolset `mcp-{server}`，与内置工具重名时**跳过以保护内置所有权**。
- **子代理**：`delegate_task`（动作 spawn/list/steer/stop/continue，支持批量任务、后台模式、输出 schema、图片输入）经 `_build_child_agent` 为每个孩子新建完整 `AIAgent`：隔离上下文、独立会话库、可跳过记忆/上下文文件；路由可由 `delegation` 配置或委派提供方插件（`DelegationProvider`）整体改派到不同 provider:model。预算由配置权威决定（`delegation.max_iterations`，调用方传值被忽略）+ 派生深度上限 + 并发孩子数上限；孩子有心跳与僵死检测，结果区分 completed / max_iterations。对插件另暴露正式生命周期 API（`SubagentLaunchRequest/Handle`，9 种状态，结果 ≤32k 字符带稳定哈希，进程内保留 1 小时）。
- **RPC 工具脚本**：`execute_code` 沙箱让模型写 Python 脚本经 RPC 回调宿主工具（`code_execution_rpc.py`：本地 UDS/TCP 或远程文件轮询两种传输；管线令牌校验 → 白名单 → 调用预算 → 分发），把多步工具流水线折叠为零上下文成本的单轮。
- **Kanban 多代理板**：更进一步的跨进程协作——`~/.hermes/kanban.db` 是一张持久任务板，多个具名 agent（各自是完整 OS 进程、独立 HERMES_HOME profile）通过看板行协作，带预算检查点（约 90% 预算时提醒收尾）、完成校验（commit/diff 不自动等于完成）、连续失败熔断与有界重试——比进程内 subagent swarm 更抗崩溃，worker 执行与回执同时落 `state.db` 台账（见 §8.1）。

---

## 6. 多平台网关（Gateway）

![Gateway 消息流水线](./images/hermes-gateway-pipeline.png)

```mermaid
sequenceDiagram
    participant P as IM 平台（Telegram/飞书/微信…）
    participant A as PlatformAdapter<br/>plugins/platforms/*
    participant G as GatewayRunner<br/>gateway/run.py
    participant S as SessionStore<br/>state.db + sessions.json
    participant AG as AIAgent
    participant T as 工具后端

    P->>A: 平台原始事件
    A->>A: 归一化为 MessageEvent
    A->>G: handle_message()
    Note over G: 会话忙 → 排队 _pending_messages<br/>+ 置中断事件；/stop /approve /deny 旁路
    G->>G: 鉴权：平台白名单 → DM 配对批准表 →<br/>GATEWAY_ALLOWED_USERS → 默认拒绝
    G->>S: 解析会话键<br/>agent:{namespace}:{platform}:{chat_type}:{chat_id}
    S-->>G: SessionEntry（历史/模型覆盖/token 计数）
    G->>AG: 创建或复用 AIAgent（挂回调）
    AG->>T: （主循环）工具调用
    AG-->>G: 最终响应
    G->>A: delivery：直接回复 / home 频道 /<br/>显式 platform:target / 跨平台投递
    A->>P: 发送（含镜像转录、编辑式流更新）
```

- **单进程多路复用**：`gateway.multiplex_profiles`（默认开）让一台主机上一个网关进程服务默认 agent + 所有 `profiles/`，每轮绑定运行时 scope，密钥越权读取直接 fail closed。
- **平台适配器 = 插件**：`BasePlatformAdapter`（`gateway/platforms/base.py`）约定 `connect/disconnect/send/get_chat_info` 四个抽象方法 + 消息回调；**21 个内置平台插件**（telegram、discord、slack、whatsapp、matrix、teams、signal、email、sms、irc、line…），**目录插件**再补 feishu、weixin、qqbot（默认安装）、homeassistant、dingtalk、wecom、yuanbao；核心侧保留 api_server、webhook、msgraph_webhook 三种 HTTP 入口与实验性 **Relay 连接器**（网关主动外连 Node connector，握手拿 CapabilityDescriptor 描述平台能力——字符上限、编辑式流、线程、markdown 方言等，网关不感知具体平台）。
- **授权纵深**：分层白名单 + **DM 配对**机制（陌生私聊收到 8 位配对码，1 小时有效、10 分钟限 1 次、错 5 次锁 1 小时，主人用 `hermes pairing approve` 或 `/pair` 批准）——把"谁能使唤这个 agent"变成显式授权问题。
- **并发安全**：bot token 作用域锁防止两个 agent 抢同一凭证（冲突时该平台以 exit 78 停放）；`state.db` 的 `runtime_epoch` 单行是**所有者围栏**，网关启动时领取 epoch，之后每次写入都校验，epoch 被抢即视为接管（且接管前还要通过保存状态兼容性检查 `state_compat`）。
- **钩子系统**：`gateway:startup`、`session:start/end/reset`、`agent:start/step/end`、`command:*` 等事件派发到 `<home>/hooks/<hook>/HOOK.yaml + handler.py`，用户可注入自定义逻辑。

### 6.1 Cron：一等公民的"Agent 任务"

定时任务调度的不是 shell 脚本而是**完整 agent 会话**：任务存 `~/.hermes/cron/jobs.json`（原子写），支持相对延时（`30m`）、间隔（`every 2h`）、5 字段 cron 表达式、ISO 时间戳四种排程（含每任务时区/宽限）；调度器每 60 秒在跨进程文件锁下 tick（可插拔 provider，托管 `chronos` webhook 支持 scale-to-zero，永远可回退内置）。每次触发新建**无历史**的 AIAgent（记忆文件照常加载），按序注入附加技能的 SKILL.md，结果经持久投递队列（`deliveries.db`：queued→ok/failed）送达 `origin`/`local`/`platform[:chat[:thread]]` 任意通道；`[SILENT]` 前缀可静默完成。模型自己也能通过 `cronjob_manage` 工具给自己排任务。

---

## 7. 学习闭环（self-improving 的实现）

![学习闭环](./images/hermes-learning-loop.png)

```mermaid
flowchart LR
    TASK["执行任务"] --> EXP["经验：会话轨迹 / 工具调用 / 结论"]
    EXP --> NUDGE{"nudge 触发<br/>每 10 个用户轮 / 10 次工具迭代"}
    NUDGE --> REV["后台评审（守护线程 fork 一个 AIAgent<br/>重放转录，agent/background_review.py）"]
    REV --> MEMW["记忆写入 memory 工具<br/>MEMORY.md（2200 字符）<br/>USER.md（1375 字符）"]
    REV --> SKW["技能创建/修补 skill_manage<br/>优先补已有技能 > 建伞形技能 > 新建"]
    MEMW --> SNAP["下个会话冻结快照进系统提示词 volatile 层"]
    SKW --> IDX["技能索引 skills_list →<br/>按需 skill_view 渐进披露<br/>每个技能同时是 /slash 命令"]
    SNAP --> TASK2["下一次更好的执行"]
    IDX --> TASK2
    TASK2 --> TASK
    SKW --> CUR["Curator 治理（空闲触发，默认 7 天周期）<br/>active → stale(14d) → archived(30d)<br/>合并冗余 · 归档不删除 · 可加锁"]
    CUR --> IDX
    EXP --> TRAJ["轨迹导出 ShareGPT JSONL<br/>trajectory_samples.jsonl"]
    TRAJ --> TRAIN["Nous 训练下一代工具调用模型"]
    TRAIN -.-> TASK
```

核心机制（源码核对）：

1. **有界记忆**：`~/.hermes/memories/MEMORY.md`（agent 笔记：环境事实、约定、教训，2200 字符）与 `USER.md`（用户画像，1375 字符）。`memory` 工具只有 add/patch/remove（无 read——快照已在提示词里），唯一子串匹配、拒绝重复与溢出（溢出报错强迫模型先合并再写）、写入前安全扫描；写盘即时（原子写），但**提示词可见性推迟到下个会话**——又是为缓存稳定性让路。
2. **nudge → 后台评审**：每 10 个用户轮（记忆）/ 每 10 次工具迭代（技能），fork 一个守护线程 AIAgent 重放转录，按评审提示词决定沉淀什么。技能评审被明确要求 "Be ACTIVE"，但优先级是：修补已加载技能 > 修补既有伞形技能 > 补充 reference/template/script 文件 > 新建类级伞形技能；强制 read-before-write，附建议性 linter（事故日志体、引用膨胀、超 24k 字符正文都会被点名）。可开 `write_approval` 把写入暂存到 `/memory pending`、`/skills pending` 由人审批。
3. **Curator 后台治理**：技能只增不减会污染目录、浪费 token，Curator 在**空闲时**（非 cron）运行：距上次 ≥168h 且空闲 ≥2h 才动手；确定性生命周期 active→stale(14d)→archived(30d)，LLM 合并评审默认关闭；使用遥测在 `.usage.json` 侧车文件；**永不删除只归档**（进 `.archive/` 可恢复），内置/hub/外部/钉住/被 cron 引用的技能不动。其提示词里那句 *"DO NOT use usage counters as a reason to skip consolidation… 'use=0' is not evidence a skill is valuable; it's absence of evidence either way"* 正是外部分析文章（AgentScope Durable 一文）指出的要害：**Hermes 的"进化"是自组织的知识治理——擅长控熵（合并冗余、归档过时），但缺少"变化确实带来改善"的闭环效果反馈**，这是设计取舍也是能力边界。
4. **跨会话回忆**：`session_search` 工具五种形态（发现/会话内搜索/滚动/读取/浏览）直接查 SQLite；FTS5 双索引——标准分词 + **trigram 分词器（支持中日韩文子串匹配）**，BM25 排序、lineage 去重、时间偏置、cron 会话降权；检索本身零 LLM 调用，总结交给消费结果的主模型。
5. **可插拔记忆提供方**：`MemoryProvider` ABC（预取、逐轮同步、自带工具 schema、压缩前/委派时钩子、镜像内置写入）+ `MemoryManager` 单选一个活动提供方与内置文件并行，出口前擦除机密。目录插件含 honcho（Plastic Labs 的**辩证式用户建模**：基础层按节奏注入会话摘要+用户表征，辩证层用 1–3 轮 LLM 推理按需补充）、mem0、openviking 等九种。
6. **数据飞轮**：每个成功/失败会话可落 ShareGPT 兼容 JSONL（工具统计字段对全部注册工具归一化补零，方便 HuggingFace 直接加载）；`batch_runner.py` 支持批量轨迹生成，`trajectory_compressor.py` 做训练前压缩——Agent 产品同时是 Nous 模型训练的数据管线。

---

## 8. 持久层与安全设计

### 8.1 state.db：一个 SQLite 承担"分布式"职责

`~/.hermes/state.db`（WAL 模式：并发多读 + 单写）不止存会话，还内建了一组**耐崩溃台账**：

| 表 | 职责 |
|---|---|
| `sessions` / `messages` | 会话元数据（token/计费/工作区/归档）与全量消息 |
| `messages_fts` / `messages_fts_trigram` | FTS5 全文检索（trigram 支持 CJK 子串） |
| `runtime_epoch` | 单行**所有者围栏**：网关启动领取 epoch，每次写入校验，防止双主 |
| `session_admissions` | 每会话持久输入 FIFO（queued→started→terminal；所有者死亡时 started 变 unknown，**绝不重放**，后续输入等待人工 `prompt.resolve_unknown`） |
| `worker_executions` / `worker_receipts` | 托管 worker/子代理/cron/kanban 执行台账与**按序、带摘要校验**的结果回执 |
| `delivery_obligations` | 网关"欠回复"发件箱（惰性创建） |
| `compression_locks` / `async_delegations` | 跨进程压缩锁、异步委派簿记 |

删除会话受 `ON DELETE RESTRICT` 保护：有活跃或 unknown 状态的工作时拒绝删除。`hermes sessions recover` 恢复时**故意不复制**四张运行时台账（半截台账可能重放已发生的副作用）。这套"epoch 围栏 + 输入准入 FIFO + 带回执的 worker 台账"，实质上是在单机 SQLite 里实现了 super-agent 架构（Router/Worker 分离、派工可恢复）所需的持久化原语——与 AgentScope Durable 用分布式中间件解决的问题同构，但走了轻量单机路线。

### 8.2 安全纵深

- **命令审批门**（`approval/gate.py` + `detection/patterns.py`）：两级模式库——`HARDLINE_PATTERNS`（rm -rf /、fork 炸弹、mkfs、dd 写块设备、格式化磁盘、根目录 curl|sh 等）是**不可豁免的底线**，YOLO/`mode: off` 也拦；`DANGEROUS_PATTERNS`（rm -r 变体、chmod 777、DROP/无 WHERE 的 DELETE、写 /etc 与 ~/.ssh、systemctl stop、bash -c、docker 生命周期、反弹 shell…）触发人工确认。检测前做归一化/去混淆（引号掩蔽、shell 记号解析、包装启动器展开）。三种模式：smart（辅助 LLM 分流：低风险自动批、明显危险自动拒、不确定上升人工）、manual、off；无人值守场景默认**拒绝**，300 秒超时同样 fail closed。CLI 走内联回调（once/session/always/deny，always 进配置白名单），网关走审批卡片（阻塞在 `threading.Event` 上，`/approve`、`/deny`、按钮或 yes/no 回复解锁，可限定应答人）。
- **提示注入防御**：所有外部文本（上下文文件、记忆条目、技能）注入前扫描不可见 Unicode/注入话术/凭证外带模式。
- **平台准入**：分层白名单 + DM 配对码（见 §6）。
- **供应链**：核心依赖精确锁版、供应商专属依赖隔离到 extras、技能 hub 安装先扫描后隔离区、信任分级（builtin/official/trusted/community）。
- **执行隔离**：推荐容器后端（docker 加固清单见 §5.2）；网关建议非 root 运行；多 agent profile 互相隔离 HERMES_HOME。

---

## 9. 设计原则总结与借鉴价值

官方六条设计原则（`architecture.md`）：

| 原则 | 落地 |
|---|---|
| Prompt 稳定性 | 系统提示词会话内不变；除显式用户动作（/model）外无破缓存变更 |
| 可观察执行 | 每次工具调用经回调对用户可见（CLI spinner / 网关进度消息） |
| 可中断 | API 调用与工具执行都可被输入或信号中途取消 |
| 平台无关核心 | 一个 AIAgent 类服务所有端，差异留在入口 |
| 松耦合 | MCP/插件/记忆提供方全部注册表模式 + check_fn 门控 |
| Agent 隔离 | 每个 profile 独立 HERMES_HOME/配置/记忆/会话/网关 PID，可并行 |

对正在调研 super-agent / durable agent 架构的读者，Hermes 最值得抄的作业：

1. **把提示词面当成受 CI 审查的交付物**（prompt surface 快照 + token 增量评审），提示词回归从"玄学"变成 diff；
2. **缓存稳定性作为一等约束**驱动整个上下文设计（三层提示词、one-shot note 通道、记忆延迟可见、压缩是唯一例外）；
3. **单机 SQLite 也能做 durable 派工**：epoch 围栏、输入准入 FIFO、worker 回执台账、恢复时拒拷半截台账——不引入消息队列就拿到了"服务重启后工单接着办"的语义；
4. **学习闭环的克制设计**：记忆/技能都有硬性字符预算与"修补优先"策略，Curator 只归档不删除、承认使用计数不构成价值证据——知识治理先行，效果反馈闭环留白（也正是其被指出的短板）；
5. **安全底线不可配置**（HARDLINE 模式 YOLO 也不放行）、无人值守 fail closed、审批超时拒绝；
6. **产品即数据管线**：轨迹导出与批量运行器让 Agent 产品直接服务于自家模型训练飞轮。

局限与取舍（同样值得注意）：

- 核心循环是**同步单会话**模型，多任务并行靠子代理/kanban 外挂，而非异步运行时原生调度（对比 AgentScope Durable 的 async subagent + 运行时派工）；
- 学习闭环**缺少效果验证**：新技能是否真的提升成功率没有量化反馈（外部分析的核心批评）；
- 网关单进程承载所有平台，扩展靠 multiplex profile 与 relay 连接器，尚无原生水平扩展；
- 记忆快照延迟到下个会话生效，会话中途"学会"的东西当前会话用不上（缓存优先的代价）。

---

## 10. 参考资料

- 仓库：<https://github.com/NousResearch/hermes-agent>（v1.0.6，commit `0618a804`）
- 官方文档：<https://hermesagent.com/docs/>（架构总览、Agent Loop、Prompt Assembly、Context Compression & Caching、Session Storage、Gateway Internals、Cron Internals、Tools Runtime、Trajectory Format 等开发者指南；本文事实均与仓库内 `apps/docs/content/en/developer-guide/*.md` 及源码核对）
- 技能标准：[agentskills.io](https://agentskills.io)；用户建模：[plastic-labs/honcho](https://github.com/plastic-labs/honcho)
- 相关外部分析：《AgentScope Durable 把 Super-agent 架构带到企业级分布式场景》（阿里云云原生公众号，2026-12）——对 Hermes"进化"边界的批评见本文 §7

*本文由自动化 agent 基于公开仓库源码与文档整理，如与上游最新版本不一致，以上游为准。*
