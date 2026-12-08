# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-07

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：以 `ui-ux-pro-max-skill`、`100x-engineer-skill`、`Claude-BugHunter` 为代表，Claude Code / Codex / Cursor 的“技能包”模式正在快速标准化，成为可复用、可分发、可组合的 Agent 能力单元。
  2. **本地推理引擎与边缘 AI 基础设施**：`magnitude`、`colibri`、`kimi-k3-in-c`、`tela` 等项目集中展示了“把大模型压进普通硬件”的工程路线，GPU/RAM/SSD 分层推理、MoE 专家冷热分层、纯 C/C++ 零依赖推理成为热点。
  3. **AI 交易研究工具链持续升温**：`TradingAgents`、`Vibe-Trading`、`daily_stock_analysis`、`tick-stock-panel`、`day-trader-skill` 等项目表明，LLM 驱动的多智能体金融研究、A 股分析工作台、Claude 交易技能包正在形成独立赛道。

- **是否出现新趋势**：出现。最显著的新趋势是 **“Agent Skill 即产品”**——大量高星项目不再是完整应用，而是面向 Claude Code / Codex / Cursor 的可插拔技能包或提示词工程资产。这与传统“交易 bot 仓库”形态明显不同。

- **是否出现值得复刻/参考的工程架构**：出现。`magnitude` 和 `colibri` 的“GPU 热专家 / RAM 温专家 / SSD 冷专家”分层推理架构，以及 `headroom` 的“LLM 前 token 压缩代理”架构，都值得在金融数据管道和 Agent 工作流中借鉴。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中存在明显噪声。`Turnitout-Humanizer` 宣称可绕过 Turnitin、GPTZero 等学术查重系统，属于高风险/灰色用途项目，不应借鉴。大量 `awesome-*` 列表类项目因关键词误命中进入候选，并非真正金融/量化项目。`awesome-design-md`、`ui-ux-pro-max-skill` 等设计类项目同样属于查询误命中，与金融交易无直接关系。

---

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 137158 | +939 | +7301 | — | 设计系统/Agent | DESIGN.md 设计系统文件集合，供编码 Agent 生成 UI | 中：Agent 上下文工程 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 160934 | +829 | +4838 | Python | AI Skill/UI | 面向多平台的 UI/UX 设计智能技能包 | 中：Skill 产品化 | 低 |
| 3 | awesome-selfhosted/awesome-selfhosted | 344271 | +348 | +2441 | — | 自托管列表 | 可自托管网络服务列表 | 低：误命中 | 中 |
| 4 | elementalsouls/Claude-BugHunter | 36552 | +483 | +7403 | Python | 安全/Agent | Claude Code 漏洞挖掘与红队技能包 | 高：Agent 安全审计 | 低 |
| 5 | magnitudedev/magnitude | 12355 | +1467 | +3077 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：边缘推理架构 | 低 |
| 6 | DeadInternetStudios/100x-engineer-skill | 5425 | +441 | +2884 | JavaScript | Agent Skill | 将提示词转为形式化验证代码的技能 | 高：形式化验证 | 低 |
| 7 | lukasz-madon/awesome-remote-job | 54932 | +1800 | +3583 | — | 远程工作列表 | 远程工作资源列表 | 低：误命中 | 低 |
| 8 | GoogleChrome/modern-web-guidance | 29675 | +186 | +1897 | — | Web 指南 | 编码 Agent 的 Web 最佳实践指南 | 中：Agent 知识注入 | 低 |
| 9 | codecrafters-io/build-your-own-x | 568063 | +242 | +1594 | Markdown | 教程列表 | 从零重建技术的教程集合 | 低：误命中 | 中 |
| 10 | TauricResearch/TradingAgents | 125774 | +103 | +1608 | TypeScript | AI 交易/多智能体 | 面向 Agentic 金融研究的多智能体框架 | 高：多 Agent 金融研究 | 低 |
| 11 | avelino/awesome-go | 198384 | +403 | +1584 | Go | Go 列表 | Go 框架与库精选列表 | 低：误命中 | 中 |
| 12 | public-apis/public-apis | 503633 | +232 | +1481 | Python | API 列表 | 免费 API 集合 | 中：数据源发现 | 中 |
| 13 | ZhuLinsen/daily_stock_analysis | 76769 | +261 | +1350 | Python | AI 股票分析 | LLM 驱动的多市场股票分析系统 | 高：A 股分析工作台 | 低 |
| 14 | JustVugg/colibri | 55348 | +200 | +1288 | C | 推理引擎 | MoE 模型分层推理引擎 | 高：MoE 分层推理 | 低 |
| 15 | nexu-io/open-design | 111504 | +146 | +1219 | TypeScript | 协作设计 | 本地优先的协作 AI 设计工作台 | 中：协作 Agent 架构 | 低 |
| 16 | Jakeschincariol/day-trader-skill | 11376 | +146 | +1170 | Python | 交易 Skill | 11 个日内交易 Claude 技能 | 中：交易研究 Skill | 低 |
| 17 | tradermonty/claude-trading-skills | 10229 | +117 | +1086 | Python | 交易 Skill | 股票投资与交易 Claude 技能 | 中：交易研究 Skill | 低 |
| 18 | vinta/awesome-python | 338752 | +264 | +699 | Python | Python 列表 | Python 工具精选列表 | 低：误命中 | 低 |
| 19 | CopilotKit/OpenBot | 14890 | +72 | +845 | TypeScript | Agent Bot | 开源可自托管 AI Bot 替代品 | 中：Agent 治理 | 中 |
| 20 | kaankiziltug/logo-design-skill | 8861 | +187 | +718 | HTML | 设计 Skill | Logo 设计 AI 技能包 | 低：误命中 | 低 |
| 21 | ripienaar/free-for-dev | 145091 | +106 | +611 | HTML | 免费资源 | SaaS/PaaS/IaaS 免费层列表 | 低：误命中 | 低 |
| 22 | jaywcjlove/awesome-mac | 120475 | +91 | +597 | Swift | macOS 列表 | macOS 软件精选 | 低：误命中 | 低 |
| 23 | GoogleChrome/modern-web-guidance-src | 12774 | +48 | +926 | TypeScript | Web 指南 | Web 最佳实践指南源码 | 低：误命中 | 低 |
| 24 | punkpeye/awesome-remote-mcp-servers | 5161 | +73 | +684 | — | MCP 列表 | 远程 MCP 服务器集合 | 中：MCP 生态 | 中 |
| 25 | hesreallyhim/awesome-claude-code | 59633 | +92 | +558 | Python | Claude 列表 | Claude Code 资源精选 | 中：Agent 生态 | 低 |
| 26 | ruvnet/ruflo | 83170 | +138 | +491 | TypeScript | Agent 编排 | 多智能体 swarm 编排框架 | 高：多 Agent 编排 | 低 |
| 27 | sickn33/agentic-awesome-skills | 51084 | +121 | +506 | Python | Skill 库 | 3000+ 可复用 AI Agent 技能库 | 高：Skill 目录 | 低 |
| 28 | headroomlabs-ai/headroom | 81713 | +61 | +536 | Python | Token 压缩 | LLM 前 token 压缩代理 | 高：上下文成本优化 | 低 |
| 29 | awesome-dsh-plugin/awesome-dsh-plugin | 26382 | +64 | +474 | JavaScript | 插件列表 | DeepSeek Harness 插件列表 | 低：误命中 | 低 |
| 30 | bex-co/beancount-io | 1275 | +362 | +466 | TypeScript | 记账 | 复式记账移动应用 | 中：金融数据建模 | 低 |
| 31 | HKUDS/Vibe-Trading | 39815 | +44 | +472 | Python | AI 交易 | 个人交易 Agent | 高：交易 Agent 框架 | 低 |
| 32 | PurpleDoubleD/locally-uncensored | 5224 | +53 | +421 | TypeScript | 本地 AI | 桌面本地 AI 工作室 | 低：误命中 | 低 |
| 33 | punkpeye/awesome-mcp-servers | 98936 | +39 | +276 | — | MCP 列表 | MCP 服务器集合 | 中：MCP 生态 | 低 |
| 34 | garrytan/gbrain | 34047 | +37 | +300 | TypeScript | Agent Brain | OpenClaw/Hermes Agent Brain | 中：Agent 架构 | 低 |
| 35 | rust-unofficial/awesome-rust | 61205 | +40 | +274 | Rust | Rust 列表 | Rust 资源精选 | 低：误命中 | 中 |
| 36 | awesomedata/awesome-public-datasets | 80750 | +49 | +180 | — | 数据集列表 | 公开数据集精选 | 中：数据源发现 | 中 |
| 37 | openbq-org/OpenBB | 76156 | +35 | +257 | Python | 金融数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 38 | shy3130/tick-stock-panel | 8798 | +25 | +350 | Python | A 股量化 | 自托管 A 股策略/监控/回测工作台 | 高：A 股量化工作台 | 低 |
| 39 | FareedKhan-dev/kimi-k3-in-c | 13067 | +51 | +232 | C | 推理引擎 | 纯 C99 单 CPU 推理 2.78T 参数模型 | 高：极致内存优化 | 低 |
| 40 | Mathieu2301/TickWire | 6151 | +132 | — | TypeScript | 市场数据 | TypeScript 市场数据工具包 | 中：TS 回测基建 | 中 |
| 41 | sfumato-ai/tela | 1221 | +308 | — | C++ | 推理引擎 | MiniMax-H3 裸金属 CUDA 推理引擎 | 中：高性能推理 | 低 |
| 42 | nidhinjs/prompt-master | 16717 | +44 | +256 | — | 提示词 Skill | 精准提示词生成技能 | 低：误命中 | 低 |
| 43 | simplexai-labs/linger | 6393 | +69 | — | TypeScript | 本地 Agent | 完全本地运行的个人 Agent | 中：本地 Agent | 低 |
| 44 | AhmadHassan-BTed/Turnitout-Humanizer | 12985 | +25 | +220 | HTML | 学术规避 | 宣称绕过查重系统的工具 | 低：灰色用途 | 中 |
| 45 | fffaraz/awesome-cpp | 74833 | +18 | +134 | — | C++ 列表 | C/C++ 资源精选 | 低：误命中 | 低 |
| 46 | code-yeongyu/oh-my-openagent | 71361 | +14 | +145 | TypeScript | Agent 编排 | 图工程 Agent 编排 | 中：Agent 编排 | 低 |
| 47 | virattt/ai-hedge-fund | 65044 | +16 | +134 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多 Agent 投研 | 低 |
| 48 | josephmisiti/awesome-machine-learning | 74986 | +11 | +46 | Python | ML 列表 | ML 框架与库精选 | 低：误命中 | 低 |
| 49 | Developer-Y/cs-video-courses | 85144 | +8 | +44 | — | 课程列表 | CS 视频课程列表 | 低：误命中 | 中 |
| 50 | vuejs/awesome-vue | 73444 | 0 | -7 | — | Vue 列表 | Vue 资源精选 | 低：误命中 | 低 |

---

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents

- **解决什么问题**：将金融研究流程拆解为多个 LLM Agent 协作完成，覆盖分析师、研究员、交易员、风控等角色，输出结构化投资研究报告。
- **为什么值得关注**：125k+ stars，7 日涨星 +1608，是“Agentic Finance Research”方向的标杆项目。TypeScript 实现，Apache-2.0 许可，维护活跃。
- **技术栈/架构亮点**：多智能体编排、角色分工、LLM 驱动的分析流水线。其“多角色辩论/协作”模式可迁移到企业级投研 Agent。
- **是否适合借鉴**：适合。可借鉴其多 Agent 角色建模、研究流程编排、报告生成链路，用于构建内部投研助手或风控分析 Agent。
- **可能风险**：研究工具属性明显，不应直接用于实盘；LLM 输出可能存在幻觉，需人工复核；金融合规需自行评估。

### 3.2 ZhuLinsen/daily_stock_analysis

- **解决什么问题**：面向 A 股的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为什么值得关注**：76k+ stars，7 日涨星 +1350，是中文 A 股 LLM 分析工作台的代表。MIT 许可，Python 实现，近 30 天有 push。
- **技术栈/架构亮点**：多源行情接入、LLM 驱动的个股分析、决策看板、自动推送。其“零成本定时运行”设计对个人开发者有参考价值。
- **是否适合借鉴**：适合。可借鉴其“数据采集 → LLM 分析 → 看板展示 → 自动推送”的流水线设计，用于构建内部研究自动化工具。
- **可能风险**：A 股数据源稳定性与合规性需关注；LLM 分析结论不可作为投资依据；需注意数据采集频率与交易所使用条款。

### 3.3 HKUDS/Vibe-Trading

- **解决什么问题**：定位为“个人交易 Agent”，将 LLM 与多智能体引入算法交易、回测与组合优化场景。
- **为什么值得关注**：39k+ stars，HKUDS 出品，MIT 许可，Python 实现，topic 覆盖 ai-agent、algorithmic-trading、backtesting、mcp、multi-agent。
- **技术栈/架构亮点**：多智能体 + MCP + 回测集成。其“Vibe-Trading”概念强调自然语言驱动的交易研究流程。
- **是否适合借鉴**：适合作为研究原型参考。可借鉴其 MCP 工具接入方式与多 Agent 交易研究流程。
- **可能风险**：研究工具属性，策略有效性未经验证；回测可能存在过拟合；不应直接用于实盘。

### 3.4 virattt/ai-hedge-fund

- **解决什么问题**：模拟一个 AI 对冲基金团队，由多个 LLM Agent 扮演不同角色进行投资研究与决策。
- **为什么值得关注**：65k+ stars，是“AI Hedge Fund”概念的最早实践之一。Python 实现，MIT 许可。
- **技术栈/架构亮点**：多 Agent 角色模拟、投资决策流水线。其简洁的 Agent 角色定义方式适合快速原型验证。
- **是否适合借鉴**：适合作为多 Agent 投研流程的教学与原型参考。
- **可能风险**：研究/教育属性，策略未经验证；LLM 决策不可作为投资依据；近 30 天 push 时间较早，活跃度一般。

### 3.5 magnitudedev/magnitude

- **解决什么问题**：将模型分布在 GPU、RAM、SSD 上，让大模型能在普通 Mac/PC 上运行。
- **为什么值得关注**：24h 涨星 +1467，7 日 +3077，Rust 实现，Apache-2.0，涨星速度极快。
- **技术栈/架构亮点**：跨存储层级模型分片推理，支持 Apple Silicon、NVIDIA、AMD、Intel、纯 CPU。这种“分层推理”架构对金融领域本地化部署 LLM 有直接参考价值。
- **是否适合借鉴**：适合。可借鉴其分层推理思想，在本地量化研究环境中部署中等规模模型，降低 GPU 门槛。
- **可能风险**：项目较新，生态与稳定性待观察；性能声明需自行验证。

### 3.6 JustVugg/colibri

- **解决什么问题**：面向 MoE 模型的分层推理引擎，热专家放 GPU、温专家放 RAM、冷专家从 NVMe 流式加载。
- **为什么值得关注**：55k+ stars，C 语言实现，Apache-2.0，7 日涨星 +1288。
- **技术栈/架构亮点**：MoE 专家冷热分层、CUDA/Vulkan 支持、纯 C 实现。对金融领域需要本地运行大模型但硬件有限的场景有启发。
- **是否适合借鉴**：适合。可借鉴其 MoE 分层调度思路，优化本地推理资源分配。
- **可能风险**：底层推理引擎与金融业务无直接关系，需自行评估集成成本。

### 3.7 headroomlabs-ai/headroom

- **解决什么问题**：在 LLM 调用前压缩工具输出、日志、文件、RAG 分块，减少 token 消耗。
- **为什么值得关注**：81k+ stars，Python 实现，Apache-2.0，提供库、代理、MCP server 三种形态。
- **技术栈/架构亮点**：上下文工程、token 优化、代理模式。对金融 Agent 高频调用 LLM 的成本控制有直接价值。
- **是否适合借鉴**：非常适合。金融数据管道中大量 JSON/日志/行情数据在进入 LLM 前可先压缩，显著降低成本。
- **可能风险**：压缩可能损失关键信息，需在金融场景中谨慎验证。

### 3.8 shy3130/tick-stock-panel

- **解决什么问题**：自托管、零运维的 A 股“自建策略 + 监控 + 回测”量化工作台，LLM 驱动策略定制与个股分析。
- **为什么值得关注**：8.7k+ stars，Python 实现，MIT 许可，topic 覆盖 duckdb、polars、fastapi、react、backtesting。
- **技术栈/架构亮点**：DuckDB + Polars 的数据层、FastAPI 后端、React 前端、LLM 能力插件化。技术选型现代，适合作为 A 股量化工作台原型参考。
- **是否适合借鉴**：适合。可借鉴其“自托管 + 插件化 + LLM 驱动”的架构，构建内部研究工具。
- **可能风险**：A 股数据合规；回测结果需独立验证；项目规模较小，维护活跃度需观察。

### 3.9 openbq-org/OpenBB

- **解决什么问题**：面向分析师、量化与 AI Agent 的开放数据平台，统一接入股票、期权、加密、固定收益、宏观等数据。
- **为什么值得关注**：76k+ stars，Python 实现，是金融数据基础设施的重要开源项目。
- **技术栈/架构亮点**：统一数据接口、多资产覆盖、AI 集成。其“数据平台 + AI Agent”定位与当前趋势高度契合。
- **是否适合借鉴**：适合。可作为金融数据层的基础设施参考，避免重复造轮子。
- **可能风险**：数据源许可与合规需关注；项目 push 时间稍早，活跃度一般。

### 3.10 bex-co/beancount-io

- **解决什么问题**：面向人类与 AI Agent 的复式记账应用，纯文本记账，React Native + Expo 实现 iOS/Android 客户端。
- **为什么值得关注**：24h 涨星 +362，虽然总 star 仅 1275，但短期增速显著。TypeScript 实现，MIT 许可。
- **技术栈/架构亮点**：Beancount 纯文本记账 + GraphQL + React Native。其“AI Agent 可读写的记账格式”对金融数据工程有启发。
- **是否适合借鉴**：适合。可借鉴其纯文本金融数据建模思路，用于构建可审计、可版本化的交易记录系统。
- **可能风险**：项目较小，生态有限；需自行评估与现有财务系统的集成成本。

---

## 4. 趋势归纳

### 技术趋势
- **Agent Skill 标准化**：Claude Code / Codex / Cursor 的“技能包”成为新的分发单元，大量项目以 `*-skill` 形态出现。
- **本地推理引擎竞赛**：Rust、C、C++ 实现的高性能本地推理引擎集中涌现，GPU/RAM/SSD 分层推理、MoE 冷热分层成为关键技术路线。
- **Token 压缩与上下文工程**：在 LLM 调用前压缩上下文以降低成本，成为 Agent 基础设施的重要环节。
- **MCP 生态持续扩张**：远程 MCP 服务器、MCP 插件列表等项目保持高热度，MCP 正在成为 Agent 工具接入的事实标准。

### 产品趋势
- **从“完整应用”到“可插拔技能”**：产品形态从独立交易 bot 转向可组合的 Agent 技能包。
- **自托管与本地优先**：`open-design`、`locally-uncensored`、`linger`、`tick-stock-panel` 等项目强调本地优先、自托管、隐私保护。
- **协作式 Agent 工作台**：`open-design`、`gbrain`、`ruflo` 等项目探索多 Agent 协作与团队工作流。

### 量化/交易策略趋势
- **LLM 驱动的多智能体投研**：`TradingAgents`、`Vibe-Trading`、`ai-hedge-fund` 持续演进，多角色 Agent 协作成为主流范式。
- **A 股量化工作台**：`daily_stock_analysis`、`tick-stock-panel` 等中文项目活跃，DuckDB + Polars + FastAPI + React 成为常见技术栈。
- **Claude 交易技能包**：`day-trader-skill`、`claude-trading-skills` 将交易研究流程封装为可复用技能。

### AI Agent 与自动化交易结合趋势
- **研究自动化优先于执行自动化**：多数高星项目定位为“研究工具”而非“自动交易 bot”，风险标记以 `likely_research_tool` 为主。
- **MCP 成为交易数据接入标准**：`Vibe-Trading`、`awesome-remote-mcp-servers` 等项目显示 MCP 正在成为行情、新闻、交易数据的标准接入方式。
- **本地化部署降低门槛**：本地推理引擎的进步使中小团队在本地运行金融 LLM Agent 成为可能。

### 值得后续做原型验证的方向
- 基于 MCP 的金融数据接入层，统一行情、新闻、基本面数据。
- 基于 Agent Skill 的交易研究流程封装，支持 Claude Code / Codex 双平台。
- 基于 DuckDB + Polars 的本地量化回测工作台。
- 基于 token 压缩代理的金融 Agent 成本优化层。

---

## 5. 今日灵感清单

1. **MVP：金融研究 Agent Skill 包**  
   参考 `day-trader-skill` 和 `claude-trading-skills`，封装一个面向 A 股/美股的 Claude Code 技能包，包含行情扫描、新闻追踪、技术指标计算、回测复盘四个技能。

2. **MVP：本地金融数据管道 + LLM 分析工作台**  
   参考 `tick-stock-panel` 和 `daily_stock_analysis`，用 DuckDB + Polars + FastAPI 构建本地行情存储，接入 LLM 生成每日分析报告。

3. **调研：MCP 金融数据服务器生态**  
   调研 `awesome-remote-mcp-servers` 中与金融数据、行情、新闻相关的 MCP 服务器，评估哪些可直接用于内部 Agent。

4. **调研：本地推理引擎在量化研究中的可行性**  
   调研 `magnitude`、`colibri`、`kimi-k3-in-c` 的技术路线，评估在本地部署中等规模金融 LLM 的硬件门槛与性能。

5. **Demo：Token 压缩代理用于金融 Agent 成本优化**  
   参考 `headroom`，在金融数据管道中引入 LLM 前压缩层，测试 JSON 行情数据、研究报告、日志的 token 节省效果。

6. **Demo：多 Agent 投研流程复现**  
   用 Codex/Agent 复现 `TradingAgents` 或 `ai-hedge-fund` 的多角色投研流程，替换为内部数据源，验证研究自动化效果。

7. **原型：纯文本交易记录与复式记账**  
   参考 `beancount-io`，设计一套可版本化、可审计的纯文本交易记录格式，支持 AI Agent 读写。

8. **调研：Agent Skill 分发与治理机制**  
   调研 `agentic-awesome-skills`、`awesome-claude-code` 的 Skill 目录结构，设计内部 Skill 注册、版本管理、安全审计机制。

9. **原型：形式化验证用于交易策略代码**  
   参考 `100x-engineer-skill`，探索在交易策略代码生成流程中引入形式化验证，降低策略实现错误。

10. **Watchlist：OpenBB 数据平台集成评估**  
    评估 `OpenBB` 作为内部金融数据统一接入层的可行性，重点关注数据源许可与 AI Agent 集成能力。

---

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| TauricResearch/TradingAgents | 多智能体金融研究标杆，架构可借鉴，维护活跃 |
| HKUDS/Vibe-Trading | 学术背景的交易 Agent 框架，MCP 集成值得关注 |
| ZhuLinsen/daily_stock_analysis | A 股 LLM 分析工作台代表，中文生态活跃 |
| shy3130/tick-stock-panel | 现代技术栈的 A 股量化工作台，DuckDB+Polars 架构值得跟踪 |
| openbq-org/OpenBB | 金融数据基础设施，AI Agent 集成方向明确 |
| magnitudedev/magnitude | 本地推理引擎新星，涨星极快，架构有参考价值 |
| headroomlabs-ai/headroom | Token 压缩代理，金融 Agent 成本优化直接相关 |
| virattt/ai-hedge-fund | AI 对冲基金概念原型，适合教学与快速验证 |
| Jakeschincariol/day-trader-skill | 交易研究 Skill 化代表，产品形态值得跟踪 |
| tradermonty/claude-trading-skills | Claude 交易技能包，与 day-trader-skill 互补 |
| bex-co/beancount-io | 纯文本复式记账 + AI Agent 可读写，金融数据建模新思路 |
| Mathieu2301/TickWire | TypeScript 市场数据与回测工具包，前端量化栈参考 |

---

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

---

## 8. 数据质量说明

- **1 日基线**：存在，`baseline_1d` 为 `2026-12-06.json`，与 `current_snapshot` 日期 `2026-12-07` 匹配，1 日涨星数据可用。
- **7 日基线**：存在，`baseline_7d` 为 `2026-11-29.json`，与当前快照间隔 8 天，略超出 7 日窗口但仍在可接受范围。部分项目（如 `TickWire`、`tela`、`linger`）的 `star_delta_7d` 为 `null`，可能因项目创建时间晚于 7 日基线或基线数据缺失。
- **30 日基线**：所有项目的 `star_delta_30d` 均为 `null`，本次报告无法提供 30 日涨星数据。
- **采集失败**：未发现明确采集失败标记，但部分项目 7 日涨星缺失，需注意。
- **样本偏差**：本次候选集存在显著关键词误命中问题。大量 `awesome-*` 列表类项目（如 `awesome-go`、`awesome-python`、`awesome-mac`、`awesome-vue`、`cs-video-courses` 等）因 README 或描述中偶然包含“trading bot”“quant”“volatility”等关键词而被纳入，实际与金融/量化/交易无直接关系。设计类项目（`awesome-design-md`、`ui-ux-pro-max-skill`、`logo-design-skill`）同样属于误命中。真正与金融/量化/交易直接相关的项目约占候选集的 30%–40%。分析时应重点参考 `category_guess` 与 `topics` 字段，而非仅依赖 `matched_queries`。
