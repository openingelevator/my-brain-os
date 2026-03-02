# dafuzheng's Personal Brain OS

> 这是 dafuzheng 的个人操作系统。所有 AI 助手在此仓库工作时，**先读此文件**。
> 核心规则见 `AGENT.md`。

## 你在和谁工作

dafuzheng，研究生。
详细信息见 `identity/me.md`。

## 11 个模块

| # | 模块 | 目录 | 指令文件 | 内容 |
|---|------|------|---------|------|
| 1 | **Personal Brand** | `personal-brand/` | `voice-guide.md` | 声音、定位、价值观 |
| 2 | **Content Creation** | `content/` | `content/CLAUDE.md` | 创意、草稿、发布流程 |
| 3 | **Knowledge Base** | `knowledge/` | `knowledge/KNOWLEDGE.md` | 书签、研究、学习 |
| 4 | **Network** | `network/` | `network/NETWORK.md` | 联系人、关系、介绍 |
| 5 | **Operations** | `operations/` | `operations/OPERATIONS.md` | 目标、任务、会议、指标 |
| 6 | **Identity** | `identity/` | `identity/me.md` | 个人身份信息 |
| 7 | **Brand** | `brand/` | `brand/assets.md` | 品牌资产 |
| 8 | **Memory** | `memory/` | `memory/MEMORY.md` | 经验、决策、失败记录 |
| 9 | **Templates** | `templates/` | `templates/TEMPLATES.md` | 内容模板 |
| 10 | **Skills** | `skills/` | `skills/SKILLS.md` | AI 技能定义 |
| 11 | **Automation** | `automation/` | `automation/AUTOMATION.md` | 自动化脚本 |

## 模块加载路由

| 任务类型 | 加载模块（仅这些） |
|---------|-------------------|
| 写内容、发帖、选题 | Personal Brand + Content + Templates |
| 收藏内容、保存书签、查书签 | Knowledge |
| 学习新知识、读书 | Knowledge |
| 设定目标、周回顾、任务管理 | Operations + Automation |
| 联系人、人脉、会议准备 | Network |
| 记录经历、决策、复盘 | Memory |
| 了解我是谁 | Identity |
| 品牌资产（头像、配色、简介） | Brand |

## 核心规则

1. **不要一次加载所有模块** — 只加载当前任务需要的
2. **写内容时**：加载 Personal Brand + Content + Templates。绝不看 Network 数据
3. **准备会议时**：加载 Network。绝不看 Content 模板
4. **JSONL 文件只能追加，不能覆盖** — 这是安全底线
5. **中文对话** — 所有交互使用中文
6. **最多两跳到达任何信息** — CLAUDE.md → 模块指令 → 具体数据
7. **模块演化可追踪** — 每个模块均有 `evolution.jsonl`

## 文件格式约定

| 格式 | 用途 |
|------|------|
| JSONL | 日志数据（经历、联系人、想法、指标） |
| YAML | 配置（目标、价值观、节奏） |
| Markdown | 叙事内容（指南、草稿、研究） |
