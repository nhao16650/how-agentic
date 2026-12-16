# 第 1 章 认识智能体 · 学习笔记

> Task 01 ｜ How-Agentic《从零开始设计智能体》 ｜ 2026-12-15
>
> 配套资料：[在线教程 · 第 1 章](https://datawhalechina.github.io/how-agentic/zh/#chapter01) ｜ [官方配套代码](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter01)

## 0. 一句话总结

**智能体 = 大模型 + 一个能反复"观察—思考—行动"的运行循环 + 能读写外部世界的工具。**
本章用一个"旅行助手"把这三件事落到代码：模型负责决策，程序负责执行工具并回填结果，`messages` 这本"工作日志"越记越厚——直到模型说"不用再查了"，循环才结束。

---

## 1. 环境配置（实际做过一遍）

| 项目 | 本机实际情况 |
| --- | --- |
| 系统 | Windows |
| Python | 3.13.14（64 位），`python -m venv .venv` 独立虚拟环境 |
| 依赖 | `requirements.txt` 锁定 14 个包，`pip check` 无冲突 |
| 模型服务 | 兼容 OpenAI Chat Completions 接口的模型（须支持原生 Function Calling） |
| 搜索服务 | Tavily（`search_web` 工具背后） |
| 工作目录 | `code/chapter01/`（命令都在这一层执行） |

**配置步骤（不含任何密钥值）：**

```powershell
# 1. 进入代码目录
cd code/chapter01

# 2. 建虚拟环境（Python 3.13）并激活
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. 装依赖并自检
python -m pip install -r requirements.txt
python -m pip check

# 4. 准备配置文件：复制 .env.example 为 .env，填入四项（见下）
#    BOOK_BASE_URL / BOOK_API_KEY / BOOK_MODEL / TAVILY_API_KEY

# 5. 运行
python -X utf8 travel_assistant\main.py
```

**`.env` 四项怎么填（本仓库的 `.env.example` 只有字段名，没有任何值）：**

| 变量 | 含义 | 注意 |
| --- | --- | --- |
| `BOOK_BASE_URL` | 模型服务的接口根地址 | 保留 `/v1` 前缀；**不要**带 `/chat/completions`，也**不是**网页控制台地址 |
| `BOOK_API_KEY` | 模型服务 API Key | 与接口地址配套 |
| `BOOK_MODEL` | 模型 ID | **必须支持原生 Function Calling**（`tools` / `tool_calls`） |
| `TAVILY_API_KEY` | Tavily 网页搜索 Key | 与模型 Key 不是同一个，别填反 |

> ⚠️ `.env` 放在 `code/chapter01/` 这一层（`travel_assistant` 的上一级），不是放 `travel_assistant/` 里面；程序固定从上一级读。

---

## 2. 概念笔记

### 2.1 智能体的定义与特征
- **感知—思考—行动**：读取环境信息 → 模型决定下一步 → 执行动作并观察结果。
- 关键区别在于**模型是否在循环里自主决定下一步**：不是人把步骤写死，而是模型根据反馈自己选。

### 2.2 上下文与决策
- 模型每轮能看到的就是整份 `messages`：`system`（规矩）、`user`（任务）、`assistant`（自己上轮说了什么、要了什么工具）、`tool`（工具结果）。
- 工具结果要带 `tool_call_id` 写回，模型才能把"我的请求"和"你的结果"对上号。

### 2.3 旅行助手的运行循环（1.3 节核心）

一次实际运行的完整轨迹（4 轮）：

| 轮次 | 模型提出（tool_calls） | 工具写回 | 消息条数 | 结果 |
| --- | --- | --- | --- | --- |
| 初始 | — | — | 2 | system + user |
| 第 1 轮 | `read_document(A.md)`、`read_document(B.md)` | 220 字 / 291 字 | 2 → 5 | 拿到偏好与约束 |
| 第 2 轮 | `search_web(浙博之江馆…)`、`search_web(灵隐飞来峰…)` | 2514 字 / 3154 字 | 5 → 8 | 拿到开放/预约信息 |
| 第 3 轮 | `search_web(公交7路…)`、`search_web(杭州博物馆…)` | 2417 字 / 2716 字 | 8 → 11 | 第 4 次搜索用满 |
| 第 4 轮 | 无工具请求 | — | 11 → 12 | 输出 3093 字方案，结束 |

**循环的四个节点：**
1. `call_model(messages)`：把整本 `messages` + 工具菜单发给模型，检查 `finish_reason` 是 `stop` 或 `tool_calls`。
2. 把回话原样 `append` 进 `messages`。
3. 看 `tool_calls` 是否为空：**为空 → 结束**，返回 `content`；**非空 → 逐个执行工具**。
4. 每个结果以 `{"role":"tool","tool_call_id":...,"content":...}` 写回，进入下一轮。

**三套上限：** 模型调用 6 次（抛错）· 工具总次数 8 次（抛错）· 网页搜索 4 次（不抛错，返回提示让模型收尾）。

更细的逐行逐变量讲解见：[notes/1.3-运行循环-零基础讲解.html](./notes/1.3-运行循环-零基础讲解.html)

### 2.4 工作流 vs 智能体
- **工作流**：人把步骤和条件写死，模型只在某个节点填内容——稳定、可控、便宜，但只能处理预料内的情况。
- **智能体**：模型自己在循环里决定"下一步做什么、要不要用工具"——灵活、能应对未知，但更难约束，需要上限与护栏。
- 旅行助手这类任务，信息缺口事先不知道（要查什么、查几轮），所以适合用循环，而不是写死流程。

### 2.5 从运行循环到智能体系统
- 一个 `while` 循环 + 两个工具 = 最小可运行的智能体；
- 再加上**上下文管理**、**记忆/RAG**、**多工具/多智能体**、**沙箱与权限**等，就是后文章节要展开的"智能体系统"。

---

## 3. 实验记录

- 运行命令：`python -X utf8 travel_assistant\main.py`（在 `code/chapter01` 下）
- 退出码：0；产物目录：`runs/20261215-211120-325628/`
- 产出：[answer.md](./runs/20261215-211120-325628/answer.md)（6.8 KB）、[messages.json](./runs/20261215-211120-325628/messages.json)（12 条消息）
- 用量：模型调用 **4 / 6**，工具执行 **6 / 8**（`read_document` 2 + `search_web` 4），搜索 **4 / 4**
- 终端日志：[logs/run-20261215-211120.txt](./logs/run-20261215-211120.txt)

**结果要点（answer.md）：**
- Day 1 灵隐飞来峰 + 灵隐寺（公交 7 路）→ 西湖湖滨；Day 2 杭州博物馆 + 河坊街·南宋御街（近龙翔桥，方便 17:00 前取行李）
- 预算估算合计约 **645–925 元**（1500 元上限内）
- 给出了闭馆/预约不上的备选，以及"出发前需确认事项"与来源链接；

**观察到的现象：**
- 第 1 轮就**并行**要了两个文件，不是一次一个；
- 搜索词是关键词（如"杭州公交7路 灵隐 龙翔桥 线路 票价"），不是整段偏好原文；
- 第 4 次搜索用满后模型没有再发起搜索，转向输出答案；
- 思考模型每轮带有 `reasoning_content`，程序不将其写入 `answer.md`。

---

## 4. 踩坑与解决

| # | 卡在哪 | 现象 / 原因 | 怎么解决 |
| --- | --- | --- | --- |
| 1 | 依赖装不上 | `requirements.txt` 硬编码 `--index-url https://pypi.org/simple`；换镜像报 `anyio==4.15.1 ... from versions: none` | 用官方源安装，不改镜像 |
| 2 | 模型额度用尽 | 原模型 `qwen-plus` 免费额度用完 | 换支持 Function Calling 的模型（`qwen4-max`）并改 `.env` 的 `BOOK_BASE_URL` / `BOOK_MODEL` |
| 3 | 首次请求超时 | 思考模型第一次非流式请求 180s 超时；服务端偶发波动 | 重测两次均 1.6s 返回 `tool_calls`；`main.py` 的 `stream=False`、45s 超时不用改 |
| 4 | 缺 `TAVILY_API_KEY` | `load_config()` 硬校验四项，启动直接报 `请在 .env 中填写：TAVILY_API_KEY` | 去 tavily.com 注册拿 `tvly-` 开头的 key；模型不能替代实时搜索 |
| 5 | 配置文件放错层 | `.env` 必须放 `code/chapter01/`，不是 `travel_assistant/` 里 | 按 `ROOT.parent / ".env"` 的路径放 |

---

## 5. 参考来源

- 教程正文：How-Agentic《从零开始设计智能体》第 1 章 认识智能体 — <https://datawhalechina.github.io/how-agentic/zh/#chapter01>
- 配套代码与运行指南：<https://github.com/datawhalechina/how-agentic>（`code/chapter01/travel_assistant/README.md`）
- 模型服务兼容接口说明（OpenAI 兼容 Chat Completions / Function Calling）：以所选用模型服务商的官方文档为准
- Tavily 搜索文档：<https://docs.tavily.com/>
- 许可：教程与代码采用 **CC BY-NC-SA 4.0**，见仓库根目录 [LICENSE](../LICENSE)

> 说明：本仓库中的代码与文档版权归 Datawhale 及原作者所有，仅为个人学习整理与引用。
