# Coding Agent Deep Dive

## 编程智能体内核拆解：Claude Code / Codex / OpenCode

> 拆开三个头部编程智能体的源码，提炼可落地的架构决策和设计模式。

本仓库是对 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（Anthropic）、[Codex](https://github.com/openai/codex)（OpenAI）和 [OpenCode](https://github.com/nicholasgriffintn/opencode)（社区）三个编程智能体源码的深度对比分析。面向正在设计或构建自有 Agent 系统的开发者和架构师。

---

### 三个系统一句话画像

| | Claude Code | Codex | OpenCode |
|---|---|---|---|
| **出品** | Anthropic | OpenAI | 社区 |
| **语言** | TypeScript / Bun | Rust | TypeScript / Effect-TS |
| **工具数** | ~50（~20 常驻） | ~25 + MCP | ~20 + 插件 |
| **模型** | Anthropic Claude | OpenAI GPT/o | 多提供方 |
| **特长** | 提示词缓存优化、三级压缩、流式工具预执行 | OS 级沙箱、SQ/EQ 协议解耦、两阶段跨会话记忆 | 多模型支持、Effect-TS 依赖注入、Ruleset 权限 |
| **短板** | 单提供方锁定、ToolUseContext 膨胀 | 代码复杂度高（83 crate）、短期压缩简单 | 无跨会话记忆、Effect 学习门槛 |
| **开源** | 否 | Apache 2.0 | 是 |

---

### 文档结构

全文分为两部分加附录，可以按需跳读：

#### 第一部分：我们可以学习什么 → [docs/01-lessons-learned.md](docs/01-lessons-learned.md)

从"如果今天从零搭一套 Agent 系统"的视角，提炼每家最值得借鉴的设计：

- **1.1** 提示词工程：分段缓存是省钱的关键
- **1.2** 工具管线：类型分层 + 并发分区的组合拳
- **1.3** 记忆管理：三级压缩打底，两阶段长记忆拔高
- **1.4** 核心循环：把事件泵和采样循环拆开
- **1.5** 值得直接复用的抽象
- **1.6** 踩过的坑——建议避免的设计
- **1.7** 推荐的架构蓝图与实施路线
- **1.8** 深入运行机制：循环本质、流式传输、缓存经济学与无状态设计

#### 第二部分：详细对比分析 → [docs/02-detailed-comparison.md](docs/02-detailed-comparison.md)

逐模块的完整技术对比，含架构图、代码片段和对比表格：

- **2.1** 全局概览
- **2.2** 架构总览（含 Mermaid 架构图）
- **2.3** 系统提示词设计
- **2.4** 工具系统（含完整工具清单）
- **2.5** 记忆与上下文管理
- **2.6** 智能体循环与编排
- **2.7** 运行时基础设施
- **2.8** 综合评估

#### 附录：核心文件路径速查表 → [docs/03-appendix.md](docs/03-appendix.md)

三个代码库中所有关键文件的路径和行号，方便直接跳入源码。

#### 完整版 → [coding_agent_deep_dive.md](coding_agent_deep_dive.md)

全文单文件版（~1300 行），适合离线阅读或 PDF 导出。

---

### 架构蓝图速览

综合三家优势推荐的架构：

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

### 分阶段落地路线

| 阶段 | 目标 | 核心工作 | 参考来源 |
|------|------|----------|----------|
| **Phase 1 — MVP** | 跑通基本可用的 Agent | SQ/EQ 双层循环 + 4 个基础工具 + 单级压缩 | Codex 循环结构 |
| **Phase 2 — 安全** | Agent 变得可信赖 | 权限系统 + 工具并发分区 + MCP + 注册表 | OpenCode 权限 + Claude Code 并发 |
| **Phase 3 — 记忆** | 长会话稳定、跨会话连续 | 三级压缩 + 文件式长期记忆 + 分段缓存提示词 | Claude Code 全套 |
| **Phase 4 — 平台** | 从 CLI 变成平台 | 传输层 + SDK + IDE 扩展 + 多智能体 | Codex 传输 + Claude Code 子智能体 |

---

### License

本分析文档基于公开可获取的源码和文档编写，仅供学习和技术交流。各项目版权归其原始作者所有。
