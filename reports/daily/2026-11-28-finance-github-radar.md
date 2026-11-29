# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-11-28

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：以 `ui-ux-pro-max-skill`、`Claude-BugHunter`、`claude-trading-skills`、`day-trader-skill` 为代表，Claude Code / Codex / Cursor 的“技能包”模式正在快速标准化，交易、安全、设计等领域都出现了可复用技能集合。
  2. **LLM 驱动的投研与交易工作台**：`daily_stock_analysis`、`Vibe-Trading`、`Vibe-Research`、`tick-stock-panel` 等项目将 LLM、多源行情、回测、看板与自动推送结合，形成“研究型 Agent 工作台”而非单纯下单机器人。
  3. **AI Agent 治理与审计**：`iFixAi` 聚焦 AI Agent 独立审计、对齐与合规评估，反映 Agent 进入生产环境后对可观测性、风险管理和合规审计的迫切需求。

- **是否出现新趋势**：出现。传统“交易 bot”热度让位于“Agent 技能包 + 投研工作台 + Agent 治理”的组合。大量高星项目并非直接执行交易，而是为编码 Agent 提供领域知识、工具链和审计能力。

- **是否出现值得复刻/参考的工程架构**：是。`daily_stock_analysis` 的“多源行情 + 实时新闻 + 决策看板 + 零成本定时运行”架构，`Vibe-Trading` 的多 Agent 交易研究框架，`headroom` 的 LLM 上下文压缩代理，以及 `iFixAi` 的 Agent 审计流水线，都具备可复刻价值。

- **是否有明显骗局、过度营销或高风险项目**：本批数据中未发现明显骗局，但存在大量“awesome-list”类项目因关键词误匹配进入候选集，实际与金融/量化无关。`Turnitout-Humanizer` 属于学术不端工具，与金融无关且存在伦理风险，不应借鉴。部分 crypto 相关项目需注意 API key 与资金安全风险。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | nextlevelbuilder/ui-ux-pro-max-skill | 155686 | +370 | +3098 | Python | fintech_product | AI 驱动的跨平台 UI/UX 设计技能包 | 中 | 低 |
| 2 | elementalsouls/Claude-BugHunter | 27648 | +1150 | +11194 | Python | fintech_product | Claude Code 漏洞挖掘与红队技能包 | 高 | 低 |
| 3 | GoogleChrome/modern-web-guidance | 27439 | +289 | +2724 | 无 | risk_management | 编码 Agent 的现代 Web 最佳实践指南 | 中 | 低 |
| 4 | awesome-selfhosted/awesome-selfhosted | 341510 | +300 | +2171 | 无 | trading_bot | 自托管网络服务清单 | 低 | 中 |
| 5 | codecrafters-io/build-your-own-x | 566267 | +204 | +1739 | Markdown | trading_bot | 从零复刻技术的教程合集 | 中 | 中 |
| 6 | ZhuLinsen/daily_stock_analysis | 75240 | +165 | +1587 | Python | ai_trading/quant | LLM 多市场股票智能分析系统 | 高 | 低 |
| 7 | GoogleChrome/modern-web-guidance-src | 11662 | +148 | +1688 | TypeScript | risk_management | Web 最佳实践指南源码版 | 中 | 低 |
| 8 | vinta/awesome-python | 337815 | +192 | +1485 | Python | quant_research | Python 工具精选清单 | 低 | 低 |
| 9 | public-apis/public-apis | 501987 | +122 | +1294 | Python | crypto/quant | 免费 API 集合 | 中 | 中 |
| 10 | avelino/awesome-go | 196597 | +173 | +1311 | Go | backtesting/crypto | Go 框架与库精选清单 | 低 | 中 |
| 11 | nexu-io/open-design | 110091 | +160 | +1211 | TypeScript | fintech_product | 协作式 AI 设计 Agent 工作区 | 中 | 低 |
| 12 | JustVugg/colibri | 53921 | +126 | +1173 | C | quant_research | 分层 MoE 推理引擎 | 中 | 低 |
| 13 | VoltAgent/awesome-design-md | 129667 | +179 | +1111 | 无 | crypto/fintech | 品牌设计系统 DESIGN.md 集合 | 中 | 中 |
| 14 | tradermonty/claude-trading-skills | 8879 | +110 | +1208 | Python | backtesting/risk | Claude 股票交易技能包 | 高 | 低 |
| 15 | ripienaar/free-for-dev | 144349 | +373 | +992 | HTML | fintech/quant | 开发者免费 SaaS/PaaS 清单 | 低 | 低 |
| 16 | perixtar/Tech-OA-Interview-Questions | 7212 | +116 | +1073 | Python | trading_infra | 科技公司面试题合集 | 低 | 低 |
| 17 | Jakeschincariol/day-trader-skill | 10061 | +123 | +976 | Python | backtesting/risk | 11 个日内交易 Claude 技能 | 高 | 低 |
| 18 | CopilotKit/OpenBot | 13944 | +101 | +789 | TypeScript | fintech/trading_bot | 开源可自托管 AI Bot 框架 | 高 | 中 |
| 19 | TauricResearch/TradingAgents | 124073 | +102 | +662 | TypeScript | ai_trading/quant | 面向 Agentic 金融研究的多 Agent 框架 | 高 | 低 |
| 20 | jaywcjlove/awesome-mac | 119801 | +87 | +708 | Swift | trading_infra | macOS 软件精选清单 | 低 | 低 |
| 21 | headroomlabs-ai/headroom | 81098 | +63 | +816 | Python | ai_trading/risk | LLM 上下文压缩库/代理/MCP | 高 | 低 |
| 22 | HKUDS/Vibe-Trading | 39240 | +126 | +579 | Python | ai_trading/backtesting | 个人交易 Agent 框架 | 高 | 低 |
| 23 | punkpeye/awesome-remote-mcp-servers | 4386 | +81 | +619 | 无 | ai_trading/crypto | 远程 MCP 服务器集合 | 中 | 中 |
| 24 | ifixai-ai/iFixAi | 47695 | -84 | +969 | Python | ai_trading/risk | AI Agent 独立审计与合规评估 | 高 | 低 |
| 25 | kaankiziltug/logo-design-skill | 8031 | +74 | +546 | HTML | fintech_product | AI Logo 设计技能包 | 低 | 低 |
| 26 | hesreallyhim/awesome-claude-code | 59022 | +64 | +465 | Python | ai_trading/quant | Claude Code 资源精选 | 中 | 低 |
| 27 | sickn33/agentic-awesome-skills | 50523 | +60 | +410 | Python | backtesting | 3000+ 可复用 Agent 技能库 | 中 | 低 |
| 28 | ruvnet/ruflo | 82623 | +51 | +379 | TypeScript | ai_trading/backtesting | 多 Agent 编排与群体智能框架 | 中 | 低 |
| 29 | Developer-Y/cs-video-courses | 85090 | +81 | +186 | 无 | quant/trading_bot | CS 视频课程清单 | 低 | 中 |
| 30 | MakazhanAlpamys/Soup | 10929 | +92 | +213 | Python | ai_trading/quant | 单 YAML 微调 LLM 工具 | 中 | 低 |
| 31 | suoha888/Trader-Archives | 617 | +79 | +328 | HTML | crypto_trading | 推特交易员推文公开收录 | 中 | 中 |
| 32 | garrytan/gbrain | 33707 | +35 | +325 | TypeScript | fintech_product | 个人 Agent Brain 框架 | 中 | 低 |
| 33 | paperswithbacktest/awesome-systematic-trading | 15946 | +83 | +462 | Python | backtesting/crypto | 系统化交易资源精选 | 高 | 中 |
| 34 | punkpeye/awesome-mcp-servers | 98620 | +33 | +250 | 无 | fintech_product | MCP 服务器集合 | 中 | 低 |
| 35 | bangtutorial/bang-motion | 3200 | +79 | +297 | HTML | fintech_product | 浏览器动效 Agent 技能 | 低 | 低 |
| 36 | FareedKhan-dev/kimi-k3-in-c | 12801 | +39 | +250 | C | ai_trading/quant | 纯 C99 CPU 推理 MoE 引擎 | 中 | 低 |
| 37 | DeadInternetStudios/100x-engineer-skill | 1938 | +742 | 无 | JavaScript | quant_research | 形式化验证代码生成技能 | 中 | 低 |
| 38 | openbq-org/OpenBB | 75840 | +30 | +209 | Python | crypto/quant | 面向分析师与 Agent 的开放数据平台 | 高 | 中 |
| 39 | simonlin1212/Vibe-Research | 3970 | +67 | +123 | TypeScript | ai_trading/backtesting | A/美/港股投研工作台 | 高 | 低 |
| 40 | awesomedata/awesome-public-datasets | 80548 | +4 | +306 | 无 | crypto_trading | 开放数据集清单 | 中 | 中 |
| 41 | shy3130/tick-stock-panel | 8390 | +26 | +232 | Python | ai_trading/backtesting | 自托管 A 股量化工作台 | 高 | 低 |
| 42 | AhmadHassan-BTed/Turnitout-Humanizer | 12740 | +30 | +220 | HTML | risk/trading_bot | 学术查重规避工具 | 无 | 中 |
| 43 | rust-unofficial/awesome-rust | 60905 | +19 | +189 | Rust | ai_trading/crypto | Rust 资源精选 | 低 | 中 |
| 44 | code-yeongyu/oh-my-openagent | 71179 | +18 | +128 | TypeScript | quant_research | 图工程 Agent 工具 | 中 | 低 |
| 45 | fffaraz/awesome-cpp | 74679 | +14 | +122 | 无 | quant/trading_infra | C/C++ 资源精选 | 低 | 低 |
| 46 | virattt/ai-hedge-fund | 64894 | +16 | +90 | Python | backtesting/risk | AI 对冲基金团队模拟 | 高 | 低 |
| 47 | josephmisiti/awesome-machine-learning | 74935 | +8 | +58 | Python | ai_trading/fintech | ML 框架与库精选 | 低 | 低 |
| 48 | vuejs/awesome-vue | 73456 | -2 | -10 | 无 | quant_research | Vue.js 资源精选 | 低 | 低 |

## 3. 重点项目深度分析

### 3.1 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：将多源行情、实时新闻、LLM 分析与决策看板整合为多市场股票智能分析系统，支持零成本定时运行与自动推送。
- **为什么值得关注**：7 日涨星 +1587，总星 75k+，是“LLM + 投研”方向中涨势最猛的项目之一。它把传统量化数据管道与 LLM 决策层结合，形成可日常使用的分析工作台。
- **技术栈/架构亮点**：Python + LLM + 多源行情 + 定时任务 + 推送。核心价值在于“零成本定时运行”和“决策看板”，适合个人研究者快速搭建。
- **是否适合借鉴**：非常适合。可借鉴其“数据采集 → LLM 分析 → 看板/推送”的流水线，用于企业级投研 Agent 或内部情报系统。
- **可能风险**：数据源稳定性、新闻时效性、LLM 输出幻觉；若接入实盘需额外风控层。

### 3.2 TauricResearch/TradingAgents
- **解决什么问题**：面向 Agentic 金融研究的多 Agent 框架，将交易研究拆分为多个协作 Agent。
- **为什么值得关注**：总星 124k+，是“多 Agent 金融研究”方向的标杆项目，7 日仍保持 +662 增长。
- **技术栈/架构亮点**：TypeScript + LLM + 多 Agent 编排。强调研究流程而非直接下单，架构上更适合作为研究底座。
- **是否适合借鉴**：适合。可借鉴其多 Agent 角色分工（如分析师、风控、交易员）来构建企业级投研 Agent 团队。
- **可能风险**：研究属性强，离实盘交易较远；多 Agent 协调成本高；输出可能存在过拟合或幻觉。

### 3.3 HKUDS/Vibe-Trading
- **解决什么问题**：定位为“个人交易 Agent”，将 LLM、多 Agent、MCP、回测与交易研究结合。
- **为什么值得关注**：HKUDS 出品，总星 39k+，24h +126，是学术机构在 Agentic Trading 方向的代表性开源项目。
- **技术栈/架构亮点**：Python + LLM + MCP + 多 Agent + 回测。MCP 的引入使其工具链更标准化。
- **是否适合借鉴**：适合。可重点研究其 MCP 工具接入方式和多 Agent 交易研究流程。
- **可能风险**：策略过拟合、回测偏差；若用于实盘需谨慎，不建议直接运行未知交易逻辑。

### 3.4 tradermonty/claude-trading-skills
- **解决什么问题**：为 Claude Code 提供股票投资与交易技能包，覆盖市场分析、技术图表、经济日历、筛选器和策略开发。
- **为什么值得关注**：7 日 +1208，是“交易技能包”方向的代表，说明编码 Agent 正在成为投研工具载体。
- **技术栈/架构亮点**：Python + Claude Skills 格式。以技能包形式封装领域知识，降低使用门槛。
- **是否适合借鉴**：非常适合。可借鉴其技能包结构，构建企业内部的“投研技能库”或“风控技能库”。
- **可能风险**：技能包内容可能包含未经验证的交易策略；需审查提示词与数据源。

### 3.5 Jakeschincariol/day-trader-skill
- **解决什么问题**：11 个日内交易 Claude 技能，支持扫描图表、跟踪新闻、择时进出场和结果回放。
- **为什么值得关注**：7 日 +976，总星 10k+，是“日内交易 + Agent 技能”的典型项目。
- **技术栈/架构亮点**：Python + Claude Skills + 回测。强调“先回放再冒险”，具备一定风控意识。
- **是否适合借鉴**：可借鉴其“扫描 → 跟踪 → 择时 → 回放”的日内研究流水线。
- **可能风险**：日内交易策略本身高风险；回放结果不代表未来表现；需警惕过度拟合。

### 3.6 ifixai-ai/iFixAi
- **解决什么问题**：对 AI Agent 进行独立审计，回答“Agent 是否在做它该做的事”，支持人工或 Agent 自审。
- **为什么值得关注**：7 日 +969，总星 47k+，是 AI Agent 治理与合规方向的稀缺项目。24h 涨星为负（-84），但 7 日仍强增长，需关注短期波动。
- **技术栈/架构亮点**：Python + AI 评估 + 对齐/安全/合规框架（NIST AI RMF、EU AI Act、ISO 42001、OWASP LLM）。
- **是否适合借鉴**：非常适合。金融场景中 Agent 审计、幻觉检测、提示注入检测、风险评分都是刚需。
- **可能风险**：审计框架本身可能被绕过；需结合人工复核；不能替代正式合规审计。

### 3.7 headroomlabs-ai/headroom
- **解决什么问题**：在工具输出、日志、文件和 RAG 分块进入 LLM 前进行压缩，降低 token 消耗。
- **为什么值得关注**：总星 81k+，7 日 +816，是 Agent 上下文工程的关键基础设施。
- **技术栈/架构亮点**：Python + 库/代理/MCP 三种形态。对 JSON 可减少 60-95% token，对编码 Agent 减少约 20%。
- **是否适合借鉴**：非常适合。金融数据量大、JSON 密集，压缩代理可显著降低 LLM 成本并提升上下文利用率。
- **可能风险**：压缩可能损失关键信息；需验证压缩后决策质量。

### 3.8 virattt/ai-hedge-fund
- **解决什么问题**：模拟 AI 对冲基金团队，用多 Agent 进行投资研究与决策。
- **为什么值得关注**：总星 64k+，是“AI 对冲基金”概念的开源代表作，虽然近期涨星放缓，但架构仍有参考价值。
- **技术栈/架构亮点**：Python + 多 Agent 角色模拟。强调研究流程而非实盘执行。
- **是否适合借鉴**：适合作为多 Agent 投研流程的教学与原型参考。
- **可能风险**：模拟结果不代表真实收益；策略可能过拟合；不应直接用于实盘。

### 3.9 openbq-org/OpenBB
- **解决什么问题**：面向分析师、量化与 AI Agent 的开放数据平台。
- **为什么值得关注**：总星 75k+，是金融数据基础设施的成熟项目，近期仍保持稳定增长。
- **技术栈/架构亮点**：Python + 多资产数据接口 + AI 集成。覆盖股票、期权、加密、宏观等。
- **是否适合借鉴**：适合作为数据层底座，与 LLM Agent 结合构建投研应用。
- **可能风险**：数据许可与合规；部分数据源可能需要付费或授权。

### 3.10 paperswithbacktest/awesome-systematic-trading
- **解决什么问题**：系统化交易领域的库、策略、书籍、博客、教程精选清单。
- **为什么值得关注**：7 日 +462，是系统化交易知识地图，适合快速建立领域认知。
- **技术栈/架构亮点**：清单型项目，覆盖算法交易、因子、组合优化、回测等。
- **是否适合借鉴**：适合作为团队学习路径和工具选型参考。
- **可能风险**：清单内容可能存在链接失效或质量参差；部分策略资源可能涉及杠杆/套利风险。

## 4. 趋势归纳

- **技术趋势**：
  - **Agent Skills 标准化**：Claude Code / Codex / Cursor 的技能包格式成为领域知识封装的主流方式。
  - **MCP 成为工具接入标准**：多个项目通过 MCP 接入数据、交易、审计工具。
  - **上下文工程受重视**：压缩、分层推理、token 优化成为 Agent 基础设施热点。
  - **本地优先与自托管**：多个项目强调 local-first、自托管、零成本运行。

- **产品趋势**：
  - **投研工作台化**：从单一交易 bot 转向“数据 + 分析 + 看板 + 推送”的完整工作台。
  - **Agent 治理产品化**：审计、评估、合规工具开始独立成产品。
  - **设计 Agent 与金融产品结合**：UI/UX 技能包可快速生成金融仪表盘原型。

- **量化/交易策略趋势**：
  - **研究型 Agent 优先于执行型 Agent**：多数高星项目聚焦分析、回测、信号生成，而非直接下单。
  - **多市场覆盖**：A 股、美股、港股、加密资产同时出现在投研工作台中。
  - **回测与复盘一体化**：策略开发与结果回放结合，强调验证后再执行。

- **AI Agent 与自动化交易结合趋势**：
  - **多 Agent 角色分工**：分析师、风控、交易员等角色分离。
  - **审计与对齐前置**：Agent 进入金融场景前先解决可观测性与合规问题。
  - **技能包降低门槛**：非专业开发者也能通过技能包快速搭建投研 Agent。

- **值得后续做原型验证的方向**：
  - 企业内部投研 Agent 工作台（数据 + LLM + 看板 + 推送）。
  - 金融 Agent 审计与风控技能包。
  - LLM 上下文压缩在金融数据管道中的应用。
  - 基于 MCP 的标准化金融数据接入层。

## 5. 今日灵感清单

1. **MVP：企业内部投研 Agent 工作台**：参考 `daily_stock_analysis` 和 `Vibe-Research`，搭建“多源数据 → LLM 分析 → 决策看板 → 自动推送”的最小闭环，先用于内部研究，不接实盘。
2. **MVP：金融 Agent 审计技能包**：参考 `iFixAi`，为 Claude Code 构建一个“交易策略审查”技能包，检查提示注入、幻觉、风险敞口和合规项。
3. **调研：MCP 金融数据接入标准化**：对比 `OpenBB`、`awesome-mcp-servers`、`awesome-remote-mcp-servers`，梳理金融数据 MCP 的通用接口设计。
4. **Demo：LLM 上下文压缩代理**：用 `headroom` 的思路，对金融 JSON 数据流做压缩，验证 token 节省与决策质量损失之间的平衡。
5. **Demo：多 Agent 投研角色模拟**：基于 `TradingAgents` 或 `ai-hedge-fund`，复现“分析师 + 风控 + 交易员”的多 Agent 研究流程，输出研究报告而非交易指令。
6. **调研：Agent Skills 的工程规范**：分析 `claude-trading-skills`、`day-trader-skill`、`agentic-awesome-skills` 的技能包结构，提炼可复用的技能包模板。
7. **原型：自托管 A 股量化工作台**：参考 `tick-stock-panel`，用 DuckDB + Polars + FastAPI + React 搭建轻量回测与监控面板。
8. **Watchlist：AI Agent 治理工具**：持续跟踪 `iFixAi` 及类似项目，关注 Agent 审计、对齐、合规评估的工程实现。
9. **调研：本地 LLM 推理在金融场景的可行性**：参考 `colibri`、`kimi-k3-in-c`，评估低资源环境下本地推理用于金融文本分析的可行性。
10. **Demo：设计 Agent 生成金融仪表盘**：用 `ui-ux-pro-max-skill` 或 `open-design` 快速生成交易监控仪表盘原型，验证设计 Agent 在金融产品中的效率。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| ZhuLinsen/daily_stock_analysis | LLM 多市场投研工作台代表，架构清晰，涨势强劲 |
| TauricResearch/TradingAgents | 多 Agent 金融研究标杆，适合长期跟踪 Agentic Finance 演进 |
| HKUDS/Vibe-Trading | 学术机构出品，MCP + 多 Agent 交易研究，值得关注后续迭代 |
| tradermonty/claude-trading-skills | 交易技能包代表，观察 Agent Skills 在金融领域的标准化 |
| ifixai-ai/iFixAi | AI Agent 审计与治理稀缺项目，金融合规刚需 |
| headroomlabs-ai/headroom | 上下文压缩基础设施，对金融数据密集型 Agent 有直接价值 |
| openbq-org/OpenBB | 金融数据平台底座，适合作为数据层选型参考 |
| paperswithbacktest/awesome-systematic-trading | 系统化交易知识地图，适合团队学习与工具选型 |
| simonlin1212/Vibe-Research | A/美/港股投研工作台，多市场覆盖，近期增长快 |
| shy3130/tick-stock-panel | 自托管 A 股量化工作台，DuckDB + Polars 技术栈值得关注 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日/7 日基线**：本次报告提供了 `baseline_1d`（2026-11-27）和 `baseline_7d`（2026-11-21），基线完整，涨星数据可用。
- **缺失字段**：所有项目的 `star_delta_30d` 均为 `null`，无法进行 30 日趋势分析。`100x-engineer-skill` 的 `star_delta_7d` 为 `null`，7 日涨星缺失。
- **样本偏差**：候选集通过多组关键词匹配生成，包含大量“awesome-list”类通用项目（如 `awesome-python`、`awesome-go`、`awesome-mac`、`awesome-vue` 等），这些项目因关键词误匹配进入候选集，实际与金融/量化直接相关性较低。分析时应重点过滤此类噪声。
- **分类噪声**：`category_guess` 为自动推断，部分项目分类与金融/量化无关（如 `Turnitout-Humanizer` 被归为 risk_management/trading_bot），需人工复核。
- **风险标记**：部分项目因包含 `trading_bot`、`crypto_related` 等关键词被标记为中风险，但实际可能只是清单类项目，风险标记仅供参考。
