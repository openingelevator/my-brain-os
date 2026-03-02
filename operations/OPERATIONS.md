# 运营模块

## 数据文件

- `goals.yaml` — 目标体系
- `meetings.jsonl` — 会议记录
- `metrics.jsonl` — 关键指标追踪

## 会议记录格式

```json
{"date": "YYYY-MM-DD", "title": "会议名称", "attendees": ["人名"], "notes": "要点", "action_items": ["TODO"]}
```

## 指标记录格式

```json
{"date": "YYYY-MM-DD", "metric": "指标名", "value": 100, "unit": "单位", "notes": "备注"}
```
