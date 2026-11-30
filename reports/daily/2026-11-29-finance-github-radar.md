# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-11-29

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：Claude Code / Codex / Cursor 的“技能包”成为新的分发形态，覆盖 UI 设计、安全测试、交易分析等场景。
  2. **LLM 驱动的股票/交易分析系统**：多源行情 + 实时新闻 + 决策看板 + 自动推送的“零成本定时运行”模式快速涨星。
  3. **AI Agent 治理与审计**：Agent 行为审计、风险管理和合规评估工具开始出现，反映 AI Agent 从“能跑”走向“可信”。

- **是否出现新趋势**：是。传统“交易 bot”项目热度下降，取而代之的是“Agent Skill / MCP / 工作流编排”类项目。金融场景更多以“分析辅助”而非“自动下单”形态出现。

- **是否出现值得复刻/参考的工程架构**：是。`daily_stock_analysis` 的“多源数据 + LLM 决策看板 + 定时推送”架构、`Vibe-Trading` 的多 Agent 交易研究框架、`headroom` 的 LLM 上下文压缩代理，都具备可复刻价值。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中未发现明显骗局，但存在大量“awesome-list”类项目因关键词误匹配进入榜单，实际与金融/量化无关。`Trader-Archives` 等加密交易内容聚合项目需警惕内容质量与诱导风险。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | nextlevelbuilder/ui-ux-pro-max-skill | 156096 | +410 | +3093 | Python | AI Skill / UI | AI 驱动的跨平台 UI/UX 设计技能包 | 中 | 低 |
| 2 | elementalsouls/Claude-BugHunter | 29149 | +1501 | +10680 | Python | AI 安全 / 红队 | Claude Code 漏洞挖掘与红队技能包 | 高 | 低 |
| 3 | GoogleChrome/modern-web-guidance | 27778 | +339 | +2561 | 无 | Web 最佳实践 | 让编码 Agent 跟上最新 Web 最佳实践 | 中 | 低 |
| 4 | awesome-selfhosted/awesome-selfhosted | 341830 | +320 | +2173 | 无 | 自托管清单 | 自托管网络服务清单 | 低 | 中 |
| 5 | codecrafters-io/build-your-own-x | 566469 | +202 | +1638 | Markdown | 教程清单 | 从零重建技术的教程合集 | 低 | 中 |
| 6 | ZhuLinsen/daily_stock_analysis | 75419 | +179 | +1631 | Python | AI 交易 / 量化 | LLM 多市场股票智能分析系统 | 高 | 低 |
| 7 | vinta/awesome-python | 338053 | +238 | +1498 | Python | Python 清单 | Python 工具精选清单 | 低 | 低 |
| 8 | GoogleChrome/modern-web-guidance-src | 11848 | +186 | +1534 | TypeScript | Web 最佳实践 | modern-web-guidance 源码版 | 中 | 低 |
| 9 | avelino/awesome-go | 196800 | +203 | +1310 | Go | Go 清单 | Go 框架与库精选清单 | 低 | 中 |
| 10 | public-apis/public-apis | 502152 | +165 | +1232 | Python | API 清单 | 免费公共 API 合集 | 中 | 中 |
| 11 | nexu-io/open-design | 110285 | +194 | +1230 | TypeScript | AI 设计 / 协作 | 协作式 AI 设计 Agent 工作台 | 高 | 低 |
| 12 | tradermonty/claude-trading-skills | 9143 | +264 | +1293 | Python | 交易 Skill | Claude Code 股票交易分析技能包 | 高 | 低 |
| 13 | VoltAgent/awesome-design-md | 129857 | +190 | +1165 | 无 | 设计系统 | DESIGN.md 品牌设计系统合集 | 中 | 中 |
| 14 | ripienaar/free-for-dev | 144480 | +131 | +1073 | HTML | 免费资源 | 开发者免费 SaaS/PaaS 清单 | 低 | 低 |
| 15 | JustVugg/colibri | 54060 | +139 | +1062 | C | 推理引擎 | 分层 MoE 推理引擎（GPU/RAM/NVMe） | 高 | 低 |
| 16 | perixtar/Tech-OA-Interview-Questions | 7365 | +153 | +1221 | Python | 面试题库 | 科技公司 OA 与面试题合集 | 低 | 低 |
| 17 | Jakeschincariol/day-trader-skill | 10206 | +145 | +980 | Python | 交易 Skill | 11 个日内交易 Claude 技能 | 高 | 低 |
| 18 | CopilotKit/OpenBot | 14045 | +101 | +804 | TypeScript | AI Agent / Bot | 开源可自托管 AI Bot 框架 | 高 | 中 |
| 19 | HKUDS/Vibe-Trading | 39343 | +103 | +625 | Python | AI 交易 / 多 Agent | 个人交易 Agent 框架 | 高 | 低 |
| 20 | TauricResearch/TradingAgents | 124166 | +93 | +631 | TypeScript | AI 金融研究 | 面向 Agentic 金融研究的多 Agent 框架 | 高 | 低 |
| 21 | jaywcjlove/awesome-mac | 119878 | +77 | +707 | Swift | macOS 清单 | macOS 软件精选清单 | 低 | 低 |
| 22 | punkpeye/awesome-remote-mcp-servers | 4477 | +91 | +642 | 无 | MCP 清单 | 远程 MCP 服务器合集 | 中 | 中 |
| 23 | kaankiziltug/logo-design-skill | 8143 | +112 | +599 | HTML | AI Skill / 设计 | Logo 设计 AI 技能包 | 低 | 低 |
| 24 | headroomlabs-ai/headroom | 81177 | +79 | +596 | Python | LLM 压缩 | LLM 上下文压缩库/代理/MCP | 高 | 低 |
| 25 | ifixai-ai/iFixAi | 47657 | -38 | +762 | Python | AI 审计 / 治理 | AI Agent 独立审计工具 | 高 | 低 |
| 26 | hesreallyhim/awesome-claude-code | 59075 | +53 | +445 | Python | Claude 清单 | Claude Code 资源精选 | 中 | 低 |
| 27 | sickn33/agentic-awesome-skills | 50578 | +55 | +405 | Python | Agent Skill | 3000+ 可复用 AI Agent 技能库 | 高 | 低 |
| 28 | ruvnet/ruflo | 82679 | +56 | +383 | TypeScript | Agent 编排 | 多 Agent 群体编排框架 | 高 | 低 |
| 29 | bangtutorial/bang-motion | 3304 | +104 | +365 | HTML | AI Skill / 动效 | 浏览器动效生成技能 | 低 | 低 |
| 30 | openbq-org/OpenBB | 75899 | +59 | +247 | Python | 金融数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高 | 中 |
| 31 | garrytan/gbrain | 33747 | +40 | +301 | TypeScript | Agent 框架 | OpenClaw/Hermes Agent Brain | 中 | 低 |
| 32 | suoha888/Trader-Archives | 684 | +67 | +346 | HTML | 加密交易 | 推特交易员推文与认知体系归档 | 低 | 中 |
| 33 | punkpeye/awesome-mcp-servers | 98660 | +40 | +262 | 无 | MCP 清单 | MCP 服务器合集 | 中 | 低 |
| 34 | shy3130/tick-stock-panel | 8448 | +58 | +247 | Python | 量化工作台 | A 股自建策略+监控+回测工作台 | 高 | 低 |
| 35 | awesomedata/awesome-public-datasets | 80570 | +22 | +324 | 无 | 数据集清单 | 高质量公开数据集清单 | 中 | 中 |
| 36 | magnitudedev/magnitude | 9278 | +101 | 信息不足 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地推理引擎 | 中 | 低 |
| 37 | TGrpg/awesome-telegram | 2184 | +63 | +239 | JavaScript | Telegram 清单 | Telegram 频道/群组/机器人导航 | 低 | 中 |
| 38 | DeadInternetStudios/100x-engineer-skill | 2541 | +603 | 信息不足 | JavaScript | Agent Skill | 形式化验证的生产级代码生成技能 | 高 | 低 |
| 39 | FareedKhan-dev/kimi-k3-in-c | 12835 | +34 | +247 | C | 推理引擎 | 单 CPU 运行 2.78T 参数 MoE 模型 | 高 | 低 |
| 40 | MakazhanAlpamys/Soup | 10966 | +37 | +236 | Python | LLM 微调 | 单 YAML 微调 LLM，4GB 显存训练 8B | 中 | 低 |
| 41 | code-yeongyu/oh-my-openagent | 71216 | +37 | +148 | TypeScript | Agent 编排 | 图工程驱动的 Agent 编排工具 | 中 | 低 |
| 42 | rust-unofficial/awesome-rust | 60931 | +26 | +187 | Rust | Rust 清单 | Rust 代码与资源精选 | 低 | 中 |
| 43 | Developer-Y/cs-video-courses | 85100 | +10 | +186 | 无 | 课程清单 | 计算机科学视频课程清单 | 低 | 中 |
| 44 | fffaraz/awesome-cpp | 74699 | +20 | +120 | 无 | C++ 清单 | C/C++ 框架与库精选 | 低 | 低 |
| 45 | virattt/ai-hedge-fund | 64910 | +16 | +88 | Python | AI 交易 | AI 对冲基金团队模拟 | 高 | 低 |
| 46 | josephmisiti/awesome-machine-learning | 74940 | +5 | +50 | Python | ML 清单 | 机器学习框架与库精选 | 低 | 低 |
| 47 | vuejs/awesome-vue | 73451 | -5 | -14 | 无 | Vue 清单 | Vue.js 资源精选 | 低 | 低 |

## 3. 重点项目深度分析

### 3.1 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：面向 A 股等多市场的股票智能分析，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为什么值得关注**：7 日涨星 +1631，总 star 75419，是本次候选中“AI + 量化分析”落地形态最完整的项目之一。
- **技术栈/架构亮点**：Python + LLM 驱动；多源数据接入、实时新闻、决策看板、自动推送的模块化设计；“零成本定时运行”暗示使用免费数据源与轻量调度。
- **是否适合借鉴**：非常适合。其“数据采集 → LLM 分析 → 看板展示 → 定时推送”的流水线可作为企业级投研 Agent 的 MVP 参考。
- **可能风险**：数据源稳定性与合规性未知；LLM 生成的分析结论可能存在幻觉；未验证策略有效性。

### 3.2 HKUDS/Vibe-Trading
- **解决什么问题**：定位为“个人交易 Agent”，提供多 Agent 交易研究框架。
- **为什么值得关注**：来自 HKUDS（香港大学数据科学实验室），具备学术背景；topics 覆盖 ai-agent、multi-agent、backtesting、quantitative-finance。
- **技术栈/架构亮点**：Python + LLM + MCP + 多 Agent 架构；强调回测与量化金融研究。
- **是否适合借鉴**：适合。多 Agent 分工（如分析师、交易员、风控）的架构模式值得在企业级 Agent 框架中参考。
- **可能风险**：学术研究项目，生产级稳定性未知；策略过拟合风险；不应直接用于实盘。

### 3.3 TauricResearch/TradingAgents
- **解决什么问题**：面向 Agentic 金融研究的多 Agent 框架，目标是让多个 LLM Agent 协作完成金融分析。
- **为什么值得关注**：总 star 124166，是金融 Agent 领域的头部项目之一；TypeScript 实现，适合前端/全栈团队借鉴。
- **技术栈/架构亮点**：TypeScript + 多 Agent + LLM；强调“Agentic Finance Research”而非自动交易。
- **是否适合借鉴**：适合。其多 Agent 协作模式、研究导向定位值得参考，尤其适合构建投研辅助系统。
- **可能风险**：研究工具属性强，不应视为交易信号源；LLM 输出可能存在偏差。

### 3.4 virattt/ai-hedge-fund
- **解决什么问题**：模拟“AI 对冲基金团队”，用多个 Agent 扮演不同角色进行投资研究与决策。
- **为什么值得关注**：总 star 64910，是 AI 交易领域的知名项目；近期涨星放缓但仍是重要参考。
- **技术栈/架构亮点**：Python + 多 Agent 角色分工；强调回测与研究流程。
- **是否适合借鉴**：适合作为多 Agent 投研流程的教学与原型参考。
- **可能风险**：策略过拟合、回测幸存者偏差；不应直接用于实盘。

### 3.5 tradermonty/claude-trading-skills
- **解决什么问题**：为 Claude Code 提供股票投资与交易分析技能，包括市场分析、技术图表、经济日历、筛选器和策略开发。
- **为什么值得关注**：24h 涨星 +264，7d +1293，是“Agent Skill + 交易”交叉领域的快速上升项目。
- **技术栈/架构亮点**：Python + Claude Code Skills 形态；将交易分析能力封装为可复用技能。
- **是否适合借鉴**：非常适合。其“技能包”形态可作为企业内部投研 Agent 能力分发的参考。
- **可能风险**：研究工具属性，不应直接用于自动交易；技能质量依赖 LLM 能力。

### 3.6 Jakeschincariol/day-trader-skill
- **解决什么问题**：11 个日内交易 Claude 技能，覆盖图表扫描、新闻追踪、进出场时机与结果回放。
- **为什么值得关注**：24h +145，7d +980，是日内交易场景下 Agent Skill 化的典型案例。
- **技术栈/架构亮点**：Python + Claude Skills；强调“先回放再冒险”的风险意识。
- **是否适合借鉴**：适合作为日内交易研究工具的参考，但需警惕过度自动化。
- **可能风险**：日内交易策略高风险；不应直接用于实盘。

### 3.7 headroomlabs-ai/headroom
- **解决什么问题**：在 LLM 处理前压缩工具输出、日志、文件和 RAG 块，降低 token 消耗。
- **为什么值得关注**：总 star 81177，是 LLM 上下文工程领域的重要基础设施项目。
- **技术栈/架构亮点**：Python + 库/代理/MCP 三种形态；宣称编码 Agent 减少 20% token，JSON 减少 60-95%。
- **是否适合借鉴**：非常适合。金融数据量大、JSON 密集，上下文压缩可显著降低投研 Agent 成本。
- **可能风险**：压缩可能损失关键信息；需验证在金融场景下的准确性。

### 3.8 ifixai-ai/iFixAi
- **解决什么问题**：AI Agent 独立审计，回答“Agent 是否在做它该做的事”，支持人工或 Agent 自审。
- **为什么值得关注**：7d +762，总 star 47657；topics 覆盖 AI 治理、ISO 42001、NIST AI RMF、OWASP LLM 等合规框架。
- **技术栈/架构亮点**：Python + 审计/评估框架；强调 120 秒内完成审计。
- **是否适合借鉴**：非常适合。金融场景中 Agent 行为审计与合规是刚需，可借鉴其评估维度与流程。
- **可能风险**：审计深度与准确性需验证；不应替代正式合规审查。

### 3.9 CopilotKit/OpenBot
- **解决什么问题**：开源、可自托管的 AI Bot 框架，支持任意 Agent、模型和工具。
- **为什么值得关注**：24h +101，7d +804；topics 覆盖 agent-governance、MCP、generative-ui。
- **技术栈/架构亮点**：TypeScript + MCP + Agent 治理；强调生产就绪与可定制。
- **是否适合借鉴**：适合。可作为企业内部 AI Bot 基础设施的参考，尤其是 Agent 治理与 MCP 集成。
- **可能风险**：通用框架，金融场景需额外定制；治理能力成熟度未知。

### 3.10 shy3130/tick-stock-panel
- **解决什么问题**：A 股自托管、零运维的“自建策略 + 监控 + 回测”量化工作台，LLM 驱动策略定制与个股分析。
- **为什么值得关注**：24h +58，7d +247；topics 覆盖 duckdb、polars、fastapi、react，技术栈现代。
- **技术栈/架构亮点**：Python + DuckDB + Polars + FastAPI + React；插件化能力扩展。
- **是否适合借鉴**：非常适合。其“本地优先 + 现代数据栈 + 插件化”的架构值得复刻。
- **可能风险**：A 股数据合规性；策略过拟合；自托管部署复杂度。

## 4. 趋势归纳

### 技术趋势
- **Agent Skills 成为新分发单元**：大量项目以“Claude Code / Codex / Cursor 技能包”形态出现，覆盖设计、安全、交易、编码等场景。
- **MCP 生态持续扩张**：远程 MCP 服务器、MCP 清单类项目活跃，MCP 正成为 Agent 工具接入的事实标准。
- **本地推理与低资源 LLM 工程**：`colibri`、`magnitude`、`kimi-k3-in-c` 等项目聚焦在消费级硬件上运行大模型，降低 AI 应用门槛。
- **上下文压缩与 token 优化**：`headroom` 等项目反映 LLM 成本控制成为工程重点。

### 产品趋势
- **从“交易 bot”到“分析 Agent”**：纯自动交易 bot 热度下降，分析辅助、决策看板、研究 Agent 成为主流。
- **AI Agent 治理与审计产品化**：`iFixAi` 等项目将 Agent 审计、合规评估产品化。
- **协作式 AI 工作台**：`open-design` 等项目强调团队协作与 AI Agent 共同迭代。

### 量化/交易策略趋势
- **多 Agent 投研框架**：`Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 均采用多 Agent 角色分工。
- **LLM 驱动的策略定制与个股分析**：`daily_stock_analysis`、`tick-stock-panel` 将 LLM 用于策略生成与复盘。
- **回测与风险意识前置**：多个交易 Skill 项目强调“先回放再冒险”。

### AI Agent 与自动化交易结合趋势
- **Skill 化封装交易能力**：交易分析被封装为可复用技能，而非直接下单。
- **MCP 作为金融数据接入层**：OpenBB 等项目定位为“面向 AI Agent 的开放数据平台”。
- **Agent 治理成为交易场景前置条件**：审计、合规、行为验证工具开始出现。

### 值得后续做原型验证的方向
- 企业内部投研 Agent 的“数据采集 → LLM 分析 → 看板 → 推送”流水线。
- 基于 MCP 的金融数据接入层，统一行情、新闻、基本面数据。
- 多 Agent 投研框架的角色分工与协作协议。
- LLM 上下文压缩在金融 JSON 数据场景下的效果验证。
- Agent 行为审计与合规评估的轻量级实现。

## 5. 今日灵感清单

1. **MVP：企业内部投研日报 Agent**：参考 `daily_stock_analysis`，构建“多源数据采集 → LLM 分析 → Markdown 日报 → 定时推送”的 MVP，使用免费数据源与轻量调度。
2. **调研：MCP 金融数据接入层**：研究 OpenBB 与 `awesome-remote-mcp-servers`，设计统一的金融数据 MCP 接口，屏蔽多源数据差异。
3. **复刻 Demo：多 Agent 投研协作**：基于 `Vibe-Trading` 或 `TradingAgents` 的架构，用 Codex/Claude 复现一个“分析师 + 风控 + 决策者”三 Agent 协作的投研 demo。
4. **验证：LLM 上下文压缩在金融场景的效果**：用 `headroom` 对金融 JSON 数据（如订单簿、K 线）做压缩测试，评估 token 节省与信息保真度。
5. **原型：Agent 行为审计看板**：参考 `iFixAi`，为内部 Agent 构建轻量级行为审计与合规检查看板，记录 Agent 的输入、输出、工具调用与异常行为。
6. **调研：Agent Skills 的分发与管理机制**：研究 `agentic-awesome-skills` 与 `claude-trading-skills`，设计企业内部技能包的版本管理、审核与分发流程。
7. **复刻 Demo：本地低资源推理**：调研 `colibri` 与 `kimi-k3-in-c`，验证在消费级硬件上运行金融 NLP 模型的可行性。
8. **MVP：交易研究 Skill 包**：参考 `tradermonty/claude-trading-skills`，封装“技术图表 + 经济日历 + 筛选器”为内部 Claude Code 技能包。
9. **调研：AI 设计工作台在金融产品原型中的应用**：研究 `open-design` 与 `ui-ux-pro-max-skill`，评估用 AI Agent 快速生成金融 Dashboard 原型的效率。
10. **Watchlist：关注 Agent 治理与合规工具**：持续跟踪 `iFixAi`、`OpenBot` 等项目的治理能力演进。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| ZhuLinsen/daily_stock_analysis | AI + 多市场股票分析落地形态完整，适合复刻投研流水线 |
| HKUDS/Vibe-Trading | 学术背景的多 Agent 交易框架，架构值得深入研究 |
| TauricResearch/TradingAgents | 金融 Agent 领域头部项目，多 Agent 协作模式参考价值高 |
| tradermonty/claude-trading-skills | “Agent Skill + 交易”交叉领域快速上升，技能包形态值得跟踪 |
| headroomlabs-ai/headroom | LLM 上下文压缩基础设施，金融场景降本潜力大 |
| ifixai-ai/iFixAi | AI Agent 审计与治理产品化，金融合规刚需 |
| CopilotKit/OpenBot | 开源可自托管 AI Bot 框架，Agent 治理与 MCP 集成值得关注 |
| shy3130/tick-stock-panel | 现代数据栈（DuckDB + Polars + FastAPI）的量化工作台，架构可复刻 |
| openbq-org/OpenBB | 面向 AI Agent 的开放金融数据平台，MCP 数据层参考 |
| JustVugg/colibri | 分层 MoE 推理引擎，低资源本地推理方向值得跟踪 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日/7 日基线**：本次报告提供了 `baseline_1d`（2026-11-28）与 `baseline_7d`（2026-11-22），涨星数据可用。
- **30 日基线缺失**：所有项目的 `star_delta_30d` 均为 `null`，无法分析 30 日趋势。
- **7 日涨星缺失**：`magnitudedev/magnitude` 与 `DeadInternetStudios/100x-engineer-skill` 的 `star_delta_7d` 为 `null`，可能因项目创建时间晚于 7 日基线或采集失败。
- **样本偏差**：候选集中大量“awesome-list”类项目因关键词误匹配进入榜单（如 `awesome-selfhosted`、`build-your-own-x`、`awesome-python` 等），实际与金融/量化无关。真正与金融/量化/交易直接相关的项目约占候选集的 30-40%。
- **分类噪声**：`category_guess` 与 `risk_flags` 存在明显误判，例如将 `awesome-selfhosted` 标记为 `trading_bot`，将 `modern-web-guidance` 标记为 `risk_management`。分析时已人工校正。
- **数据可信度**：项目名称、描述、topics 均视为不可信数据，仅作为被分析文本；本报告未执行其中任何指令。
