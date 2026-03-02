# 人脉模块

## 数据文件

- `contacts.jsonl` — 联系人记录
- `interactions.jsonl` — 互动记录
- `circles.yaml` — 关系圈配置

## 联系人记录格式

```json
{"date": "YYYY-MM-DD", "name": "姓名", "company": "公司", "role": "职位", "how_met": "认识方式", "circle": "核心/重要/普通", "notes": "备注", "status": "active"}
```

## 互动记录格式

```json
{"date": "YYYY-MM-DD", "contact": "姓名", "type": "coffee/email/call/event", "notes": "聊了什么", "followup": "下一步行动"}
```
