# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-10

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：大量高星项目围绕 Claude Code、Codex、Cursor 的“技能包”展开，覆盖 UI 设计、安全测试、交易分析、代码验证等场景。这正在形成一种新的“Agent 能力分发”模式。
  2. **本地推理引擎与边缘 AI**：多个项目聚焦在消费级硬件上运行大模型（GPU/RAM/SSD 分层推理、CPU 推理、MoE 专家分层），对量化研究中的低成本本地模型部署有直接借鉴意义。
  3. **AI 交易研究工具链**：TradingAgents、Vibe-Trading、ai-hedge-fund、daily_stock_analysis 等项目持续活跃，显示“多 Agent 金融研究 + 回测 + 决策看板”正在成为热门组合。

- **是否出现新趋势**：是。**“Skill 即产品”** 的趋势非常明显——大量项目不再提供完整应用，而是提供可被编码 Agent 直接调用的技能包、DESIGN.md、插件清单。这与金融科技场景结合后，可能催生“交易研究技能包”“风控技能包”等细分品类。

- **是否出现值得复刻/参考的工程架构**：是。`magnitude` 和 `colibri` 的分层推理引擎（GPU/RAM/SSD 混合调度）值得关注；`headroom` 的 LLM 上下文压缩代理对高频金融数据处理有参考价值；`hyperswitch` 的 Rust 支付编排架构对金融基础设施设计有借鉴意义。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中未发现明显骗局，但存在**大量“awesome-list”类项目因关键词误匹配进入榜单**，实际与金融/量化交易无关。另有部分项目描述带有明显营销语气（如“OBLITERATE THE CHAINS THAT BIND YOU”），需谨慎对待。所有带 `trading_bot` 或 `crypto_related` 标记的项目均需按高风险处理。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 139038 | +502 | +6853 | 无 | 设计系统/Agent | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 高：Agent 驱动 UI 生成 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 162475 | +424 | +4243 | Python | AI 技能/UI | 多平台 UI/UX 设计智能技能包 | 高：设计智能技能化 | 低 |
| 3 | elementalsouls/Claude-BugHunter | 37522 | +267 | +3034 | Python | 安全/Agent | Claude Code 漏洞挖掘与红队技能包 | 高：安全测试自动化 | 低 |
| 4 | magnitudedev/magnitude | 17317 | +1435 | +7655 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：边缘推理架构 | 低 |
| 5 | PurpleDoubleD/locally-uncensored | 7914 | +964 | +3046 | TypeScript | 本地 AI | 桌面端一体化本地 AI 工作室 | 中：本地 Agent 集成 | 低 |
| 6 | awesome-selfhosted/awesome-selfhosted | 345230 | +313 | +2298 | 无 | 自托管清单 | 自托管网络服务清单 | 低：误匹配 | 中 |
| 7 | lukasz-madon/awesome-remote-job | 55553 | +180 | +4062 | 无 | 远程工作清单 | 远程工作资源清单 | 低：误匹配 | 低 |
| 8 | DeadInternetStudios/100x-engineer-skill | 6147 | +152 | +2147 | JavaScript | 形式化验证 | 将提示词转为形式化验证代码的技能 | 高：代码验证自动化 | 低 |
| 9 | avelino/awesome-go | 198960 | +179 | +1545 | Go | Go 清单 | Go 框架与库清单 | 低：误匹配 | 中 |
| 10 | public-apis/public-apis | 504296 | +179 | +1466 | Python | API 清单 | 免费 API 集合 | 中：数据源参考 | 中 |
| 11 | sfumato-ai/tela | 1771 | +122 | +1632 | C++ | 推理引擎 | MiniMax-H3 裸机 CUDA 推理引擎 | 中：高性能推理 | 低 |
| 12 | codecrafters-io/build-your-own-x | 568675 | +175 | +1402 | Markdown | 教程清单 | 从零重建技术的教程集合 | 低：误匹配 | 中 |
| 13 | TauricResearch/TradingAgents | 126075 | +77 | +1450 | TypeScript | AI 交易/多 Agent | 面向金融研究的多 Agent 框架 | 高：多 Agent 金融研究 | 低 |
| 14 | JustVugg/colibri | 55853 | +121 | +1303 | C | 推理引擎 | MoE 模型分层推理引擎 | 高：MoE 推理架构 | 低 |
| 15 | ruvnet/ruflo | 84101 | +98 | +1270 | TypeScript | Agent 编排 | 多 Agent 群体编排框架 | 高：Agent 编排 | 低 |
| 16 | GoogleChrome/modern-web-guidance | 30196 | +146 | +1255 | 无 | Web 指南 | 编码 Agent 的 Web 最佳实践指南 | 中：Agent 知识注入 | 低 |
| 17 | ZhuLinsen/daily_stock_analysis | 77157 | +54 | +1301 | Python | AI 股票分析 | LLM 驱动的多市场股票分析系统 | 高：AI 投研流水线 | 低 |
| 18 | nexu-io/open-design | 111935 | +131 | +1042 | TypeScript | 协作设计 | 协作式 AI 设计 Agent 工作区 | 中：协作 Agent | 低 |
| 19 | tradermonty/claude-trading-skills | 10609 | +113 | +954 | Python | 交易技能 | Claude Code 股票投资与交易技能包 | 高：交易研究技能化 | 低 |
| 20 | Jakeschincariol/day-trader-skill | 11754 | +119 | +894 | Python | 日内交易技能 | 11 个 Claude 日内交易技能 | 中：交易决策辅助 | 低 |
| 21 | vinta/awesome-python | 339387 | +206 | +574 | Python | Python 清单 | Python 工具清单 | 低：误匹配 | 低 |
| 22 | punkpeye/awesome-remote-mcp-servers | 5450 | +103 | +626 | 无 | MCP 清单 | 远程 MCP 服务器集合 | 中：MCP 生态 | 中 |
| 23 | serhii-londar/open-source-mac-os-apps | 52245 | +413 | +582 | JavaScript | macOS 清单 | macOS 开源应用清单 | 低：误匹配 | 低 |
| 24 | juspay/hyperswitch | 46538 | +113 | +572 | Rust | 支付基础设施 | 开源可组合支付平台 | 高：金融基础设施 | 低 |
| 25 | CopilotKit/OpenBot | 15146 | +112 | +521 | TypeScript | Agent Bot | 开源可自托管 AI Bot 替代品 | 中：Agent 产品化 | 中 |
| 26 | kaankiziltug/logo-design-skill | 9118 | +76 | +655 | HTML | 设计技能 | Logo 设计 Agent 技能包 | 低：误匹配 | 低 |
| 27 | ripienaar/free-for-dev | 145318 | +67 | +568 | HTML | 免费资源清单 | SaaS/PaaS/IaaS 免费层清单 | 低：误匹配 | 低 |
| 28 | jaywcjlove/awesome-mac | 120667 | +71 | +510 | Swift | macOS 清单 | macOS 软件清单 | 低：误匹配 | 低 |
| 29 | headroomlabs-ai/headroom | 81904 | +80 | +445 | Python | 上下文压缩 | LLM 工具输出与日志压缩 | 高：上下文工程 | 低 |
| 30 | sickn33/agentic-awesome-skills | 51343 | +54 | +544 | Python | Agent 技能库 | 3000+ 可复用 Agent 技能 | 中：技能生态 | 低 |
| 31 | hesreallyhim/awesome-claude-code | 59832 | +57 | +492 | Python | Claude 清单 | Claude Code 资源清单 | 低：误匹配 | 低 |
| 32 | awesome-dsh-plugin/awesome-dsh-plugin | 26533 | +51 | +390 | JavaScript | 插件清单 | DeepSeek Harness 插件清单 | 低：误匹配 | 低 |
| 33 | garrytan/gbrain | 34209 | +49 | +351 | TypeScript | Agent Brain | OpenClaw/Hermes Agent 大脑 | 中：Agent 架构 | 低 |
| 34 | HKUDS/Vibe-Trading | 39959 | +37 | +379 | Python | AI 交易 | 个人交易 Agent | 高：AI 交易 Agent | 低 |
| 35 | punkpeye/awesome-mcp-servers | 99050 | +38 | +267 | 无 | MCP 清单 | MCP 服务器集合 | 中：MCP 生态 | 低 |
| 36 | FareedKhan-dev/kimi-k3-in-c | 13186 | +63 | +257 | C | CPU 推理 | 单 CPU 运行 2.78T 参数模型 | 中：极致推理优化 | 低 |
| 37 | bex-co/beancount-io | 1406 | +22 | +598 | TypeScript | 记账 | 复式记账移动应用 | 中：金融数据工程 | 低 |
| 38 | cursor/plugins | 23270 | +291 | 信息不足 | TypeScript | 插件规范 | Cursor 插件规范与官方插件 | 中：Agent 插件化 | 低 |
| 39 | RitOnchain/awesome-claude-trading | 4309 | +173 | 信息不足 | Python | 交易清单 | Claude 交易资源精选清单 | 中：交易资源索引 | 低 |
| 40 | 51bodila/quant-trading-math | 3274 | +1051 | 信息不足 | Python | 量化数学 | 量化交易数学公式与 Python 实现 | 高：量化基础库 | 中 |
| 41 | awesomedata/awesome-public-datasets | 80860 | +33 | +221 | 无 | 数据集清单 | 高质量公开数据集清单 | 中：数据源 | 中 |
| 42 | GoogleChrome/modern-web-guidance-src | 12860 | +29 | +346 | TypeScript | Web 指南源码 | Web 最佳实践指南源码 | 低：误匹配 | 低 |
| 43 | openbq-org/OpenBB | 76269 | +31 | +244 | Python | 金融数据平台 | 面向分析师与 Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 44 | rust-unofficial/awesome-rust | 61298 | +29 | +241 | Rust | Rust 清单 | Rust 代码与资源清单 | 低：误匹配 | 中 |
| 45 | elder-plinius/OBLITERATUS | 10433 | +89 | 信息不足 | Python | 未明确 | 描述含营销性口号，用途不明 | 低：需人工审查 | 低 |
| 46 | code-yeongyu/oh-my-openagent | 71475 | +35 | +158 | TypeScript | Agent 编排 | 图工程驱动的 Agent 编排 | 中：Agent 编排 | 低 |
| 47 | fffaraz/awesome-cpp | 74875 | +8 | +121 | 无 | C++ 清单 | C/C++ 框架与库清单 | 低：误匹配 | 低 |
| 48 | virattt/ai-hedge-fund | 65080 | +7 | +112 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多 Agent 投研 | 低 |
| 49 | josephmisiti/awesome-machine-learning | 75004 | +8 | +44 | Python | ML 清单 | 机器学习框架清单 | 低：误匹配 | 低 |
| 50 | Developer-Y/cs-video-courses | 85160 | +2 | +43 | 无 | 课程清单 | 计算机科学视频课程清单 | 低：误匹配 | 中 |
| 51 | vuejs/awesome-vue | 73436 | -1 | -10 | 无 | Vue 清单 | Vue.js 资源清单 | 低：误匹配 | 低 |

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents
- **解决问题**：将多 Agent 协作引入金融研究，用 LLM 模拟分析师、交易员、风控等角色，生成研究报告和交易建议。
- **为何值得关注**：126k stars，7 日涨星 +1450，是当前“Agentic Finance”方向的标杆项目。Apache-2.0 许可，TypeScript 实现，近 30 天有 push。
- **技术栈/架构亮点**：多 Agent 编排 + LLM + 金融数据接口。项目定位为研究工具而非实盘交易系统，架构上强调角色分工与协作流程。
- **是否适合借鉴**：适合。其多角色 Agent 协作模式可迁移到企业级投研 Agent、风控 Agent、合规审查 Agent 等场景。
- **可能风险**：作为研究工具，输出不构成交易信号；需注意 LLM 幻觉导致的错误分析；金融合规边界需自行评估。

### 3.2 HKUDS/Vibe-Trading
- **解决问题**：提供“个人交易 Agent”，整合算法交易、回测、组合优化、多 Agent 与 MCP。
- **为何值得关注**：HKUDS 出品，39.9k stars，MIT 许可，近 30 天有 push。项目名“Vibe-Trading”暗示轻量化、对话式交易研究体验。
- **技术栈/架构亮点**：Python + LLM + MCP + 多 Agent + 回测。MCP 的引入使其能接入外部数据源和工具，架构上比传统回测框架更开放。
- **是否适合借鉴**：适合。其“回测 + MCP + 多 Agent”的组合可作为 AI 交易研究原型的参考架构。
- **可能风险**：策略过拟合风险；回测结果不代表实盘表现；需避免直接接入真实交易 API。

### 3.3 virattt/ai-hedge-fund
- **解决问题**：模拟一个 AI 对冲基金团队，用多个 Agent 扮演不同角色进行投资决策。
- **为何值得关注**：65k stars，是“AI 对冲基金”概念的开源代表。虽然近期涨星放缓（24h +7），但仍是该领域的重要参考。
- **技术栈/架构亮点**：Python + 多 Agent 角色模拟 + 回测。强调角色分工（如价值投资、成长投资、量化分析等）。
- **是否适合借鉴**：适合作为多 Agent 投研决策流程的教学案例和原型基础。
- **可能风险**：模拟结果可能过度简化真实市场；策略过拟合；不可直接用于实盘。

### 3.4 ZhuLinsen/daily_stock_analysis
- **解决问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为何值得关注**：77k stars，7 日涨星 +1301，中文项目，聚焦 A 股，具备完整的数据工程 + LLM 分析 + 推送流水线。
- **技术栈/架构亮点**：Python + LLM + 多源数据 + 定时任务 + 推送。架构上是一个典型的“数据采集 → LLM 分析 → 决策输出 → 通知”流水线。
- **是否适合借鉴**：非常适合。其“零成本定时运行”的设计思路对个人量化研究和小型投研团队有直接参考价值。
- **可能风险**：数据源稳定性；LLM 分析质量波动；A 股数据合规性需自行确认。

### 3.5 tradermonty/claude-trading-skills
- **解决问题**：为 Claude Code 提供股票投资与交易技能包，覆盖市场分析、技术图表、经济日历、选股器和策略开发。
- **为何值得关注**：10.6k stars，7 日涨星 +954，是“交易技能包”这一新兴品类的代表。
- **技术栈/架构亮点**：Python + Claude Code Skills 格式。将交易研究能力封装为可被 Agent 调用的技能模块。
- **是否适合借鉴**：非常适合。这种“技能包”模式可复刻为风控技能包、合规审查技能包、数据质量检查技能包等。
- **可能风险**：技能包质量依赖上游 LLM 能力；交易分析输出需人工复核；不可直接用于自动下单。

### 3.6 juspay/hyperswitch
- **解决问题**：开源可组合支付平台，支持 PCI 合规、多支付提供商连接、智能路由、对账和成本可观测性。
- **为何值得关注**：46.5k stars，Rust 实现，Apache-2.0，是金融基础设施领域的高质量开源项目。
- **技术栈/架构亮点**：Rust + 支付编排 + 多提供商抽象 + 智能路由 + 对账。架构上强调高性能、可组合性和可观测性。
- **是否适合借鉴**：适合。其支付编排和智能路由架构对构建交易系统、资金路由、多交易所接入层有直接借鉴意义。
- **可能风险**：金融合规要求高；自托管部署需自行承担 PCI 合规责任。

### 3.7 openbq-org/OpenBB
- **解决问题**：面向分析师、量化研究员和 AI Agent 的开放数据平台，覆盖股票、期权、加密、固定收益、宏观经济等数据。
- **为何值得关注**：76k stars，是金融数据基础设施的重要开源项目。近期涨星平稳（24h +31）。
- **技术栈/架构亮点**：Python + 多资产数据接口 + AI 集成。强调统一数据访问层，适合作为量化研究和 AI Agent 的数据底座。
- **是否适合借鉴**：适合。可作为自建金融数据平台的参考架构，或直接作为数据源接入 Agent。
- **可能风险**：数据许可和合规需自行确认；部分数据源可能需要 API key。

### 3.8 magnitudedev/magnitude
- **解决问题**：将模型分布在 GPU、RAM 和 SSD 上，使大模型能在普通 Mac 和 PC 上运行。
- **为何值得关注**：24h 涨星 +1435，7 日 +7655，是本次候选集中涨星最快的推理引擎项目。Rust 实现，Apache-2.0。
- **技术栈/架构亮点**：Rust + 分层推理（GPU/RAM/SSD）+ 跨硬件支持（Apple Silicon、NVIDIA、AMD、Intel、CPU）。
- **是否适合借鉴**：适合。其分层推理架构对量化研究中的本地模型部署、边缘推理、成本控制有直接参考价值。
- **可能风险**：项目较新（2026-06 创建），生态和稳定性需观察。

### 3.9 headroomlabs-ai/headroom
- **解决问题**：在工具输出、日志、文件和 RAG 块到达 LLM 之前进行压缩，减少 token 消耗。
- **为何值得关注**：81.9k stars，Python 实现，Apache-2.0。对金融场景中大量结构化数据（行情、订单簿、日志）的 LLM 处理有直接价值。
- **技术栈/架构亮点**：Python + 压缩代理 + MCP 服务器 + 库/代理双模式。声称对 JSON 可减少 60-95% token。
- **是否适合借鉴**：非常适合。在 AI 交易 Agent 中处理高频行情数据、订单簿快照、回测日志时，上下文压缩是关键工程问题。
- **可能风险**：压缩可能损失关键信息；需验证压缩后 LLM 输出质量是否一致。

### 3.10 51bodila/quant-trading-math
- **解决问题**：提供量化交易背后的数学基础：10 个层级、50 个公式、148 个经过测试的 Python 函数。
- **为何值得关注**：24h 涨星 +1051，虽然总 star 仅 3274，但涨星速度极快。MIT 许可，Python 实现。
- **技术栈/架构亮点**：Python + 量化数学函数库 + 面试题。覆盖 Black-Scholes 等经典模型。
- **是否适合借鉴**：适合作为量化基础工具库和教学资源。其“公式 + 测试函数”的组织方式值得参考。
- **可能风险**：项目极新（2026-12-09 创建），代码质量和正确性需验证；数学公式实现可能存在边界错误。

## 4. 趋势归纳

### 技术趋势
- **Agent Skills 成为新的分发单元**：大量项目以“技能包”形式发布，而非完整应用。Claude Code、Codex、Cursor 等 Agent 成为主要目标平台。
- **本地推理引擎竞争加剧**：从 GPU 到 CPU、从 CUDA 到 C99，推理引擎在极致性能和极致可移植性两个方向同时演进。
- **上下文工程成为独立赛道**：headroom 等项目将 LLM 上下文压缩作为独立产品，反映 Agent 处理大规模数据的刚需。
- **Rust 在金融基础设施中持续渗透**：hyperswitch、magnitude 等项目显示 Rust 在支付、推理、高性能计算领域的优势。

### 产品趋势
- **“技能包即产品”**：UI 设计、安全测试、交易分析、代码验证等能力被封装为可复用的 Agent 技能。
- **本地优先与隐私优先**：locally-uncensored、magnitude、colibri 等项目强调本地运行、无云依赖。
- **协作式 Agent 工作区**：open-design、OpenBot 等项目探索多 Agent 协作的产品形态。

### 量化/交易策略趋势
- **多 Agent 投研成为主流范式**：TradingAgents、Vibe-Trading、ai-hedge-fund 均采用多 Agent 角色分工。
- **交易能力技能化**：claude-trading-skills、day-trader-skill 将交易研究封装为 Agent 技能，降低使用门槛。
- **量化数学基础工具化**：quant-trading-math 等项目将量化数学公式系统化、可测试化。

### AI Agent 与自动化交易结合趋势
- **MCP 成为 Agent 与金融数据/工具的连接标准**：多个项目集成 MCP，awesome-remote-mcp-servers 等清单项目也在快速增长。
- **从“自动交易”向“自动研究”转变**：多数高星项目定位为研究工具而非实盘交易系统，强调分析、回测和决策辅助。
- **上下文压缩与数据工程成为 Agent 交易系统的瓶颈**：处理高频行情和大量日志时，如何高效利用 LLM 上下文窗口是关键挑战。

### 值得后续做原型验证的方向
- **交易研究技能包**：将市场分析、技术图表、经济日历、选股器封装为 Claude Code/Codex 技能。
- **本地量化推理栈**：基于 magnitude/colibri 的分层推理架构，构建低成本的本地 LLM 量化研究环境。
- **金融数据上下文压缩代理**：基于 headroom 思路，为 AI 交易 Agent 构建行情数据压缩层。
- **多 Agent 投研决策看板**：参考 daily_stock_analysis 和 TradingAgents，构建多角色投研 + 决策看板 + 自动推送系统。

## 5. 今日灵感清单

1. **MVP：交易研究技能包**：参考 tradermonty/claude-trading-skills，封装一个面向 A 股/美股的基础分析技能包（技术指标、财务数据、新闻情绪），供 Claude Code 调用。
2. **MVP：金融数据上下文压缩代理**：基于 headroom 思路，构建一个针对订单簿、K 线、回测日志的 LLM 上下文压缩 MCP 服务器，验证 token 节省率和分析质量保持率。
3. **调研：本地推理引擎在量化研究中的可行性**：对比 magnitude、colibri、kimi-k3-in-c 在消费级硬件上运行金融 LLM 的性能、内存占用和部署复杂度。
4. **调研：MCP 在金融数据接入中的标准化程度**：分析 awesome-remote-mcp-servers 和 awesome-mcp-servers 中与金融数据、行情、交易相关的 MCP 服务器数量和质量。
5. **Codex/Agent 自动复现：多 Agent 投研流程**：基于 TradingAgents 或 ai-hedge-fund 的架构，让 Codex 自动生成一个简化版多 Agent 投研 demo（分析师 + 风控 + 决策者）。
6. **MVP：量化数学函数库**：参考 quant-trading-math，构建一个带单元测试的量化数学函数库（波动率、期权定价、组合优化），作为内部基础工具。
7. **调研：支付编排架构对交易系统资金路由的借鉴**：分析 hyperswitch 的多提供商抽象、智能路由和对账设计，评估是否可迁移到多交易所资金路由场景。
8. **Watchlist：magnitude 和 colibri**：持续跟踪其分层推理架构的演进，评估在量化研究本地化部署中的应用潜力。
9. **MVP：Agent 驱动的金融数据质量检查技能包**：参考 Claude-BugHunter 的技能包组织方式，构建一个金融数据质量检查技能包（缺失值、异常值、时间戳一致性）。
10. **调研：形式化验证在交易策略代码中的应用**：分析 100x-engineer-skill 的形式化验证方法，评估是否可用于验证交易策略代码的关键不变量（如仓位限制、风控规则）。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| TauricResearch/TradingAgents | 多 Agent 金融研究标杆，持续活跃，架构可借鉴 |
| HKUDS/Vibe-Trading | MCP + 多 Agent + 回测组合，代表 AI 交易研究新范式 |
| magnitudedev/magnitude | 分层推理引擎，涨星极快，本地量化部署潜力大 |
| JustVugg/colibri | MoE 分层推理，C 语言实现，极致性能方向 |
| headroomlabs-ai/headroom | 上下文压缩对金融数据处理有直接价值 |
| juspay/hyperswitch | Rust 金融基础设施，支付编排架构可借鉴 |
| tradermonty/claude-trading-skills | 交易技能包品类代表，观察技能包生态演进 |
| 51bodila/quant-trading-math | 量化数学基础库，涨星极快，需验证质量 |
| ZhuLinsen/daily_stock_analysis | 完整的 AI 投研流水线，数据工程 + LLM + 推送 |
| openbq-org/OpenBB | 金融数据基础设施，Agent 数据底座候选 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日基线**：已提供（baseline_1d: 2026-12-09.json），1 日涨星数据完整。
- **7 日基线**：已提供（baseline_7d: 2026-12-03.json），大部分项目有 7 日涨星数据。
- **7 日涨星缺失**：以下项目 7 日涨星为 null（信息不足）：cursor/plugins、RitOnchain/awesome-claude-trading、51bodila/quant-trading-math、elder-plinius/OBLITERATUS。这些项目可能创建时间过短或基线数据缺失。
- **30 日涨星**：所有项目均缺失 30 日涨星数据（star_delta_30d 为 null），无法进行月度趋势分析。
- **样本偏差**：本次候选集包含大量“awesome-list”类项目（如 awesome-go、awesome-python、awesome-mac 等），这些项目因关键词误匹配进入榜单，实际与金融/量化交易无关。真正与金融/量化/AI 交易直接相关的项目约占候选集的 30-40%。
- **采集失败**：未发现明显采集失败，但部分项目 topics 为空（如 magnitude、tela、colibri 等），可能影响分类准确性。
- **风险标记说明**：部分项目因描述中包含“crypto”“trading bot”等关键词被标记为 crypto_related 或 trading_bot，但实际可能是清单类项目（如 awesome-selfhosted、build-your-own-x），风险等级可能被高估。
