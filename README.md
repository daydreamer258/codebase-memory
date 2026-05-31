# Codebase Memory

为代码仓建立长久记忆资产，帮助 Agent 编程时复用结构化知识。

## 背景

AI 编码 Agent 的普遍问题：

- 每次新会话都要重新理解代码仓结构
- 项目约定被反复遗忘
- Token 被低效占用

Codebase Memory 旨在为代码仓建立一套**结构化、持久化、可演进**的"长期记忆"资产。

## 目录

- [docs/codebase-memory-comparison.md](docs/codebase-memory-comparison.md) — 7 大记忆模块对比总结 ⭐ 推荐先看
- [docs/codebase-memory-design-research.md](docs/codebase-memory-design-research.md) — 详细技术调研资料

## 对比的系统

| 系统 | 类型 | 亮点 |
|------|------|------|
| OpenClaw | 个人助理记忆 | Dreaming 渐进式整合 + Hybrid Search |
| Hermes Agent | 通用 Agent 记忆 | 有界容量 + 冻结快照 + 强制淘汰 |
| Cline Memory Bank | 代码仓记忆银行 | Mermaid 协议驱动 |
| OpenAI Codex CLI | 代码仓 Agent 记忆 | 双层记忆 + 双模型合并 |
| Aider Repo Map | 代码仓上下文 | 1k tokens 浓缩仓库结构 |
| Mem0 | 独立记忆服务 | 记忆服务化 + 三类型划分 |
| Superpowers | 技能+记忆框架 | Markdown + SQLite 极致简约 |

## License

MIT
