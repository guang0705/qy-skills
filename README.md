# 🌱 青芽 Skills

AI Agent 技能集合 — 让 AI 编程助手更懂业务、更规范。

## 简介

本仓库收录一系列 AI Agent Skill（Claude Code / Cursor / Windsurf / OpenClaw 等），覆盖前端开发、跨平台应用、工程规范等场景。每个 Skill 独立目录，可直接复用。

## 技能清单

| # | Skill | 说明 | 标签 |
|---|-------|------|------|
| 1 | [uniapp-skeleton-generator](./skills/uniapp-skeleton-generator/) | 一句话生成 uni-app 小程序标准化项目骨架 | `uniapp` `vue3` `typescript` `小程序` |

## 目录结构

```
qy-skills/
├── README.md                              # 本文件（项目说明）
├── skills/
│   ├── README.md                          # 技能目录索引
│   └── uniapp-skeleton-generator/         # uni-app 骨架生成器
│       └── SKILL.md                       # Skill 主文件
```

## 使用方法

### Claude Code
将 SKILL.md 放入项目的 `.claude/skills/` 目录。

### Cursor
将 SKILL.md 内容粘贴到 Project Settings → Rules。

### Windsurf
将 SKILL.md 内容添加到 Global Rules 或 Project Rules。

### OpenClaw
将 SKILL.md 放入 `~/.openclaw/workspace/skills/<skill-name>/` 目录。

### 其他工具
参考各工具自定义指令/系统提示的配置方式，将 SKILL.md 内容作为 Agent 指令。

## 贡献

欢迎提交 PR 添加新的 Skill！每个 Skill 请保持独立目录，包含 SKILL.md 主文件。

## License

MIT
