# 编程智能体内核拆解：Claude Code / Codex / OpenCode

> 这份文档面向正在设计或构建自有 Agent 系统的高级开发人员和架构师。我们拆开了三个头部编程智能体的源码，从中提炼出可直接落地的架构决策和设计模式，也标注了需要绕开的坑。全文分两部分：**第一部分讲"拿来主义"——哪些东西值得抄**；第二部分是**逐模块的技术对比**，附带代码定位，方便你直接跳进源码验证。

### 三个系统一句话画像

**Claude Code**（Anthropic 出品，TypeScript/Bun）是三者中工程打磨最深的一个。50+ 内置工具、三级上下文压缩、prompt cache 分段优化、流式工具预执行——这些功能堆叠在一起靠的是一个 `while(true)` 循环加 AsyncGenerator，没有框架抽象层。它的核心赌注是"模型够聪明，框架少管事"。代价是只支持 Anthropic 自家模型，`ToolUseContext` 膨胀到 40+ 字段，维护复杂度在涨。如果你只用 Claude 系列模型且追求极致的上下文利用率，Claude Code 的提示词和压缩策略值得逐行读。

**Codex**（OpenAI 出品，Rust）是三者中架构纪律最强的。83 个 crate 划分出清晰的模块边界，SQ/EQ 协议把引擎和客户端彻底解耦，OS 级沙箱（macOS seatbelt / Linux landlock）把安全做到了进程层面。两阶段记忆流水线（提取 → 整合）是跨会话学习做得最深入的。但 Rust 的门槛意味着社区贡献者少，单个 `codex.rs` 文件 7600+ 行也说明内部模块化还有空间。如果你的场景对安全性和多客户端支持要求高，Codex 的协议层和沙箱设计是首选参考。

**OpenCode**（社区驱动，TypeScript/Effect-TS）是三者中最开放的。它通过 Vercel AI SDK 支持 Anthropic、OpenAI、Google 等多家模型，用 Effect-TS 的 Service/Layer 做依赖注入，权限系统（Ruleset + allow/deny/ask）干净利落。20 个内置工具覆盖了编程 Agent 的核心场景，`invalid` 工具和 `experimental_repairToolCall` 体现了面对多模型差异时的实用容错思路。短板在于没有跨会话记忆、压缩只有一级、Effect-TS 的学习成本不低。如果你要做一个支持多模型的开源 Agent，OpenCode 是最直接的起点。

---

## 目录

**第一部分：我们可以学习什么**
- [1.1 提示词工程：分段缓存是省钱的关键](#11-提示词工程分段缓存是省钱的关键)
- [1.2 工具管线：类型分层 + 并发分区的组合拳](#12-工具管线类型分层--并发分区的组合拳)
- [1.3 记忆管理：三级压缩打底，两阶段长记忆拔高](#13-记忆管理三级压缩打底两阶段长记忆拔高)
- [1.4 核心循环：把事件泵和采样循环拆开](#14-核心循环把事件泵和采样循环拆开)
- [1.5 值得直接复用的抽象](#15-值得直接复用的抽象)
- [1.6 踩过的坑——建议避免的设计](#16-踩过的坑建议避免的设计)
- [1.7 推荐的架构蓝图与实施路线](#17-推荐的架构蓝图与实施路线)
- [1.8 深入运行机制：循环本质、流式传输、缓存经济学与无状态设计](#18-深入运行机制循环本质流式传输缓存经济学与无状态设计)

**第二部分：详细对比分析**
- [2.1 全局概览](#21-全局概览)
- [2.2 架构总览](#22-架构总览)
- [2.3 系统提示词设计](#23-系统提示词设计)
- [2.4 工具系统](#24-工具系统)
- [2.5 记忆与上下文管理](#25-记忆与上下文管理)
- [2.6 智能体循环与编排](#26-智能体循环与编排)
- [2.7 运行时基础设施](#27-运行时基础设施)
- [2.8 综合评估](#28-综合评估)

**附录**
- [核心文件路径速查表](#附录核心文件路径速查表)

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

---

## 附录：核心文件路径速查表

方便直接跳入源码阅读，所有路径相对于 `/Users/siyuan/workspace/coding_agent/`。

### Claude Code

| 模块 | 路径 | 关键行号 |
|------|------|----------|
| 系统提示词组装 | `claudecode/sourcecode/src/constants/prompts.ts` | `getSystemPrompt()` :444, `DYNAMIC_BOUNDARY` :114 |
| 提示词优先级 | `claudecode/sourcecode/src/utils/systemPrompt.ts` | `buildEffectiveSystemPrompt()` :41 |
| 段落缓存 | `claudecode/sourcecode/src/constants/systemPromptSections.ts` | `systemPromptSection()`, `DANGEROUS_uncached...()` |
| 工具类型与工厂 | `claudecode/sourcecode/src/Tool.ts` | `TOOL_DEFAULTS` :757, `buildTool()` :783 |
| 工具注册 | `claudecode/sourcecode/src/tools.ts` | `getAllBaseTools()`, `assembleToolPool()` |
| 工具并发编排 | `claudecode/.../services/tools/toolOrchestration.ts` | `partitionToolCalls()` :91 |
| 工具执行管线 | `claudecode/.../services/tools/toolExecution.ts` | `runToolUse()`, `checkPermissionsAndCallTool()` |
| 流式工具执行 | `claudecode/.../services/tools/StreamingToolExecutor.ts` | `StreamingToolExecutor` class |
| 智能体循环 | `claudecode/sourcecode/src/query.ts` | `queryLoop()` |
| 微压缩 | `claudecode/.../services/compact/microCompact.ts` | |
| 自动压缩 | `claudecode/.../services/compact/autoCompact.ts` | `AUTOCOMPACT_BUFFER_TOKENS` :62, `autoCompactIfNeeded()` :241 |
| 完整压缩 | `claudecode/.../services/compact/compact.ts` | `compactConversation()` |
| 持久记忆 | `claudecode/sourcecode/src/memdir/memdir.ts` | `loadMemoryPrompt()` |
| SDK | `claudecode/sourcecode/src/QueryEngine.ts` | `QueryEngine` class |
| CLI 入口 | `claudecode/sourcecode/src/entrypoints/cli.tsx` | 快速路径分发 |
| MCP 服务器 | `claudecode/sourcecode/src/entrypoints/mcp.ts` | `startMCPServer()` |

### Codex

| 模块 | 路径 | 关键行号 |
|------|------|----------|
| 系统提示词 | `codex/codex-rs/core/prompt.md` | 全文 ~276 行 |
| 工具定义 | `codex/codex-rs/tools/src/tool_definition.rs` | `ToolDefinition` :7 |
| 工具规格 | `codex/codex-rs/tools/src/tool_spec.rs` | `ToolSpec` enum :15 |
| 工具注册 | `codex/codex-rs/core/src/tools/registry.rs` | `ToolHandler` trait :39, `dispatch_any()` |
| 工具编排/沙箱 | `codex/codex-rs/core/src/tools/orchestrator.rs` | `ToolOrchestrator` :35 |
| 工具路由 | `codex/codex-rs/core/src/tools/router.rs` | `ToolRouter`, `build_tool_call()` |
| Shell handler | `codex/codex-rs/core/src/tools/handlers/shell.rs` | |
| 事件泵 | `codex/codex-rs/core/src/codex.rs` | `submission_loop()` :4360 |
| 采样循环 | 同上 | `run_turn()` :5655 |
| 上下文管理 | `codex/codex-rs/core/src/context_manager/history.rs` | `ContextManager` struct |
| 记忆-第一阶段 | `codex/codex-rs/core/src/memories/phase1.rs` | 并发提取 |
| 记忆-第二阶段 | `codex/codex-rs/core/src/memories/phase2.rs` | 整合智能体 |
| 记忆-存储 | `codex/codex-rs/core/src/memories/storage.rs` | 文件系统操作 |
| 记忆-模板 | `codex/codex-rs/core/templates/memories/` | `stage_one_system.md`, `consolidation.md` |
| 压缩模板 | `codex/codex-rs/core/templates/compact/prompt.md` | 全文 10 行 |
| 协议定义 | `codex/codex-rs/protocol/src/protocol.rs` | `Op` 枚举, `Submission` |
| 应用服务器 | `codex/codex-rs/app-server/src/` | stdio/websocket/in-process |
| CLI 入口 | `codex/codex-rs/cli/src/main.rs` | Clap 多工具模式 |

### OpenCode

| 模块 | 路径 | 关键行号 |
|------|------|----------|
| 提示词模板 | `opencode/.../session/prompt/anthropic.txt` | ~106 行 |
| 提示词模板 | `opencode/.../session/prompt/default.txt` | ~106 行 |
| 提示词组装 | `opencode/.../session/system.ts` | `SystemPrompt.provider()` :20 |
| 工具定义 | `opencode/.../tool/tool.ts` | `Tool.Def` :28, `Tool.define()` |
| 工具注册 | `opencode/.../tool/registry.ts` | `ToolRegistry.Interface` |
| 智能体循环 | `opencode/.../session/prompt.ts` | `SessionPrompt` :65 |
| 流处理器 | `opencode/.../session/processor.ts` | `DOOM_LOOP_THRESHOLD` :23 |
| LLM 集成 | `opencode/.../session/llm.ts` | `LLM.stream()` |
| 压缩 | `opencode/.../session/compaction.ts` | `isOverflow()`, `prune()`, `process()` |
| 智能体定义 | `opencode/.../agent/agent.ts` | `Agent.Info` Zod schema |
| 权限系统 | `opencode/.../permission/index.ts` | `Permission.ask()`, `Ruleset` |
| Effect 运行时 | `opencode/.../effect/run-service.ts` | `makeRuntime()` |
| Runner | `opencode/.../effect/runner.ts` | 状态机: Idle→Running→Idle |
| HTTP 服务器 | `opencode/.../server/server.ts` | Hono + 基本认证 + CORS |
| CLI 入口 | `opencode/.../index.ts` | yargs 子命令 |
