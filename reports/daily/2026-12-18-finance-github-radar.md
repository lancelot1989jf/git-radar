# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-18

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent 技能与设计系统工程化**：以 `awesome-design-md`、`ui-ux-pro-max-skill` 为代表，将设计规范、UI/UX 智能打包为可被 Claude Code、Codex、Cursor 等编码代理直接消费的“技能包”，涨星极快。
  2. **本地化/离线 AI 推理引擎**：`magnitude`、`colibri`、`project-maya`、`ds4` 等项目聚焦在消费级硬件上运行大模型，强调 GPU/RAM/SSD 分层推理、低 VRAM 门槛和隐私。
  3. **金融数据服务与 AI Agent 结合**：`Financial-API`（同花顺 A 股数据）和 `daily_stock_analysis` 显示，面向 AI Agent、MCP、CLI 的金融数据接口正在成为量化研究的基础设施新形态。

- **是否出现新趋势**：出现明显趋势。候选集中大量项目并非传统交易机器人，而是 **AI Agent 技能包、设计系统、本地推理引擎、MCP 服务器目录**。这说明“AI 编码代理 + 可复用技能/工具”正在成为金融科技和量化研究的上游基础设施热点。

- **是否出现值得复刻/参考的工程架构**：是。`magnitude` 和 `colibri` 的 GPU/RAM/SSD 分层推理架构值得关注；`Financial-API` 的 API + MCP + CLI + Python 多形态数据服务设计值得复刻；`OpenBot` 的“任意 Agent、任意模型、任意工具”可插拔架构对构建企业级 Agent 框架有参考价值。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中未发现明显骗局项目。但需注意：
  - `all-uncensored-ai`、`locally-uncensored` 等“uncensored”项目存在合规与内容安全风险。
  - `day-trader-skill`、`Vibe-Trading`、`quant-trading-math` 等交易相关项目带有营销化描述，不能将 star 或宣传语视为策略有效性证据。
  - `OpenBar` 涉及 crypto、futures、杠杆/网格相关标记，风险等级为中，需谨慎对待。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 142567 | +428 | +3090 | 无 | 设计系统/AI 技能 | 收集 DESIGN.md 文件，供编码代理生成匹配 UI | 高：设计系统可被 Agent 直接消费 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 165423 | +356 | +2568 | Python | AI 技能/UI 设计 | 为多平台 UI/UX 提供设计智能的 AI 技能 | 高：UI/UX 技能包工程化 | 低 |
| 3 | magnitudedev/magnitude | 22446 | +564 | +4341 | Rust | 本地推理引擎 | 将模型分布到 GPU/RAM/SSD，在普通设备运行 | 高：分层推理架构 | 低 |
| 4 | cursor/plugins | 26256 | +217 | +2707 | TypeScript | 插件规范 | Cursor 插件规范与官方插件 | 中：插件生态设计 | 低 |
| 5 | 51bodila/all-uncensored-ai | 7989 | +413 | +2461 | Python | 本地 AI/CLI | 一键部署本地离线未审查 AI | 中：本地模型部署自动化 | 低 |
| 6 | awesome-selfhosted/awesome-selfhosted | 347570 | +309 | +2039 | 无 | 自托管目录 | 可自托管的免费网络服务列表 | 中：自托管基础设施参考 | 中 |
| 7 | Hithink-Tech-Org/Financial-API | 7087 | +174 | +2108 | HTML | 金融数据/AI Agent | 同花顺 A 股数据服务，支持 API/MCP/CLI | 高：金融数据 MCP 化 | 低 |
| 8 | elementalsouls/Claude-BugHunter | 39530 | +246 | +1778 | Python | 安全/红队技能 | Claude Code 漏洞挖掘与红队技能包 | 中：安全 Agent 技能 | 低 |
| 9 | PurpleDoubleD/locally-uncensored | 9851 | +56 | +1753 | TypeScript | 本地 AI 工作室 | 桌面端本地 AI 聊天/图像/视频/编码代理 | 中：本地 AI 一体化 | 低 |
| 10 | vinta/awesome-python | 340920 | +169 | +1309 | Python | Python 资源目录 | Python 工具精选列表 | 低：通用资源 | 低 |
| 11 | avelino/awesome-go | 200362 | +188 | +1216 | Go | Go 资源目录 | Go 框架与库精选列表 | 低：通用资源 | 中 |
| 12 | JustVugg/colibri | 57142 | +127 | +1118 | C | 本地推理引擎 | MoE 模型分层推理引擎 | 高：MoE 分层推理 | 低 |
| 13 | codecrafters-io/build-your-own-x | 569943 | +139 | +1088 | Markdown | 教程 | 从零复刻技术的教程集合 | 中：系统学习 | 中 |
| 14 | shiyu-coder/Kronos | 50180 | +130 | +1334 | Python | 金融基础模型 | 金融市场语言基础模型 | 高：金融 LLM 研究 | 低 |
| 15 | public-apis/public-apis | 505427 | +89 | +966 | Python | API 目录 | 免费 API 集合 | 中：数据源发现 | 中 |
| 16 | CopilotKit/OpenBot | 16392 | +348 | +1024 | TypeScript | AI Agent 框架 | 开源可自托管 AI Bot 替代方案 | 高：可插拔 Agent 架构 | 中 |
| 17 | nexu-io/open-design | 112745 | +103 | +713 | TypeScript | 协作设计 Agent | 本地优先的协作式 AI 设计工作区 | 中：协作 Agent 工作区 | 低 |
| 18 | 0x4m4/hexstrike-ai | 15326 | +563 | +929 | Python | 安全 MCP | 让 AI Agent 运行 150+ 安全工具的 MCP | 中：安全工具 MCP 化 | 低 |
| 19 | GoogleChrome/modern-web-guidance | 31150 | +77 | +803 | 无 | Web 最佳实践 | 让编码代理保持最新 Web 实践 | 中：Agent 知识更新 | 低 |
| 20 | TauricResearch/TradingAgents | 126713 | +98 | +560 | TypeScript | 多 Agent 金融研究 | 面向 Agentic 金融研究的多 Agent 框架 | 高：金融多 Agent 架构 | 低 |
| 21 | Jakeschincariol/day-trader-skill | 12578 | +122 | +720 | Python | 交易技能包 | 11 个 Claude 日内交易技能 | 中：交易流程 Agent 化 | 低 |
| 22 | sfumato-ai/tela | 2488 | +134 | +624 | C++ | 推理引擎 | MiniMax-H3 裸机 CUDA 推理引擎 | 中：高性能推理 | 低 |
| 23 | punkpeye/awesome-remote-mcp-servers | 6133 | +87 | +613 | 无 | MCP 目录 | 远程 MCP 服务器集合 | 中：MCP 生态 | 中 |
| 24 | ripienaar/free-for-dev | 145933 | +68 | +570 | HTML | 免费资源 | SaaS/PaaS/IaaS 免费层列表 | 低：资源发现 | 低 |
| 25 | ruvnet/ruflo | 84702 | +69 | +551 | TypeScript | Agent 编排 | 多智能体 swarm 编排框架 | 高：多 Agent 编排 | 低 |
| 26 | jaywcjlove/awesome-mac | 121280 | +80 | +467 | Swift | macOS 软件目录 | macOS 软件精选 | 低：通用资源 | 低 |
| 27 | lukasz-madon/awesome-remote-job | 56351 | +107 | +580 | 无 | 远程工作资源 | 远程工作资源列表 | 低：通用资源 | 低 |
| 28 | sickn33/agentic-awesome-skills | 51769 | +87 | +379 | Python | Agent 技能库 | 3823+ 可复用 AI Agent 技能 | 高：技能目录与选择机制 | 低 |
| 29 | hesreallyhim/awesome-claude-code | 60328 | +73 | +424 | Python | Claude Code 资源 | Claude Code 技能与工具精选 | 中：Agent 工具生态 | 低 |
| 30 | ZhuLinsen/daily_stock_analysis | 77567 | +61 | +344 | Python | 股票分析/LLM | LLM 驱动多市场股票分析系统 | 高：LLM 股票分析流水线 | 低 |
| 31 | openbq-org/OpenBB | 76534 | +91 | +234 | Python | 开放数据平台 | 面向分析师、量化与 AI Agent 的数据平台 | 高：金融数据平台 | 中 |
| 32 | nidhinjs/prompt-master | 17112 | +92 | +270 | 无 | 提示词技能 | 为任意 AI 工具生成准确提示词的技能 | 中：提示词工程 | 低 |
| 33 | kaankiziltug/logo-design-skill | 9617 | +55 | +443 | HTML | 设计技能 | Logo 设计 AI 技能 | 低：设计技能 | 低 |
| 34 | HKUDS/Vibe-Trading | 40267 | +65 | +288 | Python | AI 交易 Agent | 个人交易 Agent | 高：交易 Agent 框架 | 低 |
| 35 | antirez/ds4 | 24732 | +91 | +148 | C | 本地推理引擎 | DeepSeek 4 本地推理引擎 | 中：本地推理 | 低 |
| 36 | headroomlabs-ai/headroom | 82290 | +45 | +331 | Python | 上下文压缩 | 压缩工具输出、日志、RAG 块以降低 token | 高：上下文工程 | 低 |
| 37 | awesome-dsh-plugin/awesome-dsh-plugin | 26864 | +47 | +300 | JavaScript | 插件目录 | DeepSeek Harness 插件列表 | 低：插件生态 | 低 |
| 38 | 51bodila/quant-trading-math | 4099 | +26 | +486 | Python | 量化数学 | 量化交易 bot 数学公式与 Python 函数 | 中：量化数学库 | 中 |
| 39 | punkpeye/awesome-mcp-servers | 99365 | +41 | +275 | 无 | MCP 目录 | MCP 服务器集合 | 中：MCP 生态 | 低 |
| 40 | mw00/project-maya | 4231 | +47 | +345 | C++ | 本地推理引擎 | 在自有 GPU 上运行多款大模型 | 中：本地多模型推理 | 低 |
| 41 | rust-unofficial/awesome-rust | 61638 | +36 | +314 | Rust | Rust 资源目录 | Rust 代码与资源精选 | 低：通用资源 | 中 |
| 42 | HKUDS/Game-Anything | 8414 | +158 | 信息不足 | JavaScript | 游戏化学习 | 玩游戏学任何东西 | 中：RL 环境 | 低 |
| 43 | nexu-io/opentv | 1505 | +330 | 信息不足 | TypeScript | AI 视频生成 | 开源短剧/动态漫画模板 | 低：内容生成 | 低 |
| 44 | awesomedata/awesome-public-datasets | 81061 | +25 | +191 | 无 | 数据集目录 | 高质量开放数据集列表 | 中：数据源发现 | 中 |
| 45 | margbug01/OpenBar | 484 | +237 | +300 | Go | 图表/交易终端 | 开源 TradingView 替代品 | 中：原生交易终端 | 中 |
| 46 | bharinosha/portfolio-analysis | 580 | +94 | 信息不足 | Python | 组合分析 | 美股组合绩效与优化分析 | 中：组合分析工具 | 低 |
| 47 | virattt/ai-hedge-fund | 65164 | +17 | +79 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多 Agent 投研 | 低 |
| 48 | fffaraz/awesome-cpp | 74971 | +10 | +86 | 无 | C++ 资源目录 | C/C++ 框架与库精选 | 低：通用资源 | 低 |
| 49 | code-yeongyu/oh-my-openagent | 71582 | +8 | +87 | TypeScript | Agent 编排 | 图工程 Agent 编排 | 中：Agent 编排 | 低 |
| 50 | Developer-Y/cs-video-courses | 85208 | +7 | +42 | 无 | 课程目录 | 计算机科学视频课程列表 | 低：学习资源 | 中 |
| 51 | josephmisiti/awesome-machine-learning | 75026 | +3 | +19 | Python | ML 资源目录 | 机器学习框架与库精选 | 低：通用资源 | 低 |
| 52 | vuejs/awesome-vue | 73417 | 0 | -17 | 无 | Vue 资源目录 | Vue.js 资源精选 | 低：通用资源 | 低 |

## 3. 重点项目深度分析

### 3.1 Hithink-Tech-Org/Financial-API

- **项目解决什么问题**：为 A 股量化研究、AI Agent 和应用开发提供统一的金融数据服务，覆盖实时行情、历史行情、财务报表、指数、板块、涨停等数据。
- **为什么最近值得关注**：7 日涨星 +2108，是候选集中少数直接面向金融数据基础设施的项目。官方背景（同花顺）使其数据源可信度相对较高。
- **技术栈/架构亮点**：同时提供 API、MCP、CLI 和 Python 四种接入方式；topics 中包含 DuckDB，暗示本地分析能力；MCP 支持使其能直接接入 Claude、Codex 等 Agent。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。其“多形态接入 + MCP 化”的设计可以作为企业金融数据服务的参考架构，尤其适合构建面向 AI Agent 的数据网关。
- **可能的风险**：数据使用条款和合规风险；HTML 作为主语言可能意味着文档或前端占比较高，核心服务实现细节需进一步核实；依赖官方 API 的稳定性和限流策略。

### 3.2 TauricResearch/TradingAgents

- **项目解决什么问题**：构建面向金融研究的多 Agent 系统，将投资研究流程拆分为多个协作 Agent。
- **为什么最近值得关注**：总 star 126713，是候选集中金融 AI Agent 方向的头部项目；近期仍有 push，维护活跃。
- **技术栈/架构亮点**：TypeScript 实现，Apache-2.0 协议；多 Agent 架构，topics 包含 agent、finance、investment、llm、multiagent、trading。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其多 Agent 投研流程设计可作为企业级金融 Agent 框架的参考，尤其是角色分工、信息流转和决策机制。
- **可能的风险**：研究工具属性明显，不应直接用于实盘；多 Agent 系统可能引入更高的不确定性和决策不一致性；需关注策略过拟合和回测偏差。

### 3.3 HKUDS/Vibe-Trading

- **项目解决什么问题**：定位为“个人交易 Agent”，将 AI Agent 应用于交易决策。
- **为什么最近值得关注**：HKUDS 出品，总 star 40267；近期有 push；topics 覆盖 ai-agent、algorithmic-trading、backtesting、mcp、multi-agent。
- **技术栈/架构亮点**：Python 实现，MIT 协议；集成 MCP 和多 Agent；强调 backtesting 能力。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：可借鉴其交易 Agent 的模块划分和 MCP 集成方式，但需谨慎对待“Vibe-Trading”这一营销化命名。
- **可能的风险**：策略有效性未经独立验证；回测可能存在幸存者偏差；不应直接用于实盘或输入真实 API key。

### 3.4 virattt/ai-hedge-fund

- **项目解决什么问题**：模拟一个 AI 对冲基金团队，通过多个 Agent 协作完成投资研究。
- **为什么最近值得关注**：总 star 65164，是 AI 金融 Agent 方向的知名项目；近期仍有 push。
- **技术栈/架构亮点**：Python 实现，MIT 协议；多 Agent 模拟对冲基金团队结构。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为多 Agent 投研流程的教学和原型参考，尤其是角色化 Agent 设计。
- **可能的风险**：研究/教育属性强，不应视为可盈利策略；回测结果可能存在过拟合；需注意 API key 安全。

### 3.5 ZhuLinsen/daily_stock_analysis

- **项目解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板和自动推送。
- **为什么最近值得关注**：总 star 77567，forks 60115，社区活跃度高；近期有 push。
- **技术栈/架构亮点**：Python + Electron 桌面应用；topics 包含 ai-agent、llm、mcp、quant、quantitative-finance；支持 A 股、港股、台股、美股。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合借鉴其“多源数据 + LLM 分析 + 决策看板 + 自动推送”的流水线设计，尤其是零成本定时运行方案。
- **可能的风险**：LLM 生成的分析可能存在幻觉；自动推送可能触发合规问题；需注意数据源稳定性。

### 3.6 openbq-org/OpenBB

- **项目解决什么问题**：面向分析师、量化研究员和 AI Agent 的开放数据平台。
- **为什么最近值得关注**：总 star 76534，是金融数据平台方向的成熟项目；近期有 push。
- **技术栈/架构亮点**：Python 实现；topics 覆盖 crypto、derivatives、equity、fixed-income、options、quantitative-finance；强调 AI 集成。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为金融数据层的参考，尤其是多资产类别数据整合和 AI Agent 接口设计。
- **可能的风险**：协议为 Other，需注意使用限制；crypto 相关数据源存在合规风险。

### 3.7 CopilotKit/OpenBot

- **项目解决什么问题**：提供开源、可自托管的 AI Bot 替代方案，支持任意 Agent、任意模型、任意工具。
- **为什么最近值得关注**：24h 涨星 +348，近期活跃；定位为生产就绪的可定制 AI Bot 平台。
- **技术栈/架构亮点**：TypeScript 实现，MIT 协议；topics 包含 ag-ui、agent-governance、ai-agents、browser-automation、generative-ui、mcp。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。其“可插拔、模型无关、工具无关”的架构理念对企业级 Agent 框架设计有直接参考价值，尤其是 agent-governance 概念。
- **可能的风险**：作为通用 Bot 框架，金融场景需额外合规设计；trading_bot 标记提示需谨慎用于交易场景。

### 3.8 magnitudedev/magnitude

- **项目解决什么问题**：将模型分布到 GPU、RAM 和 SSD，使大模型能在普通 Mac 和 PC 上运行。
- **为什么最近值得关注**：24h 涨星 +564，7d 涨星 +4341，是候选集中涨星最快的推理引擎项目。
- **技术栈/架构亮点**：Rust 实现，Apache-2.0 协议；支持 Apple Silicon、NVIDIA、AMD、Intel 和纯 CPU；分层推理架构。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：可借鉴其资源分层调度思想，用于在受限硬件上部署本地模型，支撑隐私敏感的金融分析场景。
- **可能的风险**：作为推理引擎，与金融交易无直接关系；需关注模型兼容性和性能稳定性。

### 3.9 shiyu-coder/Kronos

- **项目解决什么问题**：构建金融市场语言基础模型。
- **为什么最近值得关注**：总 star 50180，是金融 LLM 方向的代表性项目；7d 涨星 +1334。
- **技术栈/架构亮点**：Python 实现，MIT 协议；定位为 Foundation Model for Financial Markets。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合作为金融领域 LLM 的研究方向参考，尤其是金融文本理解、情绪分析和结构化信息提取。
- **可能的风险**：模型效果需独立评估；金融 LLM 可能存在数据偏差和幻觉；不应直接用于交易决策。

### 3.10 51bodila/quant-trading-math

- **项目解决什么问题**：提供量化交易 bot 背后的数学公式和 Python 实现，包含 10 个层级、50 个公式、148 个测试函数。
- **为什么最近值得关注**：7d 涨星 +486，新项目增长较快；定位为量化数学教育/工具库。
- **技术栈/架构亮点**：Python 实现，MIT 协议；topics 包含 black-scholes、quant、quantitative-finance、algorithmic-trading。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：可借鉴其将量化数学模块化、可测试化的思路，用于构建策略库或风控计算模块。
- **可能的风险**：教育属性强，公式实现需独立验证；不应将示例策略直接用于实盘。

## 4. 趋势归纳

### 技术趋势

1. **本地推理引擎爆发**：`magnitude`、`colibri`、`project-maya`、`ds4`、`tela` 等多个项目聚焦在消费级硬件上运行大模型，技术路线包括 GPU/RAM/SSD 分层、MoE 专家分层、量化、CUDA/Vulkan/ROCm 多后端。
2. **MCP 成为 AI Agent 标准接口**：`Financial-API`、`OpenBot`、`hexstrike-ai`、`ruflo`、`headroom` 等项目均集成 MCP，MCP 服务器目录项目也在快速增长。
3. **Agent 技能包工程化**：`awesome-design-md`、`ui-ux-pro-max-skill`、`agentic-awesome-skills`、`day-trader-skill` 等将领域知识打包为可复用技能，供 Claude Code、Codex、Cursor 等直接消费。

### 产品趋势

1. **从“工具”到“技能包”**：产品形态从独立工具转向可被编码代理调用的技能包，降低 AI Agent 的领域知识门槛。
2. **本地优先与隐私**：多个项目强调 local-first、offline、privacy、self-hosted，反映用户对数据主权和成本的关注。
3. **金融数据服务 MCP 化**：金融数据服务开始原生支持 MCP，直接面向 AI Agent 提供数据。

### 量化/交易策略趋势

1. **AI Agent 与量化研究融合**：`TradingAgents`、`Vibe-Trading`、`ai-hedge-fund`、`daily_stock_analysis` 等项目将 LLM 多 Agent 引入投研流程。
2. **金融基础模型探索**：`Kronos` 代表金融领域专用 LLM 的方向。
3. **量化数学模块化**：`quant-trading-math` 将量化公式系统化、可测试化，降低策略开发门槛。

### AI Agent 与自动化交易结合趋势

1. **多 Agent 投研流水线**：从数据采集、新闻分析、情绪判断到决策生成，逐步由多个协作 Agent 完成。
2. **MCP 作为数据与工具桥梁**：AI Agent 通过 MCP 接入行情、新闻、财务数据和安全工具。
3. **上下文工程成为瓶颈**：`headroom` 等项目聚焦 token 压缩和上下文优化，说明 Agent 处理大量金融数据时上下文窗口是实际瓶颈。

### 值得后续做原型验证的方向

1. **金融数据 MCP 网关**：构建统一的金融数据 MCP 服务，聚合多源行情、财务、新闻数据。
2. **本地化金融 LLM 推理**：在消费级硬件上部署金融领域模型，验证隐私敏感场景的可行性。
3. **多 Agent 投研框架**：基于 TradingAgents 或 ai-hedge-fund 的架构，构建企业级多 Agent 投研原型。
4. **Agent 技能包管理**：设计金融领域的技能包目录和选择机制，类似 agentic-awesome-skills 的 AAS Core。

## 5. 今日灵感清单

1. **MVP：金融数据 MCP 网关**：参考 `Financial-API` 的多形态接入设计，构建一个聚合 A 股、美股、加密货币数据的 MCP 服务器，让 Claude Code 或 Codex 能直接查询行情和财务数据。
2. **调研：本地推理引擎的分层调度**：深入研究 `magnitude` 和 `colibri` 的 GPU/RAM/SSD 分层策略，评估是否可用于在本地部署金融情感分析模型。
3. **Demo：多 Agent 投研流水线**：基于 `TradingAgents` 或 `ai-hedge-fund` 的架构，用 Codex 自动复现一个简化版多 Agent 投研 demo，包含数据采集、分析、风控和报告生成。
4. **原型：量化数学库**：参考 `quant-trading-math`，构建一个可测试的量化数学模块库，覆盖收益计算、风险指标、期权定价等，作为策略开发的基础设施。
5. **调研：上下文压缩在金融 Agent 中的应用**：研究 `headroom` 的 token 压缩方案，评估在金融新闻、财报等长文本场景下的效果。
6. **MVP：交易策略技能包**：参考 `day-trader-skill` 和 `agentic-awesome-skills`，将一套经过回测验证的简单策略封装为 Claude Code 技能包，但仅用于研究和模拟。
7. **调研：金融基础模型**：关注 `Kronos` 的模型架构和训练数据，评估金融领域 LLM 在情绪分析和事件驱动策略中的潜力。
8. **原型：组合分析工具**：参考 `portfolio-analysis`，构建一个支持多资产组合绩效分析、有效前沿和蒙特卡洛模拟的 CLI 工具。
9. **Watchlist：OpenBot 的 agent-governance 设计**：研究 `OpenBot` 的 agent-governance 概念，思考如何在企业级 Agent 框架中引入治理和审计机制。
10. **调研：MCP 安全风险**：结合 `hexstrike-ai` 和 `Claude-BugHunter`，调研 MCP 服务器在金融场景中的安全风险，尤其是工具调用权限和数据泄露问题。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| Hithink-Tech-Org/Financial-API | 官方背景的 A 股金融数据服务，MCP 化设计，适合作为金融数据基础设施参考 |
| TauricResearch/TradingAgents | 金融多 Agent 框架头部项目，架构设计值得持续跟踪 |
| HKUDS/Vibe-Trading | 学术背景的交易 Agent 项目，关注其 MCP 集成和多 Agent 设计 |
| virattt/ai-hedge-fund | AI 对冲基金模拟的知名项目，适合学习多 Agent 投研流程 |
| CopilotKit/OpenBot | 可插拔 Agent 框架，agent-governance 概念对企业级框架有参考价值 |
| magnitudedev/magnitude | 本地分层推理引擎，涨星极快，技术架构值得关注 |
| shiyu-coder/Kronos | 金融基础模型方向，代表金融 LLM 的探索 |
| openbq-org/OpenBB | 成熟的多资产金融数据平台，AI Agent 接口设计值得参考 |
| ZhuLinsen/daily_stock_analysis | LLM 驱动的多市场股票分析流水线，社区活跃 |
| 51bodila/quant-trading-math | 量化数学模块化库，适合作为策略开发基础设施参考 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日基线**：存在，`baseline_1d` 为 `2026-12-17.json`，当前快照为 `2026-12-18.json`，1 日涨星数据可用。
- **7 日基线**：存在，`baseline_7d` 为 `2026-12-11.json`，7 日涨星数据可用。
- **采集失败**：部分项目（如 `Game-Anything`、`opentv`、`portfolio-analysis`）的 `star_delta_7d` 为 null，7 日涨星信息不足，已在表格中标注“信息不足”。
- **样本偏差**：候选集通过关键词匹配生成，大量项目为 awesome-list、设计系统、本地推理引擎等通用项目，并非严格意义上的金融/量化/交易项目。这可能导致对金融交易方向的真实趋势反映不足。此外，`star_delta_30d` 字段全部为 null，无法评估 30 日趋势。
- **分类噪声**：部分项目的 `category_guess` 和 `matched_queries` 存在明显误匹配，例如 `awesome-design-md` 被标记为 crypto_trading，`cursor/plugins` 被标记为 backtesting。分析时已尽量基于项目实际内容判断，但分类噪声可能影响趋势归纳的准确性。
