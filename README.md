# how-agentic

Datawhale 组队学习 **《How-Agentic：从零开始设计智能体》** 的个人学习记录。

- 官方教程（在线阅读）：<https://datawhalechina.github.io/how-agentic/zh/>
- 官方开源仓库：<https://github.com/datawhalechina/how-agentic>

## 章节进度

| 章节 | 主题 | 内容 | 状态 |
| --- | --- | --- | --- |
| [chapter01](./chapter01) | 第 1 章 认识智能体 | 环境配置 · Agent Loop · 旅行助手起步 | 已完成（2026-12-15） |

## 仓库结构

```
chapter01/
├── README.md                 # 第 1 章学习笔记（主文档）
├── code/                     # 配套代码 travel_assistant（不含密钥）
├── notes/                    # 补充笔记：1.3 节运行循环讲解、运行轨迹速览
├── runs/                     # 一次实际运行的产物：answer.md + messages.json
└── logs/                     # 终端运行日志
```

## 说明

- 本仓库为个人学习笔记与实践记录。教程原文及配套代码版权归 **Datawhale 及原作者** 所有，遵循 **CC BY-NC-SA 4.0** 协议（见 [LICENSE](./LICENSE)）。
- 仓库内**不包含任何 API Key**。需要本地运行请复制 `code/.env.example` 为 `code/.env` 后自行填写；`.env` 已被 `.gitignore` 忽略。
