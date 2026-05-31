# 代码仓记忆资产 — 记忆模块对比总结

> 调研日期：2026-05-31  
> 目标：对比主流 Agent 记忆模块，提取可借鉴的设计思想，为代码仓记忆资产方案提供参考

---

## 对比范围

### 你指定的核心模块

| 模块 | 类型 | 为什么选它 |
|------|------|-----------|
| **OpenClaw** | 个人助理记忆系统 | 文件即状态 + 分层记忆 + Dreaming 整合 |
| **Hermes Agent** | 通用 Agent 记忆系统 | 有界容量 + 冻结快照 + 可插拔引擎 |
| **Superpowers** | AI 编码技能+记忆框架 | 极致简约的磁盘记忆 + Hook 自动捕获 |

### 我额外发现的高价值模块

| 模块 | 类型 | 为什么加进来 |
|------|------|------------|
| **Cline Memory Bank** | 代码仓记忆银行 | 最接近你的需求——就是给代码仓建立记忆 |
| **OpenAI Codex CLI** | 代码仓 Agent 记忆 | 双层记忆 + 双模型合并 + 衰减策略 |
| **Aider Repo Map** | 代码仓上下文压缩 | 用 1k tokens 浓缩整个仓库结构 |
| **Mem0** | 通用记忆层服务 | 记忆作为独立 API 层的完整流水线 |

---

## 核心概念速览

在深入分析之前，先对齐几个关键维度：

### 记忆的三个维度

```
维度 1: 记忆对象 — "记住什么？"
  个人记忆              项目记忆              代码仓记忆
  (OpenClaw/Hermes)     (Cline/Codex)        (Aider/RepoMap)
  用户偏好/环境         项目约定/架构          代码符号/依赖
  越靠左越通用          越靠右越具体

维度 2: 记忆生命周期 — "记多久？"
  静态 (永久)           半静态 (缓慢演变)      动态 (快速更迭)
  Agent 身份/全局规则   架构决策/设计模式       当前任务状态
  (AGENTS.md)           (DECISIONS.md)        (CURRENT.md)

维度 3: 记忆访问方式 — "怎么取？"
  启动注入              工具检索               代理导航
  会话开始自动加载       按需搜索/召回          Agent 主动查询
  (OpenClaw/Hermes)      (Mem0/向量DB)         (Potpie/图谱)
```

---

## 逐模块分析

### 1. OpenClaw — 个人助理的分层文件记忆

**一句话**: 所有记忆都是 Markdown 文件，通过 4 层架构 + Dreaming 后台系统实现渐进式记忆整合。

**架构**:

```
Session Bootstrap (每次会话自动加载):
  Layer 0: AGENTS.md + SOUL.md + USER.md    ← 静态规则, 全量注入
  Layer 1: MEMORY.md                         ← 长期记忆, 仅 Main Session
  Layer 2: memory/YYYY-MM-DD.md              ← 日常笔记, 今天+昨天

运行时:
  memory_search → Hybrid Search (语义 + 关键词混合检索)
  memory_get    → 精确读取

后台:
  Heartbeat      → 定期检查记忆质量
  Dreaming       → Light Sleep 评分 → REM Sleep 反思 → 晋升 MEMORY.md
  Compaction     → 对话压缩前自动保存重要上下文
```

**三大精妙设计**:

1. **Dreaming 系统**：记忆像人脑一样经历"浅睡→深睡"，日常笔记经过评分、去重、LLM 反思后晋升到长期记忆
2. **Hybrid Search**：语义向量搜索 + BM25 关键词搜索加权合并，嵌入不可用时自动降级
3. **安全边界**：MEMORY.md 仅在私密会话加载，群聊/sub-agent 中不可见

**对代码仓记忆的核心启示**：代码仓的经验日志应通过后台任务晋升到长期知识文件（推荐借鉴 Dreaming 模式）

---

### 2. Hermes Agent — 有界核心记忆 + 冻结快照

**一句话**: 记忆是 Prompt 的一部分而非数据库查询结果——MEMORY.md 严格限 2,200 字符，容量用满就报错，强制精炼。

**架构**:

```
Layer 1: MEMORY.md [2,200 字符] + USER.md [1,375 字符]  ← 核心, 冻结注入
Layer 2: SOUL.md                                           ← 身份层
Layer 3: skills/*/SKILL.md                                 ← 按需加载
Layer 4: state.db (SQLite FTS5)                            ← 对话历史, 工具查询
Layer 5: 外部记忆提供者 (插件, 仅限一个)                      ← 可选扩展
```

**五大精妙设计**:

1. **有界容量 + 强制淘汰**：100% 时 memory add 工具报错，拒绝写入——"无限容量 = 永不整理 = 质量下降"
2. **冻结快照**：会话开始时冻结记忆注入 prompt，中途修改仅持久化不立即反映，保证前缀缓存命中
3. **子串匹配替换**：更新记忆只需提供旧文本中的唯一子串，不需要完整匹配
4. **双模压缩**：Gateway 层(85%阈值) + Agent 层(50%阈值)，结构化摘要模板 Goal→Progress→Decisions→Files→Next Steps
5. **可插拔上下文引擎**：抽象 ContextEngine 接口，内置有损摘要 + LCM 插件无损方案

**对代码仓记忆的核心启示**：代码仓的每个记忆文件应有明确字符上限，用工具级错误强制精炼（推荐借鉴有界容量 + 冻结快照）

---

### 3. Cline Memory Bank — Mermaid 驱动的记忆银行

**一句话**: 最接近"代码仓记忆资产"的实践。用 Mermaid 流程图编码行为协议，Agent 按协议维护 6 个 Markdown 记忆文件。

**文件结构**:

```
.clinerules/memory-bank.md    ← 系统提示 (含 Mermaid 行为协议)

memory-bank/
  projectbrief.md             ← 项目目标
  productContext.md           ← 业务需求
  systemPatterns.md           ← 架构 + 设计决策
  techContext.md              ← 技术栈
  activeContext.md            ← 当前焦点
  progress.md                 ← 进展 + 已知问题
```

**行为协议**: Agent 不是被"提示"维护记忆，而是被 Mermaid 流程图**驱动**：

```
Start → Read Memory Bank → Complete?
  → No:  Create Plan → Document
  → Yes: Verify Context → Execute → Update Memory
```

**精妙设计**:

- **协议驱动 > 指令驱动**：Mermaid 的精确性消除了 Agent 对"何时读写"的歧义
- **对抗上下文截断**：记忆在文件中而非对话里，聊天窗口满了也不怕
- **全量读取**：中小项目下 6 个文件全量加载，简单可靠

**对代码仓记忆的核心启示**：6 文件结构是绝佳的起点模板，记忆的读写协议应精确编码而非模糊指令（推荐借鉴文件结构 + 协议驱动）

---

### 4. OpenAI Codex CLI — 双层记忆 + 双模型合并

**一句话**: 用户写的 AGENTS.md(静态) + Agent 生成的 Memories(动态)，通过双模型流水线在后台自动管理，30 天未命中自动衰减。

**架构**:

```
静态层 (用户写):
  ~/.codex/AGENTS.md           ← 全局
  <repo>/AGENTS.md             ← 项目级
  <repo>/src/AGENTS.md         ← 模块级 (路径叠加)
  上限 32 KiB

动态层 (Agent 生成):
  ~/.codex/memories/
  生成流程: 闲置 6h →
    提取模型 (小模型, 判断什么值得记) →
    合并模型 (大模型, 去重融合) →
    存储

  衰减: 30 天未检索 → 删除
  容量: 256 次 rollout 上限
  安全: 自动脱敏密钥/凭据
```

**三大精妙设计**:

1. **双模型流水线**：小模型做筛选(便宜)，大模型做融合(质量)，两者解耦，异步运行不打断工作流
2. **路径叠加**：repo → src → src/api 逐级叠加 AGENTS.md，天然支持 monorepo
3. **记忆衰减**：30 天未检索自动删除，重构后的旧约定自然过期

**对代码仓记忆的核心启示**：静态规则和动态经验应分离管理，记忆提取不应占用主模型注意力，旧约定需要自动过期（推荐借鉴双层分离 + 衰减策略）

---

### 5. Aider Repo Map — 符号压缩映射

**一句话**: 不搜索代码，而是预构建压缩的符号映射——文件列表 + 关键符号签名 + 依赖图谱排序 + 1k tokens 预算裁剪。

**架构**:

```
源码 → CTags 解析 → 符号表 (类/函数/变量签名)
                 → 依赖图 → 图谱排序 (PageRank)
                 → Token 预算裁剪 (~1k tokens)
                 → Repo Map (浓缩架构概述)
```

Agent 先看 Map 知道"有什么在哪里"，再按需请求加载具体文件——而非一开始就塞一大段代码。

**精妙设计**:

- **压缩而非搜索**：预构建地图而非每次搜索——Agent 直接知道文件在哪
- **图谱排序**：被依赖最多的符号排最前，类似 PageRank
- **Token 预算**：不是"多塞一点"，而是"把最重要的 1k tokens 提炼出来"

**对代码仓记忆的核心启示**：记忆应该包含一个浓缩的"架构地图"，用依赖关系而非文件大小判断重要性（推荐借鉴 Repo Map + 图谱排序）

---

### 6. Mem0 — 独立记忆层服务

**一句话**: 记忆作为独立 API 服务层，提取→合并→存储→检索全流水线，图+向量双存储，语义/情景/程序三记忆类型。

**架构**:

```
对话 → Memory Extractor (LLM 提取) 
     → Consolidator (去重, >0.85 相似度合并)
     → Vector DB + Graph DB 双存储
     → 检索注入
```

**精妙设计**:

- **提取器解耦**：小模型后台提取记忆，不占用主 Agent 注意力
- **自动合并**：相似度 >0.85 自动合并，防止措辞微小变化导致膨胀
- **记忆服务化**：作为标准 API 层，任何 Agent 框架可接入

**对代码仓记忆的核心启示**：三种记忆类型(事实/事件/模式)直接对应代码仓的配置/历史/约定，记忆可设计为独立服务（推荐借鉴类型划分 + 服务化思维）

---

### 7. Superpowers + ai-memory — 极致简约的磁盘记忆

**一句话**: "Agent memory is text. Text lives on disk. You index it with SQLite." 不依赖任何外部服务，用最简单的技术栈实现记忆。

**技术栈**:

```
不需要:                        只需要:
  ✗ 向量数据库                   ✓ Markdown 文件 (Git)
  ✗ 图数据库                     ✓ SQLite FTS5
  ✗ 外部 API                     ✓ LLM (合并/总结)
  ✗ Embedding 服务
```

**精妙设计**:

- **极致简约**：成本为零、延迟为零、复杂度极低
- **Hook 自动捕获**：Agent 做事时自动记录，不需要显式调用 memory add
- **睡眠式合并**：短期→长期→遗忘，后台异步处理
- **Git 原生**：记忆与代码同在一个仓库

**对代码仓记忆的核心启示**：简单方案在大多数场景下足够有效——不一定要上向量数据库，Markdown + SQLite 已经够用（推荐借鉴 Hook 自动捕获 + Git 原生）

---

## 横向对比总表

### 基本信息

| 维度 | OpenClaw | Hermes | Cline | Codex CLI | Aider | Mem0 | Superpowers |
|------|----------|--------|-------|-----------|-------|------|-------------|
| **定位** | 个人助理记忆 | 通用 Agent 记忆 | 代码仓记忆 | 代码仓 Agent 记忆 | 代码仓上下文 | 独立记忆服务 | 技能+记忆 |
| **存储位置** | Workspace | ~/.hermes/ | repo 内 | ~/.codex/ | 内存构建 | 外部 DB | Git repo |
| **格式** | Markdown | MD + SQLite | Markdown | Markdown | 符号表 | Vec+Graph | MD + SQLite |

### 容量策略

| 维度 | OpenClaw | Hermes | Cline | Codex CLI | Aider |
|------|----------|--------|-------|-----------|-------|
| **核心上限** | 建议 64KB | **2,200+1,375 字符** | 无硬限 | 32 KiB | **~1k tokens** |
| **满时行为** | 不拒绝 | **工具报错** | 不拒绝 | 不拒绝 | 裁剪 |
| **衰减** | 30天半衰期 | 靠容量淘汰 | 无 | **30天删除** | 图谱淘汰 |

### 更新方式

| 方式 | OpenClaw | Hermes | Cline | Codex CLI | Mem0 | Superpowers |
|------|----------|--------|-------|-----------|------|-------------|
| **Agent 写入** | ✓ | ✓ memory add | ✓ MD 写入 | ✓ | ✗ | ✓ |
| **Hook 自动** | ✓ Session Hook | ✗ | ✗ | ✗ | ✓ API | ✓ Hook |
| **后台整合** | ✓ Dreaming | ✗ | ✗ | ✓ 双模型 | ✓ Consolidator | ✓ 睡眠合并 |
| **事件触发** | ✓ Compaction | ✗ | ✓ 任务始终 | ✓ 闲置6h | ✗ | ✗ |

### 检索方式

| 方式 | OpenClaw | Hermes | Cline | Codex CLI | Aider | Mem0 |
|------|----------|--------|-------|-----------|-------|------|
| **启动注入** | ✓ | ✓ 冻结 | ✓ 全量 | ✓ 叠加 | ✓ Map | ✗ |
| **语义搜索** | ✓ Hybrid | ✗ | ✗ | ✗ | ✗ | ✓ |
| **关键词** | ✓ FTS5 | ✓ FTS5 | ✗ | ✗ | ✗ | ✓ |
| **图检索** | ✗ | ✗ | ✗ | ✗ | ✓ 依赖图 | ✓ |

### 各系统最值得借鉴的一个设计

| 系统 | 最独特的设计 |
|------|------------|
| **OpenClaw** | Dreaming — 渐进式记忆整合的后台流水线 |
| **Hermes** | 有界容量 + 强制淘汰 — 用工具错误来强制精炼 |
| **Cline** | Mermaid 协议 — 精确的行为协议替代模糊指令 |
| **Codex CLI** | 双模型流水线 — 小提取 + 大合并, 解耦高效 |
| **Aider** | Repo Map — 1k tokens 浓缩整个仓库 |
| **Mem0** | 记忆服务化 — 独立 API 层, 解耦 Agent |
| **Superpowers** | 极致简约 — Markdown + SQLite 就够用 |

---

## 可复用的 5 个设计模式

### 模式 1: 分层记忆

```
Layer 0: 静态规则 → 用户写, 很少变, 全量注入
Layer 1: 半静态知识 → Agent 维护, 随项目演进
Layer 2: 动态经验 → Agent 自动生成, 频繁更新
Layer 3: 索引层 → 自动维护, 按需检索
```

### 模式 2: 结构化模板

不用自由格式，用固定模板让 Agent 写出一致的记忆内容：
```
目标 → 涉及文件 → 关键决策 → 学到的东西 → 后续步骤
```

### 模式 3: 容量限制 + 合并衰减

- 每个文件有明确上限 → 达上限强制合并/淘汰
- N 天未使用自动衰减删除

### 模式 4: 协议驱动

记忆管理不是"建议"，而是编码的行为协议（Mermaid 或结构化规则）。

### 模式 5: 后台整合流水线

```
Hook 自动捕获 → 评分筛选 → 合并去重 → 晋升长期 → 衰减删除
(任务完成时)   (闲置期)   (闲置期)   (定期)    (超阈值)
```

---

## 代码仓记忆推荐方案

### 文件结构

```
<repo>/.agents/
├── AGENTS.md              ← 全局指令 + 约定 (用户写, 静态)
├── ARCHITECTURE.md        ← 架构概述 (用户+Agent, 半静态)   
├── CONVENTIONS.md         ← 代码规范 (Agent 自动, 半静态)
├── TECH-STACK.md          ← 技术栈 (用户写, 静态)
├── ACTIVE.md              ← 当前焦点 (Agent 自动, 动态)
├── DECISIONS.md           ← ADR 决策记录 (Agent+用户, 半静态)
├── PITFALLS.md            ← 已知坑点 (Agent 自动, 累积)
└── memory/                ← 任务经验 (Agent 自动生成)
    └── YYYY-MM-DD_slug.md
```

### 设计决策映射

| 你要做的 | 借鉴自 | 具体方法 |
|---------|--------|---------|
| 文件结构 (8 文件) | Cline + Codex | 分层：静态规则 / 长期知识 / 动态经验 |
| 容量限制 | Hermes | 核心文件 2-4k 字符上限，满时提示整合 |
| 提取方式 | Superpowers | Hook 自动捕获，不增加 Agent 负担 |
| 后台整合 | OpenClaw + Codex | 闲置时轻量评分 → 合并去重 → 晋升长期 |
| 检索方式 | OpenClaw + Aider | Repo Map(浓缩结构) + Hybrid Search(精确+语义) |
| 衰减策略 | Codex + Mem0 | N 天未命中自动过期，相似条目自动合并 |

### 渐进式实现路径

```
Phase 1: 静态文件        → .agents/ 目录 + 手动维护的 AGENTS.md
Phase 2: Agent 自动写    → Agent 任务后自动写 memory/*.md + ACTIVE.md
Phase 3: 后台整合        → 类似 Dreaming 的定期评分合并
Phase 4: 智能检索        → 符号索引 + 语义搜索
Phase 5: 知识图谱        → AST 解析 → 代码知识图谱
```

---

## 附录

详细的各系统技术分析见同目录下的 [codebase-memory-design-research.md](./codebase-memory-design-research.md)。

### 参考来源

1. OpenClaw v24.14.0 源码 + workspace 配置
2. Hermes Agent — [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) + [Context Compression](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching)
3. Cline — [Memory Bank](https://docs.cline.bot/best-practices/memory-bank)
4. Cursor — [Rules for AI](https://docs.cursor.com/context/rules-for-ai)
5. OpenAI Codex CLI — `codex exec --help` + 源码
6. Aider — [Repo Map](https://aider.chat/docs/repomap.html)
7. Mem0 — [Agent Memory Layer](https://mem0.ai)
8. Superpowers + ai-memory — [GitHub](https://github.com/coleam00/superpowers)
