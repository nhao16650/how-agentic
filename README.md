# how-agentic

Datawhale 组队学习 **《How-Agentic：从零开始设计智能体》** 的个人学习记录。

- 官方教程（在线阅读）：<https://datawhalechina.github.io/how-agentic/zh/>
- 官方开源仓库：<https://github.com/datawhalechina/how-agentic>

## 章节进度

| 章节 | 主题 | 内容 | 状态 |
| --- | --- | --- | --- |
| [chapter01](./chapter01) | 第 1 章 认识智能体 | 环境配置 · Agent Loop · 旅行助手起步 | 已完成（2026-12-15） |
| [chapter02](./chapter02) | 第 2 章 工具与执行 | 工具登记表 · 参数/版本校验 · 恢复 · MCP · Skill · 按需发现 | 已更新（2026-12-23） |
| [chapter03](./chapter03) | 第 3 章 理解上下文 | 任务状态 · 输入预算 · 压缩归档回读 · KV/前缀缓存 | 已更新（2026-12-23） |
| [chapter04](./chapter04) | 第 4 章 知识与记忆 | RAG 检索/融合/重排 · 有据回答 · 跨会话持久记忆 | 已更新（2026-12-23） |

## 仓库结构

```
chapter01/
├── README.md                 # 第 1 章学习笔记（主文档）
├── code/                     # 配套代码 travel_assistant（不含密钥）
├── notes/                    # 补充笔记：1.3 节运行循环讲解、运行轨迹速览
├── runs/                     # 一次实际运行的产物：answer.md + messages.json
└── logs/                     # 终端运行日志

chapter02/
├── README.md                 # 第 2 章学习笔记（主文档）
└── experiments/              # 本地实跑的 2-1、2-2 结果（result.json / itinerary.md / experience.html）

chapter03/
└── README.md                 # 第 3 章学习笔记（主文档）

chapter04/
├── README.md                 # 第 4 章学习笔记（主文档）
└── experiments/4-1-lexical/  # 本地实跑的 4-1 词项检索结果（三组问题）
```

## 说明

- 本仓库为个人学习笔记与实践记录。教程原文及配套代码版权归 **Datawhale 及原作者** 所有，遵循 **CC BY-NC-SA 4.0** 协议（见 [LICENSE](./LICENSE)）。
- 仓库内**不包含任何 API Key**。需要本地运行请复制 `code/.env.example` 为 `code/.env` 后自行填写；`.env` 已被 `.gitignore` 忽略。
