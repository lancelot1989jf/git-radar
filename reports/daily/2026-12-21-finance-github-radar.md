# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-21

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：以 `agentic-awesome-skills`、`ui-ux-pro-max-skill`、`Claude-BugHunter` 为代表，AI 编码代理的“技能包”正在成为新的分发单元，金融/量化场景可复用这一模式。
  2. **本地化 LLM 推理引擎**：`magnitude`、`colibri`、`ds4`、`seppia` 等项目将大模型推理下沉到消费级 GPU/RAM/SSD，为量化研究中的私有数据、离线推理和成本控制提供新基础设施。
  3. **LLM 驱动的多智能体金融研究**：`Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 持续高热，AI Agent 与交易研究结合仍是核心叙事。

- **是否出现新趋势**：出现。AI Agent 的“技能包/插件市场”模式正在从通用编码向垂直领域（安全、UI、交易）扩散；本地推理引擎从“能跑”转向“分层调度 GPU/RAM/SSD”的工程化阶段。

- **是否出现值得复刻/参考的工程架构**：是。`magnitude` 的 GPU/RAM/SSD 分层推理、`Vibe-Trading` 的 MCP + 多智能体交易框架、`Hithink-Tech-Org/Financial-API` 的“API + MCP + CLI + Python”多入口金融数据服务，均值得借鉴。

- **是否有明显骗局、过度营销或高风险项目**：本次候选列表中未发现明显骗局，但存在大量“awesome-list”类项目因关键词误匹配进入榜单，实际与金融/量化无关。`all-uncensored-ai`、`locally-uncensored` 等“无审查 AI”项目存在合规与内容安全风险，不建议直接用于金融场景。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 143988 | +568 | +3549 | 无 | 设计系统/AI Agent | DESIGN.md 设计系统集合，供编码代理生成 UI | 中：Agent 驱动的 UI 生成可复用到金融看板 | 中 |
| 2 | awesome-selfhosted/awesome-selfhosted | 348632 | +355 | +2483 | 无 | 自托管清单 | 自托管网络服务清单 | 低：可调研自托管金融数据/风控组件 | 中 |
| 3 | nextlevelbuilder/ui-ux-pro-max-skill | 166579 | +432 | +2956 | Python | AI 技能/UI | 多平台 UI/UX 设计智能技能包 | 中：金融产品前端可借鉴 Agent 化设计流程 | 低 |
| 4 | magnitudedev/magnitude | 24000 | +504 | +4590 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：量化私有模型离线推理架构 | 低 |
| 5 | cursor/plugins | 27005 | +267 | +2470 | TypeScript | 插件规范 | Cursor 插件规范与官方插件 | 中：Agent 插件化架构参考 | 低 |
| 6 | sickn33/agentic-awesome-skills | 53717 | +738 | +2230 | Python | AI Agent 技能库 | 3899+ 可复用 AI Agent 技能 | 高：技能包分发模式可复刻到量化 Agent | 低 |
| 7 | elementalsouls/Claude-BugHunter | 40237 | +238 | +1931 | Python | 安全/红队 | Claude Code 漏洞挖掘技能包 | 中：金融系统安全测试 Agent 化 | 低 |
| 8 | HKUDS/Vibe-Trading | 41931 | +802 | +1870 | Python | AI 交易/多智能体 | 个人交易 Agent，MCP + 多智能体 | 高：多智能体交易研究框架 | 低 |
| 9 | vinta/awesome-python | 341648 | +253 | +1597 | Python | Python 清单 | Python 工具精选清单 | 低 | 低 |
| 10 | 51bodila/all-uncensored-ai | 8362 | +80 | +1799 | Python | 本地 LLM | 一键部署本地无审查 AI | 低：本地模型部署脚本可参考 | 低 |
| 11 | HKUDS/Game-Anything | 8930 | +192 | +1650 | JavaScript | 游戏/强化学习 | 游戏化学习与 RL 环境 | 中：RL 环境设计可迁移到交易仿真 | 低 |
| 12 | avelino/awesome-go | 201057 | +225 | +1516 | Go | Go 清单 | Go 框架与库精选 | 低 | 中 |
| 13 | Hithink-Tech-Org/Financial-API | 7362 | +74 | +1786 | HTML | A股数据/API/MCP | 同花顺官方 A 股金融数据服务 | 高：多入口金融数据服务架构 | 低 |
| 14 | 0x4m4/hexstrike-ai | 16298 | +118 | +1827 | Python | 安全/MCP | MCP 驱动的自动化渗透测试 | 中：Agent 安全编排可复用到交易系统 | 低 |
| 15 | codecrafters-io/build-your-own-x | 570433 | +212 | +1272 | Markdown | 教程清单 | 从零复刻技术的教程集合 | 低 | 中 |
| 16 | public-apis/public-apis | 505868 | +160 | +1083 | Python | API 清单 | 免费 API 集合 | 低：可挖掘金融数据 API | 中 |
| 17 | ZhuLinsen/daily_stock_analysis | 78346 | +580 | +1016 | Python | 股票分析/LLM | LLM 多市场股票智能分析系统 | 高：LLM 股票分析产品化参考 | 低 |
| 18 | JustVugg/colibri | 57382 | +74 | +1057 | C | 推理引擎 | MoE 模型分层推理引擎 | 高：低资源推理架构 | 低 |
| 19 | nexu-io/open-design | 113065 | +129 | +856 | TypeScript | AI 设计工作区 | 协作式 AI 设计 Agent 工作区 | 中：金融仪表盘协作设计 | 低 |
| 20 | PurpleDoubleD/locally-uncensored | 10070 | +58 | +1143 | TypeScript | 本地 AI 工作室 | 桌面端本地 AI 一体化应用 | 低 | 低 |
| 21 | shiyu-coder/Kronos | 50479 | +55 | +1233 | Python | 金融基础模型 | 金融市场语言基础模型 | 高：金融 LLM 研究方向 | 低 |
| 22 | ripienaar/free-for-dev | 146278 | +93 | +735 | HTML | 免费资源清单 | 开发者免费 SaaS/PaaS 清单 | 低 | 低 |
| 23 | TauricResearch/TradingAgents | 127018 | +106 | +699 | TypeScript | 多智能体金融研究 | 面向 Agentic 金融研究的多智能体框架 | 高：多智能体金融研究范式 | 低 |
| 24 | Jakeschincariol/day-trader-skill | 12930 | +104 | +866 | Python | 日内交易技能 | 11 个 Claude 日内交易技能 | 中：交易决策 Agent 化 | 低 |
| 25 | CopilotKit/OpenBot | 16675 | +56 | +918 | TypeScript | 开放 Bot 框架 | 可自托管的开放 AI Bot 替代品 | 中：Agent 治理与浏览器自动化 | 中 |
| 26 | punkpeye/awesome-remote-mcp-servers | 6379 | +83 | +682 | 无 | MCP 清单 | 远程 MCP 服务器集合 | 低：可挖掘金融 MCP 服务 | 中 |
| 27 | GoogleChrome/modern-web-guidance | 31368 | +63 | +753 | 无 | Web 最佳实践 | 编码代理的 Web 最佳实践指南 | 低 | 低 |
| 28 | sfumato-ai/tela | 2763 | +77 | +722 | C++ | 推理引擎 | MiniMax-H3 裸机 CUDA 推理 | 中：高性能推理工程 | 低 |
| 29 | antirez/ds4 | 25200 | +79 | +602 | C | 推理引擎 | DeepSeek 4 本地推理引擎 | 中：本地推理性能优化 | 低 |
| 30 | jaywcjlove/awesome-mac | 121481 | +75 | +530 | Swift | macOS 软件清单 | macOS 软件精选 | 低 | 低 |
| 31 | ruvnet/ruflo | 84904 | +63 | +602 | TypeScript | Agent 编排 | 多智能体集群编排框架 | 高：多智能体编排可复用到交易研究 | 低 |
| 32 | kaankiziltug/logo-design-skill | 9810 | +87 | +535 | HTML | 设计技能 | Logo 设计 Agent 技能 | 低 | 低 |
| 33 | hesreallyhim/awesome-claude-code | 60514 | +61 | +501 | Python | Claude Code 清单 | Claude Code 资源精选 | 低 | 低 |
| 34 | sfumato-ai/seppia | 983 | +117 | +352 | C++ | 推理引擎 | Qwen4 裸机 CUDA 推理 | 中：单卡大上下文推理 | 低 |
| 35 | openbq-org/OpenBB | 76753 | +64 | +396 | Python | 金融数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高：金融数据平台架构 | 中 |
| 36 | headroomlabs-ai/headroom | 82444 | +45 | +380 | Python | Token 压缩 | LLM 输入压缩库/代理/MCP | 高：降低金融 Agent token 成本 | 低 |
| 37 | RitOnchain/awesome-free-ai-apis | 3338 | +28 | +534 | Python | 免费 AI API 清单 | 免费 AI API 精选 | 低 | 低 |
| 38 | punkpeye/awesome-mcp-servers | 99465 | +44 | +295 | 无 | MCP 清单 | MCP 服务器集合 | 低 | 低 |
| 39 | awesome-dsh-plugin/awesome-dsh-plugin | 26976 | +33 | +323 | JavaScript | 插件清单 | DeepSeek Harness 插件精选 | 低 | 低 |
| 40 | nidhinjs/prompt-master | 17335 | +30 | +443 | 无 | 提示词技能 | 精准提示词生成技能 | 低 | 低 |
| 41 | bex-co/beancount-io | 1659 | +222 | +229 | TypeScript | 复式记账 | 面向人类与 AI Agent 的复式记账应用 | 中：AI Agent 可读的记账数据模型 | 低 |
| 42 | rust-unofficial/awesome-rust | 61759 | +30 | +348 | Rust | Rust 清单 | Rust 资源精选 | 低 | 中 |
| 43 | nexu-io/opentv | 2063 | +210 | 无 | TypeScript | AI 视频生成 | 开源短剧/动态漫画生成工作流 | 低：与金融无关 | 低 |
| 44 | awesomedata/awesome-public-datasets | 81135 | +22 | +215 | 无 | 数据集清单 | 高质量开放数据集清单 | 低：可挖掘金融数据集 | 中 |
| 45 | virattt/ai-hedge-fund | 65228 | +25 | +115 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多角色 AI 投研决策框架 | 低 |
| 46 | fffaraz/awesome-cpp | 75031 | +8 | +107 | 无 | C++ 清单 | C++ 资源精选 | 低 | 低 |
| 47 | code-yeongyu/oh-my-openagent | 71618 | +8 | +103 | TypeScript | Agent 编排 | 图工程驱动的 Agent 编排 | 中：Agent 工作流编排 | 低 |
| 48 | Developer-Y/cs-video-courses | 85227 | +12 | +53 | 无 | 课程清单 | 计算机科学视频课程清单 | 低 | 中 |
| 49 | josephmisiti/awesome-machine-learning | 75038 | +3 | +21 | Python | ML 清单 | 机器学习资源精选 | 低 | 低 |
| 50 | vuejs/awesome-vue | 73420 | +1 | -6 | 无 | Vue 清单 | Vue 资源精选 | 低 | 低 |

## 3. 重点项目深度分析

### 3.1 HKUDS/Vibe-Trading
- **解决什么问题**：将 LLM 多智能体引入个人交易研究，覆盖算法交易、回测、组合优化等场景。
- **为什么值得关注**：24h 涨星 +802，是今日金融/交易类项目中涨星最高的；来自 HKUDS（香港大学数据科学实验室），具备学术背景。
- **技术栈/架构亮点**：Python + MCP + 多智能体；topics 显示同时覆盖 `ai-agent`、`algorithmic-trading`、`backtesting`、`quantitative-finance`。
- **是否适合借鉴**：适合。其“多智能体 + MCP 工具调用 + 回测闭环”的架构可复用到企业级投研 Agent 框架。
- **可能风险**：研究工具属性明显，策略有效性未经验证；回测结果可能存在过拟合；不建议直接接入实盘。

### 3.2 TauricResearch/TradingAgents
- **解决什么问题**：面向 Agentic 金融研究的多智能体框架，模拟投资研究团队协作。
- **为什么值得关注**：总 star 127018，是金融多智能体方向的标杆项目之一，近期仍有稳定涨星。
- **技术栈/架构亮点**：TypeScript + 多智能体编排；强调 `agent`、`finance`、`multiagent`、`trading`。
- **是否适合借鉴**：适合。其“多角色投研团队”抽象可复用到企业级研究 Agent 的角色设计与协作协议。
- **可能风险**：研究工具，非实盘系统；多智能体决策链路可能引入额外延迟与不确定性。

### 3.3 virattt/ai-hedge-fund
- **解决什么问题**：模拟 AI 对冲基金团队，用多个 AI 角色完成投资决策。
- **为什么值得关注**：总 star 65228，是“AI 对冲基金”概念的开源代表作。
- **技术栈/架构亮点**：Python；多角色 Agent 协作。
- **是否适合借鉴**：适合作为多角色投研决策的入门参考，但工程深度有限。
- **可能风险**：策略与决策逻辑偏演示性质；回测结果不代表实盘表现。

### 3.4 Hithink-Tech-Org/Financial-API
- **解决什么问题**：提供同花顺官方 A 股金融数据服务，覆盖实时行情、历史行情、财务报表、指数、板块、涨停等数据。
- **为什么值得关注**：7d 涨星 +1786，官方背景，明确面向 AI Agent、量化研究和应用开发。
- **技术栈/架构亮点**：API + MCP + CLI + Python 多入口；topics 含 `duckdb`、`mcp`、`rest-api`、`quantitative-finance`。
- **是否适合借鉴**：非常适合。其“同一数据服务多协议暴露”的架构可作为企业金融数据中台的参考。
- **可能风险**：数据合规与授权边界需确认；依赖官方服务稳定性。

### 3.5 openbq-org/OpenBB
- **解决什么问题**：面向分析师、量化与 AI Agent 的开放金融数据平台。
- **为什么值得关注**：总 star 76753，是金融数据平台方向的重要开源项目。
- **技术栈/架构亮点**：Python；覆盖股票、期权、加密、固定收益、宏观数据。
- **是否适合借鉴**：适合。可作为金融数据聚合层与 AI Agent 数据接入层的参考。
- **可能风险**：数据源授权与合规；部分数据源可能不稳定。

### 3.6 magnitudedev/magnitude
- **解决什么问题**：将模型推理分布到 GPU、RAM、SSD，使大模型可在消费级 Mac/PC 上运行。
- **为什么值得关注**：7d 涨星 +4590，Rust 编写，工程化分层推理思路清晰。
- **技术栈/架构亮点**：Rust；跨 Apple Silicon、NVIDIA、AMD、Intel、CPU。
- **是否适合借鉴**：适合。量化团队可在本地运行私有金融 LLM，降低数据外泄与推理成本。
- **可能风险**：项目较新，生态与稳定性待观察。

### 3.7 JustVugg/colibri
- **解决什么问题**：MoE 模型分层推理：热专家在 GPU、温专家在 RAM、冷专家从 NVMe 流式加载。
- **为什么值得关注**：总 star 57382，C 语言实现，面向“已有硬件”的推理优化。
- **技术栈/架构亮点**：C；CUDA/Vulkan；分层专家调度。
- **是否适合借鉴**：适合。其“热/温/冷”分层调度思想可迁移到金融数据缓存与模型服务架构。
- **可能风险**：底层实现复杂，维护与调试成本高。

### 3.8 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：LLM 驱动的多市场股票智能分析系统，集成多源行情、实时新闻、决策看板与自动推送。
- **为什么值得关注**：24h 涨星 +580，总 star 78346，是 LLM 股票分析产品化程度较高的项目。
- **技术栈/架构亮点**：Python + Electron 桌面应用；topics 含 `ai-agent`、`mcp`、`quant`、`stock-analysis`。
- **是否适合借鉴**：适合。其“多源数据 + LLM 分析 + 决策看板 + 定时推送”的产品形态可复用到投研助手。
- **可能风险**：分析结果不构成投资建议；新闻与行情数据质量影响输出。

### 3.9 shiyu-coder/Kronos
- **解决什么问题**：构建金融市场语言基础模型。
- **为什么值得关注**：总 star 50479，是金融 LLM 方向的重要研究项目。
- **技术栈/架构亮点**：Python；金融基础模型。
- **是否适合借鉴**：适合作为金融领域模型微调与预训练的研究参考。
- **可能风险**：模型能力与数据偏差需审慎评估；研究属性强，不宜直接用于交易决策。

### 3.10 headroomlabs-ai/headroom
- **解决什么问题**：在 LLM 输入前压缩工具输出、日志、文件与 RAG 块，降低 token 消耗。
- **为什么值得关注**：总 star 82444，直击金融 Agent 高 token 成本痛点。
- **技术栈/架构亮点**：Python；库 + 代理 + MCP 服务器三种形态。
- **是否适合借鉴**：非常适合。金融数据量大，Agent 调用频繁，token 压缩可显著降本。
- **可能风险**：压缩可能损失关键信息，需在金融场景中验证准确性。

## 4. 趋势归纳

- **技术趋势**：
  - 本地 LLM 推理引擎从“能跑”走向“分层调度”，GPU/RAM/SSD 混合推理成为热点。
  - MCP 成为 AI Agent 接入外部工具与数据的事实标准，金融数据服务开始原生支持 MCP。
  - Token 压缩、上下文工程成为 Agent 成本控制的关键技术。

- **产品趋势**：
  - AI Agent 的“技能包/插件”分发模式兴起，垂直领域技能包（安全、UI、交易）快速增长。
  - 金融数据服务向“API + MCP + CLI + Python”多入口形态演进。
  - LLM 股票分析产品从脚本走向桌面应用与决策看板。

- **量化/交易策略趋势**：
  - 多智能体金融研究框架持续受关注，角色分工与协作协议成为研究重点。
  - 金融基础模型（如 Kronos）探索“金融市场语言”建模。
  - 回测与模拟仍是主流，实盘自动化交易项目未见明显新增。

- **AI Agent 与自动化交易结合趋势**：
  - 交易决策 Agent 化：从单一模型调用走向多角色协作。
  - 数据接入 Agent 化：金融数据服务通过 MCP 直接暴露给 Agent。
  - 安全与风控 Agent 化：红队、漏洞挖掘技能包可迁移到交易系统安全测试。

- **值得后续做原型验证的方向**：
  - 基于 MCP 的金融数据服务 + 多智能体投研框架。
  - 本地私有化金融 LLM 推理 + token 压缩的成本优化方案。
  - 交易系统安全测试的 Agent 化技能包。

## 5. 今日灵感清单

1. **MVP：金融数据 MCP 网关**：参考 `Hithink-Tech-Org/Financial-API` 与 `OpenBB`，做一个统一 MCP 入口的金融数据服务，让 Claude/Codex 可直接查询行情、财报、指数。
2. **MVP：多角色投研 Agent 原型**：参考 `Vibe-Trading`、`TradingAgents`、`ai-hedge-fund`，用 Codex 复现一个“分析师 + 风控 + 交易员”三角色投研 demo，仅做研究输出，不下单。
3. **调研：本地金融 LLM 推理成本**：基于 `magnitude`、`colibri`、`ds4`，验证在消费级硬件上运行金融领域模型的可行性与成本。
4. **调研：Agent 技能包分发模式**：分析 `agentic-awesome-skills`、`ui-ux-pro-max-skill` 的技能包结构，设计一个“量化研究技能包”的目录规范。
5. **MVP：Token 压缩在金融 Agent 中的应用**：参考 `headroom`，测试金融新闻、财报、行情 JSON 在压缩后的信息保真度与成本节省。
6. **调研：交易系统安全测试 Agent**：参考 `Claude-BugHunter`、`hexstrike-ai`，设计针对交易系统 API 与回测平台的安全测试技能包。
7. **MVP：AI Agent 可读的复式记账数据模型**：参考 `beancount-io`，设计一个 AI Agent 可读写、可审计的 plain-text 记账格式，用于交易流水对账。
8. **调研：RL 交易仿真环境**：参考 `Game-Anything` 的 RL 环境设计，探索将游戏化学习框架迁移到交易仿真与策略训练。
9. **Watchlist：`magnitudedev/magnitude`、`JustVugg/colibri`**：关注本地推理引擎的后续迭代，评估在量化研究基础设施中的落地可能。
10. **Watchlist：`HKUDS/Vibe-Trading`、`TauricResearch/TradingAgents`**：持续跟踪多智能体金融研究框架的架构演进。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| HKUDS/Vibe-Trading | 多智能体交易研究框架，学术背景，涨星快，架构可借鉴 |
| TauricResearch/TradingAgents | 金融多智能体标杆项目，角色协作协议值得研究 |
| magnitudedev/magnitude | 本地分层推理引擎，量化私有模型部署的潜在基础设施 |
| JustVugg/colibri | MoE 分层推理，热/温/冷调度思想可迁移 |
| Hithink-Tech-Org/Financial-API | 官方 A 股数据服务，多入口架构，适合 Agent 接入 |
| openbq-org/OpenBB | 金融数据平台，数据聚合层参考 |
| headroomlabs-ai/headroom | Token 压缩，直接降低金融 Agent 成本 |
| shiyu-coder/Kronos | 金融基础模型，研究方向价值高 |
| virattt/ai-hedge-fund | AI 对冲基金概念参考，适合入门多角色投研 |
| ZhuLinsen/daily_stock_analysis | LLM 股票分析产品化形态参考 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日基线**：已提供 `baseline_1d: 2026-12-20.json`，1 日涨星数据完整。
- **7 日基线**：已提供 `baseline_7d: 2026-12-13.json`，多数项目 7 日涨星数据完整；个别项目（如 `nexu-io/opentv`）7 日涨星缺失，显示为“无”。
- **30 日基线**：未提供，所有项目 `star_delta_30d` 均为 null，无法分析 30 日趋势。
- **采集失败**：未发现明显采集失败，但 `nexu-io/opentv` 缺少 7 日涨星，可能因项目创建时间晚于 7 日基线。
- **样本偏差**：候选列表包含大量“awesome-list”类通用项目（如 `awesome-python`、`awesome-go`、`public-apis`），因关键词误匹配进入榜单，实际与金融/量化直接相关的项目占比有限。分析时应优先关注 `category_guess` 含 `ai_trading`、`quant_research`、`backtesting`、`trading_infra`、`risk_management` 的项目。
