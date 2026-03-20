# research-assistant

OpenClaw 对话式需求调研助手框架 - 技能化驱动的需求收集与整理。

## 简介

这是一个基于 OpenClaw Skill 框架的**对话式需求调研助手**，特点：

- 🧩 **技能化设计** - 每种调研方法论是一个独立可插拔的 Skill
- 💬 **纯对话交互** - 不需要 GUI，直接在 OpenClaw 对话中完成调研
- 📋 **结构化保证** - 预定义问卷模板，确保不遗漏关键点
- 🎯 **第一性原理** - 保持审慎，从原始需求出发，质疑路径，给出更优方案
- 🔧 **可扩展** - 轻松添加新的调研方法论技能

## 使用方式

在 OpenClaw 中启用 `research-assistant` 技能后，直接用自然语言启动：

```
开始需求调研，使用[模板名称]，启用[技能名称]
```

**示例：**
```
开始需求调研，使用产品需求模板，启用 lululemon-research
```

## 可用模板

模板以 JSON 格式存储在 `references/questionnaires/` 目录，自动加载：

| 文件名 | 模板名称 | 适用场景 |
|--------|----------|----------|
| `general.json` | 通用模板 | 大多数项目需求调研 |
| `product.json` | 产品需求模板 | 产品设计项目 |
| `user-research.json` | 用户研究模板 | 用户研究项目 |
| `startup.json` | 创业项目模板 | 创业项目定位 |

### 添加自定义模板

只需在 `references/questionnaires/` 添加新的 JSON 文件：

```json
{
  "title": "你的问卷标题",
  "questions": [
    {
      "id": "question_id",
      "label": "问题标签",
      "description": "问题描述"
    }
  ]
}
```

用户就可以通过名称选择你的模板：`开始需求调研，使用你的模板名称`

## 核心工作原则

> **运用第一性原理思考，拒绝经验主义和路径盲从**
> - 不要假设用户完全清楚目标，保持审慎
> - 从原始需求和问题出发
> - 若目标模糊请停下和用户讨论
> - 若目标清晰但路径非最优，请直接建议更短、更低成本的办法

## 回答格式

所有回答分为两个部分：

### • 直接执行
按照用户当前的要求和逻辑，直接给出任务结果。

### • 深度交互
基于底层逻辑对用户的原始需求进行"审慎挑战"：
- 质疑动机是否偏离目标（识别XY问题）
- 分析当前路径的弊端
- 给出更优雅的替代方案

## 添加新技能

这是一个框架，你可以添加任意调研方法论技能：

1. 使用 `skill-creator` 初始化：
```bash
python init_skill.py your-method --path D:\workspace\skills --resources references
```

2. 编辑 `SKILL.md` 写入方法论
3. 打包安装即可使用

详细说明见 [references/skill-development.md](references/skill-development.md)

## 项目结构

```
research-assistant/
├── SKILL.md                          # 主文档
├── references/
│   ├── architecture.md               # 架构设计说明
│   ├── skill-development.md        # 技能开发指南
│   ├── questionnaire-templates.md   # 问卷模板
│   └── source-code.md               # 原始GUI项目说明
└── README.md
```

## 背景

本项目重构自 `D:\workspace\需求调研助手` Streamlit GUI 项目，移除了GUI依赖，适配为纯OpenClaw Skill。

如果你需要图形化三栏界面，仍然可以运行原始Streamlit版本。

## License

MIT
