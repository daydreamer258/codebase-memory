# opencode-context-init 代码仓深度分析

> 分析日期：2026-05-31  
> 仓库地址：github.com/daydreamer258/opencode-context-init  
> 分析分支：main (v1) + feat/v2-memory-redesign (v2)

---

## 概览：这个仓库在做什么

一套为 **opencode**（AI 编程工具）设计的"项目记忆资产操作系统"。核心目标：**让 AI Agent 拥有一套可审计、可演进的结构化项目记忆，而不是每次都从零理解代码仓。**

---

## v1 vs v2：一次彻底的重构

| 维度 | v1 (main) | v2 (feat/v2-memory-redesign) |
|------|-----------|------|
| **设计哲学** | 文档模板填充 | **19 条原则驱动**的记忆体系 |
| **文档组织** | 按**主题**分类 (overview/build-and-run/conventions/gotchas/boundaries + 6 optional) | 按**代码模块**边界组织 (_global.md + 各 module.md) |
| **条目粒度** | 长段落描述 | **原子化条目** — ID / 类型 / 时间戳 / 标签 / 事实 / 为什么 / 反例 |
| **写入控制** | Skill 可主动询问"我帮你记到 X 好吗" | **所有写盘必须用户显式跑命令** — Skill 只建议 |
| **记忆生命周期** | 只有新增 | **完整 CRUD + 审计** — /remember /forget /update-memory /audit-memory |
| **质量控制** | 简单字符串查重 | **4 道过滤** — 可推导 / 秘密快变 / dedupe / 冲突检测 |
| **自捕获** | 记忆助手监听 | 记忆助手 + **failure-loop** (任务结束自检"早知道就不会犯的错") |
| **命令体系** | 2 个命令 (init-project, remember) | **5 个命令** (init-project, remember, forget, update-memory, audit-memory) |
| **模板数量** | 14 个 (5 标准 + 6 可选 + 3 基础) | **3 个** (AGENTS.md / _global.md / _module.md) |
| **AGENTS.md 结构** | 自由格式 | **4 段固定** — §1 元信息 / §2 能力与禁区 / §3 工作流钩子 / §4 文档索引 / §5 元规则 |
| **职责分离** | 命令和 Skill 混合 | **命令做入口，Skill 做共享逻辑** (原则 16) |

---

## v2 架构详解

### 文件结构

```
用户级安装 (~/.config/opencode/)              项目级产出 (项目根/)
─────────────────────────────                  ──────────────────────
commands/                                     AGENTS.md
  init-project.md                               § 1 项目元信息
  remember.md (4 道过滤 + 原子条目)              § 2 能力清单与禁区
  forget.md                                     § 3 工作流钩子
  update-memory.md                              § 4 文档索引 (何时读, 非写了什么)
  audit-memory.md (5 类问题扫描)                § 5 给 Agent 的元规则
                                              
skills/                                       docs/agent/
  project-context-bootstrap/ (哨兵: 只提示)        _global.md (G-NNN 全局条目)
  project-memory-assistant/ (建议: 只建议)        <module-A>.md (M-NNN 模块条目)
  failure-loop/ (任务结束自检)                    <module-B>.md
  memory-entry-writer/ (共享: 写入规范)
  memory-auditor/ (共享: 审计逻辑)
```

### 19 条原则

| # | 原则 | 核心思想 |
|---|------|---------|
| 1 | 不可推导性 | 只记代码推不出来的事 |
| 2 | 探索成本阈值 | 跨多文件才能搞清楚的事触发 capture |
| 3 | 不变性优先 | 记"为什么"，不记"代码长什么样" |
| 4 | 痛苦换来的知识优先 | gotcha 是最有价值的记忆 |
| 5 | AGENTS.md 唯一入口 | 统一导航 |
| 6 | 摘要-详情分层 | 索引写"何时读"而非"写了什么" |
| 7 | 模块边界对齐 | 按代码模块组织文档 |
| 8 | 可发现性 | frontmatter 含触发条件、最后更新、关联代码 |
| 9 | 用户驱动写入 | Skill 只建议，写盘必须用户跑命令 |
| 10 | 写入前 dedupe | 语义去重 + 冲突检测 |
| 11 | 衰减与审计 | 时间戳 + /audit-memory 命令 |
| 12 | 原子化条目 | ID + 类型 + 时间戳 + 标签 + 事实 + 为什么 + 反例 |
| 13 | 项目类型识别 | 自动检测语言/框架/布局 |
| 14 | 能力清单与禁区 | 明确 Agent 能干什么、不能干什么 |
| 15 | 工作流钩子 | "做 X 前先读 Y" |
| 16 | Skill 优先 Command | 共享逻辑放 Skill，入口放 Command |
| 17 | 写入有模板，读取无模板 | 强制条目标结构（写入时） |
| 18 | 失败回路 | 任务结束自检 |
| 19 | 不放秘密、不放快变数据 | 安全约束 |

### 原子条目格式

```markdown
### M-003: OAuth refresh 并发死锁  [gotcha]
- 关联代码: src/auth/oauth.ts:42-58
- 新增: 2026-05-26
- 最后验证: 2026-05-26
- 标签: oauth, race-condition, auth

**事实**: 同一 client_id 并发 token refresh 会触发 provider 端死锁
**为什么**: provider 对 client_id 加锁，并发请求互相等待
**反例**: 用 Promise.all 并发刷新——会死锁
```

### 4 道过滤（/remember 写入前）

| 过滤 | 拒绝什么 | 对应原则 |
|------|---------|---------|
| 1. 可推导性 | 能从代码/配置/目录直接读出来的事实 | 1 |
| 2. 秘密/快变 | 密钥、token、当前版本号、临时联系人 | 19 |
| 3. dedupe | 与现有条目语义相同 | 10 |
| 4. 冲突检测 | 与现有条目事实矛盾 | 10 |

### 审计扫描（/audit-memory 的 5 类问题）

| 问题代码 | 含义 | 优先级 |
|---------|------|--------|
| STALE_CODE | 关联代码路径已不存在 | 🔴 高 |
| STALE_TIME_SEVERE | 最后验证 > 1 年 | 🔴 高 |
| STALE_TIME | 最后验证 > 6 个月 | 🟡 中 |
| DERIVABLE | 内容可从代码推导 | 🟡 中 |
| DUPLICATE | 跨条目内容重叠 | 🟡 中 |
| INCOMPLETE_WHY | decision/gotcha 缺少"为什么" | 🟢 低 |

### 三种自捕获机制

| Skill | 触发时机 | 来源 | 动作 |
|-------|---------|------|------|
| project-context-bootstrap | 进入无 AGENTS.md 的项目 | 哨兵 | 提示跑 /init-project |
| project-memory-assistant | 对话中用户陈述项目事实 | 用户 | 建议跑 /remember |
| failure-loop | 任务结束时 | Agent 自检 | 建议记教训 |

**三个 Skill 都只建议，不写盘。**

---

## v2 的亮点设计

1. **原则驱动而非流程驱动**：19 条原则覆盖了"该记什么、怎么记、何时删"，是可审计的约束而非模糊提示
2. **原子条目 + CRUD**：每条记忆有 ID、独立生命周期，可增删改审
3. **4 道过滤**：写入闸门不是"提醒"，而是**硬拦截**（虽然告知用户后可绕过）
4. **failure-loop**：任务结束自检是记忆自然增长的最佳来源 — Agent 踩坑后的教训最值得记
5. **模块对齐**：按代码模块组织记忆，Agent 改哪个模块就加载哪个文档
6. **工作流钩子**：不止是"有什么文档"，而是"做 X 前先读 Y"的主动引导

---

## 与 7 大记忆系统的对照

| v2 实践 | 对应模式 | 借鉴系统 |
|---------|---------|---------|
| 19 条原则 ≈ 协议 | 协议驱动 | Cline (Mermaid 协议) |
| 原子条目 + CRUD | 结构化模板 | Hermes (子串替换) |
| 4 道过滤 | 容量控制变体 | Hermes (有界容量) |
| 命令做入口，Skill 做逻辑 | 关注点分离 | OpenClaw (Heartbeat + Dreaming) |
| failure-loop + 记忆助手 | 多轨道捕获 | OpenClaw + Superpowers |
| AGENTS.md → _global.md → module.md | 分层记忆 | OpenClaw |
| /audit-memory 5 类扫描 | 记忆衰减 | Codex CLI + Mem0 |

### v2 已经做到了的

| ✅ | 实践 |
|----|------|
| ✅ | 分层记忆 (AGENTS.md → global → module) |
| ✅ | 原子化条目 + 结构化模板 |
| ✅ | 多轨记忆捕获 (哨兵 + 助手 + failure-loop + 命令) |
| ✅ | 完整生命周期管理 (增删改审) |
| ✅ | 协议驱动 (19 条原则) |
| ✅ | 任务结束自检 (failure-loop) |
| ✅ | 质量控制 (4 道过滤) |

### v2 可以增强的（v3 方向）

| 优先级 | 增强点 | 灵感来源 | 说明 |
|--------|--------|---------|------|
| 🔴 高 | 硬容量上限 | Hermes | AGENTS.md 限 3,500 字符，每模块 ≤ 25 条目；达到阈值时 /remember 触发提醒 |
| 🔴 高 | Dreaming 式后台整合 | OpenClaw | 定期扫描相似条目 → 建议合并；多模块重复模式 → 建议晋升 _global.md |
| 🟡 中 | 记忆库摘要地图 | Aider Repo Map | AGENTS.md § 4 不只要"何时读"，还要一条"核心信息是什么"的浓缩摘要 |
| 🟡 中 | 半自动修复 | Codex 双模型 | /audit-memory 对 DERIVABLE/DUPLICATE 自动生成合并文本，用户 y/n 确认 |
| 🟡 中 | 自动衰减 | Codex CLI | 条目超过 N 天未被检索/验证 → 自动标记 STALE，而非只靠手动审计 |
| 🟢 低 | 团队级记忆复用 | — | `~/.config/opencode/team-rules/`，/init-project 时自动检测预填 |

---

## v3 分支计划

已创建分支：`feat/v3-enhancement`（基于 v2）

v3 将在 v2 基础上按上述优先级逐步增强。详见 v3 分支的 CHANGELOG.md。
