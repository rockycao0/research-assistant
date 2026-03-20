# 原始GUI项目说明

原始项目 `D:\workspace\需求调研助手` 是一个基于 Streamlit 的GUI实现，这里保留说明供参考。

## 原始项目架构

```
需求调研助手/
├── app.py                 # 入口文件
├── frontend.py            # Streamlit UI 渲染
├── backend.py             # LLM API 调用（Gemini）
├── skills.py              # 技能动态加载
├── env.py                 # 环境变量配置（GEMINI_API_KEY）
├── requirements.txt        # Python 依赖
├── skills/                # 技能目录
└── log/                   # 会话日志输出
```

## 原始GUI vs OpenClaw对话版对比

| 功能 | 原始Streamlit GUI | OpenClaw对话版 |
|------|------------------|----------------|
| 技能机制 | 从Markdown动态加载 | OpenClaw原生支持，更成熟 |
| 交互方式 | 三栏Web图形界面 | 纯对话，随时随地可用 |
| 进度展示 | 右侧勾选框进度条 | 对话中查询进度 |
| 运行依赖 | 需要Python + Streamlit + 浏览器 | 不需要额外依赖，直接用 |
| 便捷性 | 需要启动服务 | 随时可用 |
| 结构化问卷 | 支持JSON上传 | 支持模板选择，可导出JSON |

## 何时需要运行原始GUI

如果你需要：
- 图形化进度展示和勾选操作
- 多人协作或者需要分享链接给别人
- 需要文件上传UI

那么可以运行原始GUI项目：

```bash
cd D:\workspace\需求调研助手
pip install -r requirements.txt
# 编辑 env.py，填入 GEMINI_API_KEY
streamlit run app.py
```

浏览器会自动打开 `http://localhost:8501`。

## OpenClaw 对话版就是官方重构

现在我们已经把整个项目**重构为基于OpenClaw原生的Skill**：
- 保留了完整的技能机制
- 保留了所有问卷模板
- 去掉了GUI依赖，直接在对话中使用
- 更符合OpenClaw的使用方式

所以**大多数情况下，直接在OpenClaw中启用 research-assistant 就可以了**，不需要运行独立GUI。
