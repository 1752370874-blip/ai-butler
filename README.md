# 本地全能AI总管 · AI Butler

**一句话需求进来，一个能直接交付的成品文件夹出去。**

Windows 桌面应用。把「帮我做个个人博客网站，包含首页代码、一张科技风主视觉图和一份部署说明」这类需求，
交给本机最强 AI 精准拆解为带并行依赖的 DAG 计划，按能力分数与专长自动分配给你电脑上已经存在的 AI 与智能体（OpenClaw、OpenAI Codex CLI、DeepSeek Harness、Claude Code、本地 Ollama 模型、ComfyUI 绘图、各类桌面端 AI 客户端），多 AI 并行跑完，最后组装成一个纯净、可以直接打开和交付的成品目录。

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![UI](https://img.shields.io/badge/UI-PyQt5-41cd52)
![Version](https://img.shields.io/badge/Version-2.0.0-brightgreen)

<!-- closed-source release page -->
> [!IMPORTANT]
> **本仓库是闭源（专有）软件的发布与下载页**，仅包含 README、许可协议与下载页（index.html），**不提供源代码，也不在任何公开渠道提供源码**。
> 仅许可免费下载与使用；禁止复制、修改、再分发及商业使用。条款见 [LICENSE](LICENSE)。

## 下载

最新版本 **v2.0.0**（2026-12-06）· [全部历史版本](https://github.com/1752370874-blip/ai-butler/releases)

| 文件 | 大小 | 下载 |
| :-- | --: | :-- |
| `AIButler.exe` | 44.1 MB | [下载](https://github.com/1752370874-blip/ai-butler/releases/download/v2.0.0/AIButler.exe) |
| `SHA256SUMS-2.0.0.txt` | 78 B | [下载](https://github.com/1752370874-blip/ai-butler/releases/download/v2.0.0/SHA256SUMS-2.0.0.txt) |

<sub>共 3 个版本、6 个文件，见 [Releases](https://github.com/1752370874-blip/ai-butler/releases)。下载页：<https://1752370874-blip.github.io/ai-butler/></sub>

---
## 为什么需要它

大多数人机器上躺着不止一个 AI：Ollama 里几个模型、ComfyUI、已经登录的 Codex CLI、运行中的 OpenClaw、DeepSeek Harness、一堆桌面客户端。
真要用起来还是很累——**你得自己判断哪个模型干哪一步，自己把上一步的结果复制给下一步，自己把代码、图片、
文档从聊天窗口里一条条捞出来存成文件。**

总管干的就是这中间的事：精准拆解、智能择优、自动执行、纯净落盘。

![AI 能力库](docs/images/library.png)


## 工作方式

```mermaid
flowchart LR
    A["一句话需求"] --> B["AI 精准拆解<br/>自适应粒度 + DAG 依赖"]
    B --> C["全机识别与去重<br/>真实可用性健康探测"]
    C --> D["多 AI 并行调度<br/>专长择优 + 故障自动切换"]
    D --> E["全自动引擎<br/>Codex / OpenClaw / DSH / Claude<br/>Ollama / ComfyUI(按需启动)"]
    D --> F["可控桌面协同<br/>唤醒窗口 + 剪贴板一键回填"]
    E --> G["纯净成品文件夹<br/>精美HTML报告 + 可运行代码 + 图片 + 文档"]
    F --> G
```

每一步都有明确的状态：**待执行 / 排队中 / 执行中 / 完成 / 失败 / 已取消 / 已阻塞 / 待手动交接**。
前置步骤失败，下游步骤会显示「已阻塞」而不是假装完成；进度条只统计真正交付的步骤。


## 核心能力

| 能力 | 说明 |
| --- | --- |
| **AI 精准拆解** | 优先调用本机最强的自动智能体/本地模型（OpenClaw / Codex / DeepSeek Harness / Claude / Ollama）结合本机可用能力清单精准拆解，支持多拆解器自动容错与 JSON 脏转义自修复；简单任务 1~2 步直达，复杂项目 3~6 步精细并行 |
| **五路识别与自动去重** | Ollama 在线+离线 manifest、ComfyUI 在线+离线模型目录、OpenAI 兼容服务端口、自动 Agent CLI（Codex / OpenClaw / Claude Code / DeepSeek Harness 真实凭据探测）、桌面端客户端（路径 + 注册表 + 快捷方式 + 进程）；自动合并软件升级残留的重复记录 |
| **按需自动唤醒服务** | 本地 Ollama (`11434`) 与 ComfyUI (`8188`) 离线时也能识别已安装模型，真正执行任务时自动在后台静默启动对应服务，就绪后直接生成 |
| **多 Agent 专长分工与自愈** | 按能力分与专长自动分工（如 Codex 沙箱写代码、OpenClaw 推理/长文/汇总、ComfyUI 8步出图），任一自动引擎异常时无缝容错切换至下一个可用自动引擎 |
| **一键智能控制** | 支持「⚡ 一键智能完成」「👁 执行预览」「➕/➖ 增删子任务」「📄 选中步骤实时产出预览」；桌面协同自动唤醒客户端窗口、复制指令到剪贴板，支持「📋 剪贴板回填」并自动接力跑完下游 |
| **纯净成品输出** | 代码文件自动隔离文档示例片段不污染 `code/`，`.py` 文件自动执行 `py_compile` 语法检查，生成带表格/代码块一键复制/图片灯箱的精美 `成品报告.html`，并在结果页提供产物文件清单双击直开 |
| **本地优先** | 配置与历史存于 `data/ai_butler.db`（SQLite），成品存于 `outputs/`，全部留在本机 |


## 使用流程

1. 在「🎯 任务控制台」输入一句话总任务，直接点击 **「⚡ 一键智能完成」**（或先点「🧩 精准拆解」检查/微调子任务）。
2. 在子任务表中可修改标题、类型、指定 AI、增删步骤，选中任意行可在下方切换 **「✏ 选中步骤指令」** 与 **「📄 选中步骤产出」**。
3. 执行中实时查看「AI 实时监控」和运行日志；如某步指定了桌面客户端，完成后复制回答点 **「📋 剪贴板回填」** 即可自动接力跑完后续步骤。
4. 完成后自动跳转「📦 成品结果」，左侧预览报告、右侧双击产物文件直接打开，或点 **「🌐 浏览器查看精美报告」** / **「🚀 打开网站首页」**。

---

## 许可

专有软件许可协议（EULA）：**仅许可免费下载与使用**，禁止复制、修改、再分发及商业使用。完整条款见 [LICENSE](LICENSE)。

© 2026 1752370874-blip（岁月在天河）。保留所有权利。
