# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-16

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent 技能包与设计系统工程化**：`awesome-design-md`、`ui-ux-pro-max-skill`、`agentic-awesome-skills` 等项目显示，Agent 技能正在从“提示词集合”演变为可复用、可分发、可版本化的工程资产。
  2. **本地化大模型推理引擎**：`magnitude`、`colibri`、`project-maya`、`seppia` 等项目聚焦在消费级硬件上运行 MoE 大模型，强调 GPU/RAM/SSD 分层推理，对量化研究中的本地数据隐私和低成本推理有直接借鉴意义。
  3. **金融数据 API 与 AI Agent 的融合**：`Hithink-Tech-Org/Financial-API` 提供 A 股数据 API/MCP/CLI，`daily_stock_analysis` 展示 LLM 驱动的多市场股票分析系统，`TradingAgents`、`Vibe-Trading` 继续推进多 Agent 金融研究框架。

- **是否出现新趋势**：出现。**“Agent Skill 即产品”** 的趋势非常明显，多个高星项目本质上是为 Claude Code、Codex、Cursor 等编码 Agent 提供可插拔技能包。金融领域开始出现专门的 Claude 交易技能清单（`awesome-claude-trading`、`day-trader-skill`、`quant-strategies`）。

- **是否出现值得复刻/参考的工程架构**：是。`magnitude` 和 `colibri` 的“热专家在 GPU、温专家在 RAM、冷专家从 NVMe 流式加载”的分层推理架构，对金融领域需要本地运行大模型做研报分析、舆情处理、策略生成的企业场景有参考价值。`Hithink-Tech-Org/Financial-API` 的 API/MCP/CLI/Python 多形态数据服务设计也值得借鉴。

- **是否有明显骗局、过度营销或高风险项目**：`Carm1ne6/quant-strategies` 描述中声称“GPT-6.3 Astra agent 独立工作台、14 个 AQR/Bridgewater/WorldQuant 策略、10 个 SEC 13F/CFTC 机器人”，但项目仅 293 stars、51 forks，创建仅数天，营销话术明显夸大，需高度警惕。`CryptoPerpML` 涉及加密货币永续合约、杠杆相关标记，且无 license，风险较高。多个 awesome-list 类项目因关键词误匹配进入候选，实际与金融交易无关。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 141667 | +782 | +3131 | 无 | 设计系统/Agent 技能 | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 高：Agent 驱动的设计系统工程化 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 164686 | +591 | +2635 | Python | AI 技能/UI 设计 | 多平台专业 UI/UX 设计智能技能包 | 高：技能包产品化 | 低 |
| 3 | magnitudedev/magnitude | 21358 | +983 | +5476 | Rust | 推理引擎/量化研究 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：分层推理架构 | 低 |
| 4 | cursor/plugins | 25749 | +484 | +2770 | TypeScript | 插件规范/回测 | Cursor 插件规范与官方插件 | 中：Agent 插件生态 | 低 |
| 5 | PurpleDoubleD/locally-uncensored | 9677 | +362 | +2727 | TypeScript | 本地 AI/Agent | 桌面端一体化本地 AI 工作室 | 中：本地 Agent 工作台 | 低 |
| 6 | awesome-selfhosted/awesome-selfhosted | 346974 | +446 | +2057 | 无 | 自托管清单 | 可自托管的免费软件网络服务清单 | 低：误匹配，非交易项目 | 中 |
| 7 | elementalsouls/Claude-BugHunter | 39052 | +417 | +1797 | Python | 安全/Agent 技能 | Claude Code 漏洞挖掘与红队技能包 | 中：Agent 安全审计 | 低 |
| 8 | 51bodila/quant-trading-math | 4056 | +80 | +1833 | Python | 量化数学/回测 | 量化交易数学：10 级、50 公式、148 个 Python 函数 | 高：量化数学工程化 | 中 |
| 9 | Hithink-Tech-Org/Financial-API | 6588 | +789 | +1716 | HTML | 金融数据/AI Agent | 同花顺官方 A 股数据服务，支持 API/MCP/CLI | 高：金融数据 MCP 化 | 低 |
| 10 | vinta/awesome-python | 340566 | +267 | +1385 | Python | 清单 | Python 工具精选清单 | 低：误匹配，非交易项目 | 低 |
| 11 | avelino/awesome-go | 199997 | +237 | +1216 | Go | 清单 | Go 框架与库精选清单 | 低：误匹配 | 中 |
| 12 | codecrafters-io/build-your-own-x | 569641 | +289 | +1141 | Markdown | 教程清单 | 从零重建技术的教程集合 | 低：误匹配 | 中 |
| 13 | public-apis/public-apis | 505207 | +208 | +1090 | Python | API 清单 | 免费 API 集合清单 | 中：数据源发现 | 中 |
| 14 | JustVugg/colibri | 56862 | +294 | +1130 | C | 推理引擎 | MoE 模型分层推理引擎，C 语言实现 | 高：高性能本地推理 | 低 |
| 15 | shiyu-coder/Kronos | 49873 | +472 | +1188 | Python | 金融基础模型 | 金融市场语言基础模型 | 高：金融 LLM 方向 | 低 |
| 16 | GoogleChrome/modern-web-guidance | 30978 | +153 | +928 | 无 | Web 指南 | 编码 Agent 的 Web 最佳实践指南 | 低：误匹配 | 低 |
| 17 | nexu-io/open-design | 112526 | +187 | +722 | TypeScript | 协作设计/Agent | 协作式 AI 设计 Agent 工作空间 | 中：Agent 协作架构 | 低 |
| 18 | CopilotKit/OpenBot | 15874 | +57 | +840 | TypeScript | AI Bot/Agent | 开源可自托管 AI Bot 替代方案 | 高：Agent 治理与工具编排 | 中 |
| 19 | TauricResearch/TradingAgents | 126527 | +113 | +529 | TypeScript | 多 Agent 金融研究 | Agentic 金融研究框架 | 高：多 Agent 金融分析 | 低 |
| 20 | punkpeye/awesome-remote-mcp-servers | 5951 | +134 | +604 | 无 | MCP 清单 | 远程 MCP 服务器集合 | 中：MCP 生态观察 | 中 |
| 21 | Jakeschincariol/day-trader-skill | 12329 | +132 | +694 | Python | 日内交易/Claude 技能 | 11 个 Claude 日内交易技能 | 中：交易 Agent 技能化 | 低 |
| 22 | ripienaar/free-for-dev | 145753 | +139 | +502 | HTML | 清单 | SaaS/PaaS/IaaS 免费层清单 | 低：误匹配 | 低 |
| 23 | ruvnet/ruflo | 84533 | +125 | +530 | TypeScript | Agent 编排 | 多智能体集群与自主工作流框架 | 高：Agent 编排架构 | 低 |
| 24 | jaywcjlove/awesome-mac | 121130 | +93 | +534 | Swift | 清单 | macOS 软件精选清单 | 低：误匹配 | 低 |
| 25 | sfumato-ai/tela | 2272 | +157 | +623 | C++ | 推理引擎 | MiniMax-H3 裸机 CUDA 推理引擎 | 中：高性能推理 | 低 |
| 26 | kaankiziltug/logo-design-skill | 9489 | +111 | +447 | HTML | 设计技能 | Logo 设计 Agent 技能包 | 低：误匹配 | 低 |
| 27 | lukasz-madon/awesome-remote-job | 56142 | +60 | +769 | 无 | 清单 | 远程工作资源清单 | 低：误匹配 | 低 |
| 28 | hesreallyhim/awesome-claude-code | 60180 | +92 | +405 | Python | Claude Code 清单 | Claude Code 资源精选 | 中：Agent 生态观察 | 低 |
| 29 | ZhuLinsen/daily_stock_analysis | 77455 | +79 | +352 | Python | 股票分析/LLM | LLM 驱动的多市场股票智能分析系统 | 高：LLM 金融分析产品化 | 低 |
| 30 | headroomlabs-ai/headroom | 82194 | +75 | +370 | Python | Token 压缩 | LLM 输入前的工具输出/日志压缩 | 高：降低 Agent 推理成本 | 低 |
| 31 | RitOnchain/awesome-claude-trading | 4680 | +57 | +544 | Python | Claude 交易清单 | Claude 交易资源精选清单 | 中：交易 Agent 生态 | 低 |
| 32 | sickn33/agentic-awesome-skills | 51630 | +74 | +341 | Python | Agent 技能库 | 3823+ 可复用 AI Agent 技能 | 高：技能库工程化 | 低 |
| 33 | mw00/project-maya | 4141 | +93 | +297 | C++ | 本地 LLM | 8GB 显存起运行多款 MoE 大模型 | 中：本地推理 | 低 |
| 34 | punkpeye/awesome-mcp-servers | 99286 | +72 | +274 | 无 | MCP 清单 | MCP 服务器集合 | 中：MCP 生态观察 | 低 |
| 35 | serhii-londar/open-source-mac-os-apps | 52380 | +23 | +548 | JavaScript | 清单 | macOS 开源应用清单 | 低：误匹配 | 低 |
| 36 | rust-unofficial/awesome-rust | 61546 | +76 | +277 | Rust | 清单 | Rust 资源精选 | 低：误匹配 | 中 |
| 37 | garrytan/gbrain | 34450 | +57 | +290 | TypeScript | Agent 大脑 | OpenClaw/Hermes Agent 大脑 | 中：Agent 架构 | 低 |
| 38 | awesome-dsh-plugin/awesome-dsh-plugin | 26765 | +45 | +283 | JavaScript | 插件清单 | DeepSeek Harness 插件精选 | 低：误匹配 | 低 |
| 39 | HKUDS/Vibe-Trading | 40157 | +60 | +235 | Python | AI 交易/多 Agent | 个人交易 Agent 框架 | 高：多 Agent 交易研究 | 低 |
| 40 | sfumato-ai/seppia | 751 | +56 | +377 | C++ | 推理引擎 | Qwen4-35B 裸机 CUDA 推理 | 中：高性能推理 | 低 |
| 41 | awesomedata/awesome-public-datasets | 80997 | +58 | +170 | 无 | 数据集清单 | 高质量开放数据集清单 | 中：数据源发现 | 中 |
| 42 | HKUDS/Game-Anything | 8099 | +380 | 无 | JavaScript | 游戏学习/Agent | 玩游戏学任何东西 | 低：误匹配 | 低 |
| 43 | 51bodila/all-uncensored-ai | 7192 | +224 | 无 | Python | 本地 AI | 一键部署本地无审查 AI | 低：误匹配 | 低 |
| 44 | openbq-org/OpenBB | 76410 | +28 | +172 | Python | 金融数据平台 | 面向分析师、量化与 AI Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 45 | Carm1ne6/quant-strategies | 293 | +219 | 无 | Python | 量化策略/Agent | 声称的量化策略 Agent 合集 | 低：营销话术可疑 | 中 |
| 46 | code-yeongyu/oh-my-openagent | 71555 | +26 | +115 | TypeScript | Agent 编排 | 图工程 Agent 编排工具 | 中：Agent 编排 | 低 |
| 47 | fffaraz/awesome-cpp | 74945 | +21 | +78 | 无 | 清单 | C/C++ 资源精选 | 低：误匹配 | 低 |
| 48 | Developer-Y/cs-video-courses | 85191 | +8 | +33 | 无 | 课程清单 | 计算机科学视频课程清单 | 低：误匹配 | 中 |
| 49 | virattt/ai-hedge-fund | 65134 | +5 | +61 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 中：多 Agent 投资研究 | 低 |
| 50 | josephmisiti/awesome-machine-learning | 75020 | +4 | +24 | Python | 清单 | 机器学习资源精选 | 低：误匹配 | 低 |
| 51 | Linus-Ma/CryptoPerpML | 249 | +160 | 无 | Python | 加密永续/深度学习 | 加密货币永续合约深度学习 CTA 系统 | 中：CTA 研究框架 | 中 |
| 52 | vuejs/awesome-vue | 73418 | -5 | -19 | 无 | 清单 | Vue.js 资源精选 | 低：误匹配 | 低 |

## 3. 重点项目深度分析

### 3.1 Hithink-Tech-Org/Financial-API

- **解决什么问题**：为 A 股市场提供统一的金融数据访问层，覆盖实时行情、历史行情、财务报表、指数、板块、涨停等数据，面向 AI Agent、量化研究和应用开发。
- **为什么值得关注**：24h 涨星 +789，7d +1716，是候选项目中少有的“官方背景”金融数据服务。同花顺作为 A 股数据头部供应商，官方开源 API 对国内量化生态有实际意义。
- **技术栈/架构亮点**：同时提供 REST API、MCP、CLI 和 Python 包，并集成 DuckDB。MCP 形态意味着可以直接被 Claude Code、Codex 等 Agent 调用，是“金融数据即 Agent 工具”的典型实现。
- **是否适合借鉴**：非常适合。企业级 Agent 框架中，数据获取层可以借鉴其“多形态统一接口”设计——同一数据服务同时暴露 API、MCP、CLI，降低不同 Agent 的接入成本。
- **可能风险**：数据合规与授权边界需确认；HTML 作为主语言暗示仓库可能以文档为主，实际代码量需进一步核实；依赖同花顺官方服务稳定性。

### 3.2 magnitudedev/magnitude

- **解决什么问题**：让大模型在普通 Mac/PC 上运行，通过将模型分布在 GPU、RAM 和 SSD 上，降低本地推理的硬件门槛。
- **为什么值得关注**：24h 涨星 +983，7d +5476，是候选项目中涨星最猛的项目之一。Rust 实现，Apache-2.0 协议，活跃度高。
- **技术栈/架构亮点**：分层推理架构——热参数在 GPU、温参数在 RAM、冷参数从 SSD 流式加载。支持 Apple Silicon、NVIDIA、AMD、Intel 和纯 CPU。
- **是否适合借鉴**：适合。金融场景中，研报分析、舆情处理、合规审查等任务若需本地运行 LLM 以保护数据隐私，这种分层推理架构可以显著降低硬件成本。
- **可能风险**：推理性能与云端 GPU 仍有差距；项目较新，API 稳定性待观察；与金融业务无直接耦合，需要自行构建上层应用。

### 3.3 51bodila/quant-trading-math

- **解决什么问题**：将量化交易背后的数学体系工程化——10 个层级、50 个公式、148 个经过测试的 Python 函数，附带面试题。
- **为什么值得关注**：7d 涨星 +1833，创建仅一周左右（2026-12-09），说明市场对“量化数学系统化学习/复用”有强烈需求。
- **技术栈/架构亮点**：以“公式→Python 函数→测试”的方式组织，覆盖 Black-Scholes 等经典模型。MIT 协议，Python 实现。
- **是否适合借鉴**：适合作为量化团队的知识库和入职培训材料。其“公式-代码-测试”三位一体的组织方式，可以复用到企业内部策略库的文档化。
- **可能风险**：作为教学/研究工具，不应直接用于实盘；公式实现可能存在边界条件处理不足；项目极新，维护持续性未知。

### 3.4 TauricResearch/TradingAgents

- **解决什么问题**：构建面向金融研究的多 Agent 框架，将投资分析拆解为多个协作 Agent。
- **为什么值得关注**：126K stars 的成熟项目，近期仍有稳定涨星和 push。是“Agentic Finance Research”方向的代表性项目。
- **技术栈/架构亮点**：TypeScript 实现，Apache-2.0 协议。多 Agent 协作架构，将分析师、研究员、交易员等角色 Agent 化。
- **是否适合借鉴**：适合。其多 Agent 角色分工模式可以迁移到企业级投研 Agent 框架中，尤其是“研究-分析-决策”的流水线设计。
- **可能风险**：作为研究框架，信号质量未经实盘验证；多 Agent 系统的协调成本和 token 消耗较高；不应将输出直接视为交易信号。

### 3.5 HKUDS/Vibe-Trading

- **解决什么问题**：定位为“个人交易 Agent”，结合 LLM、MCP、多 Agent 和回测能力。
- **为什么值得关注**：HKUDS 出品，40K stars，近期持续 push。代表了学术机构在“LLM+交易”方向的探索。
- **技术栈/架构亮点**：Python 实现，集成 MCP、多 Agent、回测模块。topics 覆盖 ai-agent、algorithmic-trading、backtesting、fintech、llm、mcp、multi-agent。
- **是否适合借鉴**：适合作为“LLM 交易 Agent”的参考架构，尤其是 MCP 在交易工具接入中的使用方式。
- **可能风险**：学术研究属性强，策略有效性未经验证；回测结果可能存在过拟合；不应直接用于实盘。

### 3.6 ZhuLinsen/daily_stock_analysis

- **解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板和自动推送，支持零成本定时运行。
- **为什么值得关注**：77K stars，持续活跃。是“LLM+股票分析”产品化程度较高的开源项目，面向 A 股用户。
- **技术栈/架构亮点**：Python 实现，整合多源数据、LLM 分析、看板可视化和自动推送。强调“零成本定时运行”，说明在成本控制上有工程考量。
- **是否适合借鉴**：适合。其“数据采集→LLM 分析→看板展示→自动推送”的流水线，可以作为企业级投研日报 Agent 的 MVP 参考。
- **可能风险**：LLM 生成的股票分析可能存在幻觉；自动推送若被误用可能构成投资建议合规风险；数据源稳定性需关注。

### 3.7 headroomlabs-ai/headroom

- **解决什么问题**：在工具输出、日志、文件和 RAG 块进入 LLM 之前进行压缩，减少 token 消耗。
- **为什么值得关注**：82K stars，近期持续活跃。直接解决 Agent 推理成本问题，对金融领域大量数据处理场景有实际价值。
- **技术栈/架构亮点**：提供库、代理和 MCP 服务器三种形态。声称对编码 Agent 减少 20% token，对 JSON 减少 60-95% token。
- **是否适合借鉴**：非常适合。金融 Agent 需要处理大量行情数据、财报、新闻，token 压缩可以显著降低推理成本。其“库+代理+MCP”的多形态设计也值得参考。
- **可能风险**：压缩可能损失关键信息，金融场景需验证压缩后 LLM 输出质量；代理模式引入额外延迟。

### 3.8 CopilotKit/OpenBot

- **解决什么问题**：提供开源、可自托管的 AI Bot 替代方案，支持任意 Agent、任意模型、任意工具。
- **为什么值得关注**：CopilotKit 出品，近期 7d 涨星 +840。代表了“AI Bot 基础设施开源化”的趋势。
- **技术栈/架构亮点**：TypeScript 实现，集成 AG-UI、Agent 治理、浏览器自动化、生成式 UI 和 MCP。强调“生产就绪、完全可定制”。
- **是否适合借鉴**：适合。金融场景中，若需要构建面向内部或客户的投资研究助手，其 Agent 治理和工具编排能力可以借鉴。
- **可能风险**：作为通用 Bot 框架，金融合规能力需自行构建；自托管部署的运维成本需评估。

### 3.9 openbq-org/OpenBB

- **解决什么问题**：面向分析师、量化研究员和 AI Agent 的开放数据平台，覆盖股票、期权、加密货币、固定收益、宏观经济等。
- **为什么值得关注**：76K stars 的成熟金融数据基础设施项目，近期仍有活跃。是“金融数据平台开源化”的代表。
- **技术栈/架构亮点**：Python 实现，覆盖多资产类别。topics 显示支持 AI、衍生品、经济学、股票、量化金融等。
- **是否适合借鉴**：适合。作为金融数据基础设施的参考架构，其多资产数据统一接入模式值得企业级平台借鉴。
- **可能风险**：数据源授权和合规需自行确认；项目维护活跃度近期有所下降（pushed_at 为 2026-11-29）；部分数据源可能需要付费订阅。

### 3.10 Linus-Ma/CryptoPerpML

- **解决什么问题**：加密货币永续合约的深度学习 CTA 系统，包含 PyTorch、前向验证、事件驱动回测、组合风险控制和云端模拟交易。
- **为什么值得关注**：24h 涨星 +160，虽然基数小（249 stars），但作为新项目展示了“深度学习+加密永续+完整研究流程”的工程化尝试。
- **技术栈/架构亮点**：Python 实现，覆盖数据工程、深度学习、回测、风险管理和模拟交易全流程。包含离线回放功能。
- **是否适合借鉴**：其“前向验证+事件驱动回测+组合风险控制”的研究流程设计值得参考，尤其是 walk-forward validation 在加密 CTA 中的应用。
- **可能风险**：涉及加密货币永续合约和杠杆，风险标记包含 leverage_or_grid_related；无 license，使用和分发权限不明；项目极新，代码质量未经验证；深度学习策略极易过拟合。

## 4. 趋势归纳

### 技术趋势

1. **Agent 技能工程化**：从 `awesome-design-md` 到 `agentic-awesome-skills`，技能包正在成为标准化的 Agent 扩展单元，具备目录发现、版本管理、跨平台兼容（Claude Code、Codex、Cursor、Gemini CLI）等特征。
2. **本地推理分层化**：`magnitude`、`colibri`、`project-maya`、`seppia` 等项目共同指向“GPU/RAM/SSD 分层推理”的技术方向，目标是在消费级硬件上运行大模型。
3. **MCP 成为金融数据接入标准**：`Financial-API`、`Vibe-Trading`、`OpenBot` 等项目都将 MCP 作为核心集成方式，金融数据服务正在 MCP 化。
4. **Token 压缩成为 Agent 成本控制关键**：`headroom` 的快速增长说明，随着 Agent 处理的数据量增大，token 优化正在成为独立的技术赛道。

### 产品趋势

1. **“技能包即产品”**：多个高星项目的核心交付物是技能包而非传统软件，产品形态从“应用”转向“Agent 能力扩展”。
2. **金融数据服务多形态化**：同一数据服务同时提供 API、MCP、CLI、Python 包，以覆盖不同类型的消费者（人类开发者、Agent、脚本）。
3. **本地优先与隐私保护**：`locally-uncensored`、`all-uncensored-ai`、`project-maya` 等项目强调本地运行、离线可用、隐私保护，反映了对云端依赖和审查的担忧。

### 量化/交易策略趋势

1. **LLM 与多 Agent 交易研究持续升温**：`TradingAgents`、`Vibe-Trading`、`ai-hedge-fund`、`daily_stock_analysis` 等项目表明，LLM 在投资研究中的应用正在从“单 Agent 分析”向“多 Agent 协作”演进。
2. **量化数学知识体系化**：`quant-trading-math` 的快速增长说明，市场对系统化、可测试的量化数学实现有需求。
3. **深度学习 CTA 在加密市场探索**：`CryptoPerpML` 代表了将深度学习应用于加密永续合约 CTA 的方向，但风险较高。

### AI Agent 与自动化交易结合趋势

1. **交易技能包出现**：`day-trader-skill`、`awesome-claude-trading`、`quant-strategies` 等项目将交易能力封装为 Agent 技能，降低了 Agent 参与交易研究的门槛。
2. **MCP 作为交易工具接入层**：多个交易相关项目通过 MCP 接入行情、新闻、回测等工具，MCP 正在成为 Agent 与交易系统之间的标准接口。
3. **Agent 治理与安全审计需求上升**：`Claude-BugHunter` 的快速增长说明，随着 Agent 在金融等敏感领域的应用扩大，Agent 安全审计正在成为独立需求。

### 值得后续做原型验证的方向

1. **金融数据 MCP 服务器**：基于 `Financial-API` 的模式，构建企业内部金融数据 MCP 服务器，统一服务人类分析师和 AI Agent。
2. **投研日报 Agent**：参考 `daily_stock_analysis`，构建“数据采集→LLM 分析→看板→推送”的企业级投研日报流水线。
3. **Token 压缩中间层**：参考 `headroom`，在金融 Agent 的数据处理链路中引入 token 压缩，验证成本降低与输出质量之间的平衡。
4. **本地化金融 LLM 推理**：参考 `magnitude`/`colibri` 的分层推理架构，探索在本地硬件上运行金融领域 LLM 的可行性。

## 5. 今日灵感清单

1. **MVP：金融数据 MCP 服务器**：参考 `Hithink-Tech-Org/Financial-API`，用 FastAPI + MCP 构建一个内部金融数据服务，同时暴露 REST API 和 MCP 接口，让 Claude Code/Codex 能直接查询行情和财报。

2. **MVP：投研日报 Agent**：参考 `daily_stock_analysis`，用 Codex 自动搭建一个“多源数据采集→LLM 分析→Markdown 日报→自动推送”的流水线，先跑通 A 股或美股的日报生成。

3. **调研：Agent 技能包的工程化标准**：深入研究 `agentic-awesome-skills` 和 `awesome-design-md` 的技能包组织方式，总结出一套企业内部 Agent 技能包的目录结构、版本管理和分发规范。

4. **调研：分层推理架构在金融场景的适用性**：研究 `magnitude` 和 `colibri` 的技术方案，评估在本地运行金融 LLM（如 Kronos 类模型）进行研报分析、舆情处理的可行性。

5. **Demo：Token 压缩在金融 Agent 中的应用**：参考 `headroom`，在金融数据处理链路中引入 token 压缩，对比压缩前后 LLM 分析质量和推理成本的变化。

6. **Demo：多 Agent 投资研究流水线**：参考 `TradingAgents` 和 `Vibe-Trading`，用 Codex 搭建一个“宏观分析 Agent + 行业研究 Agent + 个股分析 Agent + 风控 Agent”的协作原型，输出结构化研究报告。

7. **Watchlist：量化数学知识库**：将 `quant-trading-math` 加入 watchlist，评估其公式覆盖范围和代码质量，考虑将其作为团队内部量化数学培训的基础材料。

8. **调研：MCP 在交易工具接入中的安全边界**：研究 `OpenBot` 和 `Vibe-Trading` 中 MCP 的使用方式，总结交易场景下 MCP 工具调用的权限控制和安全审计要点。

9. **Demo：Agent 安全审计技能包**：参考 `Claude-BugHunter` 的技能包组织方式，构建一个面向金融 Agent 的安全审计技能包，覆盖 API key 泄露检测、权限越界检查、敏感数据暴露扫描等。

10. **Watchlist：Kronos 金融基础模型**：将 `shiyu-coder/Kronos` 加入 watchlist，关注金融领域基础模型的进展，评估其在市场预测、风险建模等任务上的能力边界。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| Hithink-Tech-Org/Financial-API | 官方 A 股数据服务，MCP 形态，对国内量化 Agent 有直接价值 |
| magnitudedev/magnitude | 分层推理架构代表，涨星迅猛，技术方向有前瞻性 |
| 51bodila/quant-trading-math | 量化数学系统化工程，适合作为知识库和培训材料 |
| TauricResearch/TradingAgents | 多 Agent 金融研究框架的成熟代表 |
| HKUDS/Vibe-Trading | 学术机构在 LLM+交易方向的探索，MCP 集成值得关注 |
| headroomlabs-ai/headroom | Token 压缩对金融 Agent 成本控制有实际价值 |
| CopilotKit/OpenBot | Agent 治理与工具编排的开源参考 |
| shiyu-coder/Kronos | 金融基础模型方向，长期跟踪 |
| openbq-org/OpenBB | 金融数据基础设施的成熟开源方案 |
| ZhuLinsen/daily_stock_analysis | LLM 股票分析产品化程度较高的参考 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

**特别警示**：

- `Carm1ne6/quant-strategies` 的描述包含大量夸大营销话术（声称 GPT-6.3 Astra agent、AQR/Bridgewater/WorldQuant 策略），但项目仅 293 stars、创建数天，应视为高风险/过度营销项目，不建议直接采用。
- `CryptoPerpML` 涉及加密货币永续合约和杠杆，且无 license，风险标记包含 leverage_or_grid_related，不建议直接运行。
- 多个 awesome-list 类项目（如 `awesome-selfhosted`、`awesome-go`、`build-your-own-x`、`public-apis` 等）因关键词误匹配进入候选，与金融交易无直接关系，不应作为交易项目参考。
- `day-trader-skill`、`quant-strategies` 等交易技能包项目，其策略有效性未经独立验证，回测结果可能存在过拟合和幸存者偏差。

## 8. 数据质量说明

- **基线数据**：本次报告使用了 `baseline_1d`（2026-12-15）和 `baseline_7d`（2026-12-09）两个基线文件，1 日和 7 日涨星数据基本完整。
- **缺失数据**：部分项目（如 `Game-Anything`、`all-uncensored-ai`、`quant-strategies`、`CryptoPerpML`）的 `star_delta_7d` 为 null，原因是这些项目创建时间晚于 7 日基线日期，无法计算 7 日涨星。所有项目的 `star_delta_30d` 均为 null，说明本次数据未提供 30 日基线。
- **样本偏差**：候选项目通过关键词匹配（如 "quant"、"trading bot"、"backtesting"、"fintech" 等）筛选，导致大量 awesome-list 类项目因 README 或 topics 中包含匹配关键词而进入候选，实际与金融交易无关。这会造成“高 star 清单类项目占据榜单”的偏差。
- **分类可信度**：`category_guess` 字段为自动分类结果，存在误分类。例如 `awesome-design-md` 被标记为 crypto_trading/fintech_product，但其实际内容是设计系统文件集合，与金融交易无关。
- **风险标记可信度**：`risk_flags` 字段基于关键词自动标记，如 `trading_bot`、`crypto_related` 等标记可能因 README 中出现相关词汇而触发，不一定代表项目本身具有实际风险。
