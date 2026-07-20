# save & load

Claude Code 对话知识卡存档系统。3 条指令、9 个档位，跨对话窗手动传递关键上下文。

## 安装

将仓库内容复制到 `~/.claude/` 目录：

```bash
cp -r skills/* ~/.claude/skills/
cp -r cards/ ~/.claude/cards/
```

重启 Claude Code 即可用。

## 使用

```
/save 1         存档到 1 号位，已有内容则覆盖
/load 1 3       载入 1 号、3 号卡作为当前对话背景
/save-delete 1  删除 1 号卡
```

存档时会自动用 LLM 压缩对话，去掉闲聊只留结论。读档时卡片内容注入当前对话窗口。

## 结构

```
~/.claude/
├── skills/
│   ├── save/SKILL.md        /save 存档指令
│   ├── load/SKILL.md        /load 读档指令
│   └── save-delete/SKILL.md /save-delete 删档指令
└── cards/
    ├── index.json           9 个档位的索引
    └── card-1.md ~ card-9.md
```
