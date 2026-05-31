# 代码仓记忆资产 — 设计调研与启示

> 调研日期: 2026-05-31  
> 目标: 研究主流 Agent 记忆系统的设计思想，为「代码仓记忆资产」方案提供设计参考

---

## 一、为什么需要"代码仓记忆"？

当前 AI 编码 Agent 的普遍困境：

| 问题 | 表现 |
|------|------|
| **上下文失忆** | 每次新会话 Agent 都要重新理解代码仓结构 |
| **知识漂移** | Agent 在第 3 轮生成的代码风格与第 1 轮不一致 |
| **重复探索** | 同样的架构推理、同样的文件定位，每次都要重来 |
| **遗忘约定** | 项目约定的命名规范、错误处理模式、测试惯例被反复遗忘 |
| **Token 浪费** | 每次靠塞大段文件内容来"让 Agent 理解"，上下文窗口被低效占用 |

**代码仓记忆资产** 的目标：让 Agent 拥有一套关于代码仓的**结构化、持久化、可演进**的"长期记忆"，而不是每次都从头开始理解。

---

## 二、调研对象概览

| # | 系统 | 记忆类型 | 核心方法论 |
|---|------|---------|-----------|
| 1 | **OpenClaw** | 个人助理记忆 | 文件即状态、分层记忆、混合检索、Dreaming 系统 |
| 2 | **Hermes Agent** | 通用 Agent 记忆 | 有界核心记忆、冻结快照、双模压缩、可插拔引擎 |
| 3 | **Cline Memory Bank** | 代码仓记忆 | Mermaid 流程图协议、6 文件结构、全量读取 |
| 4 | **Cursor Rules + Memory** | 代码仓记忆 | 分层规则 (全局→项目→模块) + 动态记忆银行 |
| 5 | **OpenAI Codex CLI** | 代码仓记忆 | AGENTS.md + 自动 Memories、双模型合并、衰减策略 |
| 6 | **OpenSpec** | 规范驱动记忆 | Proposal → Specs → Design → Tasks 四层工件 |
| 7 | **Aider Repo Map** | 代码仓上下文 | 符号压缩映射、图谱排序、Token 预算 |
| 8 | **Potpie** | 代码知识图谱 | AST 解析 → 知识图谱、图+向量双索引、工具化访问 |
| 9 | **Codebase RAG (通用)** | 代码仓 RAG | Tree-Sitter AST → 知识图谱 + 向量 RAG、多跳检索 |
| 10 | **Mem0** | 通用记忆层 | 提取→合并→存储→检索 流水线、独立记忆服务 |
| 11 | **Superpowers + ai-memory** | 技能+记忆 | 极致简约磁盘记忆、SMART 评分去重、睡眠式合并 |

---

## 三、各系统核心理念分析

### 3.1 OpenClaw — 文件即状态 + 分层记忆 + Dreaming 整合

**一句话核心**: 所有记忆都是 Markdown 文件，没有隐式状态。通过分层（指令→长期记忆→日常笔记→梦境日记）和后台 Dreaming 系统实现记忆的渐进式整合。

**关键设计**:

```
Layer 0: Project Context (SOUL.md, AGENTS.md, ...)     ← 每次会话自动加载
Layer 1: MEMORY.md                                       ← 仅在安全私密会话中加载
Layer 2: memory/YYYY-MM-DD.md                           ← 今天+昨天自动注入
Layer 3: DREAMS.md                                       ← Dreaming 系统输出
索引层: SQLite FTS5 + sqlite-vec 向量索引               ← 混合检索
```

**核心机制**:

- **Hybrid Search**: 语义向量搜索 + BM25 关键词搜索，加权合并。嵌入不可用时自动降级为纯关键词搜索
- **Dreaming 系统**: 两阶段睡眠（Light Sleep 评分去重 → REM Sleep LLM 反思），将日常笔记中的精华晋升到 MEMORY.md
- **Heartbeat 维护**: 定期后台任务检查记忆质量，执行合并和清理
- **安全隔离**: MEMORY.md 仅 Main Session 加载，群聊/共享上下文中不可见
- **Compaction Flush**: 对话压缩前自动触发记忆保存，防止上下文丢失

**对代码仓记忆的启示**:

- 代码仓的"长期记忆文件"应随代码版本控制
- 后台自动整合机制（类似 Dreaming）可定期将开发经验提炼到记忆文件
- 混合检索：符号精确匹配 + 语义模糊搜索
- 安全边界：敏感信息只注入私密开发会话

---

### 3.2 Hermes Agent — 有界核心记忆 + 冻结快照 + 双模压缩

**一句话核心**: 记忆是 Prompt 的一部分而非数据库查询结果——核心记忆有严格字符上限，会话开始时冻结注入，中途修改仅持久化不立即反映。

**关键设计**:

```
MEMORY.md:   上限 2,200 字符 (~800 tokens)      ← Agent 个人笔记
USER.md:     上限 1,375 字符 (~500 tokens)      ← 用户画像
压缩策略:    Gateway 层 (85%) + Agent 层 (50%) 双保险
冻结快照:    会话开始冻结，修改仅持久化，保证前缀缓存命中
```

**核心机制**:

- **容量强制**: 达到 100% 上限时工具返回错误，强制 Agent 总结淘汰
- **子串匹配替换**: `memory replace(old_text="dark mode", content="...")` — 通过子串定位条目
- **双模压缩**: Gateway Session Hygiene (85% 安全网) + ContextCompressor (50% 主动性压缩)
- **结构化摘要模板**: Goal → Progress → Decisions → Files → Next Steps，非自由格式
- **可插拔上下文引擎**: 抽象 ContextEngine 接口，支持 LCM 等无损方案
- **冻结机制**: 记忆在会话开始后冻结，修改不立即反映到提示词中，保证 cache 命中

**对代码仓记忆的启示**:

- 代码仓记忆应有**明确容量上限**，防止无限膨胀
- 采用**结构化模板**（而非自由文本）记录开发决策
- 考虑**双模压缩**：项目的静态架构记忆 vs 当前任务的动态上下文
- **可插拔设计**：允许不同项目使用不同的记忆策略

---

### 3.3 Cline Memory Bank — Mermaid 流程图协议 + 6 文件体系

**一句话核心**: 将记忆管理协议编码为 Mermaid 流程图写入 `.clinerules`，Agent 按协议自动维护 6 个 Markdown 文件的记忆银行。

**关键设计**:

```
.clinerules/memory-bank.md    ← 系统提示，含 Mermaid 行为协议

memory-bank/
  projectbrief.md             ← 为什么要做这个项目
  productContext.md           ← 产品需求、业务规则
  systemPatterns.md           ← 架构模式、设计决策
  techContext.md              ← 技术栈、环境约束
  activeContext.md            ← 当前焦点、进行中工作
  progress.md                 ← 完成状态、已知问题
```

**行为协议 (Mermaid)**:

```
Start → Read Memory Bank → Files Complete?
  No  → Create Plan → Document in Memory
  Yes → Verify Context → Develop Strategy → Present → Execute → Update Memory
```

**核心机制**:

- **Mermaid 流程图即协议**: Agent 直接解析流程图作为行为指令，而非自然语言描述
- **全量读取**: 每次任务开始读取所有记忆文件，不做选择性检索
- **持续更新循环**: read → verify → execute → update
- **对抗截断**: 记忆存在 repo 文件中，不依赖 chat buffer

**对代码仓记忆的启示**:

- 记忆文件应定义**明确的协议/规则**，告诉 Agent "何时读、何时写"
- **全量读取在小项目中可行**，大型项目需要选择性加载
- 6 文件结构是一个很好的**起点模板**

---

### 3.4 OpenAI Codex CLI — 双层记忆 + 双模型合并 + 衰减策略

**一句话核心**: 用户控制的 AGENTS.md（静态）+ Agent 从会话中自动生成的 Memories（动态），双模型流水线提取和合并记忆，30 天未使用自动衰减删除。

**关键设计**:

```
静态层 (用户写):
  ~/.codex/AGENTS.md           ← 全局
  <repo>/**/AGENTS.md          ← 路径逐级叠加
  默认 32 KiB 上限

动态层 (Agent 生成):
  ~/.codex/memories/           ← Markdown 文件
  生成流程: 闲置 6h → 提取模型 → 合并模型 → 去重 → 存储
  容量: 256 次 rollout 上限
  衰减: 30 天未命中 → 删除
  脱敏: 自动删除密钥/凭据
```

**核心机制**:

- **路径叠加**: `repo/AGENTS.md` → `repo/src/AGENTS.md` → `repo/src/api/AGENTS.md` 逐级叠加
- **双模型流水线**: 一个轻量模型提取值得记忆的内容，另一个模型负责与已有记忆融合去重
- **自动衰减**: 记忆不是永久保存——30 天未被检索就自动删除
- **双开关**: 读/写独立控制，支持调试模式

**对代码仓记忆的启示**:

- **双层记忆**: 用户维护的稳定事实（架构决策）+ Agent 自动捕获的经验（今天学到的东西）
- **路径叠加**: monorepo 中每个子模块有独立的 AGENTS.md
- **自动衰减**: 代码仓记忆也需要过期机制——重构后旧记忆应自动失效
- **异步生成**: 记忆更新不影响正常编码工作流

---

### 3.5 Aider Repo Map — 符号压缩映射 + 图谱排序

**一句话核心**: 不靠 RAG 搜索代码，而是预构建压缩的符号映射（文件列表 + 关键符号签名），用依赖图谱排序最相关的部分，控制在 1k tokens 以内。

**关键设计**:

```
源码 → CTags 解析 → 符号表 (类/函数/变量/签名)
                → 依赖图 (文件节点 + 导入边)
                → 图谱排序 (PageRank 式算法)
                → Token 预算裁剪 (~1k tokens)
                → Repo Map

LLM: 先看 Map → 识别需要的文件 → 逐文件请求加载
```

**核心机制**:

- **压缩而非搜索**: 不分散搜索，而是预构建浓缩的结构摘要
- **图谱排序**: 最常被引用/依赖的符号优先展示
- **签名优先**: 只显示函数签名和类定义，不显示实现代码
- **按需展开**: LLM 从 Map 确定需要哪些文件 → 第二次请求加载

**对代码仓记忆的启示**:

- 代码仓记忆应包含一个**浓缩的架构地图**而非全量代码
- 使用**依赖图谱排序**确定"哪些东西最重要"
- 记忆应该是**索引+指针**而非数据本身，按需加载细节

---

### 3.6 Potpie — 代码知识图谱 + 工具化访问

**一句话核心**: 将代码仓解析为知识图谱（节点=文件/类/函数/API，边=调用/导入/依赖），Agent 通过工具层进行结构化查询而非批量文本注入。

**关键设计**:

```
源码 → AST 解析 → 知识图谱 (节点+边)
                → 图 DB + 向量 DB 双索引
                → 工具层封装: get_code_from_node, get_code_graph, ...
                → Agent 通过工具主动导航
```

**核心机制**:

- **本体优先**: 节点 = 实体（文件/类/函数/API），边 = 关系（调用/导入/依赖）
- **图+向量双索引**: 结构化查询用图遍历，语义搜索用向量
- **工具化封装**: Agent 不直接查索引，而是通过语义化工具调用
- **多跳推理**: bug → 追踪调用链 → 定位根因 → 提议修复

**对代码仓记忆的启示**:

- 代码仓记忆的索引不一定是纯向量——**图结构**更适合表示代码关系
- 记忆应该是**Agent 的工具**而非被动注入的文本
- **多跳检索**比一次性 RAG 更精准

---

### 3.7 Mem0 — 独立记忆层 + 提取合并流水线

**一句话核心**: 将记忆作为独立于 Agent 的服务层，提供 提取→合并→存储→检索 的完整流水线，支持语义/情景/程序性三种记忆类型。

**关键设计**:

```
对话消息 → Memory Extractor (LLM提取候选)
        → Consolidator (去重、合并、更新)
        → Vector DB + Graph DB 双存储
        → 检索时自动注入 LLM 上下文

记忆类型:
  - 语义记忆: 事实 ("项目使用 Go 1.22")
  - 情景记忆: 交互记录 ("上次修了 X bug")
  - 程序记忆: 工作流 ("测试用 make test")
```

**核心机制**:

- **提取器解耦**: 小模型先提取候选记忆，不影响主模型推理
- **合并去重**: 新记忆与已有记忆相似度 > 0.85 时自动合并
- **图增强 (Mem0ᵍ)**: 构建实体-关系图，支持知识推理
- **框架集成**: 通过标准 API 接入任何 Agent 框架

**对代码仓记忆的启示**:

- 记忆提取不应该占用主编码 Agent 的注意力
- **独立记忆层**可以在多个 Agent/工具之间共享
- 三种记忆类型（语义/情景/程序）的划分也适用于代码仓记忆

---

### 3.8 Superpowers + ai-memory — 极致简约的磁盘记忆

**一句话核心**: "Agent memory is text. Text lives on disk. You index it with SQLite. You compile with an LLM." 不依赖复杂的向量/图数据库。

**关键设计**:

```
存储: Markdown 文件 (Git 仓库内)
索引: SQLite FTS5 全文搜索
捕获: Hook 自动记录
整理: 睡眠式合并 (短期→长期→遗忘)
评分: SMART 去重 (Semantic Matching And Relevance Threshold)
```

**核心机制**:

- **极致简约**: 不用向量 DB、不用图 DB、不用外部服务
- **Git 原生**: 记忆与代码共存于同一个 Git 仓库
- **Hook 自动化**: 任务完成时自动捕获记忆
- **睡眠式合并**: 非实时，后台异步处理
- **衰减遗忘**: 旧记忆自动压缩或删除

**对代码仓记忆的启示**:

- 最简单的方案往往最可靠——不一定需要复杂的基础设施
- **Git 原生**意味着记忆天然版本控制和协作
- Hook 自动捕获 > 手动记录

---

## 四、跨系统设计模式提炼

### 模式 1: 分层记忆 (Tiered Memory)

几乎所有系统都将记忆分为多个层级：

```
┌──────────────────────────────────────────────────┐
│ Layer 0: 身份/规则 (静态)                          │
│  Agent 人格、行为规范、全局约定                     │
│  对应代码仓: AGENTS.md, .cursorrules, .clinerules │
├──────────────────────────────────────────────────┤
│ Layer 1: 长期记忆 (半静态, Agent 维护)             │
│  架构决策、设计模式、技术栈约定                     │
│  对应代码仓: ARCHITECTURE.md, systemPatterns.md   │
├──────────────────────────────────────────────────┤
│ Layer 2: 工作经验 (动态, Agent 自动生成)           │
│  最近完成的任务、临时决策、教训                     │
│  对应代码仓: progress.md, activeContext.md        │
├──────────────────────────────────────────────────┤
│ Layer 3: 索引层 (后台维护)                         │
│  全文搜索、语义搜索、代码图谱                       │
│  对应代码仓: 符号索引、依赖图、向量嵌入             │
└──────────────────────────────────────────────────┘
```

### 模式 2: Repo-Native Storage (仓库原生存储)

**8/10 系统将记忆存储在代码仓内**:

- 天然版本控制（记忆随代码演进）
- 团队共享（git pull = 同步记忆）
- 工具无关（任何编辑器/Agent 可读）
- 人类可读（Markdown 格式）

### 模式 3: Structured Over Pure Vector Search (结构化优于纯向量)

趋势：从"全量 RAG"走向"结构化索引 + 按需检索"

| 旧范式 | 新范式 |
|--------|--------|
| 整仓向量嵌入 → chunk 检索 | AST 解析 → 知识图谱 → 符号级检索 |
| 被动注入大块文本 | Agent 通过工具主动导航 |
| 一次性多 chunk 注入 | 迭代式多跳检索 |
| 纯语义匹配 | 语义 + 图遍历 + 精确符号搜索 |

### 模式 4: Token Budget & Compression (Token 预算与压缩)

| 系统 | 策略 | 典型大小 |
|------|------|----------|
| Aider | 符号映射 + 图谱排序 + Token 裁剪 | ~1k tokens |
| Hermes | 核心记忆上限 + 双模压缩 | ~1.3k tokens (核心) |
| Codex | 32 KiB 上限 + 路径叠加 | ~32 KiB |
| Cline | 6 文件全量读取 | ~3-5k words |

### 模式 5: Auto-Maintenance (自动维护)

记忆不是一次写入永久生效——需要持续维护：

| 机制 | 系统 | 说明 |
|------|------|------|
| Dreaming 系统 | OpenClaw | Light Sleep 评分 → REM 反思 → 晋升到 MEMORY.md |
| 睡眠式合并 | ai-memory | 短期→长期→遗忘，后台异步处理 |
| 双模型合并 | Codex | 提取模型 + 合并模型，保证记忆质量 |
| 自动衰减 | Codex, Mem0 | N 天未命中自动删除，相似度过高自动合并 |
| Heartbeat 维护 | OpenClaw | 定期后台任务检查记忆质量 |

---

## 五、对"代码仓记忆资产"的设计建议

### 5.1 推荐的文件结构

```
<repo>/
├── .agents/                       ← 代码仓记忆根目录
│   ├── AGENTS.md                  ← 全局 Agent 指令和约定
│   ├── ARCHITECTURE.md            ← 架构概述、核心模块、数据流
│   ├── CONVENTIONS.md             ← 命名规范、代码风格、错误处理模式
│   ├── TECH-STACK.md              ← 语言版本、框架、工具链、环境配置
│   ├── PATTERNS.md                ← 项目中使用的设计模式及示例
│   ├── CURRENT.md                 ← 当前焦点、活跃分支、进行中任务
│   ├── DECISIONS.md               ← 关键设计决策及理由 (ADR 格式)
│   ├── PITFALLS.md                ← 已知坑点、注意事项、常见错误
│   └── memory/                    ← 自动生成的任务经验
│       ├── 2026-05-31_refactor-auth.md
│       ├── 2026-05-30_fix-cache-bug.md
│       └── ...
├── src/
├── tests/
└── ...
```

### 5.2 文件角色与更新方式

| 文件 | 更新方式 | 更新频率 | 典型内容 |
|------|---------|---------|----------|
| AGENTS.md | 用户手动 | 很少 | 项目目标、全局约束 |
| ARCHITECTURE.md | 用户 + Agent 提议 | 架构变更时 | 模块划分、数据流、依赖关系 |
| CONVENTIONS.md | Agent 自动 (经用户审阅) | 发现新模式时 | 命名、错误处理、测试模式 |
| TECH-STACK.md | 用户手动 | 版本升级时 | 语言版本、框架、工具链 |
| PATTERNS.md | Agent 自动 | 发现新用法时 | 设计模式 + 代码示例 |
| CURRENT.md | Agent 自动 | 每次任务前后 | 当前焦点、活跃分支 |
| DECISIONS.md | Agent 提议 + 用户确认 | 做关键决策时 | ADR (Architecture Decision Record) |
| PITFALLS.md | Agent 自动 | 遇到问题时 | 坑点描述 + 正确做法 |
| memory/*.md | Agent 自动 (后台异步) | 每次任务后 | 任务摘要、教训 |

### 5.3 双层维护策略

```
用户维护 (稳定事实):
  AGENTS.md, ARCHITECTURE.md, TECH-STACK.md
  → 不频繁变更，需人工审阅

Agent 自动维护 (涌现经验):
  CONVENTIONS.md, PATTERNS.md, CURRENT.md, PITFALLS.md, memory/*
  → 自动生成，建议定期人工审阅
  → 参考 Codex 的双模型合并：提取 + 去重 + 合并
```

### 5.4 核心设计原则

1. **Repo-Native**: 所有记忆文件存在 `.agents/` 目录下，随代码 Git 版本控制
2. **分层明确**: 静态文件（用户维护）vs 动态文件（Agent 自动生成）
3. **结构化模板**: 每个文件有固定模板，便于 Agent 理解和维护
4. **容量控制**: 关键文件设置字符/Token 上限，防止膨胀
5. **自动维护**: Agent 在任务完成时自动更新 CURRENT.md 和 memory/*
6. **衰减机制**: 旧的经验记录在 N 天后自动合并或归档
7. **按需加载**: Agent 根据当前任务类型选择性加载相关记忆文件，而非全量注入
8. **混合检索**: 精确文件名/符号搜索 + 语义相似度搜索
9. **安全边界**: 包含密钥/凭据的记忆自动脱敏
10. **跨工具可移植**: 纯 Markdown 格式，Claude Code / Cursor / Copilot 均可使用

### 5.5 记忆资产的使用流程

```
┌─────────────────────────────────────────────────────┐
│                  Agent 编码任务流程                    │
├─────────────────────────────────────────────────────┤
│                                                       │
│  1. 任务接收                                          │
│     ↓                                                 │
│  2. 加载相关记忆                                       │
│     ├── 始终加载: AGENTS.md (全局约定)                  │
│     ├── 架构任务: ARCHITECTURE.md + PATTERNS.md       │
│     ├── Bug修复: PITFALLS.md + memory/*.md             │
│     ├── 新功能: TECH-STACK.md + CONVENTIONS.md         │
│     └── 重构: ARCHITECTURE.md + DECISIONS.md           │
│     ↓                                                 │
│  3. 上下文组装                                        │
│     ├── 记忆文件(选择性) + Repo Map (浓缩结构)          │
│     └── 控制在 Token 预算内                            │
│     ↓                                                 │
│  4. 执行任务                                          │
│     ├── 遵循 CONVENTIONS.md 的规范                     │
│     ├── 参考 PATTERNS.md 的示例                        │
│     └── 避开 PITFALLS.md 的已知坑                       │
│     ↓                                                 │
│  5. 任务完成后                                        │
│     ├── 更新 CURRENT.md (当前状态)                     │
│     ├── 写入 memory/YYYY-MM-DD_slug.md (经验记录)      │
│     ├── 如发现新模式 → 提议更新 PATTERNS.md             │
│     └── 如做了关键决策 → 提议更新 DECISIONS.md          │
│     ↓                                                 │
│  6. 后台维护 (类似 Dreaming/Heartbeat)                 │
│     ├── 定期合并 memory/*.md 中的重复经验               │
│     ├── 衰减旧记录                                     │
│     └── 提炼有价值的经验到长期文件                       │
│                                                       │
└─────────────────────────────────────────────────────┘
```

### 5.6 渐进式实现路径

| 阶段 | 内容 | 复杂度 |
|------|------|--------|
| **Phase 1: 静态记忆文件** | 创建 `.agents/` 目录 + AGENTS.md + ARCHITECTURE.md + CONVENTIONS.md，Agent 在启动时阅读 | 低 |
| **Phase 2: 自动更新** | Agent 在任务完成后自动写 memory/*.md，更新 CURRENT.md | 中 |
| **Phase 3: 后台整合** | 类似 Dreaming 的定期合并和清理机制 | 中 |
| **Phase 4: 智能检索** | 代码符号索引 + 语义搜索 + Token 预算管理 | 高 |
| **Phase 5: 知识图谱** | AST 解析 → 代码知识图谱 → 工具化查询 | 高 |

---

## 六、关键启示总结

### 从各系统学到的核心经验

| 经验 | 来源系统 |
|------|---------|
| 记忆文件应随代码版本控制 | OpenClaw, Cline, ai-memory |
| 分层记忆：静态规则 + 动态经验 | OpenClaw, Hermes, Codex, Cursor |
| 后台自动整合机制 (Dreaming/Heartbeat) | OpenClaw |
| 有界容量 + 强制淘汰 | Hermes |
| 结构化模板而非自由文本 | Hermes, Cline |
| 冻结快照 + 前缀缓存友好 | Hermes |
| 双模型合并保证记忆质量 | Codex |
| 路径叠加实现模块级记忆 | Codex |
| 自动衰减防止记忆膨胀 | Codex, Mem0, ai-memory |
| AST 级索引优于文本级 chunk | Potpie, Codebase RAG |
| 图结构优于纯向量搜索 | Potpie, Codebase RAG |
| Repo Map: 浓缩结构概览 | Aider |
| Token 预算 + 按需展开 | Aider |
| 记忆作为独立服务层 | Mem0 |
| Hook 自动捕获 > 手动记录 | ai-memory |

### 一句话总结

> 代码仓记忆资产的本质是**将 Agent 的"工作经验"持久化到仓库中**——不是存储代码本身，而是存储关于代码的**结构化知识**（架构、约定、决策、坑点），通过**分层管理 + 自动维护 + 选择性加载**，让 Agent 记住项目中"值得记住的事情"。

---

## 附录：参考资料

1. OpenClaw v24.14.0 源码 + workspace 配置
2. Hermes Agent — [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
3. Hermes Agent — [Context Compression and Caching](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching)
4. Cline — [Memory Bank Best Practices](https://docs.cline.bot/best-practices/memory-bank)
5. Cursor — [Rules for AI](https://docs.cursor.com/context/rules-for-ai)
6. OpenAI Codex CLI — `codex exec --help` + 源码
7. Fission-AI — [OpenSpec Specification](https://github.com/Fission-AI/OpenSpec)
8. Aider — [Repo Map Documentation](https://aider.chat/docs/repomap.html)
9. Potpie — [Code Knowledge Graph](https://potpie.ai)
10. Mem0 — [Agent Memory Layer](https://mem0.ai)
11. Superpowers — [GitHub Repository](https://github.com/coleam00/superpowers)
12. ai-memory — [Agent Memory System](https://github.com/rohitg00/agentmemory)
