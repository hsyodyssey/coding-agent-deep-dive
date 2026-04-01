[← 上一篇：我们可以学习什么](01-lessons-learned.md) | [返回首页](../README.md) | [下一篇：附录 →](03-appendix.md)

---


# 第二部分：详细对比分析

以下是三个代码库逐模块的完整技术对比。每个小节都包含架构图、核心代码片段和对比表格。

## 2.1 全局概览

| 维度 | Claude Code | Codex (OpenAI) | OpenCode (Anomaly) |
|------|-------------|-----------------|---------------------|
| **语言** | TypeScript (Bun) | Rust + Node.js 包装 | TypeScript (Bun + Effect-TS) |
| **模型** | Anthropic Claude 系列 | OpenAI GPT/o 系列 | 多提供方 |
| **界面** | CLI (Ink TUI) + IDE + Web | CLI (Ratatui TUI) + IDE | CLI + 桌面 + Web |
| **仓库** | 单包 | 83 crate 的 Rust workspace | ~20 包的 Turbo monorepo |
| **工具** | ~50 内置（~20 常驻 + ~30 按功能开关启用） | ~20 核心 + MCP 扩展 | ~20 内置 + 插件 |
| **记忆** | 文件 memdir + 三级压缩 | 两阶段提取/整合 + SQLite | 压缩 + 修剪 |
| **开源** | 否 | 是 (Apache 2.0) | 是 |

三者的共同基因：一个循环——发消息给 LLM，拿到文本和工具调用，执行工具，把结果喂回去。分歧在细节：工具的类型系统怎么设计、上下文窗口怎么管理、提示词怎么写、运行时怎么部署。

---

## 2.2 架构总览

### Claude Code — 流式生成器驱动的单体

Claude Code 用 Bun 构建，React Ink 画终端界面。架构的核心特征是 `query()` 函数是一个 `AsyncGenerator`——它一边从 API 拉流式响应，一边 yield 事件给调用者，同时在循环内管理压缩、工具执行、附件注入等一系列副作用。

```mermaid
flowchart TB
    subgraph entrypoints [入口]
        CLI["CLI (cli.tsx)"]
        SDK["SDK (QueryEngine.ts)"]
        MCP_S["MCP 服务器 (mcp.ts)"]
    end

    subgraph core [核心循环]
        query["query() / queryLoop()"]
        streaming["StreamingToolExecutor"]
        orch["toolOrchestration: runTools()"]
        exec["toolExecution: runToolUse()"]
    end

    subgraph tools [工具系统]
        buildTool["buildTool() 工厂"]
        toolsTs["tools.ts: getAllBaseTools()"]
        mcpTools["MCP 工具集成"]
    end

    subgraph memory [记忆/上下文]
        micro["微压缩"]
        auto["自动压缩"]
        full["完整压缩"]
        memdir["Memdir (持久化)"]
    end

    subgraph prompts [系统提示词]
        sections["systemPromptSections"]
        getSystemPrompt["getSystemPrompt()"]
        buildEffective["buildEffectiveSystemPrompt()"]
    end

    CLI --> query
    SDK --> query
    MCP_S --> exec
    query --> streaming
    query --> orch
    orch --> exec
    exec --> buildTool
    toolsTs --> buildTool
    mcpTools --> toolsTs
    query --> micro
    query --> auto
    auto --> full
    query --> getSystemPrompt
    getSystemPrompt --> sections
    buildEffective --> getSystemPrompt
    memdir --> getSystemPrompt
```

**核心源文件定位：**
| 模块 | 路径 | 关键符号 |
|------|------|----------|
| 智能体循环 | `claudecode/sourcecode/src/query.ts` | `queryLoop()` |
| 工具类型 | `claudecode/sourcecode/src/Tool.ts` | `buildTool()` :783, `TOOL_DEFAULTS` :757 |
| 工具注册 | `claudecode/sourcecode/src/tools.ts` | `getAllBaseTools()`, `assembleToolPool()` |
| 工具编排 | `claudecode/.../services/tools/toolOrchestration.ts` | `partitionToolCalls()` :91, `runTools()` |
| 工具执行 | `claudecode/.../services/tools/toolExecution.ts` | `runToolUse()`, `checkPermissionsAndCallTool()` |
| 提示词 | `claudecode/sourcecode/src/constants/prompts.ts` | `getSystemPrompt()` :444 |
| 提示词优先级 | `claudecode/sourcecode/src/utils/systemPrompt.ts` | `buildEffectiveSystemPrompt()` :41 |
| 压缩 | `claudecode/.../services/compact/` | `autoCompact.ts`, `microCompact.ts`, `compact.ts` |
| 记忆 | `claudecode/sourcecode/src/memdir/memdir.ts` | `loadMemoryPrompt()` |

### Codex — SQ/EQ 协议驱动的 Rust 引擎

Codex 用 Rust 写核心、Node.js 做 npm 分发包装。最突出的架构特征是 SQ/EQ 协议——所有客户端（TUI、VS Code、SDK）都通过提交队列发 `Submission`，通过事件队列收 `Event`。这个协议定义在独立的 `protocol` crate 里，确保了核心引擎和客户端的完全解耦。

```mermaid
flowchart TB
    subgraph clients [客户端]
        TUI["TUI (Ratatui)"]
        VSCode["VS Code 扩展"]
        PythonSDK["Python SDK"]
    end

    subgraph appServer [应用服务器]
        stdio["stdio"]
        ws["WebSocket"]
        inproc["进程内"]
        msgProc["MessageProcessor"]
    end

    subgraph core [核心引擎]
        subLoop["submission_loop()"]
        runTurn["run_turn()"]
        sampling["run_sampling_request()"]
    end

    subgraph toolSystem [工具系统]
        toolsCrate["tools crate"]
        registry["ToolRegistry"]
        orchestrator["ToolOrchestrator"]
        router["ToolRouter"]
        handlers["Handlers"]
    end

    subgraph memorySystem [记忆/上下文]
        ctxMgr["ContextManager"]
        memories["Memories (两阶段)"]
        stateDB["State (SQLite)"]
    end

    TUI --> stdio
    VSCode --> ws
    PythonSDK --> inproc
    stdio --> msgProc
    ws --> msgProc
    inproc --> msgProc
    msgProc --> subLoop
    subLoop --> runTurn
    runTurn --> sampling
    sampling --> router
    router --> registry
    registry --> orchestrator
    orchestrator --> handlers
    toolsCrate --> router
    runTurn --> ctxMgr
    memories --> stateDB
```

**核心源文件定位：**
| 模块 | 路径 | 关键符号 |
|------|------|----------|
| 事件泵 | `codex/codex-rs/core/src/codex.rs` | `submission_loop()` :4360 |
| 采样循环 | 同上 | `run_turn()` :5655 |
| 工具定义 | `codex/codex-rs/tools/src/tool_definition.rs` | `ToolDefinition` :7 |
| 工具注册 | `codex/codex-rs/core/src/tools/registry.rs` | `ToolHandler` trait :39, `dispatch_any()` |
| 工具编排 | `codex/codex-rs/core/src/tools/orchestrator.rs` | `ToolOrchestrator` :35, `run()` |
| 工具路由 | `codex/codex-rs/core/src/tools/router.rs` | `ToolRouter`, `build_tool_call()` |
| 上下文 | `codex/codex-rs/core/src/context_manager/history.rs` | `ContextManager`, `for_prompt()` |
| 记忆 | `codex/codex-rs/core/src/memories/` | `phase1.rs`, `phase2.rs`, `storage.rs` |
| 协议 | `codex/codex-rs/protocol/src/protocol.rs` | `Op` 枚举, `Submission` |
| 提示词 | `codex/codex-rs/core/prompt.md` | 整体 Markdown (~276 行) |

### OpenCode — Effect-TS 服务层架构

OpenCode 用 Effect-TS 做依赖注入和并发管理。每个核心组件（工具注册表、会话处理器、LLM 集成、压缩服务）都是一个 Effect Service，通过 Layer 组合。这是三者中服务间类型安全做得最好的。

```mermaid
flowchart TB
    subgraph entrypoints [入口]
        CLI_OC["CLI (yargs)"]
        Server["HTTP 服务器 (Hono)"]
        Desktop["桌面端 (Electron/Tauri)"]
    end

    subgraph effectRuntime [Effect 运行时]
        makeRuntime["makeRuntime()"]
        runner["Runner"]
        instanceState["InstanceState"]
    end

    subgraph sessionLayer [会话层]
        promptSvc["SessionPrompt.loop()"]
        processor["SessionProcessor"]
        llm["LLM.stream()"]
    end

    subgraph toolLayer [工具层]
        toolDefine["Tool.define()"]
        toolReg["ToolRegistry"]
        mcpClient["MCP Client"]
        plugins["Plugin System"]
    end

    subgraph memoryLayer [记忆/上下文]
        compaction["SessionCompaction"]
        prune["Prune"]
        messageV2["MessageV2"]
    end

    subgraph agentLayer [智能体层]
        agentDef["Agent.Info (Zod)"]
        builtIn["内置智能体"]
        generate["Agent.generate()"]
    end

    CLI_OC --> makeRuntime
    Server --> makeRuntime
    Desktop --> makeRuntime
    makeRuntime --> runner
    runner --> promptSvc
    promptSvc --> processor
    processor --> llm
    promptSvc --> toolReg
    toolReg --> toolDefine
    toolReg --> mcpClient
    toolReg --> plugins
    promptSvc --> compaction
    compaction --> prune
    promptSvc --> agentDef
    agentDef --> builtIn
    llm --> messageV2
```

**核心源文件定位：**
| 模块 | 路径 | 关键符号 |
|------|------|----------|
| 智能体循环 | `opencode/.../session/prompt.ts` | `SessionPrompt` :65, `runLoop()` |
| 流处理器 | `opencode/.../session/processor.ts` | `SessionProcessor`, `DOOM_LOOP_THRESHOLD` :23 |
| LLM | `opencode/.../session/llm.ts` | `LLM.stream()` |
| 工具定义 | `opencode/.../tool/tool.ts` | `Tool.Def` :28, `Tool.define()` |
| 工具注册 | `opencode/.../tool/registry.ts` | `ToolRegistry.Interface` |
| 提示词 | `opencode/.../session/system.ts` | `SystemPrompt.provider()` :20 |
| 提示词模板 | `opencode/.../session/prompt/*.txt` | `anthropic.txt`, `default.txt`, `codex.txt` 等 |
| 压缩 | `opencode/.../session/compaction.ts` | `isOverflow()`, `prune()`, `process()` |
| 智能体 | `opencode/.../agent/agent.ts` | `Agent.Info` (Zod schema) |
| 权限 | `opencode/.../permission/index.ts` | `Permission.ask()`, `Ruleset` |

---

## 2.3 系统提示词设计

### 组装策略对比

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **格式** | 动态 TypeScript 组装（`string[]`） | 静态 Markdown 编译时嵌入 | 按提供方的静态 `.txt` 文件 |
| **主入口** | `getSystemPrompt()` — `prompts.ts:444` | `include_str!("prompt.md")` | `SystemPrompt.provider()` — `system.ts:20` |
| **段落数** | ~15 个动态段落 | 整体 ~276 行 + 模型变体 | 按提供方模板 ~80-106 行 + 环境 + 技能 |
| **缓存** | 静态/动态分割 + 段落级 memoization | 编译时固定 | 无显式缓存 |
| **变体** | `feature()` 构建时 DCE + `USER_TYPE` | 按模型的 `.md` 文件 | 按提供方的 `.txt` 文件 |

Claude Code 的提示词组装在生产环境中经历了大量迭代。从源码可以看到它对缓存命中率的执念：每个动态段落都通过 `systemPromptSection()` 注册，只在 `/clear` 或 `/compact` 时失效；少数必须每轮重算的段落（比如 MCP 指令——因为 MCP 服务器可能随时连断）用 `DANGEROUS_uncachedSystemPromptSection()` 标记，函数名本身就是警告。

### 优先级机制

Claude Code 实现了最完整的优先级链（`systemPrompt.ts:41` — `buildEffectiveSystemPrompt()`）：

```
0. Override（循环模式，完全替换）
1. Coordinator（协调器模式，替换默认）
2. Agent（智能体定义中的提示词——在主动模式下追加，否则替换）
3. Custom（--system-prompt CLI 参数，替换默认）
4. Default（标准 getSystemPrompt() 输出）
+ appendSystemPrompt — 始终追加，除非 override 生效
```

Codex 的注入方式是分层标签：基础指令始终存在，`<user_instructions>` 来自 AGENTS.md，`<environment_context>` 来自运行时——这些标签定义在 `protocol.rs:86-100`。

OpenCode 在 `LLM.stream()` 内部做拼接：智能体提示词 || 提供方模板 + 环境 + 技能 + 用户覆盖。

### 提示词内容对比

| 主题 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **身份** | "帮助用户完成软件工程任务的交互式智能体" | "运行在 Codex CLI 中的终端编码助手" | "OpenCode，地球上最好的编码智能体" |
| **简洁性** | "工具调用间 ≤25 词"（内部版） | 前言简短；详细的最终答案格式 | "少于 4 行"、"最好单词回答" |
| **工具策略** | 强制偏好，逐个列出替代方案 | "优先 `rg`"、"优先 `apply_patch`" | "尽量用专用工具而非 bash" |
| **安全** | OWASP Top 10、可逆性分析、风险操作分类 | 最小变更哲学 | 安全强调，禁止随意加注释 |
| **代码风格** | "三行相似代码优于过早抽象" | "根因修复，最小变更" | "遵循现有约定" |
| **自主性** | "持续到任务完成" + 安全护栏 | "持续到查询完全解决" | 因模板而异 |

---

## 2.4 工具系统

### 工具定义的三种范式

**Claude Code** — 宽松对象 + 工厂默认值：

```typescript
// 📍 claudecode/sourcecode/src/Tool.ts:757
const TOOL_DEFAULTS = {
    isEnabled: () => true,
    isConcurrencySafe: () => false,  // 保守默认
    isReadOnly: () => false,
    isDestructive: () => false,
    checkPermissions: async (input) => ({ behavior: 'allow', updatedInput: input }),
}

// :783
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
    return { ...TOOL_DEFAULTS, userFacingName: () => def.name, ...def }
}
```

**Codex** — Rust trait 系统 + 类型分层：

```rust
// 📍 codex/codex-rs/tools/src/tool_definition.rs:7
pub struct ToolDefinition {
    pub name: String,
    pub description: String,
    pub input_schema: JsonSchema,
    pub output_schema: Option<JsonValue>,
    pub defer_loading: bool,
}

// 📍 codex/codex-rs/core/src/tools/registry.rs:39
pub trait ToolHandler: Send + Sync {
    type Output: ToolOutput + 'static;
    fn kind(&self) -> ToolKind;
    async fn is_mutating(&self, invocation: &ToolInvocation) -> bool;
    async fn handle(&self, invocation: ToolInvocation) -> Result<Self::Output, FunctionCallError>;
}
```

**OpenCode** — Zod schema + Effect 上下文：

```typescript
// 📍 opencode/packages/opencode/src/tool/tool.ts:28
export interface Def<P extends z.ZodType, M extends Metadata> {
    description: string
    parameters: P
    execute(args: z.infer<P>, ctx: Context): Promise<{
        title: string, metadata: M, output: string, attachments?: FilePart[]
    }>
}
```

### 注册与发现

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **入口** | `getAllBaseTools()` — `tools.ts` | `ToolRegistryBuilder::build()` | `ToolRegistry.Layer` — `registry.ts` |
| **功能开关** | `feature()` DCE + `process.env` | 编译时 `cfg` + `ToolsConfig` | 功能标志 + 按模型过滤 |
| **MCP 合并** | `assembleToolPool()` 内置优先 | `from_config()` 统一合并 | `resolveTools()` 中合并 |
| **延迟加载** | ToolSearch 惰性发现 | `defer_loading` 标志 | 不支持 |
| **插件** | 仅 MCP | MCP + 动态工具 | `Plugin.Service` 钩子 |

### 执行管线对比

**Claude Code — 批次分区并行执行**（源码入口：`toolOrchestration.ts:91`）：
```
模型响应 → partitionToolCalls() → [并发批次, 串行批次, ...]
    并发批次 → runToolsConcurrently() → runToolUse() × N
    串行批次 → runToolsSerially()    → runToolUse() × 1
每个 runToolUse(): Zod 验证 → 回填 → PreToolUse 钩子 → 权限 → tool.call() → PostToolUse 钩子
```

**Codex — 编排式沙箱执行**（源码入口：`orchestrator.rs:35`）：
```
模型响应 → ToolRouter.build_tool_call() → ToolInvocation
    → ToolRegistry.dispatch_any() → PreToolUse 钩子 → 变更门控
    → ToolOrchestrator.run() → 审批 → 沙箱选择 → 执行 → (失败则升级重试)
```

**OpenCode — 流事件驱动**（源码入口：`processor.ts:23`）：
```
LLM.stream() → Event 流 → handleEvent()
    tool-call → Permission.ask() → tool.execute()
    → 死循环检测 (3次相同调用)
    → "compact" | "stop" | "continue"
```

### 工具清单：三家各自带了什么

弄清楚每个 Agent 到底有多少工具、哪些是常驻哪些是按需启用，对理解它们的能力边界有直接帮助。下面是从源码中逐个数出来的。

**Claude Code — 50+ 定义，~20 常驻**

工具注册入口在 `claudecode/sourcecode/src/tools.ts:193` 的 `getAllBaseTools()`。按是否常驻分：

| 类别 | 工具名 | 常驻 | 说明 |
|------|--------|------|------|
| 子智能体 | Agent, TaskOutput, TaskStop | 是 | 生成子 Agent 执行复杂任务；TaskOutput 读取子任务输出 |
| Shell | Bash, PowerShell | Bash 常驻 | PowerShell 仅 Windows |
| 文件操作 | FileRead, FileEdit, FileWrite, NotebookEdit | 是 | 核心 CRUD；NotebookEdit 处理 .ipynb |
| 搜索 | Glob, Grep, ToolSearch | 有条件 | 有嵌入式搜索时 Glob/Grep 不加载；ToolSearch 用于延迟发现 |
| 网络 | WebFetch, WebSearch | 是 | HTTP 抓取和搜索引擎查询 |
| 计划/模式 | EnterPlanMode, ExitPlanMode, Brief | 是 | 计划模式切换；Brief 控制输出简洁度 |
| 用户交互 | AskUserQuestion, SendMessage, TodoWrite | 是 | 向用户提问、发送消息、管理待办 |
| 扩展 | Skill, MCP, ListMcpResources, ReadMcpResource | 是 | 技能系统和 MCP 协议工具 |
| 高级（按功能开关） | TaskCreate/Get/Update/List, Team\*, Cron\*, Worktree\*, LSP, WebBrowser, REPL, Monitor, Workflow, Sleep, Snip, ... | 否 | 约 30 个工具通过 `feature()` 或环境变量门控 |

Claude Code 的工具调用方式：模型在响应中返回 `tool_use` 块（Anthropic Messages API 的标准格式），每个块包含 `name` + `input` JSON。CLI 侧用 `findToolByName()` 查找工具（支持别名），然后走 `runToolUse()` 管线。**一次模型响应可以包含多个 tool_use 块**，Claude Code 会用 `partitionToolCalls()` 分批并发执行。

**Codex — ~25 内置 + MCP/动态扩展**

工具注册入口在 `codex/codex-rs/core/src/tools/spec.rs`，通过 `register_handler()` 逐个注册。去掉别名和测试工具后的清单：

| 类别 | 工具名 | 说明 |
|------|--------|------|
| Shell | shell (+ container.exec, local\_shell 别名), shell\_command | shell 执行命令；shell\_command 是变体 |
| 统一执行 | exec\_command, write\_stdin | 代码模式下的统一执行接口 |
| 文件操作 | apply\_patch, list\_dir | apply\_patch 是 Codex 的核心文件编辑工具（非 read/write 分离） |
| JS 运行时 | js\_repl, js\_repl\_reset | 内嵌 JS REPL 环境 |
| 搜索/发现 | tool\_search, tool\_suggest | 工具延迟发现和推荐 |
| 用户交互 | request\_user\_input, request\_permissions | 请求用户输入和权限提升 |
| 计划 | update\_plan | 更新执行计划 |
| 资源 | list\_mcp\_resources, list\_mcp\_resource\_templates, read\_mcp\_resource | MCP 资源操作 |
| 视觉 | view\_image | 图像查看 |
| 多智能体 v2 | spawn\_agent, send\_message, assign\_task, wait\_agent, close\_agent, list\_agents | 6 个工具组成完整的多智能体协调 |
| 多智能体 v1 | spawn\_agent, send\_input, wait\_agent, close\_agent, resume\_agent | v1 版（v1/v2 二选一） |
| 批量任务 | spawn\_agents\_on\_csv, report\_agent\_job\_result | CSV 驱动的批量智能体任务 |
| MCP/动态 | (按连接动态注册) | MCP 服务器工具和配置中的动态工具 |

Codex 的工具调用方式：模型通过 OpenAI Responses API 返回 `function_call` 类型的 item。`ToolRouter.build_tool_call()` 把 API 响应解析为 `ToolInvocation`，`ToolRegistry.dispatch_any()` 根据名称查找 `ToolHandler` 并分发。和 Claude Code 不同，**Codex 的 apply_patch 工具同时承担了读和写的职责**（通过 patch 格式描述变更），不像 Claude Code 分成 Read/Edit/Write 三个工具。

**OpenCode — 20 内置 + 插件**

工具注册入口在 `opencode/packages/opencode/src/tool/registry.ts`，通过扫描 `tool/` 目录下的 `Tool.define()` 调用自动收集：

| 类别 | 工具名 | 说明 |
|------|--------|------|
| Shell | bash | 带 tree-sitter 安全分析 |
| 文件操作 | read, write, edit, multiedit, apply\_patch, ls | edit 用模糊匹配替换；multiedit 批量编辑 |
| 搜索 | grep, glob, codesearch | codesearch 是语义搜索 |
| 网络 | webfetch, websearch | |
| 子智能体 | task, batch | task 启动子会话；batch 并行多任务 |
| 用户交互 | question, todo | |
| 计划 | plan (两个变体) | 创建和更新计划 |
| 扩展 | skill, lsp | LSP 集成、技能系统 |
| 内部 | invalid | 处理无法识别的工具调用，返回错误信息让模型重试 |

OpenCode 的工具调用方式：Vercel AI SDK 的 `streamText()` 自动处理模型返回的工具调用事件。`SessionProcessor` 在流事件中捕获 `tool-call` 事件，用 `Permission.ask()` 检查权限后调用 `tool.execute()`。一个独特设计是 **`invalid` 工具**——当模型调用了不存在的工具时，`experimental_repairToolCall` 先尝试大小写修复，修复不了就路由到 `invalid` 工具，该工具返回错误提示让模型重试，而不是让整个流程崩溃。

### 工具调用方式对比

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **API 格式** | Anthropic `tool_use` 块 | OpenAI `function_call` item | Vercel AI SDK 统一 `tool-call` |
| **查找机制** | `findToolByName()` + 别名表 | `ToolRegistry` HashMap + 别名 | 名称直接匹配 + 大小写修复 |
| **无效调用处理** | 返回错误结果给模型 | 返回 `ToolError` | 路由到 `invalid` 工具 |
| **输入验证** | Zod schema + `validateInput()` | JSON Schema + Rust 类型 | Zod schema（`Tool.define()` 自动注入） |
| **输出截断** | 大结果写磁盘、保留引用 | 按配置截断 | `Truncate.output()` 自动截断 |
| **核心编辑工具** | FileRead + FileEdit + FileWrite（分离） | apply\_patch（统一 patch 格式） | read + edit + write + multiedit（分离 + 批量） |
| **子智能体** | Agent（复用 query()） | spawn/close/wait/send（邮箱模型） | task（新 session loop） |

### 并发模型

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **并行调用** | `isConcurrencySafe` 批次分区 | `supports_parallel_tool_calls` 标记 | 依赖 LLM SDK |
| **流式执行** | `StreamingToolExecutor` 响应未完即开始 | 采样循环内顺序 | 流处理内顺序 |
| **错误传播** | Bash 错误中止兄弟；其他独立 | 不级联 | 关键错误时流中止 |
| **最大并发** | 可配置，默认 10 | 按工具规格 | 无限制 (Effect 纤程) |

---

## 2.5 记忆与上下文管理

### 短期上下文

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **结构** | `Message[]` 可变数组 | `Vec<ResponseItem>` — `ContextManager` | `MessageV2.WithParts[]` |
| **Token 追踪** | 外部估算 + API 用量 | 字节启发式 + API 用量 | 部件级追踪 `StepFinishPart` |
| **规范化** | `normalizeMessagesForAPI()` | `for_prompt()` 按模态剥离 | `toModelMessages()` 处理压缩/待处理 |
| **回滚** | 压缩边界标记 | `drop_last_n_user_turns()` | 会话级还原 |

### 压缩策略

**Claude Code — 三级压缩**（详见 1.3 节）：

```mermaid
flowchart LR
    subgraph tier1 [L1 微压缩]
        timeBasedMC["基于时间：清旧结果"]
        cachedMC["缓存：cache-editing API"]
    end

    subgraph tier2 [L2 自动压缩]
        threshold["Token 阈值"]
        sessionMem["会话记忆压缩"]
        fullCompact["回退到 L3"]
    end

    subgraph tier3 [L3 完整压缩]
        forkAgent["派生智能体摘要"]
        ptlRetry["PTL 重试"]
        attachments["压缩后附件"]
    end

    everyTurn["每轮"] --> tier1
    overThreshold["超阈值"] --> tier2
    tier2 --> tier3
    tier3 --> forkAgent --> ptlRetry --> attachments
```

**Codex — 简单压缩 + 两阶段长期记忆**：

```mermaid
flowchart TB
    subgraph shortTerm [短期]
        compact["检查点压缩"]
        handoff["LLM 交接摘要 (10行提示词)"]
    end

    subgraph longTerm [长期]
        subgraph phase1 [阶段一：提取]
            rollouts["选取 rollouts"]
            extract["并发提取 (8路)"]
            rawMem["原始记忆"]
        end

        subgraph phase2 [阶段二：整合]
            lock["全局锁"]
            merge["合并"]
            agent["整合智能体"]
            files["MEMORY.md + summary + skills/"]
        end
    end

    compact --> handoff
    rollouts --> extract --> rawMem
    rawMem --> lock --> merge --> agent --> files
    files -.->|"注入系统提示词"| compact
```

**OpenCode — 修剪 + 摘要**：

```mermaid
flowchart LR
    overflow["Token 溢出"] --> prune["修剪旧输出 (保护 40K)"]
    prune --> create["CompactionPart"]
    create --> process["摘要智能体"]
    process --> summary["替换历史"]
    summary --> replay["重放末条用户消息"]
```

### 长期记忆

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **存储** | `~/.claude/projects/<cwd>/memory/` | `$CODEX_HOME/memories/` + SQLite | 无 |
| **类型** | 4 类：偏好/反馈/上下文/参考 | 原始→手册+摘要+技能 | — |
| **写入** | 主题文件 + MEMORY.md 索引 | 两阶段流水线 | — |
| **读取** | 每轮注入系统提示词 | summary 在提示词；MEMORY.md 关键词搜索 | — |
| **跨会话** | 是 (按项目) | 是 (全局) | 否 |

---

## 2.6 智能体循环与编排

### 核心循环模式

**Claude Code** — AsyncGenerator 状态机：

```typescript
// 📍 claudecode/sourcecode/src/query.ts — queryLoop()
async function* queryLoop(params, consumedCommandUuids) {
    let state: State = { messages, toolUseContext, autoCompactTracking, ... }
    while (true) {
        // 1. 预处理：技能预取、工具结果预算、截断、微压缩
        // 2. 系统提示词组装
        // 3. 自动压缩检查
        // 4. 流式 API 调用
        // 5. 流式工具执行（与 API 响应并发）
        // 6. 恢复：提示词过长 / 输出上限
        // 7. 停止钩子
        // 8. 批量剩余工具
        // 9. 附件注入
        // 10. 轮次上限检查
        // 11. 构建下一状态 → continue
    }
}
```

终止条件：`completed` / `aborted` / `hook_stopped` / `max_turns` / `blocking_limit` / `prompt_too_long` / `model_error`。

**Codex** — 两级循环（详见 1.4 节）。

**OpenCode** — Effect-TS 流式管线：

```typescript
// 📍 opencode/packages/opencode/src/session/prompt.ts:65 — SessionPrompt
while (true) {
    const messages = await loadMessages(sessionID);
    if (isFinished(lastAssistant)) break;

    const handle = await SessionProcessor.create({ ... });
    const result = await handle.process({ system, messages, tools, ... });

    switch (result) {
        case "stop":    return lastMessage;
        case "compact": await SessionCompaction.create({ ... }); break;
        case "continue": break;
    }
}
```

概念上最清晰，Effect 运行时自动管理并发和取消。

### 多智能体协调

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **机制** | `AgentTool` → `runAgent()` 复用 `query()` | `spawn_agent` / `close_agent` / `wait_agent` | `TaskTool` → 新 `SessionPrompt.loop()` |
| **内置** | Explore、Plan、Verification | 多智能体 v1/v2 | Build、Plan、General、Explore、Compaction、Title、Summary |
| **隔离** | 独立 ToolUseContext，共享文件系统 | 邮箱 + 注册表 | 独立会话 + 智能体权限 |
| **通信** | 文本摘要返回父级 | 邮箱消息 | 部件嵌入 |

### 错误恢复

| 场景 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **提示词过长** | 折叠→响应式压缩→暴露错误 | 循环内自动压缩 | 溢出触发压缩 |
| **输出上限** | 升级到 64K → 3 次多轮恢复 | 模型自行处理 | 输出长度错误 |
| **模型错误** | 备用模型重试 | 错误事件 + 中断 | Effect 重试策略 |
| **工具错误** | 每工具错误结果；Bash 中止兄弟 | `ToolError::Rejected` | 错误部件 + 死循环检测 |
| **用户中断** | `AbortController` 级联 | `CancellationToken` | Effect 纤程中断 |

---

## 2.7 运行时基础设施

### 部署模式

| 模式 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **交互式 CLI** | Ink TUI (React) | Ratatui TUI (Rust) | Yargs + TUI |
| **非交互 CLI** | `--print` / headless | `exec` 子命令 | `run` 子命令 |
| **SDK** | `QueryEngine.ts` | Python + TypeScript SDK | JS SDK |
| **IDE** | VS Code, JetBrains | VS Code (app-server) | VS Code (SDK) |
| **MCP 服务器** | 是 | 是 | 是 |
| **Web** | claude.ai/code | 无 | opencode.ai |
| **桌面** | Mac, Windows | 无 | Electron / Tauri |
| **HTTP 服务器** | 无 | JSON-RPC app-server | Hono HTTP |

### 传输层

Claude Code 主要在进程内运行——CLI、SDK、MCP 服务器都调同一个 `query()` 函数。

Codex 的传输最完整：专用 app-server 提供 stdio（嵌入 IDE）、WebSocket（远程）、进程内（SDK）三种传输。所有流量走 SQ/EQ 协议。

OpenCode 用 Hono HTTP 服务器，提供 REST + SSE + 基本认证 + CORS。

### 配置

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **配置文件** | `.claude/settings.json` (项目+全局) | `codex.toml` / `codex.json` | `opencode.jsonc` |
| **指令文件** | `CLAUDE.md` (按目录) | `AGENTS.md` (按目录) | `AGENTS.md` |
| **环境变量** | `CLAUDE_CODE_*` | `CODEX_*` | `OPENCODE_*` |
| **权限** | default/auto/plan + allow/deny/ask | 审批+沙箱策略 | Ruleset: allow/deny/ask |

### 安全/沙箱

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **沙箱** | 权限式 (无 OS 沙箱) | OS 级 (landlock/seatbelt) | 权限式 |
| **网络** | 无控制 | 托管审批 (即时+延迟) | 无控制 |
| **审批** | `canUseTool` + 钩子 | `ExecApprovalRequirement` + `ReviewDecision` | `Permission.ask()` + 模式匹配 |
| **升级** | 钩子覆盖 | 沙箱拒绝→重新审批→绕过沙箱 | 一次/始终/拒绝 |

---

## 2.8 综合评估

### 各自优势

**Claude Code**：提示词工程最精密（分段缓存、feature flag 粒度控制）；上下文优化投入最重（三级压缩、cache-editing API、流式工具预执行）；工具数量最多（50+ 定义，约 20 个常驻加载）；持久化项目记忆。

**Codex**：安全模型最强（OS 级沙箱 + 网络审批 + 升级策略）；长期记忆最精密（两阶段流水线）；工程质量最高（Rust 类型安全 + crate 边界清晰）；协议分离支撑多客户端。

**OpenCode**：多提供方支持最好；依赖注入最强（Effect-TS Layer）；插件系统最可扩展（每层钩子）；智能体抽象最干净（Zod schema + Ruleset）。

### 各自短板

**Claude Code**：单提供方锁定；`ToolUseContext` 过度耦合（~50 字段）；功能标志组合爆炸。

**Codex**：代码库复杂度高（83 crate，单文件 7600+ 行）；绑定 OpenAI Responses API；短期压缩较简单。

**OpenCode**：无跨会话记忆；压缩仅单级；Effect-TS 学习成本高。

### 设计哲学

| 维度 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **理念** | 快速交付，重度优化 | 正确工程，全面沙箱 | 整洁组合，多方兼容 |
| **类型** | 松散对象 + 工厂默认值 | 强 trait + 类型擦除 | Zod + Effect 服务 |
| **扩展** | MCP + 技能 + 功能标志 | MCP + AGENTS.md + 动态工具 | 插件 + MCP + 配置工具 |
| **提示词** | 深度优化、缓存感知 | 干净 Markdown、编译时 | 提供方模板 |
| **记忆** | 多级压缩 | 提取→整合→服务 | 修剪→摘要 |

三家没有谁是"最佳答案"。实际操作上更务实的方式是按需拼接：**Claude Code 的提示词和压缩 + Codex 的协议和沙箱 + OpenCode 的权限和插件**，根据自己的场景组合。

