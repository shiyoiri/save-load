---
name: save-delete
description: 删除指定知识卡。触发词：「/save-delete」「删卡」「删除卡片」「清档」。
---

# /save-delete · 删除知识卡

> 删除指定卡号的卡片文件并从索引中移除。不可恢复。

---

## 触发时执行以下流程

用户以 `/save-delete <卡号>` 格式调用，如 `/save-delete 1`。

### Step 1：解析卡号

从参数中提取卡号（1-9）。如果用户没带卡号，询问"要删除哪张卡？1-9。"

### Step 2：读取索引确认卡片存在

```bash
cat "C:/Users/31213/.claude/cards/index.json"
```

检查 `cards` 字段中该卡号是否存在。不存在则告知用户"该卡位为空"。

### Step 3：确认

向用户展示卡片标题和摘要，确认是否删除。用户已明确指定卡号则可跳过确认。

### Step 4：删除卡片文件

```bash
rm "C:/Users/31213/.claude/cards/card-{slot}.md"
```

### Step 5：更新 index.json

从 `cards` 字段中移除该卡号条目。

### Step 6：告知用户

告知已删除 card-{slot}（标题）。剩余卡片数量。
