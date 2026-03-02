# 关系维护检查

## 执行步骤

1. 读取 `network/contacts.jsonl` 中 circle 为「核心」的联系人
2. 读取 `network/interactions.jsonl`，找出每人最近一次互动时间
3. 找出超过 30 天未联系的核心联系人
4. 给出联系建议（上次聊什么、可以分享什么）
