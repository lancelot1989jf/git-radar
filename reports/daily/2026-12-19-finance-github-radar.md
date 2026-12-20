# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-19

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent 技能化与设计系统工程化**：以 `ui-ux-pro-max-skill`、`awesome-design-md`、`agentic-awesome-skills` 为代表，AI coding agent 正在从“通用代码生成”走向“可复用技能包 + 设计规范注入”的工程化阶段。
  2. **本地化/边缘化大模型推理引擎**：`magnitude`、`colibri`、`project-maya`、`ds4` 等项目集中出现，核心思路是把大模型分层调度到 GPU/RAM/SSD，让普通硬件也能跑前沿模型，对量化研究中的本地数据隐私和低成本推理有直接借鉴意义。
  3. **金融数据 API 化与 AI Agent 原生接入**：`Hithink-Tech-Org/Financial-API` 明确面向 AI Agent、MCP、CLI 提供 A 股数据服务，`Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 则继续推动多 Agent 金融研究框架。

- **是否出现新趋势**：出现。今日候选项目明显向“AI Agent 技能包/插件生态”和“本地模型推理引擎”集中，纯交易 bot 项目占比下降，说明热点正在从“直接交易执行”转向“Agent 能力基础设施”和“研究/分析工作流”。

- **是否出现值得复刻/参考的工程架构**：是。`magnitude` 和 `colibri` 的“GPU/RAM/SSD 分层推理”架构、`Hithink-Tech-Org/Financial-API` 的“API + MCP + CLI + Python”多入口数据服务架构、`Vibe-Trading` 的多 Agent 交易研究框架，都具备较高工程参考价值。

- **是否有明显骗局、过度营销或高风险项目**：本次候选项目中未发现明显骗局。但需注意：`all-uncensored-ai`、`locally-uncensored` 等“uncensored”类项目存在合规与内容安全风险；`day-trader-skill` 等日内交易技能包存在策略过拟合和误导性营销风险；多个项目因描述含“trading bot”“crypto”等关键词被自动标记为中风险，但实际内容可能只是 awesome list，需人工甄别。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | nextlevelbuilder/ui-ux-pro-max-skill | 165770 | +347 | +2582 | Python | AI 技能/UI 设计 | 面向多平台的 UI/UX 设计智能技能包 | 高：Agent 技能工程化 | 低 |
| 2 | VoltAgent/awesome-design-md | 142961 | +394 | +3017 | 无 | 设计系统/AI 编码 | 品牌设计系统 DESIGN.md 文件集合 | 高：设计规范注入 Agent | 中 |
| 3 | magnitudedev/magnitude | 23034 | +588 | +4294 | Rust | 推理引擎/量化研究 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：分层推理架构 | 低 |
| 4 | cursor/plugins | 26467 | +211 | +2575 | TypeScript | 插件规范/回测 | Cursor 插件规范与官方插件 | 中：Agent 插件生态 | 低 |
| 5 | awesome-selfhosted/awesome-selfhosted | 347892 | +322 | +2077 | 无 | 自托管列表 | 可自托管的免费网络服务列表 | 中：自托管基础设施 | 中 |
| 6 | 51bodila/all-uncensored-ai | 8161 | +172 | +2091 | Python | 本地 AI/量化研究 | 一键部署本地离线无审查 AI | 中：本地模型部署 | 低 |
| 7 | elementalsouls/Claude-BugHunter | 39751 | +221 | +1726 | Python | 安全/红队 | Claude Code 漏洞挖掘技能包 | 中：安全测试自动化 | 低 |
| 8 | Hithink-Tech-Org/Financial-API | 7197 | +110 | +1795 | HTML | 金融数据/量化 | 同花顺 A 股金融数据 API/MCP/CLI | 高：金融数据 Agent 化 | 低 |
| 9 | vinta/awesome-python | 341144 | +224 | +1310 | Python | Python 资源列表 | Python 工具精选列表 | 低：资源索引 | 低 |
| 10 | PurpleDoubleD/locally-uncensored | 9929 | +78 | +1564 | TypeScript | 本地 AI 工作室 | 桌面端本地 AI 一体化应用 | 中：本地 Agent 工作台 | 低 |
| 11 | avelino/awesome-go | 200595 | +233 | +1259 | Go | Go 资源列表 | Go 框架与库精选列表 | 低：资源索引 | 中 |
| 12 | shiyu-coder/Kronos | 50317 | +137 | +1405 | Python | 金融基础模型 | 金融市场语言基础模型 | 高：金融 LLM 研究 | 低 |
| 13 | 0x4m4/hexstrike-ai | 15845 | +519 | +1409 | Python | AI 安全/MCP | AI Agent 驱动的 150+ 安全工具 MCP | 中：Agent 工具编排 | 低 |
| 14 | codecrafters-io/build-your-own-x | 570077 | +134 | +1062 | Markdown | 编程教程 | 从零复刻技术的教程合集 | 低：学习资源 | 中 |
| 15 | JustVugg/colibri | 57238 | +96 | +1057 | C | 推理引擎 | MoE 模型分层推理引擎 | 高：MoE 推理优化 | 低 |
| 16 | public-apis/public-apis | 505554 | +127 | +936 | Python | API 列表 | 免费公共 API 合集 | 低：数据源索引 | 中 |
| 17 | sickn33/agentic-awesome-skills | 52267 | +498 | +833 | Python | Agent 技能库 | 3823+ 可复用 AI Agent 技能 | 高：Agent 技能生态 | 低 |
| 18 | CopilotKit/OpenBot | 16515 | +123 | +838 | TypeScript | AI Bot 框架 | 开源可自托管 AI Bot 替代方案 | 高：Agent 治理框架 | 中 |
| 19 | HKUDS/Vibe-Trading | 40813 | +546 | +798 | Python | AI 交易/多 Agent | 个人交易 Agent 框架 | 高：多 Agent 交易研究 | 低 |
| 20 | nexu-io/open-design | 112836 | +91 | +726 | TypeScript | AI 设计工作台 | 协作式 AI 设计 Agent 工作区 | 中：协作 Agent 架构 | 低 |
| 21 | ripienaar/free-for-dev | 146080 | +147 | +627 | HTML | 免费资源 | 开发者免费 SaaS/PaaS 列表 | 低：资源索引 | 低 |
| 22 | TauricResearch/TradingAgents | 126819 | +106 | +597 | TypeScript | AI 交易/多 Agent | 面向 Agentic 金融研究的框架 | 高：多 Agent 金融研究 | 低 |
| 23 | Jakeschincariol/day-trader-skill | 12693 | +115 | +743 | Python | 日内交易/技能包 | 11 个 Claude 日内交易技能 | 中：交易研究工作流 | 低 |
| 24 | GoogleChrome/modern-web-guidance | 31219 | +69 | +749 | 无 | Web 最佳实践 | 编码 Agent 的 Web 最佳实践指南 | 中：Agent 知识注入 | 低 |
| 25 | sfumato-ai/tela | 2598 | +110 | +645 | C++ | 推理引擎 | MiniMax-H3 裸机推理引擎 | 中：高性能推理 | 低 |
| 26 | punkpeye/awesome-remote-mcp-servers | 6210 | +77 | +604 | 无 | MCP 列表 | 远程 MCP 服务器合集 | 中：MCP 生态 | 中 |
| 27 | ruvnet/ruflo | 84776 | +74 | +560 | TypeScript | Agent 编排 | 多智能体集群编排框架 | 高：Agent 编排架构 | 低 |
| 28 | ZhuLinsen/daily_stock_analysis | 77664 | +97 | +390 | Python | 股票分析/LLM | LLM 驱动多市场股票分析系统 | 高：LLM 股票分析 | 低 |
| 29 | jaywcjlove/awesome-mac | 121344 | +64 | +466 | Swift | macOS 软件列表 | macOS 高质量软件合集 | 低：资源索引 | 低 |
| 30 | nidhinjs/prompt-master | 17251 | +139 | +371 | 无 | 提示词工程 | 精准提示词生成技能 | 中：提示词工程 | 低 |
| 31 | antirez/ds4 | 24902 | +170 | +312 | C | 推理引擎 | DeepSeek 4 本地推理引擎 | 中：本地推理 | 低 |
| 32 | hesreallyhim/awesome-claude-code | 60384 | +56 | +431 | Python | Claude Code 资源 | Claude Code 精选资源列表 | 低：资源索引 | 低 |
| 33 | kaankiziltug/logo-design-skill | 9678 | +61 | +452 | HTML | 设计技能 | Logo 设计 AI 技能包 | 低：设计技能 | 低 |
| 34 | openbq-org/OpenBB | 76617 | +83 | +295 | Python | 金融数据平台 | 面向分析师和 AI Agent 的开放数据平台 | 高：金融数据平台 | 中 |
| 35 | headroomlabs-ai/headroom | 82343 | +53 | +334 | Python | Token 压缩 | LLM 上下文压缩工具 | 高：上下文工程 | 低 |
| 36 | awesome-dsh-plugin/awesome-dsh-plugin | 26910 | +46 | +308 | JavaScript | 插件列表 | DeepSeek Harness 插件精选 | 低：插件生态 | 低 |
| 37 | mw00/project-maya | 4280 | +49 | +376 | C++ | 推理引擎 | 多模型本地 GPU 推理引擎 | 中：本地多模型推理 | 低 |
| 38 | shy3130/tick-stock-panel | 9197 | +68 | +246 | Python | A 股量化工作台 | 自托管 A 股策略+监控+回测引擎 | 高：量化工作台 | 低 |
| 39 | rust-unofficial/awesome-rust | 61679 | +41 | +323 | Rust | Rust 资源列表 | Rust 代码与资源精选 | 低：资源索引 | 中 |
| 40 | HKUDS/Game-Anything | 8583 | +169 | 无 | JavaScript | 游戏学习/RL | 玩游戏学任何东西的 Agent | 中：RL 环境 | 低 |
| 41 | nexu-io/opentv | 1649 | +144 | 无 | TypeScript | AI 视频生成 | 开源短剧/动态漫画生成工作流 | 低：内容生成 | 低 |
| 42 | punkpeye/awesome-mcp-servers | 99379 | +14 | +252 | 无 | MCP 列表 | MCP 服务器合集 | 中：MCP 生态 | 低 |
| 43 | awesomedata/awesome-public-datasets | 81088 | +27 | +200 | 无 | 数据集列表 | 高质量开放数据集列表 | 低：数据源索引 | 中 |
| 44 | fffaraz/awesome-cpp | 75004 | +33 | +96 | 无 | C++ 资源列表 | C/C++ 框架与库精选 | 低：资源索引 | 低 |
| 45 | code-yeongyu/oh-my-openagent | 71605 | +23 | +99 | TypeScript | Agent 编排 | 图工程 Agent 编排工具 | 中：Agent 编排 | 低 |
| 46 | virattt/ai-hedge-fund | 65187 | +23 | +86 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多 Agent 投研 | 低 |
| 47 | Developer-Y/cs-video-courses | 85213 | +5 | +47 | 无 | 课程列表 | 计算机科学视频课程列表 | 低：学习资源 | 中 |
| 48 | josephmisiti/awesome-machine-learning | 75029 | +3 | +19 | Python | ML 资源列表 | 机器学习框架与库精选 | 低：资源索引 | 低 |
| 49 | vuejs/awesome-vue | 73419 | +2 | -13 | 无 | Vue 资源列表 | Vue.js 相关资源精选 | 低：资源索引 | 低 |

## 3. 重点项目深度分析

### 3.1 Hithink-Tech-Org/Financial-API
- **解决什么问题**：为 A 股量化研究、AI Agent 和应用开发提供统一的金融数据访问层，覆盖实时行情、历史行情、财务报表、指数、板块、涨停等数据。
- **为什么值得关注**：7 日涨星 +1795，是本次候选中少有的“官方背景 + 明确面向 AI Agent”的金融数据服务。同花顺作为 A 股数据头部供应商，其官方开源 API 对国内量化生态有实际意义。
- **技术栈/架构亮点**：多入口设计——API、MCP、CLI、Python 包、npm 包，并集成 DuckDB，说明其架构考虑了“数据获取 + 本地分析”一体化。MCP 入口使其能直接被 Claude、Codex 等 Agent 调用。
- **是否适合借鉴**：非常适合。其“同一数据服务多协议暴露”的模式，可作为企业级金融数据中台或 Agent 数据接入层的参考架构。
- **可能风险**：数据合规与授权边界需确认；HTML 作为主语言可能意味着文档/前端占比较高，核心数据能力需进一步验证；依赖同花顺数据源，存在供应商锁定风险。

### 3.2 HKUDS/Vibe-Trading
- **解决什么问题**：构建“个人交易 Agent”，将 LLM、多 Agent 协作、MCP 与算法交易、回测、组合优化结合。
- **为什么值得关注**：24h 涨星 +546，7d +798，来自 HKUDS（香港大学数据科学实验室），具备学术背景。项目名“Vibe-Trading”直接呼应“vibe coding”趋势，代表“用自然语言驱动交易研究”的产品化方向。
- **技术栈/架构亮点**：Python + LLM + MCP + multi-agent。从 topics 看，覆盖 algorithmic-trading、backtesting、quantitative-finance，说明其试图打通“研究-回测-交易”全链路。
- **是否适合借鉴**：适合作为“多 Agent 投研框架”的原型参考，尤其是 Agent 角色分工、MCP 工具接入、回测集成方式。
- **可能风险**：策略过拟合、回测幸存者偏差；“Vibe-Trading”概念容易被误读为“无脑 AI 交易”；学术项目维护活跃度和生产可用性需谨慎评估。

### 3.3 TauricResearch/TradingAgents
- **解决什么问题**：面向“Agentic Finance Research”的多 Agent 金融研究框架，将投资分析拆分为多个协作 Agent。
- **为什么值得关注**：stars 126819，7d +597，是金融多 Agent 领域的成熟参考项目。TypeScript 实现，说明其偏向应用层/前端可交互的研究工作流。
- **技术栈/架构亮点**：TypeScript + LLM + multiagent。与 Python 系量化项目不同，其选择 TS 可能更侧重研究过程的交互式展示和 Agent 编排。
- **是否适合借鉴**：适合借鉴其“多 Agent 角色化投研”的产品设计，尤其是如何把分析师、交易员、风控等角色抽象为 Agent。
- **可能风险**：研究工具属性强，不应直接用于实盘；多 Agent 的决策一致性和风控约束需要额外设计。

### 3.4 magnitudedev/magnitude
- **解决什么问题**：让大模型在普通 Mac/PC 上运行，通过把模型分层调度到 GPU、RAM、SSD，降低本地推理门槛。
- **为什么值得关注**：24h +588，7d +4294，是今日涨星最猛的项目之一。Rust 实现，Apache-2.0 协议，工程化程度较高。
- **技术栈/架构亮点**：Rust 编写，跨 Apple Silicon、NVIDIA、AMD、Intel、CPU。核心是“分层推理”——热参数放 GPU，温参数放 RAM，冷参数从 SSD 流式加载。
- **是否适合借鉴**：对量化研究中的本地数据隐私、离线模型推理、低成本研究环境有直接价值。其分层调度思路也可迁移到金融数据缓存、因子计算等场景。
- **可能风险**：项目较新，生态和稳定性待观察；性能指标需自行验证。

### 3.5 JustVugg/colibri
- **解决什么问题**：面向 MoE（Mixture-of-Experts）前沿模型的分层推理引擎，热专家放 GPU，温专家放 RAM，冷专家从 NVMe 流式加载。
- **为什么值得关注**：stars 57238，7d +1057。C 语言编写，Apache-2.0，强调“用你已有的硬件跑前沿模型”。
- **技术栈/架构亮点**：C 实现，CUDA/Vulkan 支持，针对 MoE 模型的专家分层调度。相比 magnitude 的通用分层，colibri 更聚焦 MoE 架构特性。
- **是否适合借鉴**：MoE 分层推理思路对金融领域的大模型部署有参考价值，尤其是需要在本地跑大模型做研报分析、舆情分析时。
- **可能风险**：C 语言项目维护门槛高；硬件兼容性和模型支持范围需验证。

### 3.6 shiyu-coder/Kronos
- **解决什么问题**：构建“金融市场语言基础模型”，即专门针对金融领域训练的 Foundation Model。
- **为什么值得关注**：stars 50317，7d +1405。金融垂直领域基础模型是当前 AI+金融的重要研究方向。
- **技术栈/架构亮点**：Python + MIT。项目描述极简，技术细节需深入 README 才能确认，但“Foundation Model for the Language of Financial Markets”的定位清晰。
- **是否适合借鉴**：适合作为“金融垂直 LLM”的研究方向参考，尤其是金融语料构建、领域微调、评估方法。
- **可能风险**：金融基础模型的评估标准不成熟；可能存在数据泄露、前视偏差等研究风险；项目 push 时间较早（2026-04），活跃度需关注。

### 3.7 virattt/ai-hedge-fund
- **解决什么问题**：模拟一个“AI 对冲基金团队”，用多个 AI Agent 扮演不同投研角色。
- **为什么值得关注**：stars 65187，是 AI 多 Agent 投研的经典开源项目，长期保持关注度。
- **技术栈/架构亮点**：Python + 多 Agent 角色化设计。虽然本次涨星不高（7d +86），但其架构思路已被大量项目借鉴。
- **是否适合借鉴**：适合作为“多 Agent 投研团队”的教学原型和架构起点。
- **可能风险**：明确是研究/模拟工具，不可直接实盘；策略表现不代表真实收益。

### 3.8 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板和自动推送。
- **为什么值得关注**：stars 77664，forks 60169，是国内 A 股/港股/美股/台股分析的热门项目。支持零成本定时运行。
- **技术栈/架构亮点**：Python + Electron + LLM + MCP。桌面应用形态 + 定时任务 + 多市场数据源，产品化程度较高。
- **是否适合借鉴**：适合借鉴其“数据聚合 + LLM 分析 + 决策看板 + 自动推送”的闭环设计，尤其是零成本定时运行的产品思路。
- **可能风险**：数据源稳定性；分析结果不可作为投资依据；自动推送可能放大情绪化决策。

### 3.9 shy3130/tick-stock-panel
- **解决什么问题**：自托管、零运维的 A 股“自建策略 + 监控 + 回测”量化工作台，支持 LLM 驱动策略定制和个股分析。
- **为什么值得关注**：7d +246，定位清晰，技术栈现代（DuckDB、Polars、FastAPI、React）。
- **技术栈/架构亮点**：Python + DuckDB + Polars + FastAPI + React + LLM。插件化能力扩展设计，支持第三方数据源接入。
- **是否适合借鉴**：适合作为“本地量化工作台”的架构参考，尤其是 DuckDB+Polars 的轻量数据处理组合、插件化扩展机制。
- **可能风险**：回测质量需自行验证；自托管项目的数据合规和策略有效性风险。

### 3.10 CopilotKit/OpenBot
- **解决什么问题**：开源、可自托管的 AI Bot 替代方案，强调“任何 Agent、任何模型、任何工具”的接入能力。
- **为什么值得关注**：7d +838，TypeScript 实现，CopilotKit 团队出品，具备一定生态背书。
- **技术栈/架构亮点**：TypeScript + MCP + ag-ui + generative-ui + agent-governance。其“agent-governance”标签值得关注，说明项目在 Agent 治理层面有设计。
- **是否适合借鉴**：适合借鉴其“Agent 治理”和“多模型/多工具接入”的框架设计，尤其是企业级 Agent 编排场景。
- **可能风险**：项目较新，open_issues 432，生态成熟度待观察；与金融交易结合需额外风控设计。

## 4. 趋势归纳

### 技术趋势
- **本地/边缘推理引擎爆发**：`magnitude`、`colibri`、`ds4`、`project-maya`、`tela` 等多个项目集中出现，核心思路都是“分层调度 + 消费级硬件跑大模型”。Rust、C、C++ 等系统级语言成为主流实现选择。
- **MCP 成为 Agent 工具接入事实标准**：大量项目（Financial-API、Vibe-Trading、hexstrike-ai、OpenBot、ruflo 等）都集成了 MCP，MCP 生态列表项目（awesome-mcp-servers、awesome-remote-mcp-servers）也保持高关注度。
- **Agent 技能包工程化**：从“写 prompt”进化到“打包可复用技能”，出现专门的技能库（agentic-awesome-skills）、技能规范（cursor/plugins）和设计规范注入（awesome-design-md）。

### 产品趋势
- **从“交易 bot”转向“研究/分析 Agent”**：纯交易执行类项目减少，更多项目聚焦投研分析、决策看板、数据服务。
- **金融数据服务 Agent 化**：数据服务开始原生提供 MCP/CLI/API 多入口，直接面向 AI Agent 设计。
- **本地优先与隐私优先**：多个项目强调 local-first、offline、privacy，反映用户对数据主权和成本的关注。

### 量化/交易策略趋势
- **多 Agent 投研框架成为主流范式**：Vibe-Trading、TradingAgents、ai-hedge-fund 都采用多 Agent 角色化设计。
- **LLM 与回测/组合优化结合**：项目开始把 LLM 能力嵌入策略定制、个股分析、复盘环节，而非直接生成交易信号。
- **金融垂直基础模型探索**：Kronos 代表“金融语言基础模型”方向，值得长期跟踪。

### AI Agent 与自动化交易结合趋势
- **Agent 治理与安全边界意识增强**：OpenBot 的 agent-governance、Claude-BugHunter 的安全测试技能，说明 Agent 自动化场景开始重视治理和安全。
- **上下文工程成为瓶颈突破点**：headroom 等项目专注 token 压缩，说明 Agent 处理大量金融数据时的上下文成本是现实痛点。

### 值得后续做原型验证的方向
- 金融数据 MCP Server + 本地 DuckDB 分析工作流
- 多 Agent 投研框架的“角色化 + 风控约束”设计
- 本地分层推理引擎在金融舆情/研报分析中的应用
- Agent 技能包在量化研究中的标准化封装

## 5. 今日灵感清单

1. **MVP：金融数据 MCP 网关**：参考 `Hithink-Tech-Org/Financial-API`，做一个统一 MCP Server，把多个金融数据源（行情、财报、新闻）封装为标准化 MCP 工具，供 Claude/Codex 调用，本地用 DuckDB 缓存。
2. **MVP：多 Agent 投研复盘工作流**：参考 `Vibe-Trading` 和 `TradingAgents`，用 Codex/Claude 搭建“分析师 Agent + 风控 Agent + 复盘 Agent”的每日投研流水线，输出结构化 Markdown 报告。
3. **调研：本地分层推理引擎在金融场景的可行性**：深入研究 `magnitude` 和 `colibri` 的 GPU/RAM/SSD 分层调度机制，评估能否用于本地跑金融垂直模型做舆情分析。
4. **Demo：Agent 技能包标准化**：参考 `agentic-awesome-skills` 和 `cursor/plugins`，把常用的量化研究流程（数据获取、因子计算、回测、报告生成）封装为可复用 Agent 技能包。
5. **原型：Token 压缩在金融数据管道中的应用**：参考 `headroom`，验证在向 LLM 投喂大量行情/财报数据时，token 压缩能否显著降低成本并保持分析质量。
6. **调研：金融垂直基础模型**：跟踪 `Kronos`，调研金融领域 Foundation Model 的训练数据构建、评估方法和潜在应用场景。
7. **MVP：本地量化工作台**：参考 `tick-stock-panel`，用 DuckDB + Polars + FastAPI 搭建轻量级本地回测和监控工作台，支持插件化数据源。
8. **Demo：Agent 治理框架**：参考 `OpenBot` 的 agent-governance 设计，为多 Agent 交易研究系统加入权限控制、操作审计和风控约束层。
9. **Watchlist：MCP 生态**：持续跟踪 `awesome-mcp-servers` 和 `awesome-remote-mcp-servers`，关注金融领域 MCP Server 的新增和演化。
10. **原型：设计规范注入 Agent**：参考 `awesome-design-md`，为金融数据看板/交易终端建立 DESIGN.md 规范，让 Agent 生成符合品牌规范的 UI。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| Hithink-Tech-Org/Financial-API | 官方 A 股数据服务，MCP 原生支持，对国内量化 Agent 开发有直接价值 |
| HKUDS/Vibe-Trading | 学术背景的多 Agent 交易研究框架，代表“vibe trading”产品化方向 |
| magnitudedev/magnitude | 分层推理架构创新，涨星迅猛，值得跟踪其工程演进 |
| JustVugg/colibri | MoE 分层推理的 C 实现，技术独特性强 |
| shiyu-coder/Kronos | 金融垂直基础模型，长期研究方向 |
| TauricResearch/TradingAgents | 成熟的多 Agent 金融研究框架，适合作为架构参考 |
| CopilotKit/OpenBot | Agent 治理 + 多模型接入框架，企业级 Agent 编排参考 |
| shy3130/tick-stock-panel | 本地量化工作台，技术栈现代，插件化设计 |
| sickn33/agentic-awesome-skills | Agent 技能生态的集大成者，观察技能标准化趋势 |
| headroomlabs-ai/headroom | 上下文压缩是 Agent 处理金融大数据的现实瓶颈 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **基线数据**：本次报告使用了 `baseline_1d: 2026-12-18.json` 和 `baseline_7d: 2026-12-12.json`，1 日和 7 日涨星数据基本完整。
- **缺失情况**：部分项目（如 `Game-Anything`、`opentv`）的 `star_delta_7d` 为 null，说明 7 日基线中不存在这些项目（可能为近期新建项目），7 日涨星数据缺失。所有项目的 `star_delta_30d` 均为 null，30 日涨星数据完全缺失。
- **采集失败**：未发现明确采集失败标记，但 `star_delta_7d` 为 null 的项目需注意数据不完整。
- **样本偏差**：候选项目通过关键词匹配（fintech、quant、trading bot、backtesting、crypto trading 等）筛选，导致大量 awesome list、通用 AI 工具、设计工具因 README 或描述中偶然包含关键词而被纳入，与金融/量化/交易的真实相关性参差不齐。报告中的分类和风险标记基于自动猜测，需人工复核。部分项目（如 `ui-ux-pro-max-skill`、`awesome-design-md`）虽涨星极高，但与金融交易直接相关性较低，其灵感价值主要体现在 AI Agent 工程化层面。
