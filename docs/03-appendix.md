[← 上一篇：详细对比分析](02-detailed-comparison.md) | [返回首页](../README.md)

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
