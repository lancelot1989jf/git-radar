# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-09

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills / Claude Code 技能包生态**：大量高星项目围绕“给编码 Agent 注入领域知识”展开，包括 UI/UX 设计技能、安全测试技能、交易分析技能。这是当前涨星最猛的方向。
  2. **本地化 LLM 推理引擎**：多个项目聚焦在消费级硬件上运行大模型，包括 GPU/RAM/SSD 分层推理、MoE 专家分层加载、纯 C 实现 CPU 推理。对量化研究中的低成本本地模型部署有直接参考价值。
  3. **AI 交易研究工具与多 Agent 金融分析**：TradingAgents、Vibe-Trading、daily_stock_analysis 等项目持续活跃，LLM 驱动的多市场分析、决策看板、自动推送是明显趋势。

- **是否出现新趋势**：出现。**“Agent Skill 即产品”** 的趋势非常明显——大量项目不再是完整应用，而是可被 Claude Code、Codex、Cursor 等编码 Agent 直接加载的技能包/提示词库/设计规范集合。这与传统“开源交易系统”形态有本质区别。

- **是否出现值得复刻/参考的工程架构**：出现。`magnitude` 和 `colibri` 的分层推理引擎（GPU/RAM/SSD 分层加载模型）是值得深入研究的架构；`TradingAgents` 的多 Agent 金融研究框架是 AI 交易系统的重要参考；`hyperswitch` 的 Rust 支付编排架构对金融基础设施有借鉴意义。

- **是否有明显骗局、过度营销或高风险项目**：本次候选列表中未发现明显骗局。但需注意：大量项目名称和描述带有强烈营销色彩（如 “100x”、“pro-max”、“uncensored”），且多个项目被标记为 `crypto_related` 或 `trading_bot`，需谨慎对待。`awesome-design-md`、`ui-ux-pro-max-skill` 等项目虽被归入金融/量化查询命中，但实际内容与金融交易无关，属于**查询误匹配**，不应作为交易灵感来源。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 138536 | +645 | +7294 | 无 | 设计系统/Agent 技能 | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 中（Agent 技能分发模式） | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 162051 | +590 | +4468 | Python | UI/UX Agent 技能 | 为多平台 UI/UX 设计提供智能的 AI 技能包 | 中（技能包产品化） | 低 |
| 3 | elementalsouls/Claude-BugHunter | 37255 | +374 | +4204 | Python | 安全测试/Agent 技能 | 85 个漏洞挖掘技能的 Claude Code 技能包 | 高（安全审计自动化） | 低 |
| 4 | magnitudedev/magnitude | 15882 | +1900 | +6426 | Rust | 本地推理引擎 | 将模型分层分布到 GPU/RAM/SSD 的推理引擎 | 高（低成本本地推理） | 低 |
| 5 | awesome-selfhosted/awesome-selfhosted | 344917 | +339 | +2301 | 无 | 自托管列表 | 可自托管的免费网络服务列表 | 低（通用资源） | 中 |
| 6 | DeadInternetStudios/100x-engineer-skill | 5995 | +241 | +2386 | JavaScript | 形式化验证/Agent 技能 | 将提示词转化为形式化验证的生产级代码 | 高（代码可靠性） | 低 |
| 7 | lukasz-madon/awesome-remote-job | 55373 | +139 | +3935 | 无 | 远程工作列表 | 远程工作资源列表 | 低（与金融无关） | 低 |
| 8 | PurpleDoubleD/locally-uncensored | 6950 | +1212 | +2093 | TypeScript | 本地 AI 工作室 | 桌面端一体化本地 AI 应用 | 中（本地 Agent 部署） | 低 |
| 9 | TauricResearch/TradingAgents | 125998 | +123 | +1568 | TypeScript | AI 交易/多 Agent | 面向 Agentic 金融研究的多 Agent 框架 | 高（多 Agent 金融分析） | 低 |
| 10 | avelino/awesome-go | 198781 | +188 | +1535 | Go | Go 资源列表 | Go 框架与库精选列表 | 低（通用资源） | 中 |
| 11 | public-apis/public-apis | 504117 | +248 | +1468 | Python | 公共 API 列表 | 免费 API 集合列表 | 中（数据源发现） | 中 |
| 12 | codecrafters-io/build-your-own-x | 568500 | +251 | +1457 | Markdown | 教程列表 | 从零重建技术的教程集合 | 低（通用教程） | 中 |
| 13 | JustVugg/colibri | 55732 | +169 | +1390 | C | 本地推理引擎 | MoE 模型分层推理引擎（GPU/RAM/NVMe） | 高（MoE 推理架构） | 低 |
| 14 | sfumato-ai/tela | 1649 | +189 | +1546 | C++ | 推理引擎 | MiniMax-H3 的裸机 CUDA 推理引擎 | 中（高性能推理） | 低 |
| 15 | ZhuLinsen/daily_stock_analysis | 77103 | +93 | +1385 | Python | AI 股票分析 | LLM 驱动的多市场股票分析系统 | 高（AI 投研工作流） | 低 |
| 16 | GoogleChrome/modern-web-guidance | 30050 | +200 | +1355 | 无 | Web 最佳实践 | 为编码 Agent 提供最新 Web 最佳实践 | 低（与金融无关） | 低 |
| 17 | ruvnet/ruflo | 84003 | +380 | +1219 | TypeScript | Agent 编排 | 多 Agent 群体部署与协调框架 | 高（Agent 编排架构） | 低 |
| 18 | nexu-io/open-design | 111804 | +151 | +1047 | TypeScript | 协作设计 | 协作式 AI 设计 Agent 工作空间 | 中（协作 Agent 产品） | 低 |
| 19 | tradermonty/claude-trading-skills | 10496 | +144 | +993 | Python | 交易分析技能 | 面向股票投资者的 Claude Code 技能包 | 高（交易研究自动化） | 低 |
| 20 | Jakeschincariol/day-trader-skill | 11635 | +119 | +962 | Python | 日内交易技能 | 11 个日内交易 Claude 技能 | 中（交易决策辅助） | 低 |
| 21 | vinta/awesome-python | 339181 | +210 | +565 | Python | Python 资源列表 | Python 工具精选列表 | 低（通用资源） | 低 |
| 22 | kaankiziltug/logo-design-skill | 9042 | +105 | +666 | HTML | 设计技能 | Logo 设计 Agent 技能包 | 低（与金融无关） | 低 |
| 23 | punkpeye/awesome-remote-mcp-servers | 5347 | +85 | +615 | 无 | MCP 服务器列表 | 远程 MCP 服务器集合 | 中（MCP 生态） | 中 |
| 24 | ripienaar/free-for-dev | 145251 | +74 | +572 | HTML | 免费资源列表 | 开发者免费资源列表 | 低（通用资源） | 低 |
| 25 | juspay/hyperswitch | 46425 | +231 | +462 | Rust | 支付基础设施 | 开源可组合支付平台 | 高（金融基础设施） | 低 |
| 26 | sickn33/agentic-awesome-skills | 51289 | +79 | +546 | Python | Agent 技能库 | 3000+ 可复用 AI Agent 技能 | 中（技能库生态） | 低 |
| 27 | CopilotKit/OpenBot | 15034 | +77 | +507 | TypeScript | AI Bot 框架 | 可自托管的 AI Bot 替代方案 | 中（Agent 产品框架） | 中 |
| 28 | hesreallyhim/awesome-claude-code | 59775 | +67 | +506 | Python | Claude Code 资源 | Claude Code 精选资源列表 | 中（Agent 生态） | 低 |
| 29 | jaywcjlove/awesome-mac | 120596 | +41 | +511 | Swift | macOS 软件列表 | macOS 高质量软件列表 | 低（与金融无关） | 低 |
| 30 | headroomlabs-ai/headroom | 81824 | +43 | +441 | Python | Token 压缩 | 压缩工具输出/日志/RAG 块以减少 token | 高（降低 LLM 成本） | 低 |
| 31 | HKUDS/Vibe-Trading | 39922 | +52 | +402 | Python | AI 交易 Agent | “Vibe-Trading”个人交易 Agent | 高（AI 交易框架） | 低 |
| 32 | garrytan/gbrain | 34160 | +67 | +329 | TypeScript | Agent 大脑 | OpenClaw/Hermes Agent 大脑 | 中（Agent 架构） | 低 |
| 33 | awesome-dsh-plugin/awesome-dsh-plugin | 26482 | +45 | +391 | JavaScript | 插件列表 | DeepSeek Harness 插件精选列表 | 低（插件生态） | 低 |
| 34 | hummingbot/hummingbot | 21672 | +104 | +193 | Python | 加密交易机器人 | 高频加密交易机器人框架 | 中（交易系统架构） | 中 |
| 35 | punkpeye/awesome-mcp-servers | 99012 | +37 | +267 | 无 | MCP 服务器列表 | MCP 服务器集合 | 中（MCP 生态） | 低 |
| 36 | GoogleChrome/modern-web-guidance-src | 12831 | +28 | +436 | TypeScript | Web 最佳实践 | modern-web-guidance 源码 | 低（与金融无关） | 低 |
| 37 | openbq-org/OpenBB | 76238 | +50 | +237 | Python | 开放数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高（金融数据基础设施） | 中 |
| 38 | cursor/plugins | 22979 | +313 | 信息不足 | TypeScript | Cursor 插件 | Cursor 插件规范与官方插件 | 低（工具生态） | 低 |
| 39 | shy3130/tick-stock-panel | 8883 | +43 | +291 | Python | A 股量化工作台 | 自托管 A 股策略+监控+回测工作台 | 高（量化工作台） | 低 |
| 40 | bex-co/beancount-io | 1384 | +20 | +576 | TypeScript | 复式记账 | 面向人类和 AI Agent 的纯文本记账 | 中（金融数据工程） | 低 |
| 41 | RitOnchain/awesome-claude-trading | 4136 | +1754 | 信息不足 | Python | Claude 交易资源 | Claude 交易资源精选列表 | 中（交易资源聚合） | 低 |
| 42 | rust-unofficial/awesome-rust | 61269 | +37 | +250 | Rust | Rust 资源列表 | Rust 代码与资源精选列表 | 低（通用资源） | 中 |
| 43 | code-yeongyu/oh-my-openagent | 71440 | +36 | +146 | TypeScript | Agent 编排 | 图形工程 Agent 编排工具 | 中（Agent 编排） | 低 |
| 44 | awesomedata/awesome-public-datasets | 80827 | +20 | +208 | 无 | 公共数据集 | 高质量开放数据集列表 | 中（数据源发现） | 中 |
| 45 | nidhinjs/prompt-master | 16791 | +42 | +264 | 无 | 提示词技能 | 为 AI 工具编写准确提示词的 Claude 技能 | 低（提示词工程） | 低 |
| 46 | FareedKhan-dev/kimi-k3-in-c | 13123 | +23 | +217 | C | CPU 推理引擎 | 2.78 万亿参数模型在单 CPU 上推理 | 高（极致推理优化） | 低 |
| 47 | fffaraz/awesome-cpp | 74867 | +21 | +123 | 无 | C++ 资源列表 | C++ 框架与库精选列表 | 低（通用资源） | 低 |
| 48 | virattt/ai-hedge-fund | 65073 | +12 | +119 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高（多 Agent 投研） | 低 |
| 49 | Developer-Y/cs-video-courses | 85158 | +6 | +45 | 无 | 课程列表 | 计算机科学视频课程列表 | 低（通用资源） | 中 |
| 50 | josephmisiti/awesome-machine-learning | 74996 | +6 | +42 | Python | ML 资源列表 | 机器学习框架与库精选列表 | 低（通用资源） | 低 |
| 51 | vuejs/awesome-vue | 73437 | -4 | -9 | 无 | Vue 资源列表 | Vue.js 精选资源列表 | 低（与金融无关） | 低 |

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents

- **项目解决什么问题**：构建面向金融研究的多 Agent 框架，将 LLM 驱动的多个专业角色（如分析师、研究员、交易员、风控）组织成协作系统，用于金融分析和交易研究。
- **为什么最近值得关注**：12.6 万 star，7 日涨星 +1568，持续活跃。它是“Agentic Finance Research”方向的标杆项目，代表了 AI Agent 在金融研究中的主流架构。
- **技术栈/架构亮点**：TypeScript 实现，多 Agent 协作架构，Apache-2.0 许可。核心价值在于将金融研究流程拆解为多个专业 Agent 的协作，而非单一 LLM 调用。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。其多 Agent 角色分工、研究流程编排、决策链路设计可直接借鉴到企业级投研 Agent 框架中。
- **可能的风险**：标记为 `likely_research_tool`，说明定位是研究工具而非实盘交易系统。需注意策略过拟合、回测偏差，不应直接用于实盘。

### 3.2 magnitudedev/magnitude

- **项目解决什么问题**：将大模型分层分布到 GPU、RAM 和 SSD 上，使模型能在普通 Mac 和 PC 上运行，降低本地推理的硬件门槛。
- **为什么最近值得关注**：24 小时涨星 +1900，7 日 +6426，是本次候选列表中涨星最快的项目之一。Rust 实现，Apache-2.0 许可。
- **技术栈/架构亮点**：分层推理引擎架构——热数据在 GPU、温数据在 RAM、冷数据在 SSD。这种“分层存储 + 按需加载”的思路对资源受限环境下的模型部署非常有价值。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。量化研究常需在本地运行模型以保护数据隐私，分层推理可显著降低硬件成本。其架构思路也可借鉴到金融数据的冷热分层存储。
- **可能的风险**：项目较新（2026 年 6 月创建），生态和稳定性待验证。无 topics 信息，需自行评估代码质量。

### 3.3 ZhuLinsen/daily_stock_analysis

- **项目解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板和自动推送，支持零成本定时运行。
- **为什么最近值得关注**：7.7 万 star，7 日涨星 +1385。中文项目，聚焦 A 股，是“LLM + 股票分析”落地较完整的案例。
- **技术栈/架构亮点**：Python 实现，整合多源行情和新闻数据，提供决策看板和自动推送。核心价值在于将 LLM 分析能力与实时市场数据流结合，形成可定时运行的自动化分析工作流。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“多源数据 + LLM 分析 + 决策看板 + 自动推送”的流水线设计可直接借鉴到企业级投研 Agent 的日报/周报自动化场景。
- **可能的风险**：分析结果依赖 LLM 输出质量，存在幻觉风险。需注意数据源合规性和定时运行的成本控制。

### 3.4 HKUDS/Vibe-Trading

- **项目解决什么问题**：定位为“个人交易 Agent”，将 LLM 与算法交易、回测、组合优化结合，提供 AI 驱动的交易研究框架。
- **为什么最近值得关注**：近 4 万 star，7 日涨星 +402。来自 HKUDS（香港大学数据科学实验室），学术背景增加了可信度。
- **技术栈/架构亮点**：Python 实现，集成 MCP、多 Agent、回测、量化金融等模块。MIT 许可。核心价值在于将学术研究与工程实践结合。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为研究参考。其 MCP 集成和多 Agent 设计对构建模块化交易 Agent 有借鉴意义。
- **可能的风险**：标记为 `likely_research_tool` 和 `risk_keyword_low`，定位是研究工具。需注意策略过拟合和回测偏差，不应直接用于实盘。

### 3.5 juspay/hyperswitch

- **项目解决什么问题**：开源可组合支付平台，支持 PCI 合规、SaaS 和自托管，连接多个支付、欺诈、金库和令牌化提供商。
- **为什么最近值得关注**：4.6 万 star，24 小时涨星 +231。Rust 实现，是金融基础设施领域少有的高活跃开源项目。
- **技术栈/架构亮点**：Rust 编写，Apache-2.0 许可。核心架构是“支付编排”——智能路由、收入恢复、成本可观测性、对账自动化。这是企业级金融基础设施的典型架构。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“多提供商编排 + 智能路由 + 可观测性”的架构思路可借鉴到交易执行路由、多交易所接入、风控编排等场景。
- **可能的风险**：支付领域合规要求高，自托管部署需自行承担 PCI 合规责任。项目 open issues 较多（2406），需关注维护质量。

### 3.6 virattt/ai-hedge-fund

- **项目解决什么问题**：模拟 AI 对冲基金团队，将多个 AI Agent 组织成投研团队，进行股票分析和投资决策模拟。
- **为什么最近值得关注**：6.5 万 star，是“AI 对冲基金”方向的知名项目。虽然近期涨星放缓（7 日 +119），但仍是多 Agent 投研的重要参考。
- **技术栈/架构亮点**：Python 实现，MIT 许可。核心价值在于将传统对冲基金的团队结构（分析师、研究员、交易员、风控）映射为多个 AI Agent。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为多 Agent 投研流程的参考实现。其角色分工和决策流程设计有借鉴价值。
- **可能的风险**：标记为 `likely_research_tool`，是模拟/研究工具，不是实盘交易系统。需注意回测幸存者偏差和过拟合。

### 3.7 tradermonty/claude-trading-skills

- **项目解决什么问题**：为 Claude Code 提供股票投资和交易分析技能，包括市场分析、技术图表、经济日历、筛选器和交易策略开发。
- **为什么最近值得关注**：1 万 star，7 日涨星 +993。代表了“交易分析技能包”这一新兴产品形态。
- **技术栈/架构亮点**：Python 实现，MIT 许可。核心价值在于将交易分析流程封装为可被编码 Agent 直接调用的技能模块。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“技能包”设计思路可借鉴到企业级投研 Agent 的能力模块化设计。
- **可能的风险**：标记为 `likely_research_tool` 和 `risk_keyword_low`。分析结果依赖 LLM 质量，不应直接用于交易决策。

### 3.8 headroomlabs-ai/headroom

- **项目解决什么问题**：在工具输出、日志、文件和 RAG 块到达 LLM 之前进行压缩，减少 token 消耗，降低编码 Agent 和 JSON 处理的成本。
- **为什么最近值得关注**：8.2 万 star，7 日涨星 +441。解决的是 AI Agent 规模化部署中的核心成本问题。
- **技术栈/架构亮点**：Python 实现，Apache-2.0 许可。提供库、代理和 MCP 服务器三种形态。核心价值在于“上下文工程”——在信息到达 LLM 前进行智能压缩。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。金融数据量大，LLM 上下文窗口有限，token 压缩技术可直接降低投研 Agent 的运营成本。
- **可能的风险**：压缩可能损失关键信息，需在压缩率和信息保真度之间权衡。对金融场景，需特别验证压缩后数据的准确性。

### 3.9 hummingbot/hummingbot

- **项目解决什么问题**：创建和部署高频加密交易机器人的开源框架，支持做市、套利等策略。
- **为什么最近值得关注**：2.2 万 star，是加密交易机器人领域的知名项目。虽然涨星放缓，但持续活跃。
- **技术栈/架构亮点**：Python 实现，Apache-2.0 许可。支持多交易所、做市、套利、回测等。核心价值在于其模块化的策略框架和交易所连接器架构。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为交易系统架构参考。其策略模块化、交易所连接器抽象、回测框架设计有借鉴价值。
- **可能的风险**：标记为 `crypto_related` 和 `trading_bot`，风险等级中。做市和套利策略存在资金风险，不应直接用于实盘。

### 3.10 shy3130/tick-stock-panel

- **项目解决什么问题**：自托管、零运维的 A 股量化工作台，支持自建策略、监控、回测，LLM 驱动策略定制和个股分析。
- **为什么最近值得关注**：8883 star，7 日涨星 +291。中文项目，聚焦 A 股，技术栈现代（DuckDB、Polars、FastAPI、React）。
- **技术栈/架构亮点**：Python 实现，MIT 许可。使用 DuckDB 和 Polars 进行数据处理，FastAPI 后端，React 前端。核心价值在于“自托管 + 插件化 + LLM 驱动”的量化工作台设计。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“能力插件化、自由扩展”的设计思路对构建模块化量化平台有借鉴意义。DuckDB + Polars 的组合是轻量级量化数据工程的优秀实践。
- **可能的风险**：标记为 `likely_research_tool`。A 股数据合规性需关注。项目较新，生态待验证。

## 4. 趋势归纳

### 技术趋势

1. **Agent Skills 成为新的分发单元**：大量项目以“技能包”形式发布，可被 Claude Code、Codex、Cursor 等编码 Agent 直接加载。这改变了开源工具的分发和消费方式。
2. **本地推理引擎分层化**：GPU/RAM/SSD 分层加载、MoE 专家分层、纯 C 实现 CPU 推理——本地 LLM 推理正在向“消费级硬件可运行”方向快速演进。
3. **Rust 在金融基础设施中持续渗透**：hyperswitch（支付）、magnitude（推理引擎）均采用 Rust，反映了金融基础设施对内存安全和性能的重视。
4. **MCP 生态快速扩张**：多个项目涉及 MCP 服务器和插件，MCP 正在成为 AI Agent 连接外部工具的标准协议。

### 产品趋势

1. **“技能包即产品”**：UI/UX 设计技能、安全测试技能、交易分析技能——垂直领域的 Agent 技能包正在成为独立产品形态。
2. **自托管 AI 工作台**：locally-uncensored、tick-stock-panel 等项目强调本地化、自托管、隐私保护，反映了对数据主权的关注。
3. **协作式 Agent 工作空间**：open-design 等项目将 AI Agent 与团队协作结合，Agent 正在从个人工具向团队工具演进。

### 量化/交易策略趋势

1. **LLM 驱动的多 Agent 投研**：TradingAgents、Vibe-Trading、ai-hedge-fund 均采用多 Agent 架构，将投研流程拆解为多个专业角色。
2. **交易分析技能化**：claude-trading-skills、day-trader-skill 将交易分析封装为可复用的 Agent 技能，降低了 AI 交易研究的门槛。
3. **A 股量化工作台兴起**：daily_stock_analysis、tick-stock-panel 等中文项目聚焦 A 股，结合 LLM 和现代数据处理技术。

### AI Agent 与自动化交易结合趋势

1. **从“AI 选股”到“AI 投研团队”**：单一 LLM 调用正在被多 Agent 协作取代，角色分工和流程编排成为核心设计。
2. **技能包降低交易 Agent 开发门槛**：交易分析技能包让非专业开发者也能快速构建 AI 交易研究工具。
3. **成本优化成为关键**：headroom 等 token 压缩工具的出现，反映了 AI Agent 规模化部署中的成本压力。

### 值得后续做原型验证的方向

1. **多 Agent 投研框架**：基于 TradingAgents 的架构，构建企业级投研 Agent 原型。
2. **交易分析技能包**：将交易分析流程封装为可复用的 Agent 技能模块。
3. **本地推理 + 金融数据隐私**：利用分层推理引擎，在本地运行金融分析模型。
4. **Token 压缩在金融场景的应用**：验证 headroom 类工具在金融数据处理中的效果。
5. **DuckDB + Polars 量化数据工程**：参考 tick-stock-panel，构建轻量级量化数据管道。

## 5. 今日灵感清单

1. **MVP：企业级投研日报 Agent**：参考 daily_stock_analysis 的流水线设计，构建一个整合多源数据、LLM 分析、自动推送的投研日报 Agent。可先聚焦单一市场，使用开源 LLM 降低成本。

2. **MVP：交易分析技能包**：参考 claude-trading-skills 和 day-trader-skill，将常用的技术分析、市场扫描、新闻跟踪流程封装为 Claude Code 技能包，验证“技能包即产品”的可行性。

3. **调研：分层推理引擎在量化研究中的应用**：深入研究 magnitude 和 colibri 的分层推理架构，评估在本地运行金融分析模型的可行性和成本收益。

4. **调研：MCP 协议在交易系统集成中的应用**：研究 awesome-remote-mcp-servers 和 awesome-mcp-servers 中的交易相关 MCP 服务器，评估 MCP 作为交易系统工具集成标准的可行性。

5. **Codex/Agent 自动复现：多 Agent 投研流程**：基于 TradingAgents 或 ai-hedge-fund 的架构，让 Codex 自动复现一个简化的多 Agent 投研流程 demo，验证 Agent 自动生成多 Agent 系统的能力。

6. **MVP：Token 压缩在金融数据管道中的应用**：参考 headroom 的设计，构建一个金融数据 token 压缩代理，验证在投研 Agent 中降低 LLM 成本的效果。

7. **调研：DuckDB + Polars 量化数据工程**：研究 tick-stock-panel 的数据处理架构，评估 DuckDB + Polars 组合在量化数据管道中的性能和易用性。

8. **Watchlist：hyperswitch 的支付编排架构**：深入研究 hyperswitch 的智能路由和可观测性设计，评估其架构思路在交易执行路由中的应用。

9. **MVP：本地化金融分析工作台**：参考 locally-uncensored 和 tick-stock-panel，构建一个本地运行的金融分析工作台，强调数据隐私和自托管。

10. **调研：形式化验证在交易策略代码中的应用**：研究 100x-engineer-skill 的形式化验证方法，评估其在交易策略代码可靠性保障中的应用。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| TauricResearch/TradingAgents | 多 Agent 金融研究标杆，架构设计值得持续跟踪 |
| magnitudedev/magnitude | 分层推理引擎，涨星极快，技术架构有突破性 |
| ZhuLinsen/daily_stock_analysis | LLM 股票分析落地案例，中文生态代表 |
| HKUDS/Vibe-Trading | 学术背景的 AI 交易研究框架，MCP 集成值得关注 |
| juspay/hyperswitch | Rust 金融基础设施，支付编排架构有借鉴价值 |
| headroomlabs-ai/headroom | Token 压缩技术，AI Agent 成本优化的关键方向 |
| shy3130/tick-stock-panel | A 股量化工作台，DuckDB + Polars 技术栈值得关注 |
| tradermonty/claude-trading-skills | 交易分析技能包，代表新兴产品形态 |
| virattt/ai-hedge-fund | 多 Agent 投研参考实现，持续活跃 |
| hummingbot/hummingbot | 加密交易系统架构参考，模块化设计值得研究 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

**特别强调**：

- **GitHub star 不是投资建议**：本次候选列表中多个项目涨星极快，但这只反映社区关注度，不代表项目质量或交易策略有效性。
- **不运行未知 trading bot**：hummingbot 等项目虽为知名开源项目，但直接运行仍需充分了解代码和策略逻辑。
- **不泄露交易所 API key**：任何涉及交易所连接的项目，都应使用最小权限 API key，并避免在代码或配置中硬编码。
- **注意马丁、网格、套利、杠杆类项目的爆仓风险**：hummingbot 等支持做市和套利策略，这些策略在极端市场条件下可能导致重大损失。
- **注意回测幸存者偏差和过拟合**：TradingAgents、Vibe-Trading、ai-hedge-fund 等项目的回测结果可能存在幸存者偏差和过拟合，不应直接作为实盘依据。

## 8. 数据质量说明

- **1 日/7 日基线**：本次报告提供了 `baseline_1d`（2026-12-08）和 `baseline_7d`（2026-12-02）基线文件，大部分项目有完整的 1 日和 7 日涨星数据。
- **7 日涨星缺失**：`cursor/plugins`（排名 38）和 `RitOnchain/awesome-claude-trading`（排名 41）的 `star_delta_7d` 为 null，可能因项目创建时间晚于 7 日基线或基线数据缺失。`RitOnchain/awesome-claude-trading` 创建于 2026-12-08，晚于 7 日基线（2026-12-02），因此 7 日涨星无法计算，属正常情况。
- **30 日涨星缺失**：所有项目的 `star_delta_30d` 均为 null，说明本次数据未提供 30 日基线。
- **查询误匹配**：本次候选列表中存在明显的查询误匹配。多个项目（如 awesome-design-md、ui-ux-pro-max-skill、awesome-remote-job、modern-web-guidance 等）虽被标记为金融/量化相关分类，但实际内容与金融交易无关。这些项目被纳入候选列表是因为其 README 或描述中包含了匹配关键词，而非真正属于金融/量化领域。分析时需注意区分。
- **样本偏差**：候选列表由特定查询条件生成，偏向于包含特定关键词（如 “quant”、“trading bot”、“backtesting”、“fintech” 等）的项目，可能遗漏其他重要的金融科技项目。此外，高 star 项目在排序中占优势，可能掩盖新兴但有潜力的低 star 项目。
