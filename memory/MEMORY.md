# 记忆模块

## 数据文件

- `experiences.jsonl` — 重要经历
- `decisions.jsonl` — 重要决策
- `failures.jsonl` — 失败复盘

## 记录格式

### 经历
```json
{"date": "YYYY-MM-DD", "title": "事件标题", "what_happened": "发生了什么", "what_learned": "学到了什么", "tags": ["tag"]}
```

### 决策
```json
{"date": "YYYY-MM-DD", "decision": "做了什么决定", "context": "背景", "reasoning": "理由", "outcome": "结果（事后填写）", "tags": ["tag"]}
```

### 失败
```json
{"date": "YYYY-MM-DD", "what_failed": "什么失败了", "root_cause": "根本原因", "what_id_do_differently": "如果重来怎么做", "status": "active"}
```
