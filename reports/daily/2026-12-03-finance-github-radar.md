# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-03

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：以 `Claude-BugHunter`、`day-trader-skill`、`claude-trading-skills` 为代表，大量项目将交易、安全、设计能力封装为可被 Claude Code / Codex / Cursor 直接调用的“技能包”，而非传统独立应用。
  2. **LLM 驱动的股票/量化分析工作台**：`daily_stock_analysis`、`tick-stock-panel`、`Vibe-Trading`、`TradingAgents` 等项目将多源行情、新闻、LLM 决策、回测与看板整合为本地可运行的研究系统。
  3. **本地优先的模型推理与微调基础设施**：`colibri`、`magnitude`、`kimi-k3-in-c`、`Soup` 等项目聚焦在消费级硬件上运行/微调大模型，为量化研究中的本地 LLM 部署提供工程参考。

- **是否出现新趋势**：出现明显趋势。候选集中大量项目并非传统“交易机器人”，而是 **Agent Skill / MCP 工具集合**。这说明开源社区的重心正从“写一个完整交易系统”转向“为编码 Agent 提供可组合的领域能力模块”。同时，**“本地优先 + 零 API key”** 的桌面/研究工具（如 `OpenBar`）开始出现。

- **是否出现值得复刻/参考的工程架构**：有。`QuantDinger` 提出“自托管 Agentic Trading OS”的完整分层架构（研究、策略、回测、优化、模拟/实盘、风控、监控、MCP、多租户）；`tick-stock-panel` 采用 DuckDB + Polars + FastAPI + React 的轻量数据栈；`headroom` 提供 LLM 上下文压缩的库/代理/MCP 三层形态，对高频调用 LLM 的量化 Agent 有直接借鉴价值。

- **是否有明显骗局、过度营销或高风险项目**：存在明显噪声与高风险信号。`Turnitout-Humanizer` 宣称可绕过 Turnitin、GPTZero 等学术查重系统，属于学术不端工具，且被错误匹配进金融候选集，不应作为灵感来源。`Trader-Archives` 以“推特顶级实战派交易员”为卖点，内容可信度无法验证，需警惕幸存者偏差与营销话术。`OpenBar` 虽为技术向项目，但涉及 crypto、期货、杠杆/网格相关标记，且 star 基数极低，需谨慎观察。多个 awesome-list 类项目因关键词误匹配进入候选集，实际与金融/量化关联较弱。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 132185 | +943 | +2879 | 无 | 设计系统/Agent UI | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 中：Agent 生成金融看板 UI 的规范参考 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 158232 | +649 | +3436 | Python | AI Skill/UI | 多平台 UI/UX 设计智能技能包 | 中：金融产品前端快速原型 | 低 |
| 3 | elementalsouls/Claude-BugHunter | 34488 | +1437 | +9322 | Python | 安全/Agent Skill | 85 个漏洞挖掘技能、681 个披露报告模式 | 高：交易系统红队测试与安全审计 | 低 |
| 4 | awesome-selfhosted/awesome-selfhosted | 342932 | +316 | +2020 | 无 | 自托管清单 | 可自托管网络服务清单 | 中：自托管交易/数据服务选型 | 中 |
| 5 | GoogleChrome/modern-web-guidance | 28941 | +246 | +2099 | 无 | Web 最佳实践 | 为编码 Agent 提供最新 Web 最佳实践 | 中：金融前端 Agent 上下文注入 | 低 |
| 6 | codecrafters-io/build-your-own-x | 567273 | +230 | +1420 | Markdown | 教程清单 | 从零重建技术的教程集合 | 中：重建撮合/回测引擎的学习路径 | 中 |
| 7 | vinta/awesome-python | 338813 | +197 | +1391 | Python | Python 清单 | Python 工具选型清单 | 中：量化 Python 技术选型 | 低 |
| 8 | avelino/awesome-go | 197415 | +169 | +1182 | Go | Go 清单 | Go 框架与库清单 | 中：低延迟交易基础设施选型 | 中 |
| 9 | nexu-io/open-design | 110893 | +136 | +1163 | TypeScript | 协作设计/Agent | 本地优先的协作 AI 设计工作台 | 中：金融仪表盘协作设计 | 低 |
| 10 | public-apis/public-apis | 502830 | +181 | +1106 | Python | API 清单 | 免费 API 集合 | 中：金融/加密数据源发现 | 中 |
| 11 | GoogleChrome/modern-web-guidance-src | 12514 | +119 | +1179 | TypeScript | Web 最佳实践 | 上述项目的源码版 | 低 | 低 |
| 12 | ZhuLinsen/daily_stock_analysis | 75856 | +138 | +927 | Python | AI 交易/量化 | LLM 驱动的多市场股票分析系统 | 高：LLM 决策看板与自动推送架构 | 低 |
| 13 | JustVugg/colibri | 54550 | +208 | +915 | C | 推理引擎 | MoE 模型分层推理引擎，GPU/RAM/NVMe 混合 | 高：本地 LLM 推理成本优化 | 低 |
| 14 | Jakeschincariol/day-trader-skill | 10860 | +187 | +1038 | Python | 交易/Agent Skill | 11 个日内交易 Claude 技能 | 高：交易决策 Agent 的技能化拆解 | 低 |
| 15 | tradermonty/claude-trading-skills | 9655 | +152 | +1001 | Python | 交易/Agent Skill | 股票投资者 Claude Code 技能集 | 高：投研工作流 Agent 化 | 低 |
| 16 | CopilotKit/OpenBot | 14625 | +98 | +913 | TypeScript | Agent 框架 | 开源可自托管 AI Bot 替代方案 | 高：企业级 Agent 治理与生成式 UI | 中 |
| 17 | ripienaar/free-for-dev | 144750 | +71 | +958 | HTML | 免费资源清单 | SaaS/PaaS/IaaS 免费层清单 | 中：低成本金融数据/算力资源 | 低 |
| 18 | TauricResearch/TradingAgents | 124625 | +195 | +746 | TypeScript | AI 交易/多 Agent | 面向 Agentic 金融研究的多 Agent 框架 | 高：多 Agent 投研决策框架 | 低 |
| 19 | magnitudedev/magnitude | 9662 | +206 | +664 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地推理引擎 | 高：本地量化 LLM 推理 | 低 |
| 20 | punkpeye/awesome-remote-mcp-servers | 4824 | +92 | +605 | 无 | MCP 清单 | 远程 MCP 服务器集合 | 中：交易数据 MCP 服务发现 | 中 |
| 21 | jaywcjlove/awesome-mac | 120157 | +72 | +538 | Swift | macOS 软件清单 | macOS 高质量软件清单 | 低 | 低 |
| 22 | kaankiziltug/logo-design-skill | 8463 | +87 | +560 | HTML | 设计/Agent Skill | Logo 设计技能包 | 低 | 低 |
| 23 | headroomlabs-ai/headroom | 81459 | +76 | +493 | Python | LLM 上下文压缩 | 压缩工具输出、日志、RAG 块以降低 token | 高：降低量化 Agent 的 LLM 调用成本 | 低 |
| 24 | HKUDS/Vibe-Trading | 39580 | +60 | +550 | Python | AI 交易/多 Agent | “Vibe-Trading”个人交易 Agent | 高：多 Agent 交易决策框架 | 低 |
| 25 | hesreallyhim/awesome-claude-code | 59340 | +71 | +441 | Python | Claude Code 清单 | Claude Code 资源精选 | 中：Agent 工作流灵感 | 低 |
| 26 | perixtar/Tech-OA-Interview-Questions | 7588 | +42 | +670 | Python | 面试题 | 科技公司 OA/面试题 | 低 | 低 |
| 27 | sickn33/agentic-awesome-skills | 50799 | +56 | +377 | Python | Agent Skills | 3000+ 可复用 AI Agent 技能 | 中：交易 Agent 技能库参考 | 低 |
| 28 | ruvnet/ruflo | 82831 | +47 | +306 | TypeScript | 多 Agent 编排 | Agent 编排框架，支持 swarm、记忆、RAG | 高：多 Agent 交易系统编排 | 低 |
| 29 | punkpeye/awesome-mcp-servers | 98783 | +38 | +223 | 无 | MCP 清单 | MCP 服务器集合 | 中：MCP 生态观察 | 低 |
| 30 | shy3130/tick-stock-panel | 8634 | +42 | +292 | Python | 量化工作台 | A 股自托管策略+监控+回测工作台 | 高：DuckDB+Polars 轻量量化数据栈 | 低 |
| 31 | DeadInternetStudios/100x-engineer-skill | 4000 | +391 | 信息不足 | JavaScript | 形式化验证/Agent Skill | 将提示词转为形式化验证的生产级代码 | 中：交易系统代码正确性验证 | 低 |
| 32 | rust-unofficial/awesome-rust | 61057 | +38 | +203 | Rust | Rust 清单 | Rust 代码与资源清单 | 中：低延迟交易系统 Rust 选型 | 中 |
| 33 | openbq-org/OpenBB | 76025 | +24 | +240 | Python | 金融数据平台 | 面向分析师、量化与 AI Agent 的开放数据平台 | 高：统一金融数据接入层 | 中 |
| 34 | garrytan/gbrain | 33858 | +27 | +211 | TypeScript | Agent 框架 | OpenClaw/Hermes Agent Brain | 中：Agent 框架参考 | 低 |
| 35 | bangtutorial/bang-motion | 3473 | +42 | +378 | HTML | 动效/Agent Skill | 浏览器动效生成技能 | 低 | 低 |
| 36 | awesome-dsh-plugin/awesome-dsh-plugin | 26143 | +52 | 信息不足 | JavaScript | DeepSeek 插件清单 | DeepSeek Harness 插件列表 | 低 | 低 |
| 37 | suoha888/Trader-Archives | 755 | +21 | +361 | HTML | 加密交易/内容库 | 推特交易员推文收录与数据湖 | 低：内容可信度存疑 | 中 |
| 38 | code-yeongyu/oh-my-openagent | 71317 | +23 | +167 | TypeScript | Agent 编排 | 图工程 Agent 编排工具 | 中：Agent 工作流编排 | 低 |
| 39 | OpenByteInc/QuantDinger | 14192 | +34 | +179 | Python | 量化交易 OS | 自托管 Agentic Trading OS | 高：完整交易系统分层架构 | 中 |
| 40 | FareedKhan-dev/kimi-k3-in-c | 12929 | +23 | +206 | C | 推理引擎 | 单 CPU 8.24GB 运行 2.78T 参数模型 | 高：极致资源约束下的推理 | 低 |
| 41 | MakazhanAlpamys/Soup | 11045 | +20 | +233 | Python | LLM 微调 | 一个 YAML 微调 LLM，4GB 笔记本 GPU 训练 8B | 高：低资源 LLM 微调用于金融文本 | 低 |
| 42 | AhmadHassan-BTed/Turnitout-Humanizer | 12869 | +29 | +180 | HTML | 学术不端工具 | 宣称绕过 Turnitin/GPTZero 的“降重”工具 | 无：不应借鉴 | 中 |
| 43 | awesomedata/awesome-public-datasets | 80639 | +20 | +119 | 无 | 数据集清单 | 高质量开放数据集清单 | 中：另类数据源发现 | 中 |
| 44 | fffaraz/awesome-cpp | 74754 | +10 | +105 | 无 | C++ 清单 | C/C++ 框架与库清单 | 中：低延迟交易系统 C++ 选型 | 低 |
| 45 | Developer-Y/cs-video-courses | 85117 | +4 | +118 | 无 | 课程清单 | 计算机科学视频课程清单 | 低 | 中 |
| 46 | virattt/ai-hedge-fund | 64968 | +14 | +98 | Python | AI 交易/多 Agent | AI 对冲基金团队模拟 | 高：多 Agent 投研决策参考 | 低 |
| 47 | josephmisiti/awesome-machine-learning | 74960 | +6 | +38 | Python | ML 清单 | 机器学习框架与库清单 | 中：ML 选型 | 低 |
| 48 | vuejs/awesome-vue | 73446 | 0 | -11 | 无 | Vue 清单 | Vue.js 资源清单 | 低 | 低 |
| 49 | margbug01/OpenBar | 104 | +95 | 信息不足 | Go | 图表/交易终端 | 开源原生 TradingView 替代品 | 中：无 Electron 的桌面图表架构 | 中 |

## 3. 重点项目深度分析

### 3.1 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：将多源行情、实时新闻、LLM 分析与决策看板整合为可定时运行的股票分析系统，强调“零成本定时运行”。
- **为什么值得关注**：7 日涨星 +927，总 star 75,856，是候选集中少数真正聚焦“LLM + 股票分析”且规模较大的项目。其“零成本定时运行”的定位对个人量化研究者有吸引力。
- **技术栈/架构亮点**：Python + LLM 驱动；多源行情与新闻接入；决策看板与自动推送分离。可作为“研究型 Agent 定时任务”的参考架构。
- **是否适合借鉴**：适合。可借鉴其“数据采集 → LLM 分析 → 看板展示 → 自动推送”的流水线设计，尤其适合构建企业内部投研日报 Agent。
- **可能的风险**：LLM 输出可能包含幻觉，需人工校验；新闻源与行情源的数据质量、延迟未在 JSON 中体现；自动推送若接入实盘决策，存在误判风险。

### 3.2 TauricResearch/TradingAgents
- **解决什么问题**：面向“Agentic Finance Research”的多 Agent 框架，将投研流程拆分为多个协作 Agent。
- **为什么值得关注**：总 star 124,625，24h 涨星 +195，是候选集中规模最大的 AI 交易研究项目之一。其“多 Agent 投研”范式是当前 AI 金融研究的主流方向。
- **技术栈/架构亮点**：TypeScript 实现；多 Agent 协作；LLM 驱动。具体 Agent 角色与消息协议在 JSON 中未展开，但“多 Agent 分工”本身是核心架构信号。
- **是否适合借鉴**：适合。可借鉴其多 Agent 角色划分（如分析师、交易员、风控、研究员）来设计企业级投研 Agent 框架。
- **可能的风险**：研究型项目，不应直接用于实盘；多 Agent 协作可能引入更高的 LLM 调用成本与不确定性；需关注其维护活跃度与社区质量。

### 3.3 HKUDS/Vibe-Trading
- **解决什么问题**：定位为“个人交易 Agent”，将算法交易、回测、多 Agent、MCP 等能力整合到一个 Python 项目中。
- **为什么值得关注**：来自 HKUDS（香港大学数据科学实验室），具备学术背景；总 star 39,580，7 日涨星 +550。其“Vibe-Trading”命名暗示了“自然语言驱动交易”的产品方向。
- **技术栈/架构亮点**：Python；集成 MCP、多 Agent、回测、量化金融等模块。MCP 的引入意味着其可能支持外部工具/数据源的标准化接入。
- **是否适合借鉴**：适合作为“对话式交易研究 Agent”的原型参考，尤其是 MCP 在交易工具链中的应用。
- **可能的风险**：学术原型与生产系统差距较大；策略过拟合风险；若用户直接接入实盘 API，存在资金安全风险。

### 3.4 OpenByteInc/QuantDinger
- **解决什么问题**：宣称提供“最完整的开源自托管 Agentic Trading OS”，覆盖 AI 研究、Python 策略、因子发现、回测、优化、模拟/实盘多资产执行、风控、监控、MCP 与多租户 SaaS。
- **为什么值得关注**：其描述展示了一个完整的交易系统分层架构蓝图，是候选集中架构野心最大的项目之一。Apache-2.0 协议，Python 实现。
- **技术栈/架构亮点**：分层清晰：研究 → 策略 → 回测 → 优化 → 执行 → 风控 → 监控；支持 MCP 与多租户。这种“可审计的单一栈”设计值得企业级交易系统参考。
- **是否适合借鉴**：适合。即使不直接使用，其模块划分与“自托管 + 可审计”理念对设计内部量化平台有参考价值。
- **可能的风险**：涉及 crypto、多资产实盘执行，风险较高；项目较新（2025-12 创建），star 基数 14,192，需验证其代码质量与真实完成度；不应直接接入实盘 API。

### 3.5 shy3130/tick-stock-panel
- **解决什么问题**：A 股“自建策略 + 监控 + 回测”量化工作台，强调自托管、零运维、LLM 驱动策略定制与个股分析。
- **为什么值得关注**：技术栈信号明确：DuckDB + Polars + FastAPI + React。这是轻量、本地优先的量化数据栈代表，与传统的 Pandas + Jupyter 路线形成对比。
- **技术栈/架构亮点**：DuckDB 做本地分析型存储，Polars 做高性能 DataFrame 处理，FastAPI 提供 API，React 做前端。插件化能力扩展设计。
- **是否适合借鉴**：非常适合。可借鉴其“DuckDB + Polars”组合来构建低资源消耗的本地回测与监控系统，尤其适合个人或小团队。
- **可能的风险**：A 股数据源合规性与稳定性；LLM 生成策略的过拟合风险；项目 star 基数较小（8,634），需关注维护活跃度。

### 3.6 virattt/ai-hedge-fund
- **解决什么问题**：模拟“AI 对冲基金团队”，用多个 AI Agent 扮演不同角色进行投资研究与决策。
- **为什么值得关注**：总 star 64,968，是 AI 交易领域的知名参考项目。虽然近期涨星放缓（24h +14），但其多 Agent 投研范式仍具长期参考价值。
- **技术栈/架构亮点**：Python；多 Agent 角色模拟。具体角色与决策流程在 JSON 中未展开，但其“团队模拟”思路与 TradingAgents 类似。
- **是否适合借鉴**：适合作为多 Agent 投研决策的教学与原型参考。
- **可能的风险**：研究/教育属性强，不应直接用于实盘；策略表现可能受 LLM 随机性与过拟合影响。

### 3.7 headroomlabs-ai/headroom
- **解决什么问题**：在工具输出、日志、文件、RAG 块进入 LLM 前进行压缩，宣称编码 Agent 可减少 20% token，JSON 可减少 60-95% token，且答案不变。
- **为什么值得关注**：总 star 81,459，7 日涨星 +493。对量化 Agent 而言，LLM 调用成本是核心瓶颈之一，上下文压缩直接降低运营成本。
- **技术栈/架构亮点**：提供库、代理、MCP 服务器三种形态；Python 实现；支持 FastAPI、LangChain、OpenAI、Anthropic 等生态。
- **是否适合借鉴**：非常适合。可将其作为量化 Agent 的“上下文压缩中间层”，尤其适合高频调用 LLM 的新闻分析、研报摘要、日志分析场景。
- **可能的风险**：压缩可能丢失关键信息，需在金融场景中验证“答案不变”的可靠性；依赖其压缩算法对金融文本的适应性。

### 3.8 JustVugg/colibri 与 magnitudedev/magnitude
- **解决什么问题**：两者均致力于在消费级硬件上运行大模型。colibri 将 MoE 模型的热专家放 GPU、温专家放 RAM、冷专家从 NVMe 流式加载；magnitude 将模型分布到 GPU、RAM、SSD。
- **为什么值得关注**：colibri 24h 涨星 +208，magnitude 24h 涨星 +206，均处于快速上升期。本地 LLM 推理是量化研究“数据不出域”的关键基础设施。
- **技术栈/架构亮点**：colibri 用 C 实现，强调 CUDA/Vulkan 与硬件分层；magnitude 用 Rust 实现，强调跨平台。两者都体现了“分层存储 + 推理”的架构思想。
- **是否适合借鉴**：适合。若企业需要在本地运行 LLM 进行金融文本分析或策略生成，可调研其分层推理方案以降低硬件门槛。
- **可能的风险**：推理性能与精度需自行验证；项目较新，生态与文档可能不完善。

### 3.9 Jakeschincariol/day-trader-skill 与 tradermonty/claude-trading-skills
- **解决什么问题**：将日内交易/股票投资能力封装为 Claude Code 技能包。day-trader-skill 提供 11 个技能（图表扫描、新闻跟踪、进出场时机、结果回放）；claude-trading-skills 提供市场分析、技术图表、经济日历、筛选器与策略开发。
- **为什么值得关注**：两者 7 日涨星均超 +1000，反映“交易能力技能化”的强需求。这种形态比传统独立交易软件更轻、更易集成到现有 Agent 工作流。
- **技术栈/架构亮点**：以 Claude Skills 为载体，Python 实现。核心价值在于“领域知识的提示词化 + 工具调用封装”。
- **是否适合借鉴**：适合。可借鉴其“将交易研究流程拆解为可复用技能”的思路，构建企业内部的投研 Agent 技能库。
- **可能的风险**：技能质量依赖提示词工程，实际效果需验证；若技能中包含实盘下单能力，存在资金风险；应仅用于研究与模拟。

### 3.10 margbug01/OpenBar
- **解决什么问题**：开源原生 TradingView 替代品，支持 crypto、CME 期货、外汇与股票，兼容 Pine Script v5/v6，无 Electron、无登录、无 API key。
- **为什么值得关注**：24h 涨星 +95，但总 star 仅 104，属于早期项目。其“无 Electron + 原生桌面 + 无 API key”的定位在隐私与性能敏感的交易终端领域有差异化价值。
- **技术栈/架构亮点**：Go + MyGo 实现，强调原生桌面性能；支持 bar replay、价格警报、41 种布局。
- **是否适合借鉴**：可借鉴其“原生桌面 + 脚本化策略”的架构思路，用于构建内部图表与回测可视化工具。
- **可能的风险**：项目极早期，star 基数极低，代码成熟度与维护持续性未知；涉及 crypto、期货、杠杆/网格相关标记，风险较高；不应直接用于实盘交易。

## 4. 趋势归纳

- **技术趋势**：
  - **Agent Skills 取代独立应用**：交易、安全、设计能力正被封装为 Claude Code / Codex / Cursor 可调用的技能包，降低集成门槛。
  - **本地优先推理与微调**：colibri、magnitude、kimi-k3-in-c、Soup 等项目推动 LLM 在消费级硬件上运行，支撑“数据不出域”的金融研究。
  - **轻量数据栈**：DuckDB + Polars + FastAPI 组合在量化工作台中出现，替代传统重数据库方案。
  - **MCP 成为标准接口**：多个项目集成或聚合 MCP 服务器，工具调用标准化趋势明显。

- **产品趋势**：
  - **从“交易机器人”到“研究型 Agent 工作台”**：项目重心从自动下单转向投研分析、决策看板、策略回测与监控。
  - **自托管与可审计**：QuantDinger、tick-stock-panel 等项目强调自托管、零运维、可审计，契合金融合规需求。
  - **无 API key、无登录的本地工具**：OpenBar 等产品试图消除对中心化服务的依赖。

- **量化/交易策略趋势**：
  - **LLM 驱动的多 Agent 投研**：TradingAgents、Vibe-Trading、ai-hedge-fund 均采用多 Agent 分工模式。
  - **策略开发技能化**：day-trader-skill、claude-trading-skills 将策略开发流程提示词化。
  - **因子发现与策略定制 LLM 化**：QuantDinger、tick-stock-panel 宣称支持 LLM 驱动策略定制。

- **AI Agent 与自动化交易结合趋势**：
  - **多 Agent 协作成为主流范式**：分析师、交易员、风控等角色由不同 Agent 承担。
  - **MCP 连接数据与工具**：标准化工具调用使 Agent 能更灵活地接入行情、新闻、回测与执行模块。
  - **上下文成本优化**：headroom 等项目解决 Agent 高频调用 LLM 的成本问题，是自动化交易 Agent 落地的关键基础设施。

- **值得后续做原型验证的方向**：
  - 基于 DuckDB + Polars 的本地量化研究工作台。
  - 将投研流程拆解为可复用 Agent Skills 的企业内部技能库。
  - 多 Agent 投研决策框架（分析师/交易员/风控分工）。
  - LLM 上下文压缩在金融新闻与研报分析中的效果验证。
  - 本地 LLM 推理在金融文本分类与情绪分析中的可行性。

## 5. 今日灵感清单

1. **MVP：本地投研日报 Agent**：参考 `daily_stock_analysis`，用 DuckDB 存储本地行情数据，LLM 生成每日个股/行业分析，FastAPI 提供看板，定时推送到企业微信/邮件。不接实盘，只做研究输出。

2. **MVP：交易 Agent 技能库**：参考 `day-trader-skill` 与 `claude-trading-skills`，将“技术图表解读”“新闻情绪分析”“经济日历提醒”“回测报告生成”封装为 5-10 个 Claude Code 技能，供内部研究员调用。

3. **调研：MCP 在量化数据接入中的应用**：调研 `awesome-remote-mcp-servers` 与 `awesome-mcp-servers` 中与金融数据、行情、新闻相关的 MCP 服务器，评估能否标准化接入内部数据源。

4. **调研：LLM 上下文压缩对金融文本的效果**：基于 `headroom` 的思路，测试其对研报、新闻、日志的压缩率与信息保留度，评估在量化 Agent 中的成本收益。

5. **Codex/Agent 自动复现 demo：多 Agent 投研决策**：让 Codex 基于 `TradingAgents` 或 `ai-hedge-fund` 的公开结构，复现一个最小化的“分析师 + 交易员 + 风控”三 Agent 投研 demo，仅输出研究报告，不下单。

6. **原型：本地 LLM 推理用于金融情绪分析**：调研 `colibri` 或 `magnitude`，在本地 GPU/CPU 上运行小型 LLM，对新闻标题做多空情绪分类，验证“数据不出域”的可行性。

7. **原型：无 Electron 的轻量图表组件**：参考 `OpenBar` 的 Go 原生桌面思路，评估用 Go 或 Rust 构建内部回测可视化组件的可行性，避免 Electron 的资源开销。

8. **Watchlist：QuantDinger**：持续观察其“自托管 Agentic Trading OS”的架构演进，尤其关注风控、监控与多租户模块的实现质量。

9. **Watchlist：tick-stock-panel**：关注其 DuckDB + Polars 数据栈的实践细节，以及 LLM 策略定制的实际效果。

10. **安全审计灵感：交易系统红队测试**：参考 `Claude-BugHunter` 的技能化安全测试思路，构建针对自研交易系统的 Agent 化安全审计流程，覆盖 API key 泄露、注入攻击、权限绕过等场景。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| OpenByteInc/QuantDinger | 完整交易系统分层架构，自托管 + 可审计理念，适合长期观察其工程实现 |
| shy3130/tick-stock-panel | DuckDB + Polars 轻量量化数据栈，LLM 策略定制，A 股场景参考价值高 |
| TauricResearch/TradingAgents | 多 Agent 投研框架的标杆项目，学术背景，适合跟踪其架构演进 |
| HKUDS/Vibe-Trading | 学术背景的“个人交易 Agent”，MCP 集成，适合观察对话式交易研究形态 |
| headroomlabs-ai/headroom | LLM 上下文压缩对量化 Agent 成本优化有直接价值，适合跟踪其算法与生态 |
| JustVugg/colibri | 本地 MoE 推理引擎，若验证有效可大幅降低本地 LLM 部署门槛 |
| magnitudedev/magnitude | 与 colibri 同赛道，Rust 实现，适合对比技术路线 |
| Jakeschincariol/day-trader-skill | 交易能力技能化的代表，适合观察 Agent Skills 在交易领域的演进 |
| tradermonty/claude-trading-skills | 同上，覆盖股票投资全流程，适合作为技能库设计参考 |
| margbug01/OpenBar | 早期但方向独特（无 Electron 原生图表终端），适合观察其能否存活并形成社区 |
| virattt/ai-hedge-fund | 经典 AI 多 Agent 投研参考项目，适合作为教学与原型基线 |
| elementalsouls/Claude-BugHunter | 安全测试技能化，适合为交易系统安全审计提供方法论参考 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **基线完整性**：本次报告提供了 `baseline_1d`（2026-12-02）与 `baseline_7d`（2026-11-26），1 日与 7 日涨星数据总体可用。
- **缺失数据**：部分项目 `star_delta_7d` 为 `null`（如 `100x-engineer-skill`、`awesome-dsh-plugin`、`OpenBar`），原因是这些项目在 7 日基线中不存在或未采集到，表中已标注“信息不足”。所有项目的 `star_delta_30d` 均为 `null`，因此无法提供 30 日趋势判断。
- **样本偏差**：候选集由关键词匹配生成，存在明显误匹配。大量 awesome-list、设计工具、面试题、学术不端工具等项目因描述或 README 中偶然出现“quant”“trading”“volatility”“fintech”等词而被纳入，实际与金融/量化关联较弱。报告已尽量筛选并标注，但样本噪声仍较高。
- **分类可信度**：`category_guess` 与 `risk_flags` 为自动推断结果，存在误判可能。例如 `awesome-selfhosted`、`build-your-own-x` 被标记为 `trading_bot`，`modern-web-guidance` 被标记为 `risk_management`，均属关键词误匹配，不应作为真实项目属性。
- **风险提示**：`Turnitout-Humanizer` 属于学术不端工具，不应作为灵感来源；`Trader-Archives` 内容可信度无法验证；`OpenBar` 涉及杠杆/网格相关标记且 star 基数极低，需谨慎对待。
