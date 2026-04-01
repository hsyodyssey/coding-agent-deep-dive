[← 返回首页](../README.md) | [下一篇：详细对比分析 →](02-detailed-comparison.md)

---

# 第一部分：我们可以学习什么

这一部分不做面面俱到的陈列，而是聚焦在"如果今天从零搭一套 Agent 系统，哪些设计决策应该参考谁"。

## 1.1 提示词工程：分段缓存是省钱的关键

三家都在系统提示词上花了大量心思，但 Claude Code 走得最远——它把提示词拆成了十几个独立段落，中间插了一个缓存边界标记，把"不会变的"和"每轮都变的"物理隔开。这不是过度设计：**边界以上的内容可以命中 Anthropic 的 prompt cache，直接省掉大量输入 token 的费用**。

看看它的实际返回结构：

```typescript
// 📍 claudecode/sourcecode/src/constants/prompts.ts:444 — getSystemPrompt()
return [
    // ——— 静态内容：身份、行为规范、工具策略、语调 ———
    getSimpleIntroSection(outputStyleConfig),
    getSimpleSystemSection(),
    getSimpleDoingTasksSection(),       // 编码风格、安全规范
    getActionsSection(),                // 操作可逆性分析指南
    getUsingYourToolsSection(tools),    // 工具使用的强制偏好
    getSimpleToneAndStyleSection(),
    getOutputEfficiencySection(),
    // ═══ 缓存边界：以上全局可缓存，以下按会话动态 ═══
    ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
    // ——— 动态内容：记忆、环境信息、MCP、语言偏好等 ———
    ...resolvedDynamicSections,
]
```

> **`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`** 定义在 `prompts.ts:114`，值是 `'__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'`。API 层根据这个标记将数组切成两半，前半段打 `scope: 'global'`。

进一步地，动态段落本身也不是每轮全部重算。Claude Code 用了两个原语来控制粒度：

```typescript
// 📍 claudecode/sourcecode/src/constants/systemPromptSections.ts
systemPromptSection('memory', () => loadMemoryPrompt())           // 缓存直到 /clear 或 /compact
DANGEROUS_uncachedSystemPromptSection('mcp_instructions', ...)    // 每轮重算，因为 MCP 服务器可能随时连接断开
```

相比之下，Codex 把提示词作为 Markdown 文件编译时嵌入二进制（`codex/codex-rs/core/prompt.md`，~276 行），不可在运行时按模块调整。OpenCode 按模型提供方选择不同的 `.txt` 模板文件（`opencode/.../session/prompt/anthropic.txt` 等），结构比 Codex 灵活，但没有做缓存分割。

**建议**：采纳 Claude Code 的分段缓存思路。具体做法是维护一个 `PromptSection[]`，每个 section 带 `{ name, compute, cacheable }` 三元组；在序列化成 API 请求时，以边界标记分割，cacheable 部分统一打缓存 scope。

---

## 1.2 工具管线：类型分层 + 并发分区的组合拳

工具系统是 Agent 的骨架。三家的做法差异很大，但各有一个亮点值得组合起来用。

**从 Codex 学类型设计**。它把工具相关的类型分成了三层，每层职责清晰：

```rust
// 📍 codex/codex-rs/tools/src/tool_definition.rs:7
pub struct ToolDefinition {       // 第一层：内部元数据，开发时用
    pub name: String,
    pub description: String,
    pub input_schema: JsonSchema,
    pub output_schema: Option<JsonValue>,
    pub defer_loading: bool,      // 支持延迟加载——工具多了之后很有用
}

// 📍 codex/codex-rs/tools/src/tool_spec.rs:15
pub enum ToolSpec { ... }         // 第二层：API 线路格式，发给模型

// ConfiguredToolSpec 包装了 ToolSpec，加上运行时标记
pub struct ConfiguredToolSpec {   // 第三层：运行时配置
    pub spec: ToolSpec,
    pub supports_parallel_tool_calls: bool,  // 并发标记
}
```

这种分层比 Claude Code 的单一 `Tool` 对象（~20 个方法塞在一起）或 OpenCode 的 Zod-only 方案都更可维护。新增工具时，你只需要关心 `ToolDefinition`；面向模型的序列化和运行时策略是独立的关注点。

**从 Claude Code 学并发执行**。当模型一次返回多个工具调用时，Claude Code 的做法是先对调用列表做一遍分区：连续的并发安全工具合并成一个并行批次，不安全的单独串行。这个分区算法很短，但效果很好：

```typescript
// 📍 claudecode/sourcecode/src/services/tools/toolOrchestration.ts:91
function partitionToolCalls(toolUseMessages, toolUseContext): Batch[] {
    return toolUseMessages.reduce((acc, toolUse) => {
        const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
        const isConcurrencySafe = /* 解析输入后判断 */
        // 连续安全的工具合并到同一批次
        if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
            acc[acc.length - 1].blocks.push(toolUse)
        } else {
            acc.push({ isConcurrencySafe, blocks: [toolUse] })
        }
        return acc
    }, [])
}
```

更进一步，Claude Code 还实现了 `StreamingToolExecutor`——在模型响应还没返回完的时候就开始执行已解析出的工具。用户能感知到的首次工具响应延迟会明显缩短。

**从 Codex 学沙箱**。如果你的 Agent 需要执行任意 shell 命令，Codex 的 `ToolOrchestrator`（`codex/codex-rs/core/src/tools/orchestrator.rs:35`）提供了一套完整的"审批 → 沙箱选择 → 执行 → 失败后升级"流程。它甚至支持"第一次用沙箱执行被拒绝后，经用户批准，第二次绕过沙箱重试"——在生产环境中，这种渐进式信任模型比"一刀切"要实际得多。

---

## 1.3 记忆管理：三级压缩打底，两阶段长记忆拔高

上下文窗口管理直接决定了 Agent 在长会话中的可用性。三家的方案从简到繁，各有取舍。

**Claude Code 的三级压缩**在短期记忆管理上做得最成体系。思路很直接——能用便宜方案解决的，不动用昂贵方案：

| 级别 | 触发时机 | 具体操作 | 成本 | 源码位置 |
|------|----------|----------|------|----------|
| L1 微压缩 | 每轮调用前 | 把旧工具结果的内容替换成 `[Old tool result content cleared]` | 接近零 | `claudecode/.../compact/microCompact.ts` |
| L2 自动压缩 | 当 token 量 > contextWindow - 33K | 先尝试会话记忆压缩，失败则回退到 L3 | 中等 | `claudecode/.../compact/autoCompact.ts:241` — `autoCompactIfNeeded()` |
| L3 完整压缩 | L2 回退或用户手动触发 | 派生一个专门的智能体来摘要整个对话 | 较高 | `claudecode/.../compact/compact.ts` — `compactConversation()` |

其中 L1 还有一个巧妙的变体：利用 Anthropic 的 cache-editing API 做"缓存友好删除"——在不破坏 prompt cache 的前提下清除旧结果。阈值常量定义在 `autoCompact.ts:62`：`AUTOCOMPACT_BUFFER_TOKENS = 13_000`。

**Codex 的两阶段长期记忆**在跨会话学习方面做得最深入。它在启动时运行一条后台流水线：

- **第一阶段**（`codex/codex-rs/core/src/memories/phase1.rs`）：从 SQLite 选取过去的会话（rollout），用轻量模型（`gpt-5.1-codex-mini`）并发提取原始记忆。最多 8 路并行。
- **第二阶段**（`codex/codex-rs/core/src/memories/phase2.rs`）：获取全局锁后，由整合智能体（`gpt-5.3-codex`）将原始记忆整合为结构化文件——`MEMORY.md`（手册式知识）、`memory_summary.md`（始终注入系统提示词的摘要）、`skills/`（可复用操作流程）。

这套流水线的提示词本身也值得一读：第一阶段的 `stage_one_system.md`（~570 行）里有一条"no-op 门控"——"未来的智能体会因为这条记忆做出更好的决策吗？如果不会，就不要写。"这种"反过来想"的约束有效避免了记忆膨胀。

**OpenCode** 的压缩相对简单：token 溢出时向后遍历消息，修剪旧工具输出（保护最近 40K token），然后跑一轮摘要智能体。没有持久化的跨会话记忆。

**建议**：v1 先实现 Claude Code 的三级压缩（工作量不大，效果可观）；v2 再加文件式长期记忆（Claude Code 的 `MEMORY.md` + 主题文件模式，实现在 `claudecode/.../memdir/memdir.ts`）；如果资源充足，v3 可以参考 Codex 的两阶段流水线做自动化记忆提取。

---

## 1.4 核心循环：把事件泵和采样循环拆开

三家的核心循环在概念上都是"while(true): 调模型 → 跑工具 → 判断是否继续"，但结构上的差异直接影响了系统的可扩展性。

Codex 把循环拆成了两层，这个设计最值得学：

```rust
// 📍 codex/codex-rs/core/src/codex.rs:4360
// 外层：纯事件泵。从提交队列取操作，分发给对应 handler。
// 它永远不阻塞在模型调用上，所以中断、配置变更、审批这些事情随时都能处理。
async fn submission_loop(sess: Arc<Session>, config: Arc<Config>, rx_sub: Receiver<Submission>) {
    while let Ok(sub) = rx_sub.recv().await {
        match sub.op {
            Op::UserTurn { .. } => handlers::user_input_or_turn(sess, ...).await,
            Op::Interrupt     => handlers::interrupt(sess, ...).await,
            Op::Shutdown      => { handlers::shutdown(sess, ...).await; break; }
            // 还有 30+ 其他操作变体：审批、MCP、回滚、记忆...
        }
    }
}

// 📍 codex/codex-rs/core/src/codex.rs:5655
// 内层：采样循环。一次用户轮次的完整生命周期。
// 反复调用模型直到它不再请求工具调用。
pub(crate) async fn run_turn(sess, turn_context, input, ...) -> Option<String> {
    loop {
        let history = sess.clone_history().await.for_prompt(&model_modalities);
        match run_sampling_request(sess, turn_context, history, ...).await {
            Ok(result) if result.needs_follow_up => {
                if token_limit_reached { run_auto_compact().await; continue; }
                // stop hooks 可以强制模型继续
            }
            Ok(_) => break,  // 模型认为任务完成
            Err(e) => { handle_error(e); break; }
        }
    }
}
```

这种分离的好处在于：
1. 外层循环的关注点是"会话级别的事件调度"，内层是"一次对话轮次的执行"
2. 同一套核心可以被 CLI、VS Code 扩展、Python SDK 等不同客户端通过同一个提交队列驱动
3. 中断处理天然正确——外层收到 `Op::Interrupt` 时，内层的 `CancellationToken` 自动级联

相比之下，Claude Code 把 10+ 种关注点揉在一个 `queryLoop()` 里（微压缩、自动压缩、流式工具执行、停止钩子、附件注入...），虽然功能强大但维护成本高。OpenCode 的 Effect-TS 流式管线概念上最清晰，但 Effect 的学习曲线对团队来说是个实际障碍。

---

## 1.5 值得直接复用的抽象

下面这些模式可以几乎不做修改地搬到自己的系统中：

| 抽象 | 来源 | 做什么 | 源码位置 |
|------|------|--------|----------|
| `buildTool()` + 保守默认值 | Claude Code | 所有新工具只需声明自己"特别"的部分，`isConcurrencySafe: false`、`isReadOnly: false` 等默认值保证安全兜底 | `claudecode/.../Tool.ts:757` — `TOOL_DEFAULTS`；`:783` — `buildTool()` |
| `partitionToolCalls()` | Claude Code | 10 行代码实现最优工具并发——连续安全工具并行，非安全串行 | `claudecode/.../toolOrchestration.ts:91` |
| SQ/EQ 协议分离 | Codex | 核心引擎与客户端完全解耦；`Submission` 进、`Event` 出，支撑 N 种客户端 | `codex/.../protocol/src/protocol.rs` — `Op` 枚举 |
| `Permission.ask()` + Ruleset | OpenCode | 最干净的权限模型：`Rule[]` 数组，每条规则指定 `permission` + `pattern` + `action(allow/deny/ask)` | `opencode/.../permission/index.ts` |
| `Tool.define()` 自动验证+截断 | OpenCode | 工厂函数自动注入 Zod 输入验证和输出截断，工具作者不需要手写样板代码 | `opencode/.../tool/tool.ts:28` — `Def` 接口 |
| 三级压缩阈值体系 | Claude Code | L1 每轮清旧结果 → L2 超阈值时摘要 → L3 完整压缩；渐进式成本控制 | `claudecode/.../compact/autoCompact.ts:62` — 阈值常量 |
| 死循环检测 | OpenCode | 连续 3 次相同工具调用自动触发权限确认，防止模型陷入无意义重试 | `opencode/.../processor.ts:23` — `DOOM_LOOP_THRESHOLD = 3` |

---

## 1.6 踩过的坑——建议避免的设计

| 反模式 | 出处 | 问题在哪 | 怎么改 |
|--------|------|----------|--------|
| ~50 字段的上下文包 | Claude Code `ToolUseContext` | 几乎所有组件都依赖这个巨型对象，增删字段牵一发动全身 | 拆成独立的 PermissionCtx、SessionCtx、FileCtx 等小接口 |
| 7600 行的单文件 | Codex `codex.rs` | `submission_loop`、`run_turn`、所有 handler 都在一个文件里 | 按职责拆文件：event_dispatch.rs、turn.rs、handlers/ |
| 无跨会话记忆 | OpenCode | Agent 每次启动都是"失忆"状态，用户被迫反复交代同样的偏好 | 至少实现文件式 MEMORY.md，成本极低 |
| 编译时嵌入提示词 | Codex `include_str!` | 无法根据运行时的工具列表、模型能力动态调整提示词内容 | 运行时组装 + 缓存，参考 Claude Code 方案 |
| Effect-TS 全栈 | OpenCode | 团队需要同时掌握 TypeScript 和 Effect 两套心智模型，onboarding 成本翻倍 | 核心逻辑用标准 async/await，只在需要结构化并发管理的层引入 Effect |

---

## 1.7 推荐的架构蓝图与实施路线

综合三家的优势，推荐的架构如下：

```mermaid
flowchart TB
    subgraph transport [传输层]
        stdio["stdio (嵌入 IDE)"]
        http["HTTP/SSE (Web/桌面)"]
        ws["WebSocket (远程)"]
    end

    subgraph protocol [协议层 — 参考 Codex SQ/EQ]
        SQ["提交队列 Submission"]
        EQ["事件队列 Event"]
    end

    subgraph core [核心引擎]
        eventPump["事件泵 (外层循环)"]
        turnLoop["采样循环 (内层循环)"]
        contextMgr["上下文管理器"]
    end

    subgraph toolPipeline [工具管线 — 参考 Claude Code + Codex]
        registry["工具注册表"]
        partitioner["批次分区器"]
        orchestrator["执行编排器 (审批+沙箱)"]
        handlers["工具处理器"]
    end

    subgraph memoryStack [记忆栈 — 参考 Claude Code 三级]
        microCompact["L1: 微压缩 (每轮)"]
        autoCompact["L2: 自动压缩 (阈值)"]
        fullCompact["L3: 完整压缩 (摘要)"]
        longTermMem["长期记忆 (文件式)"]
    end

    subgraph promptEngine [提示词引擎 — 参考 Claude Code 分段]
        staticSections["静态段 (可缓存)"]
        boundary["缓存边界"]
        dynamicSections["动态段 (记忆+环境+插件)"]
    end

    transport --> SQ
    EQ --> transport
    SQ --> eventPump
    eventPump --> turnLoop
    turnLoop --> contextMgr
    turnLoop --> partitioner
    partitioner --> orchestrator
    orchestrator --> handlers
    registry --> partitioner
    turnLoop --> microCompact
    microCompact --> autoCompact
    autoCompact --> fullCompact
    longTermMem --> dynamicSections
    staticSections --> boundary --> dynamicSections
```

**分阶段落地路线**：

| 阶段 | 目标 | 核心工作 | 参考来源 |
|------|------|----------|----------|
| **Phase 1 — MVP** | 跑通基本可用的 Agent | SQ/EQ 双层循环 + 4 个基础工具 (Shell/Read/Write/Edit) + 单级压缩 | Codex 循环结构 |
| **Phase 2 — 安全** | Agent 变得可信赖 | 权限系统 (Ruleset) + 工具并发分区 + MCP 集成 + 工具注册表 | OpenCode 权限 + Claude Code 并发 |
| **Phase 3 — 记忆** | 长会话稳定运行、跨会话连续 | 三级压缩 + 文件式长期记忆 + 分段缓存提示词引擎 | Claude Code 全套 |
| **Phase 4 — 平台** | 从 CLI 工具变成平台 | app-server 传输层 + SDK + IDE 扩展 + 多智能体协调 | Codex 传输 + Claude Code 子智能体 |

---

## 1.8 深入运行机制：循环本质、流式传输、缓存经济学与无状态设计

前面几节侧重架构决策层面的"学什么"，这一节往下钻一层，从运行时行为的角度把三个系统摊开来看。很多文章（包括近期社区里对 Claude Code 的一些源码拆解）都注意到了一个有趣的事实：**Claude Code 的整个 Agent 框架本质上就是一个 while 循环**。但这个观察如果只停留在 Claude Code 自己身上就浪费了——把 Codex 和 OpenCode 放在一起看，会发现这三家对"循环该怎么转"、"流该怎么收"、"缓存该怎么省"、"状态该放哪里"这几个基本问题给出了截然不同的回答。

### 1.8.1 循环的本质：复杂框架 vs 朴素 while

Agent 系统的核心可以归结为一句话：**调 API → 拿到响应 → 发现有工具调用就执行 → 把结果塞回消息列表 → 再调 API → 直到模型说"我说完了"**。三家对这件事的实现复杂度差异巨大。

**Claude Code** 的 `queryLoop()` 本质上就是一个 `while(true)` 加 yield。模型返回 `end_turn` 就 break，返回 `tool_use` 就执行工具再 continue。没有 DAG 编排，没有状态机，没有工作流引擎。这种"less scaffolding, more model"的哲学能成立，前提是模型本身的推理能力足够强——Claude Code 押注 Claude 模型能自己决定下一步该干什么，而不需要外部框架替它编排。

```typescript
// 📍 claudecode/sourcecode/src/query.ts — queryLoop() 简化逻辑
while (true) {
    // ... 预处理（微压缩、自动压缩、提示词组装）
    const response = await callModel(messages, tools, systemPrompt);
    // ... 处理响应中的 tool_use 块
    if (noMoreToolCalls) break;  // end_turn
    // ... 执行工具，把 tool_result 追加到 messages
    // continue → 下一轮
}
```

**Codex** 走了一条更"工程化"的路。它把这个循环拆成了两层（见 1.4 节），但内层 `run_turn()` 的核心逻辑也是同一个模式——反复调用 `run_sampling_request()` 直到 `!needs_follow_up`：

```rust
// 📍 codex/codex-rs/core/src/codex.rs:5655 — run_turn() 内层
loop {
    let history = sess.clone_history().await.for_prompt(&modalities);
    // 📍 :6434 — run_sampling_request() 封装了对 OpenAI Responses API 的流式调用
    match run_sampling_request(sess, turn_context, history, ...).await {
        Ok(result) => {
            if result.needs_follow_up {
                // 模型还想继续（有 tool calls 要执行）
                if token_limit_reached { run_auto_compact().await; }
                continue;
            }
            // 模型说完了
            break;
        }
        Err(e) => { /* 错误处理 */ break; }
    }
}
```

差异在于 Codex 在这个循环的**外面**又包了一层事件泵（`submission_loop`），用来处理中断、审批、配置变更等"非模型交互"事件。这给了它更好的可扩展性，代价是架构复杂度更高。

**OpenCode** 的做法概念上最干净：

```typescript
// 📍 opencode/packages/opencode/src/session/prompt.ts:65 — runLoop()
while (true) {
    const messages = await loadMessages(sessionID);
    if (isFinished(lastAssistant)) break;
    // ... 构建系统提示词、解析工具
    const result = await processor.process({ system, messages, tools });
    // result 只有三种值："stop" | "compact" | "continue"
    if (result === "stop") break;
}
```

三值返回（stop/compact/continue）把循环的退出条件和压缩逻辑做了干净的分离。但它没有 Codex 那样的外层事件泵，意味着循环执行期间无法响应外部事件（中断依赖 Effect 纤程中断机制）。

一个值得记住的结论：三家都没有用 LangChain 式的 DAG 或 AutoGPT 式的"思考-行动-观察"状态机。**朴素的 while 循环 + 模型自主决策**就是当前 production agent 的实际做法。框架层要做的不是替模型编排，而是把工具执行、权限检查、上下文管理这些管道工程做扎实。

### 1.8.2 流式传输：SSE vs Responses API Streaming vs Vercel AI SDK

模型响应的流式传输直接影响用户体感（首字延迟、工具执行启动时间）和架构选择。

**Claude Code** 使用 Anthropic 的 SSE（Server-Sent Events）协议。文本通过 `content_block_delta` 事件逐 token 到达；工具调用的 JSON 输入也是分片传输的，需要在客户端攒齐后才能解析完整参数。Claude Code 的 `StreamingToolExecutor` 巧妙地利用了这个特性——**在模型还没说完的时候就开始执行已经解析出的工具调用**，后续工具排队等待。这是三者中唯一一个做到"流式工具预执行"的。

```typescript
// 📍 claudecode/.../services/tools/StreamingToolExecutor.ts
// 每当从流中解析出一个完整的 tool_use 块，立即加入执行队列
// 并发安全的工具可以在上一个工具还在执行时就开始
addTool(toolUse) → canExecuteTool(tool) → execute immediately or queue
```

**Codex** 使用 OpenAI 的 Responses API 流式端点（`codex/codex-rs/core/src/client.rs:986` — `stream_responses_api()`）。OpenAI 的流式格式不同于 SSE——它是基于 HTTP/2 的流式 JSON。Codex 的流事件处理在 `stream_events_utils.rs` 中，按事件类型分发到不同处理器。但 Codex **没有做流式工具预执行**——它等一轮完整的模型响应结束后，才开始执行其中的工具调用。

```rust
// 📍 codex/codex-rs/core/src/stream_events_utils.rs
// 处理从 Responses API 流回的事件，构建 TurnItem
// 工具调用在完整响应处理完毕后，由 ToolRouter 统一分发执行
```

**OpenCode** 通过 Vercel AI SDK 的 `streamText()` 函数（`opencode/.../session/llm.ts:259`）统一了多提供方的流式接口。不管后面是 Anthropic 还是 OpenAI 还是 Google，上层都看到同一个 `Stream<Event>` 类型。这是多提供方支持的关键抽象，但也意味着它无法利用各家 API 的特有流式优化（比如 Anthropic 的 cache-editing）。

```typescript
// 📍 opencode/packages/opencode/src/session/llm.ts:259
return streamText({
    // ... model, system, messages, tools
    experimental_repairToolCall(failed) {
        // 工具名大小写自动修复 — 一个实用的容错设计
        const lower = failed.toolCall.toolName.toLowerCase()
        if (lower !== failed.toolCall.toolName && tools[lower]) {
            return { ...failed.toolCall, toolName: lower }
        }
        // 无法修复的 → 路由到 "invalid" 工具
        return { ...failed.toolCall, toolName: "invalid" }
    },
})
```

值得注意的是 OpenCode 的 `experimental_repairToolCall` 逻辑：如果模型返回了一个大小写不对的工具名（比如 `Read` 而非 `read`），它会自动修复而不是报错。这种实用主义的容错在多模型支持场景下很有价值——不同模型对工具名的大小写处理不一致。

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **协议** | Anthropic SSE | OpenAI Responses API (HTTP/2) | Vercel AI SDK `streamText()` |
| **文本流** | `content_block_delta` 事件 | 流式 JSON 事件 | 统一 `Stream<Event>` |
| **工具调用流** | 分片传输，攒齐后解析 | 完整响应后处理 | SDK 抽象处理 |
| **流式预执行** | 是（`StreamingToolExecutor`） | 否 | 否 |
| **多提供方** | 仅 Anthropic | 仅 OpenAI | 是（统一 SDK 抽象） |
| **容错** | 别名回退（`findToolByName` 支持 aliases） | 无自动修复 | 大小写自动修复 + invalid 兜底 |
| **关键源码** | `StreamingToolExecutor.ts` | `client.rs:986`, `stream_events_utils.rs` | `llm.ts:259` |

### 1.8.3 Prompt Caching 经济学：谁在认真省钱

LLM API 的定价模型决定了 Agent 的运行成本。当一个编程 Agent 的系统提示词就占了 15,000-25,000 token（上下文窗口的 20-30%），而且每轮都要发送完整对话历史时，缓存策略直接决定了月账单是四位数还是五位数。

**Claude Code** 对此投入了工程上最大的精力。它的缓存策略分三层：

1. **系统提示词分割**（见 1.1 节）：`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`（`prompts.ts:114`）把提示词切成"全局可缓存"和"按会话动态"两半。Anthropic 的 prompt cache 对前半段可以跨组织复用。

2. **段落级 memoization**：动态段落不是每轮都重算。`systemPromptSection()` 创建的段落只计算一次，直到 `/clear` 或 `/compact` 才失效。只有 `DANGEROUS_uncachedSystemPromptSection()` 标记的段落（如 MCP 指令）每轮重算。

3. **Cache-editing 微压缩**：这是技术含量最高的一层——利用 Anthropic API 的 `cache_edits` 机制，在不破坏已缓存前缀的情况下删除旧工具结果。普通的删除操作会使缓存后的所有内容失效，但 cache-editing 可以精准地"抠掉"中间的内容。

Anthropic prompt cache 的成本模型：
- 缓存写入：比正常 input token **贵 25%**
- 缓存读取：只需正常 token 的 **10%**
- 有效期：5 分钟，每次命中刷新
- 最小缓存量：1024 tokens

这意味着一个持续 30 分钟的编程会话，到后期 90%+ 的输入 token 都走缓存读取路径，实际成本可能只有不缓存时的 1/5。

**Codex** 的做法完全不同。它调用的是 OpenAI Responses API（`client.rs:986`），OpenAI 的 API 有自己的服务端缓存机制（自动的，不需要客户端显式管理），但 Codex 在客户端层面没有做任何主动的缓存优化。它的系统提示词是编译时嵌入的固定内容，不存在"动态段落会破坏缓存"的问题——因为它压根没有动态段落。

```rust
// 📍 codex/codex-rs/core/src/client.rs:986
// stream_responses_api() — 直接发完整 prompt 给 OpenAI
// OpenAI 服务端自动管理缓存，客户端无需显式控制
```

这种"甩手给 API 提供方"的策略在 OpenAI 生态里够用——OpenAI 的 API pricing 本身就更便宜（相对于同等能力模型），且 Responses API 有内置的上下文缓存。但如果你要支持多提供方，就不能依赖单一厂商的缓存机制。

**OpenCode** 通过 Vercel AI SDK 抽象了提供方差异，但 **没有任何主动缓存优化**。它既没有提示词分割，也没有段落 memoization，更没有 cache-editing。这是它作为多提供方系统的一个明显短板——不同提供方的缓存 API 差异很大（Anthropic 有 prompt cache、Google 有 context caching、OpenAI 有自动缓存），统一抽象意味着"全部放弃"。

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **缓存策略** | 三层主动优化 | 依赖 OpenAI 服务端自动缓存 | 无主动缓存 |
| **提示词分割** | `DYNAMIC_BOUNDARY` 分隔 | 无（编译时固定） | 无 |
| **段落 memoization** | `systemPromptSection()` | 不适用 | 无 |
| **Cache-editing** | 微压缩利用 `cache_edits` | 不适用 | 无 |
| **成本影响** | 长会话后 90%+ 走缓存（~1/5 成本） | OpenAI 自动优化 | 每轮全额计费 |
| **多提供方适配** | 仅 Anthropic | 仅 OpenAI | 统一 SDK，但放弃各家缓存特性 |

**建议**：如果你的系统需要支持多提供方，可以设计一个 `CacheStrategy` 接口，根据当前 provider 选择不同的实现——Anthropic 用显式分割 + cache breakpoints，OpenAI 用自动缓存（无需干预），Google 用 context caching API。这比 OpenCode 的"全部放弃"和 Claude Code 的"只支持一家"都要好。

### 1.8.4 无状态模型 + 有状态客户端：谁持有"真相"

LLM 模型本身是无状态的——每次 API 调用都需要发送完整的对话历史。这个看似"浪费"的设计实际上是一个重要的架构决策点：**谁来持有对话状态，以及状态的格式是什么**。

**Claude Code** 的做法最直接：`QueryEngine` 内部维护一个 `Message[]` 数组（`claudecode/.../QueryEngine.ts`），每次调用前把整个数组序列化发给 API。CLI 进程是对话历史的"唯一真相源"。好处是：
- 出错重试天然正确——只要重发最后一轮就行
- 上下文截断可以直接操作数组（`compact` 就是删掉旧消息、插入摘要）
- 历史回溯和分叉会话也只是数组操作

```typescript
// 📍 claudecode/sourcecode/src/QueryEngine.ts
// Message[] 是唯一的真相。所有的压缩、截断、回滚都是对这个数组的操作。
private mutableMessages: Message[]
```

**Codex** 把状态管理做得更重。`ContextManager`（`codex/.../context_manager/history.rs`）不仅维护 `Vec<ResponseItem>` 的对话历史，还跟踪 token 使用信息、维护一个 `reference_context_item` 用于增量 diff（而非每轮全量重注入设置变更）。此外还有 SQLite 持久化（`state/` crate）——这意味着 Codex 可以跨进程恢复会话，而不仅仅依赖内存中的数组。

```rust
// 📍 codex/codex-rs/core/src/context_manager/history.rs
pub(crate) struct ContextManager {
    items: Vec<ResponseItem>,       // 对话历史
    token_info: Option<TokenUsageInfo>,  // 累计 token 用量
    reference_context_item: Option<TurnContextItem>,  // 上一轮的"快照"，用于 diff
}
// for_prompt() — 输出给模型前做规范化：配对 call/output、剥离不支持的模态等
```

**OpenCode** 用 `MessageV2.WithParts[]` 管理状态，每条消息由多个"部件"（Part）组成——TextPart、ToolPart（带状态机 `pending→running→completed`）、CompactionPart（压缩边界标记）等。状态不在内存里维护，而是通过 `loadMessages(sessionID)` 每轮从存储层加载。这意味着 OpenCode 的会话状态天然可持久化、可跨进程共享。

```typescript
// 📍 opencode/packages/opencode/src/session/message-v2.ts
// 每条消息是一个 Part 数组。ToolPart 自带状态机。
// CompactionPart 标记压缩边界——压缩就是插入一个新 Part，旧 Part 被标记为 compacted。
type Part = TextPart | ReasoningPart | ToolPart | SubtaskPart | CompactionPart | ...
```

| 方面 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| **状态载体** | `Message[]` 内存数组 | `Vec<ResponseItem>` + SQLite | `MessageV2.WithParts[]` 存储层 |
| **真相源** | CLI 进程内存 | ContextManager + StateDB | 存储服务（每轮加载） |
| **会话恢复** | 数组序列化到磁盘 | SQLite 原生支持 | 存储层原生支持 |
| **增量更新** | 无（每轮全量） | `reference_context_item` diff | 部件级更新 |
| **压缩实现** | 删旧消息 + 插摘要 | `replace()` 全量替换 | CompactionPart 标记 + 内容清除 |
| **关键源码** | `QueryEngine.ts` | `context_manager/history.rs` | `session/message-v2.ts` |

### 1.8.5 工具执行管道：不是裸调，而是一套完整的"中间件栈"

另一个容易被忽略的细节是工具执行并非"拿到参数就直接调"。三家都在工具执行的路径上插入了多层中间件。搞清楚这些中间件的顺序和各自的职责，在设计自己的工具系统时会少走弯路。

**Claude Code** 的管道最长，从 `toolExecution.ts` 的 `checkPermissionsAndCallTool()` 可以拆出 10 个阶段：

```
Zod 输入验证 → tool.validateInput() → 推测分类器（Bash 安全性预判）
→ 输入回填（backfillObservableInput，供钩子和 SDK 观察）
→ PreToolUse 钩子（用户自定义，可阻止/修改/批准）
→ OTel span 开启 → 权限决议（合并钩子决策 + canUseTool 回调）
→ tool.call() 执行
→ PostToolUse 钩子（可替换输出）→ 结果序列化 + 大结果落盘
→ 分析事件上报
```

这里有两个值得注意的设计：**推测分类器**会在权限检查之前就开始分析 Bash 命令是否安全（异步，不阻塞），这样等到需要权限决策时，分类结果可能已经就绪了。**大结果落盘**把超过阈值的工具输出写到磁盘，消息列表里只保留引用，避免 token 膨胀。

**Codex** 的管道通过 `ToolRegistry.dispatch_any()` 实现，层次同样清晰：

```
ToolRouter.build_tool_call() 解析模型输出 → ToolRegistry 查找 handler
→ PreToolUse 钩子 → is_mutating() 检查 → 如果是变更操作，等待 tool_call_gate
→ ToolOrchestrator.run(): 审批检查 → 沙箱选择 → ToolRuntime.run()
→ (如果沙箱拒绝) 升级审批 → 无沙箱重试
→ PostToolUse 钩子 → AfterToolUse 钩子（legacy）→ OTel 指标
```

Codex 独有的是 **tool_call_gate**——一个"就绪门控"，确保在执行变更性操作之前，所有前置条件（如文件系统 watch 就绪、沙箱初始化完成）都已满足。以及**两次尝试的沙箱升级**——第一次在沙箱里跑失败了，可以经用户批准后在无沙箱环境中重试。

**OpenCode** 的管道最简洁，核心在 `processor.ts` 的 `handleEvent()`：

```
工具调用事件到达 → 解析参数 → 死循环检测（3 次相同调用 → 请求用户确认）
→ Permission.ask()（匹配 Ruleset → allow/deny/ask）
→ tool.execute(args, ctx)
→ Truncate.output()（自动截断过长输出）
→ 结果写入 ToolPart
```

OpenCode 的死循环检测（`DOOM_LOOP_THRESHOLD = 3`，`processor.ts:23`）是三者中最显式的安全阀——如果模型连续三次用相同参数调用同一个工具，系统会强制请求用户确认。Claude Code 和 Codex 没有这种显式检测，依赖模型自身的判断力来避免重复。

**建议**：自研系统的工具管道至少应该包含这五层：**输入验证 → 权限检查 → 钩子（可选）→ 执行 → 输出处理**。如果需要执行 shell 命令，再加上沙箱层（参考 Codex）。死循环检测（参考 OpenCode）成本极低但收益明显，建议默认开启。

