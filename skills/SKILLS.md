# 技能模块

## 什么是技能

技能是针对特定任务的详细工作流指令，帮助 AI 以一致的方式完成复杂任务。

## 如何创建技能

1. 在 `skills/` 下创建 `[skill-name].md`
2. 在 AGENT.md 的决策表中添加触发词
3. 技能文件包含：目标、步骤、输出格式

## 示例触发词

- `/write-blog [主题]` → 加载 `skills/write-blog.md`
- `/research [主题]` → 加载 `skills/research.md`
