# 书签系统

## 数据文件

`index.jsonl` — 每行一条书签记录

## 记录格式

```json
{"date": "YYYY-MM-DD", "url": "...", "title": "...", "tags": ["tag1"], "note": "一句话总结", "status": "active"}
```

## 标签约定

根据你的领域自定义标签体系。示例：
- `tech`, `design`, `business`, `life`
