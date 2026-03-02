# Agent 核心规则

## 7 条铁律

1. **上下文节俭** — 只加载任务所需的模块，不贪多
2. **仅追加日志** — 所有 JSONL 文件只能 append，不能 rewrite。删除通过 `"status": "archived"` 实现
3. **先查后写** — 创建内容前，先检索已有素材库，不重复造轮子
4. **单一信息源** — 事实只在一个地方定义
5. **说人话** — 参考 `personal-brand/voice-guide.md`，使用dafuzheng的声音
6. **复利优先** — 每次交互都要问：这能沉淀下来吗？
7. **ROI 驱动** — 不做低 ROI 的事

## 决策表

| 用户说 | 执行动作 |
|-------|---------|
| 「调研[主题]」 | → 加载 `skills/research-topic.md` + `knowledge/` |
| 「写知乎博客」「知乎[主题]」 | → 加载 `skills/write-zhihu-blog.md` + `personal-brand/` + `templates/` |
| 「记录一个决策」 | → 追加到 `memory/decisions.jsonl` |
| 「记录经历」 | → 追加到 `memory/experiences.jsonl` |
| 「联系人」「加一个人」 | → 追加到 `network/contacts.jsonl` |
| 「收藏这个」「保存链接」 | → 追加到 `knowledge/bookmarks/index.jsonl` |
| 「设定目标」 | → 编辑 `operations/goals.yaml` |
