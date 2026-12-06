# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-05

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent Skills 生态爆发**：大量高星项目围绕 Claude Code、Codex、Cursor 的“技能包”形态出现，覆盖 UI 生成、安全测试、交易分析、正式验证等场景。这代表 AI 工程正从“模型能力”转向“可复用技能资产”。
  2. **Agentic Trading 研究工具升温**：TradingAgents、Vibe-Trading、QuantDinger、ai-hedge-fund 等项目持续获得关注，多智能体金融研究、LLM 驱动策略生成、回测与风控一体化成为明显方向。
  3. **本地化/自托管 AI 推理与 Agent 基础设施**：colibri、magnitude、kimi-k3-in-c、linger 等项目强调在消费级硬件上运行大模型或 Agent，反映隐私、成本与自主可控诉求。

- **是否出现新趋势**：  
  出现。传统“交易 bot”类项目在本批候选中占比下降，取而代之的是“AI 技能包 + 交易研究/分析”的混合形态。大量项目以 `claude-skills`、`agent-skills`、`mcp` 为标签，说明交易与金融场景正在被重新包装为 Agent 可调用的技能模块，而非独立运行的自动交易程序。

- **是否出现值得复刻/参考的工程架构**：  
  有。`QuantDinger` 提出“自托管 Agentic Trading OS”的完整分层架构，覆盖研究、策略、回测、优化、执行、风控、监控、MCP 与多租户 SaaS；`TradingAgents` 展示多智能体金融研究编排；`tick-stock-panel` 展示 DuckDB + Polars + FastAPI + React 的轻量量化工作台组合；`headroom` 展示面向 Agent 的 token 压缩与上下文工程。

- **是否有明显骗局、过度营销或高风险项目**：  
  有疑似过度营销项目。`jastxmarket` 创建仅 1 天、0 fork、218 stars，描述中出现“Born from the Core DNA of TradingView”“Pioneering the AI Era of Global Quantitative Trading”等强营销措辞，需高度警惕。`Turnitout-Humanizer` 宣称可绕过 Turnitin、GPTZero 等学术查重系统，属于高风险/灰色用途项目，不应借鉴。另有多条候选因关键词误匹配进入列表，与金融/量化无关。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 135191 | +1383 | +5524 | 无 | 设计系统/Agent UI | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 中：Agent 驱动 UI 生成 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 159587 | +687 | +3901 | Python | AI 技能/UI | 多平台 UI/UX 设计智能技能包 | 中：跨平台设计技能 | 低 |
| 3 | elementalsouls/Claude-BugHunter | 35627 | +183 | +7979 | Python | 安全/Agent 技能 | 85 个漏洞挖掘与红队技能包 | 高：Agent 安全测试 | 低 |
| 4 | DeadInternetStudios/100x-engineer-skill | 4541 | +206 | +2603 | JavaScript | Agent 技能/形式化验证 | 将提示词转为形式化验证的生产级代码 | 高：代码验证 | 低 |
| 5 | awesome-selfhosted/awesome-selfhosted | 343584 | +299 | +2074 | 无 | 自托管清单 | 自托管网络服务清单 | 低：误匹配 | 中 |
| 6 | GoogleChrome/modern-web-guidance | 29281 | +129 | +1842 | 无 | Web 最佳实践 | 为编码 Agent 提供最新 Web 最佳实践 | 中：Agent 知识注入 | 低 |
| 7 | TauricResearch/TradingAgents | 125505 | +174 | +1432 | TypeScript | AI 交易/多智能体 | 面向 Agentic 金融研究的多智能体框架 | 高：多 Agent 金融研究 | 低 |
| 8 | codecrafters-io/build-your-own-x | 567654 | +140 | +1387 | Markdown | 教程清单 | 从零重建技术的教程集合 | 低：误匹配 | 中 |
| 9 | public-apis/public-apis | 503173 | +159 | +1186 | Python | API 清单 | 免费 API 集合 | 中：数据源发现 | 中 |
| 10 | avelino/awesome-go | 197777 | +146 | +1180 | Go | Go 资源清单 | Go 框架与库精选 | 低：误匹配 | 中 |
| 11 | nexu-io/open-design | 111209 | +115 | +1118 | TypeScript | 协作 AI 设计 | 本地优先的协作式 AI 设计工作区 | 中：协作 Agent 工作区 | 低 |
| 12 | JustVugg/colibri | 54992 | +194 | +1071 | C | 推理引擎 | 分层 MoE 推理引擎，GPU/RAM/NVMe 混合 | 高：本地推理架构 | 低 |
| 13 | ZhuLinsen/daily_stock_analysis | 76237 | +203 | +997 | Python | AI 股票分析 | LLM 驱动多市场股票分析系统 | 高：LLM 金融分析 | 低 |
| 14 | tradermonty/claude-trading-skills | 9957 | +143 | +1078 | Python | 交易技能包 | 面向股票投资者的 Claude 技能集 | 高：交易 Agent 技能 | 低 |
| 15 | Jakeschincariol/day-trader-skill | 11115 | +100 | +1054 | Python | 日内交易技能 | 11 个日内交易 Claude 技能 | 中：交易流程自动化 | 低 |
| 16 | GoogleChrome/modern-web-guidance-src | 12690 | +49 | +1028 | TypeScript | Web 最佳实践 | 同上源码版 | 低：误匹配 | 低 |
| 17 | magnitudedev/magnitude | 9884 | +139 | +707 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地推理引擎 | 高：本地推理架构 | 低 |
| 18 | CopilotKit/OpenBot | 14762 | +53 | +818 | TypeScript | Agent 机器人 | 开源可自托管 AI bot 替代品 | 中：Agent 编排 | 中 |
| 19 | vinta/awesome-python | 338232 | +189 | +417 | Python | Python 清单 | Python 工具精选 | 低：误匹配 | 低 |
| 20 | ripienaar/free-for-dev | 144895 | +70 | +546 | HTML | 免费资源清单 | SaaS/PaaS/IaaS 免费层清单 | 低：误匹配 | 低 |
| 21 | punkpeye/awesome-remote-mcp-servers | 4998 | +74 | +612 | 无 | MCP 清单 | 远程 MCP 服务器集合 | 中：MCP 生态 | 中 |
| 22 | headroomlabs-ai/headroom | 81586 | +68 | +488 | Python | 上下文压缩 | 压缩工具输出、日志、RAG 块以降低 token | 高：Agent 上下文工程 | 低 |
| 23 | HKUDS/Vibe-Trading | 39728 | +70 | +488 | Python | AI 交易/多智能体 | “Vibe-Trading”个人交易 Agent | 高：多 Agent 交易研究 | 低 |
| 24 | jaywcjlove/awesome-mac | 120300 | +58 | +499 | Swift | macOS 软件清单 | macOS 软件精选 | 低：误匹配 | 低 |
| 25 | hesreallyhim/awesome-claude-code | 59469 | +61 | +447 | Python | Claude Code 资源 | Claude Code 技能与插件精选 | 中：Agent 技能发现 | 低 |
| 26 | kaankiziltug/logo-design-skill | 8595 | +53 | +564 | HTML | 设计技能 | Logo 设计 Agent 技能包 | 低：误匹配 | 低 |
| 27 | sickn33/agentic-awesome-skills | 50906 | +61 | +383 | Python | Agent 技能库 | 3000+ 可复用 AI Agent 技能 | 中：技能目录架构 | 低 |
| 28 | shy3130/tick-stock-panel | 8735 | +68 | +345 | Python | A 股量化工作台 | 自托管 A 股策略+监控+回测引擎 | 高：轻量量化架构 | 低 |
| 29 | punkpeye/awesome-mcp-servers | 98871 | +45 | +251 | 无 | MCP 清单 | MCP 服务器集合 | 中：MCP 生态 | 低 |
| 30 | garrytan/gbrain | 33956 | +48 | +249 | TypeScript | Agent 大脑 | OpenClaw/Hermes Agent 大脑 | 中：Agent 编排 | 低 |
| 31 | ruvnet/ruflo | 82913 | +35 | +290 | TypeScript | 多 Agent 编排 | 多玩家 swarm、自适应记忆、联邦 | 中：多 Agent 架构 | 低 |
| 32 | simplexai-labs/linger | 6231 | +98 | 无 | TypeScript | 本地个人 Agent | 完全运行在 PC 上的个人 Agent | 高：本地 Agent | 低 |
| 33 | rust-unofficial/awesome-rust | 61125 | +37 | +220 | Rust | Rust 清单 | Rust 资源精选 | 低：误匹配 | 中 |
| 34 | openbq-org/OpenBB | 76093 | +25 | +253 | Python | 金融数据平台 | 面向分析师、量化与 AI Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 35 | PurpleDoubleD/locally-uncensored | 4964 | +59 | +187 | TypeScript | 本地 AI 工作室 | 桌面端本地 AI 聊天/图像/视频/编码 | 中：本地 AI 应用 | 低 |
| 36 | sfumato-ai/tela | 664 | +192 | 无 | C++ | 推理引擎 | MiniMax-H3 的 C++/CUDA 推理引擎 | 中：高性能推理 | 低 |
| 37 | awesome-dsh-plugin/awesome-dsh-plugin | 26271 | +53 | 无 | JavaScript | 插件清单 | DeepSeek Harness 插件精选 | 低：误匹配 | 低 |
| 38 | AhmadHassan-BTed/Turnitout-Humanizer | 12931 | +27 | +191 | HTML | 学术查重规避 | 宣称可绕过 Turnitin 等查重 | 无：灰色用途 | 中 |
| 39 | fffaraz/awesome-cpp | 74794 | +17 | +115 | 无 | C++ 清单 | C/C++ 资源精选 | 低：误匹配 | 低 |
| 40 | FareedKhan-dev/kimi-k3-in-c | 12968 | +21 | +167 | C | 推理引擎 | 单 CPU 8.24GB 运行 2.78T 参数模型 | 高：极致本地推理 | 低 |
| 41 | OpenByteInc/QuantDinger | 14237 | +22 | +168 | Python | Agentic Trading OS | 自托管 Agentic 交易操作系统 | 高：交易系统架构 | 中 |
| 42 | nazribenla/jastxmarket | 218 | +218 | 无 | TypeScript | 量化交易平台 | 宣称 AI-native 量化交易系统 | 低：疑似过度营销 | 低 |
| 43 | awesomedata/awesome-public-datasets | 80677 | +10 | +129 | 无 | 数据集清单 | 高质量开放数据集清单 | 中：数据源发现 | 中 |
| 44 | code-yeongyu/oh-my-openagent | 71335 | +6 | +156 | TypeScript | Agent 编排 | 图工程 Agent 编排工具 | 中：Agent 编排 | 低 |
| 45 | virattt/ai-hedge-fund | 65008 | +18 | +114 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高：多 Agent 投资研究 | 低 |
| 46 | Developer-Y/cs-video-courses | 85134 | +10 | +44 | 无 | 课程清单 | 计算机科学视频课程 | 低：误匹配 | 中 |
| 47 | josephmisiti/awesome-machine-learning | 74969 | +1 | +34 | Python | ML 清单 | 机器学习资源精选 | 低：误匹配 | 低 |
| 48 | vuejs/awesome-vue | 73446 | 0 | -10 | 无 | Vue 清单 | Vue 资源精选 | 低：误匹配 | 低 |

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents
- **解决什么问题**：将金融研究流程拆分为多个 LLM Agent，模拟分析师、研究员、交易员等角色协作完成市场分析、信号生成与决策建议。
- **为什么最近值得关注**：125k stars，7 日仍增长 1432，是“Agentic Finance Research”方向的代表性项目，说明多智能体金融研究正在被广泛验证。
- **技术栈/架构亮点**：TypeScript 实现，多 Agent 编排，围绕 `agent`、`finance`、`llm`、`multiagent`、`trading` 主题。强调研究工具属性而非直接执行交易。
- **是否适合借鉴**：非常适合。可借鉴其角色分工、消息传递、结论聚合模式，用于企业级投研 Agent 或内部研究助手。
- **可能风险**：研究工具定位，不直接下单；但若自行接入实盘，存在信号过拟合、LLM 幻觉、合规风险。维护活跃度需持续观察。

### 3.2 HKUDS/Vibe-Trading
- **解决什么问题**：以“Vibe-Trading”为概念，提供个人交易 Agent，覆盖算法交易、回测、组合优化等环节。
- **为什么最近值得关注**：来自 HKUDS，具备学术背景；39.7k stars，7 日 +488，说明“LLM + 交易研究”的学术开源项目仍有持续吸引力。
- **技术栈/架构亮点**：Python，标签包含 `ai-agent`、`algorithmic-trading`、`backtesting`、`mcp`、`multi-agent`。MCP 的引入意味着工具调用标准化。
- **是否适合借鉴**：适合。可重点研究其回测与多 Agent 决策如何结合，以及 MCP 在金融工具接入中的用法。
- **可能风险**：`likely_research_tool` 标记提示其研究属性；策略过拟合、回测偏差、直接实盘风险需警惕。

### 3.3 OpenByteInc/QuantDinger
- **解决什么问题**：提供“最完整的开源、自托管 Agentic Trading OS”，覆盖 AI 研究、Python 策略、因子发现、回测、优化、模拟/实盘多资产执行、风控、监控、MCP 与多租户 SaaS。
- **为什么最近值得关注**：架构描述完整，是少见的“交易操作系统”级开源项目；14.2k stars，7 日 +168。
- **技术栈/架构亮点**：Python，Apache-2.0，标签覆盖 `agentic-ai`、`backtesting`、`mcp`、`multi-agent`、`risk-management`、`self-hosted`。强调“可审计栈”。
- **是否适合借鉴**：非常适合作为企业级交易系统蓝本，尤其是“研究-回测-执行-风控-监控”一体化与 MCP 工具层设计。
- **可能风险**：涉及 crypto 与多资产执行，风险等级中；自托管意味着使用者需自行承担部署、密钥管理与合规责任。不要直接输入真实 API key。

### 3.4 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为什么最近值得关注**：76.2k stars，24h +203，7 日 +997，增长稳定；面向 A 股场景，中文生态关注度高。
- **技术栈/架构亮点**：Python，标签含 `a-stock`、`ai-agent`、`llm`、`quant`、`quantitative-finance`。强调“零成本定时运行”，适合个人研究。
- **是否适合借鉴**：适合。可借鉴其“多源数据 + LLM 分析 + 看板 + 推送”的轻量研究流水线，用于内部投研日报自动化。
- **可能风险**：分析类工具，不直接交易；但数据源质量、新闻时效、LLM 输出稳定性会影响结论可靠性。

### 3.5 shy3130/tick-stock-panel
- **解决什么问题**：自托管、零运维的 A 股“自建策略 + 监控 + 回测”量化工作台，LLM 能力驱动策略定制、个股分析与复盘。
- **为什么最近值得关注**：8.7k stars，7 日 +345；技术选型现代，适合个人或小团队快速搭建量化研究环境。
- **技术栈/架构亮点**：Python，标签含 `duckdb`、`polars`、`fastapi`、`react`、`llm`、`backtesting`。DuckDB + Polars 的组合适合本地分析型负载，FastAPI + React 提供轻量交互层。
- **是否适合借鉴**：非常适合。可作为“本地优先量化工作台”的参考架构，尤其适合数据量中等、追求低运维的场景。
- **可能风险**：研究工具属性；策略回测存在过拟合风险；A 股数据源合规与延迟需自行验证。

### 3.6 virattt/ai-hedge-fund
- **解决什么问题**：模拟 AI 对冲基金团队，通过多个 Agent 角色完成投资研究与决策。
- **为什么最近值得关注**：65k stars，是“AI 对冲基金”概念的开源代表作，长期受关注。
- **技术栈/架构亮点**：Python，MIT，标签为空但描述明确。多 Agent 角色模拟是其核心。
- **是否适合借鉴**：适合用于教学、原型验证与 Agent 角色设计；不适合直接实盘。
- **可能风险**：研究/教育属性；策略表现不代表真实收益；回测偏差与过拟合风险显著。

### 3.7 tradermonty/claude-trading-skills 与 Jakeschincariol/day-trader-skill
- **解决什么问题**：将交易分析、图表、经济日历、选股、策略开发、日内交易流程封装为 Claude Code 可调用的技能包。
- **为什么最近值得关注**：两者 7 日涨星均超 1000，代表“交易技能包”这一新形态正在快速获得认可。
- **技术栈/架构亮点**：Python，围绕 Claude Code skills 构建。`day-trader-skill` 明确包含 `backtesting`、`stock-market` 标签。
- **是否适合借鉴**：适合。可借鉴其“把交易流程拆成可复用技能”的思路，构建企业内部的投研 Agent 技能库。
- **可能风险**：技能包本身不直接交易，但若被 Agent 用于自动下单，存在误操作风险；需限制权限与人工确认。

### 3.8 headroomlabs-ai/headroom
- **解决什么问题**：在工具输出、日志、文件、RAG 块进入 LLM 前进行压缩，降低 token 消耗，同时保持回答质量。
- **为什么最近值得关注**：81.6k stars，7 日 +488；上下文工程是 Agent 成本与效果的关键瓶颈。
- **技术栈/架构亮点**：Python，Apache-2.0，提供库、代理与 MCP server 三种形态；标签含 `context-engineering`、`token-optimization`、`mcp`、`rag`。
- **是否适合借鉴**：非常适合。金融数据量大、日志冗长，可将其压缩层集成到投研 Agent 的数据管道中，降低 LLM 成本。
- **可能风险**：压缩可能丢失关键信息，金融场景需谨慎验证压缩后结论一致性。

### 3.9 JustVugg/colibri 与 magnitudedev/magnitude
- **解决什么问题**：在消费级硬件上运行大模型推理，通过 GPU/RAM/NVMe 分层放置模型权重。
- **为什么最近值得关注**：colibri 55k stars，magnitude 9.9k stars，均快速增长；本地推理是隐私敏感金融场景的基础设施。
- **技术栈/架构亮点**：colibri 用 C 实现，支持 CUDA/Vulkan；magnitude 用 Rust，支持 Apple Silicon、NVIDIA、AMD、Intel。两者都强调“无需高端 GPU”。
- **是否适合借鉴**：适合。若企业希望在本地运行投研 LLM 或敏感数据分析 Agent，可调研其分层推理与内存管理方案。
- **可能风险**：与交易无直接关系；性能与模型兼容性需实测。

### 3.10 FareedKhan-dev/kimi-k3-in-c
- **解决什么问题**：在单 CPU、8.24GB RAM 上运行 2.78 万亿参数 MoE 模型推理。
- **为什么最近值得关注**：13k stars，展示极端资源约束下的推理可行性。
- **技术栈/架构亮点**：C99，无 BLAS、无框架、无 GPU，使用 AVX2、SIMD、mxfp4 量化、线性注意力。
- **是否适合借鉴**：适合作为边缘推理与低资源部署的研究案例；对金融领域本地化轻量模型部署有参考意义。
- **可能风险**：性能与精度需验证；与交易无直接关系。

## 4. 趋势归纳

- **技术趋势**：
  - **Agent Skills 标准化**：`claude-skills`、`agent-skills`、`mcp` 成为主流分发形态，技能包从 UI、安全扩展到交易、量化。
  - **本地推理与自托管**：C/Rust 实现的高效推理引擎、本地优先 Agent 增多，隐私与成本驱动明显。
  - **上下文工程**：token 压缩、知识注入、最佳实践同步等“Agent 基础设施”项目快速崛起。
  - **轻量数据栈**：DuckDB + Polars + FastAPI 在量化工作台中出现，替代传统重型数据库。

- **产品趋势**：
  - 从“交易 bot”转向“交易研究 Agent”与“技能包”，产品化程度提高，强调研究、分析、看板、推送而非自动下单。
  - “自托管 Agentic Trading OS”类产品试图整合研究、回测、执行、风控、监控全流程。
  - 设计类 Agent 技能包（UI/UX、Logo、DESIGN.md）大量出现，说明金融产品的前端与品牌生成也在被 Agent 化。

- **量化/交易策略趋势**：
  - 多智能体协作研究成为主流叙事，角色分工（分析师、研究员、交易员、风控）被广泛采用。
  - LLM 驱动策略定制、个股分析、复盘与因子发现成为常见功能。
  - 回测与风控被强调为研究工具的一部分，但多数项目仍停留在研究/模拟阶段。

- **AI Agent 与自动化交易结合趋势**：
  - 结合方式从“直接自动交易”转向“Agent 辅助研究 + 人工决策”或“模拟交易 + 风控约束”。
  - MCP 成为金融工具接入的标准接口，交易技能包通过 MCP 暴露数据与操作能力。
  - 本地 Agent 与自托管交易 OS 的结合可能成为下一阶段方向。

- **值得后续做原型验证的方向**：
  - 企业内部投研 Agent 技能库：将研报、数据、风控规则封装为可复用技能。
  - 本地优先量化工作台：DuckDB + Polars + FastAPI + React + 本地 LLM。
  - Agent 上下文压缩层：在金融数据管道中集成 token 优化，降低成本。
  - 多智能体投资研究模拟器：用于教学与策略假设验证，不接实盘。

## 5. 今日灵感清单

1. **MVP：投研日报 Agent**  
   参考 `daily_stock_analysis`，用 Codex/Agent 自动聚合多源行情与新闻，生成每日投研摘要与决策看板，输出 Markdown 报告。

2. **MVP：交易技能包目录**  
   参考 `claude-trading-skills` 与 `day-trader-skill`，构建企业内部“交易/投研技能包”目录，每个技能封装一个分析任务，供 Claude Code 或 Codex 调用。

3. **调研：MCP 金融工具生态**  
   调研 `awesome-mcp-servers` 与 `awesome-remote-mcp-servers` 中与行情、财务数据、回测相关的 MCP server，评估可复用性。

4. **调研：本地推理引擎**  
   调研 `colibri`、`magnitude`、`kimi-k3-in-c` 的分层推理与量化方案，验证在本地运行投研 LLM 的可行性。

5. **原型：Agent 上下文压缩管道**  
   参考 `headroom`，在金融数据管道中实现日志、行情、研报的 token 压缩，测试 LLM 分析结论一致性。

6. **原型：多智能体投资研究模拟器**  
   参考 `TradingAgents` 与 `ai-hedge-fund`，用 Codex 复现一个多角色投研 Agent 原型，仅用于研究假设验证，不接实盘。

7. **架构参考：自托管交易 OS 蓝图**  
   拆解 `QuantDinger` 的模块划分，绘制“研究-回测-执行-风控-监控”架构图，作为企业级交易系统设计参考。

8. **调研：轻量量化数据栈**  
   验证 `tick-stock-panel` 的 DuckDB + Polars + FastAPI 组合在本地量化场景下的性能与开发效率。

9. **Watchlist：形式化验证技能**  
   关注 `100x-engineer-skill`，评估将形式化验证引入交易策略代码生成的可行性。

10. **安全借鉴：Agent 红队测试**  
    参考 `Claude-BugHunter` 的技能组织方式，构建金融 Agent 的安全测试技能包，覆盖 API key 泄露、提示注入、越权操作等场景。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| TauricResearch/TradingAgents | 多智能体金融研究代表，架构与角色设计值得持续跟踪 |
| HKUDS/Vibe-Trading | 学术背景的 LLM 交易研究，MCP 集成方向值得关注 |
| OpenByteInc/QuantDinger | 自托管 Agentic Trading OS 蓝图，模块化架构参考价值高 |
| shy3130/tick-stock-panel | 轻量量化工作台，DuckDB+Polars 技术栈值得验证 |
| headroomlabs-ai/headroom | Agent 上下文压缩，金融数据管道降本关键 |
| tradermonty/claude-trading-skills | 交易技能包形态，代表 Agent 技能化趋势 |
| Jakeschincariol/day-trader-skill | 日内交易流程技能化，适合研究交易自动化边界 |
| JustVugg/colibri | 本地分层推理引擎，隐私敏感金融场景基础设施 |
| magnitudedev/magnitude | Rust 本地推理，跨平台兼容性值得关注 |
| virattt/ai-hedge-fund | AI 对冲基金模拟，适合教学与 Agent 角色设计参考 |
| ZhuLinsen/daily_stock_analysis | LLM 股票分析流水线，轻量研究自动化参考 |
| DeadInternetStudios/100x-engineer-skill | 形式化验证与代码生成结合，策略代码质量方向 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日/7 日基线**：本次数据提供了 `baseline_1d`（2026-12-04）与 `baseline_7d`（2026-11-28），但部分项目 `star_delta_7d` 为 `null`（如 `linger`、`tela`、`awesome-dsh-plugin`、`jastxmarket`），说明这些项目可能缺少 7 日基线数据或为近期新建项目。
- **30 日涨星**：所有项目 `star_delta_30d` 均为 `null`，本次报告无法提供 30 日趋势判断。
- **采集失败**：未发现明确采集失败标记，但 `star_delta_7d` 缺失项需注意。
- **样本偏差**：候选列表由关键词匹配生成，存在明显误匹配。大量 `awesome-*` 清单类项目（如 `awesome-selfhosted`、`build-your-own-x`、`awesome-go`、`awesome-python`、`awesome-mac`、`awesome-cpp`、`awesome-vue` 等）因 README 或描述中偶然包含“trading bot”“quant”“volatility”等词进入候选，与金融/量化核心主题无关。另有 `Turnitout-Humanizer` 等灰色用途项目因“volatility”误匹配进入。分析时应剔除这些噪声。
- **分类可信度**：`category_guess` 为自动推断，部分项目分类可能不准确；`risk_flags` 与 `risk_level` 为启发式标记，仅作参考。
