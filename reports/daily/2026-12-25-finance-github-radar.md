# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-25

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent 技能包 / Skill 生态爆发**：以 `ui-ux-pro-max-skill`、`agentic-awesome-skills`、`day-trader-skill` 为代表，围绕 Claude Code、Codex、Cursor 的可复用技能库正在快速涨星，说明“把专业能力封装成 Agent 可调用的 skill”已成为新的分发形态。
  2. **多智能体金融研究框架**：`Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 等项目持续受关注，LLM 驱动的多角色交易/投研 Agent 仍是量化开源领域的主线。
  3. **本地化 / 裸机推理引擎**：`magnitude`、`colibri`、`ds4`、`seppia`、`tela` 等项目聚焦在消费级硬件上运行大模型，反映“去云端、本地推理”的工程趋势，对金融数据隐私和低延迟场景有潜在借鉴意义。

- **是否出现新趋势**：出现。**“Agent Skill 即产品”** 的趋势非常明显——大量高星项目不再是完整应用，而是面向编码 Agent 的技能包、设计规范、MCP 服务器清单。金融/交易领域也开始出现同类形态（如 `day-trader-skill`）。

- **是否出现值得复刻/参考的工程架构**：是。`Vibe-Trading` 的多智能体 + MCP 架构、`daily_stock_analysis` 的“多源行情 + LLM 决策看板 + 定时推送”架构、`Financial-API` 的“API + MCP + CLI + Python”多入口数据服务架构，都值得拆解。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中未发现明显骗局，但存在大量**关键词误匹配**项目（如 `awesome-design-md`、`magnitude`、`opentv` 等与金融/交易无关，仅因描述或 readme 中命中关键词被纳入）。部分项目描述带有强烈营销语气（如 `opentv` 宣称“Ship 1M-view & $100K dramas”），需谨慎对待。`trading_bot` 类标记项目（如 `awesome-selfhosted`、`build-your-own-x`）实为资源列表，并非真实交易机器人。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 146433 | +480 | +3866 | 无 | 设计系统/Agent 技能 | DESIGN.md 设计规范合集，供编码 Agent 生成匹配 UI | 中：Agent 驱动的 UI 生成规范 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 172035 | +1457 | +6612 | Python | AI 技能/UI 设计 | 面向多平台的专业 UI/UX 设计智能技能包 | 高：Skill 封装与分发模式 | 低 |
| 3 | HKUDS/Vibe-Trading | 43778 | +229 | +3511 | Python | AI 交易/多智能体 | “Vibe-Trading”个人交易 Agent | 高：多智能体交易框架 | 低 |
| 4 | sickn33/agentic-awesome-skills | 55091 | +127 | +3322 | Python | Agent 技能库 | 3967+ 可复用 AI Agent 技能合集 | 高：Agent 技能目录与选择机制 | 低 |
| 5 | magnitudedev/magnitude | 25287 | +241 | +2841 | Rust | 本地推理引擎 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 中：异构硬件推理调度 | 低 |
| 6 | awesome-selfhosted/awesome-selfhosted | 349878 | +300 | +2308 | 无 | 自托管清单 | 可自托管的免费网络服务列表 | 低：误匹配，非交易项目 | 中 |
| 7 | vinta/awesome-python | 342474 | +212 | +1554 | Python | Python 资源清单 | Python 工具精选列表 | 低：误匹配，非交易项目 | 低 |
| 8 | avelino/awesome-go | 201884 | +222 | +1522 | Go | Go 资源清单 | Go 框架与库精选列表 | 低：误匹配，非交易项目 | 中 |
| 9 | cursor/plugins | 27813 | +174 | +1557 | TypeScript | 插件规范 | Cursor 插件规范与官方插件 | 中：Agent 插件生态 | 低 |
| 10 | elementalsouls/Claude-BugHunter | 40976 | +171 | +1446 | Python | 安全/红队技能 | Claude Code 漏洞挖掘与红队技能包 | 中：安全审计 Agent 化 | 低 |
| 11 | 0x4m4/hexstrike-ai | 16896 | +134 | +1570 | Python | 安全/MCP | 150+ 网络安全工具的 MCP Agent 服务器 | 中：MCP 工具编排 | 低 |
| 12 | codecrafters-io/build-your-own-x | 571108 | +137 | +1165 | Markdown | 教程清单 | 从零复刻技术的教程合集 | 低：误匹配，非交易项目 | 中 |
| 13 | public-apis/public-apis | 506364 | +141 | +937 | Python | API 清单 | 免费公共 API 合集 | 低：误匹配，非交易项目 | 中 |
| 14 | HKUDS/Game-Anything | 9472 | +142 | +1058 | JavaScript | 游戏生成/RL | 玩游戏学任何东西的生成式 Agent | 低：误匹配，非交易项目 | 低 |
| 15 | nexu-io/opentv | 2578 | +87 | +1073 | TypeScript | AI 视频生成 | 开源短剧/动态漫画模板工作流 | 低：误匹配，非交易项目 | 低 |
| 16 | ZhuLinsen/daily_stock_analysis | 78757 | +27 | +1190 | Python | 股票分析/LLM | LLM 驱动的多市场股票智能分析系统 | 高：多源数据 + LLM 决策看板 | 低 |
| 17 | nexu-io/open-design | 113565 | +96 | +820 | TypeScript | AI 设计工作区 | 协作式 AI 设计 Agent 工作区 | 中：协作式 Agent 工作区 | 低 |
| 18 | Hithink-Tech-Org/Financial-API | 7978 | +171 | +891 | HTML | 金融数据服务 | 同花顺官方 A 股金融数据 API/MCP/CLI | 高：官方金融数据多入口服务 | 低 |
| 19 | 51bodila/all-uncensored-ai | 8716 | +98 | +727 | Python | 本地 LLM | 一键部署本地离线未审查 AI | 低：误匹配，非交易项目 | 低 |
| 20 | TauricResearch/TradingAgents | 127386 | +91 | +673 | TypeScript | AI 交易/多智能体 | 面向 Agentic 金融研究的多智能体框架 | 高：多角色投研 Agent 架构 | 低 |
| 21 | Jakeschincariol/day-trader-skill | 13369 | +110 | +791 | Python | 交易技能包 | 11 个 Claude 日内交易技能 | 高：交易流程 Agent 技能化 | 低 |
| 22 | bex-co/beancount-io | 2250 | +139 | +814 | TypeScript | 记账/金融 | 复式记账移动应用，面向人类与 AI Agent | 中：AI 可读的记账数据层 | 低 |
| 23 | ruvnet/ruflo | 85263 | +103 | +561 | TypeScript | Agent 编排 | 多智能体 swarm 编排框架 | 中：多 Agent 协调与记忆 | 低 |
| 24 | GoogleChrome/modern-web-guidance | 31782 | +208 | +632 | 无 | Web 最佳实践 | 编码 Agent 的 Web 最佳实践指南 | 低：误匹配，非交易项目 | 低 |
| 25 | punkpeye/awesome-remote-mcp-servers | 6756 | +78 | +623 | 无 | MCP 清单 | 远程 MCP 服务器合集 | 中：远程 MCP 生态观察 | 中 |
| 26 | JustVugg/colibri | 57691 | +73 | +549 | C | 本地推理引擎 | MoE 模型分层推理引擎 | 中：分层推理调度 | 低 |
| 27 | PurpleDoubleD/locally-uncensored | 10408 | +86 | +557 | TypeScript | 本地 AI 工作室 | 桌面端本地 AI 一体化应用 | 低：误匹配，非交易项目 | 低 |
| 28 | ripienaar/free-for-dev | 146507 | +52 | +574 | HTML | 免费资源清单 | SaaS/PaaS/IaaS 免费层合集 | 低：误匹配，非交易项目 | 低 |
| 29 | jaywcjlove/awesome-mac | 121753 | +65 | +473 | Swift | macOS 软件清单 | macOS 高质量软件合集 | 低：误匹配，非交易项目 | 低 |
| 30 | sfumato-ai/tela | 3061 | +62 | +573 | C++ | 推理引擎 | MiniMax-H3 裸机 CUDA 推理引擎 | 低：误匹配，非交易项目 | 低 |
| 31 | hesreallyhim/awesome-claude-code | 60768 | +61 | +440 | Python | Claude Code 资源 | Claude Code 精选资源合集 | 中：Agent 生态观察 | 低 |
| 32 | CopilotKit/OpenBot | 16853 | +47 | +461 | TypeScript | AI Bot 框架 | 开源可自托管 AI Bot 替代方案 | 中：Agent 治理与生成式 UI | 中 |
| 33 | antirez/ds4 | 25302 | +18 | +570 | C | 本地推理引擎 | DeepSeek 4 本地推理引擎 | 低：误匹配，非交易项目 | 低 |
| 34 | FareedKhan-dev/kimi-k3-in-c | 13692 | +85 | +319 | C | CPU 推理 | 单 CPU 运行 2.78T 参数模型 | 低：误匹配，非交易项目 | 低 |
| 35 | openbq-org/OpenBB | 76978 | +36 | +444 | Python | 金融数据平台 | 面向分析师、量化与 AI Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 36 | kaankiziltug/logo-design-skill | 10012 | +50 | +395 | HTML | 设计技能包 | Logo 设计 Agent 技能 | 低：误匹配，非交易项目 | 低 |
| 37 | headroomlabs-ai/headroom | 82600 | +39 | +310 | Python | Token 压缩 | LLM 输入前压缩工具输出与日志 | 中：上下文工程 | 低 |
| 38 | awesome-dsh-plugin/awesome-dsh-plugin | 27128 | +36 | +264 | JavaScript | 插件清单 | DeepSeek Harness 插件精选列表 | 低：误匹配，非交易项目 | 低 |
| 39 | sfumato-ai/seppia | 1185 | +49 | +378 | C++ | 推理引擎 | Qwen4 等模型裸机 CUDA 推理 | 低：误匹配，非交易项目 | 低 |
| 40 | punkpeye/awesome-mcp-servers | 99595 | +23 | +230 | 无 | MCP 清单 | MCP 服务器合集 | 中：MCP 生态观察 | 低 |
| 41 | rust-unofficial/awesome-rust | 61896 | +25 | +258 | Rust | Rust 资源清单 | Rust 代码与资源精选 | 低：误匹配，非交易项目 | 中 |
| 42 | RitOnchain/opentick | 1655 | +107 | 信息不足 | HTML | 交易图表 | 开源 TradingView 替代品，单二进制 | 高：轻量级行情图表架构 | 低 |
| 43 | vunokfertoas/rattle | 604 | +89 | 信息不足 | Python | 编程语言 | 依赖类型系统语言 | 低：误匹配，非交易项目 | 低 |
| 44 | zaserbinomk/rustyfiles | 352 | +93 | 信息不足 | Python | 文件管理器 | 异步 Rust 文件管理器 | 低：误匹配，非交易项目 | 低 |
| 45 | awesomedata/awesome-public-datasets | 81193 | +9 | +132 | 无 | 数据集清单 | 高质量开放数据集合集 | 低：误匹配，非交易项目 | 中 |
| 46 | fffaraz/awesome-cpp | 75092 | +13 | +121 | 无 | C++ 资源清单 | C/C++ 框架与库精选 | 低：误匹配，非交易项目 | 低 |
| 47 | virattt/ai-hedge-fund | 65282 | +10 | +118 | Python | AI 交易/多智能体 | AI 对冲基金团队模拟 | 高：多角色投研决策模拟 | 低 |
| 48 | code-yeongyu/oh-my-openagent | 71645 | +12 | +63 | TypeScript | Agent 编排 | 图工程驱动的 Agent 编排 | 低：误匹配，非交易项目 | 低 |
| 49 | Developer-Y/cs-video-courses | 85263 | +6 | +55 | 无 | 课程清单 | 计算机科学视频课程列表 | 低：误匹配，非交易项目 | 中 |
| 50 | josephmisiti/awesome-machine-learning | 75037 | +1 | +11 | Python | ML 资源清单 | 机器学习框架与库精选 | 低：误匹配，非交易项目 | 低 |
| 51 | vuejs/awesome-vue | 73409 | -1 | -8 | 无 | Vue 资源清单 | Vue.js 精选资源 | 低：误匹配，非交易项目 | 低 |

## 3. 重点项目深度分析

### 3.1 HKUDS/Vibe-Trading

- **解决什么问题**：将 LLM 多智能体协作引入个人交易决策，试图用“Vibe”式交互降低量化交易的使用门槛。
- **为什么值得关注**：7 日涨星 +3511，是本次候选集中金融/交易类涨星最快的项目之一；来自 HKUDS（香港大学数据科学实验室），有学术背景。
- **技术栈/架构亮点**：Python + MCP + 多智能体 + LLM，topics 包含 `ai-agent`、`multi-agent`、`backtesting`、`quantitative-finance`。架构上强调 Agent 间协作与工具调用标准化。
- **是否适合借鉴**：适合。多智能体交易决策框架、MCP 工具接口设计、回测与 Agent 评估的耦合方式，都值得在企业级 Agent 框架中参考。
- **可能风险**：研究工具属性强，实盘可靠性未知；策略可能过拟合；MIT 协议但学术项目维护持续性需观察。

### 3.2 TauricResearch/TradingAgents

- **解决什么问题**：构建面向金融研究的多智能体系统，模拟分析师、研究员、交易员等多角色协作。
- **为什么值得关注**：总 star 127386，是 AI 交易多智能体方向的标杆项目之一，7 日仍保持 +673 增长。
- **技术栈/架构亮点**：TypeScript 实现，Apache-2.0 协议，多角色 Agent 编排。强调“Agentic Finance Research”而非直接实盘交易。
- **是否适合借鉴**：适合。多角色投研决策流程、Agent 间信息传递与辩论机制，可作为企业级投研 Agent 的参考架构。
- **可能风险**：研究导向，决策质量依赖 LLM 能力；回测结果可能无法迁移到实盘；需注意金融合规边界。

### 3.3 ZhuLinsen/daily_stock_analysis

- **解决什么问题**：LLM 驱动的多市场（A 股、港股、美股、台股）股票智能分析，提供决策看板与自动推送。
- **为什么值得关注**：总 star 78757，7 日 +1190，是本次候选集中最贴近“实用投研工具”的项目；支持零成本定时运行。
- **技术栈/架构亮点**：Python + Electron 桌面应用 + MCP + LLM。多源行情、实时新闻、决策看板、自动推送一体化。topics 包含 `quant`、`quantitative-finance`、`ai-agent`。
- **是否适合借鉴**：非常适合。其“多源数据接入 → LLM 分析 → 看板展示 → 定时推送”的流水线，是 AI 投研产品化的直接参考。
- **可能风险**：分析结果不构成投资建议；数据源合规性需确认；LLM 生成内容可能存在幻觉。

### 3.4 Hithink-Tech-Org/Financial-API

- **解决什么问题**：同花顺官方提供的 A 股金融数据服务，覆盖实时行情、历史行情、财务报表、指数、板块、涨停等数据。
- **为什么值得关注**：官方背景 + 多入口设计（API、MCP、CLI、Python），7 日 +891，24h +171，增长稳健。
- **技术栈/架构亮点**：HTML 主语言（可能为文档站点），topics 包含 `duckdb`、`mcp`、`rest-api`、`npm-package`。面向 AI Agent 和量化研究设计。
- **是否适合借鉴**：非常适合。官方数据源 + MCP 标准化接入 + CLI/Python 多入口，是金融数据服务工程化的优秀范式。
- **可能风险**：数据使用需遵守服务条款；依赖官方服务稳定性；许可范围需确认。

### 3.5 virattt/ai-hedge-fund

- **解决什么问题**：模拟 AI 对冲基金团队，用多个 LLM Agent 扮演不同角色进行投资决策。
- **为什么值得关注**：总 star 65282，是 AI 多智能体投资的经典开源项目，虽然近期涨星放缓（7 日 +118），但架构参考价值高。
- **技术栈/架构亮点**：Python + 多 Agent 角色模拟，强调回测与风险管理的结合。
- **是否适合借鉴**：适合。多角色决策模拟、回测框架、风险提示机制，可作为 AI 投研 Agent 的教学级参考。
- **可能风险**：模拟性质强，不可直接用于实盘；策略表现可能过拟合；需警惕将模拟结果误解为真实收益。

### 3.6 Jakeschincariol/day-trader-skill

- **解决什么问题**：将日内交易流程拆解为 11 个 Claude 技能，覆盖图表扫描、新闻跟踪、进出场时机、结果回放。
- **为什么值得关注**：代表了“交易能力 Agent 技能化”的新形态，7 日 +791，24h +110。
- **技术栈/架构亮点**：Python + Claude Skills，topics 包含 `backtesting`、`day-trading`、`stock-market`。强调“先回放结果再冒险”。
- **是否适合借鉴**：适合。将交易决策流程拆解为可复用技能模块的思路，可迁移到企业级投研 Agent 的工具链设计。
- **可能风险**：日内交易本身高风险；技能质量未经独立验证；不可直接用于实盘。

### 3.7 openbq-org/OpenBB

- **解决什么问题**：面向分析师、量化与 AI Agent 的开放数据平台，覆盖股票、期权、加密、固定收益、经济数据等。
- **为什么值得关注**：总 star 76978，是金融数据基础设施领域的成熟项目，持续吸引关注。
- **技术栈/架构亮点**：Python 为主，topics 包含 `ai`、`quantitative-finance`、`derivatives`、`fixed-income`。强调开放数据与 AI Agent 友好。
- **是否适合借鉴**：适合。统一数据接入层、多资产类别覆盖、AI Agent 接口设计，是企业级金融数据平台的参考。
- **可能风险**：数据源许可需确认；部分数据可能需要付费订阅；项目维护活跃度需持续观察。

### 3.8 RitOnchain/opentick

- **解决什么问题**：开源 TradingView 替代品，单原生二进制，130 KB UI，约 8 MB 内存，零依赖，无需注册或 API key。
- **为什么值得关注**：24h 涨星 +107，虽然总 star 仅 1655，但轻量级行情图表架构值得关注。
- **技术栈/架构亮点**：用 Anthropic 的 Rattle 语言编写，强调极简与自托管。
- **是否适合借鉴**：适合作为轻量级行情前端原型参考，但项目极新（2026-12-19 创建），成熟度低。
- **可能风险**：项目极新，功能完整性未知；7 日基线缺失；不可替代专业行情终端。

### 3.9 bex-co/beancount-io

- **解决什么问题**：复式记账移动应用，强调“面向人类和 AI Agent 的纯文本记账”。
- **为什么值得关注**：24h +139，7 日 +814，虽然总 star 仅 2250，但“AI 可读的记账数据层”概念有前瞻性。
- **技术栈/架构亮点**：TypeScript + React Native + Expo + GraphQL，基于 Beancount 纯文本记账格式。
- **是否适合借鉴**：适合。纯文本、AI 可读的财务数据层设计，对构建 Agent 友好的金融数据基础设施有启发。
- **可能风险**：项目较新，生态较小；移动端记账市场竞争激烈。

### 3.10 headroomlabs-ai/headroom

- **解决什么问题**：在 LLM 处理前压缩工具输出、日志、文件和 RAG 块，减少 token 消耗。
- **为什么值得关注**：总 star 82600，7 日 +310。对金融场景中大量行情数据、日志、报表的 LLM 上下文管理有直接价值。
- **技术栈/架构亮点**：Python + FastAPI + MCP，提供库、代理、MCP 服务器三种形态。
- **是否适合借鉴**：适合。金融数据量大，上下文压缩是 AI 投研 Agent 的关键工程问题。
- **可能风险**：压缩可能损失关键信息；需验证在金融数据上的准确性。

## 4. 趋势归纳

### 技术趋势

1. **Agent Skill 封装成为主流分发形态**：大量高星项目不再是完整应用，而是面向 Claude Code、Codex、Cursor 的技能包。金融交易领域也开始出现 `day-trader-skill` 这类垂直技能包。
2. **MCP 成为 AI Agent 工具调用的事实标准**：从 `Financial-API` 到 `hexstrike-ai`、`headroom`，MCP 接口几乎成为标配。
3. **本地推理引擎爆发**：`magnitude`、`colibri`、`ds4`、`seppia`、`tela` 等项目聚焦消费级硬件上的高效推理，反映隐私与成本驱动的本地化趋势。
4. **多智能体架构在金融领域持续深化**：`Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 均采用多角色 Agent 协作模式。

### 产品趋势

1. **从“工具”到“技能包”**：产品形态从独立应用转向可嵌入编码 Agent 的技能模块。
2. **金融数据服务多入口化**：API + MCP + CLI + Python 成为金融数据服务的标准交付形态。
3. **AI 投研产品化加速**：`daily_stock_analysis` 的“数据 → LLM 分析 → 看板 → 推送”流水线代表了 AI 投研从脚本到产品的演进。

### 量化/交易策略趋势

1. **LLM 多角色决策模拟仍是主流**：分析师、研究员、交易员、风控等多角色协作是当前 AI 交易框架的通用模式。
2. **回测与 Agent 评估耦合**：多个项目将回测作为 Agent 决策质量的评估手段。
3. **日内交易技能化**：`day-trader-skill` 将日内交易流程拆解为可复用技能，代表策略流程的模块化趋势。

### AI Agent 与自动化交易结合趋势

1. **交易决策流程的 Agent 技能化**：将图表扫描、新闻跟踪、进出场判断等拆分为独立技能。
2. **金融数据源的原生 Agent 接口**：`Financial-API`、`OpenBB` 等项目直接面向 AI Agent 设计数据接口。
3. **上下文工程成为关键瓶颈**：金融数据量大，token 压缩、上下文管理成为 AI 交易 Agent 的工程重点。

### 值得后续做原型验证的方向

1. **金融数据 MCP 服务器**：构建标准化的行情、财务、新闻 MCP 接口。
2. **投研 Agent 技能包**：将研报分析、财务建模、风险评估封装为可复用技能。
3. **轻量级行情前端**：参考 `opentick` 的极简架构，构建自托管行情看板。
4. **AI 可读的财务数据层**：参考 `beancount-io`，构建 Agent 友好的纯文本财务数据格式。

## 5. 今日灵感清单

1. **MVP：金融数据 MCP 服务器**：参考 `Financial-API` 和 `OpenBB`，构建一个标准化的金融数据 MCP 服务器，统一接入行情、财务、新闻数据，供 Claude Code / Codex 调用。
2. **MVP：投研 Agent 技能包**：参考 `day-trader-skill` 和 `agentic-awesome-skills`，将“财报分析”“估值建模”“风险扫描”封装为 Claude/Codex 可调用的技能模块。
3. **调研：多智能体交易框架的决策质量评估**：对比 `Vibe-Trading`、`TradingAgents`、`ai-hedge-fund` 的多角色协作机制，提炼可复用的 Agent 编排模式。
4. **调研：本地推理引擎在金融数据隐私场景的应用**：研究 `magnitude`、`colibri` 的异构硬件推理调度，评估在本地运行金融 LLM 分析的可行性。
5. **Codex 自动复现：轻量级行情看板**：参考 `opentick` 的极简架构，用 Codex 自动生成一个自托管行情图表 MVP。
6. **调研：上下文压缩在金融数据上的准确性**：评估 `headroom` 的 token 压缩方案在行情数据、财务报表上的信息保真度。
7. **MVP：AI 可读的纯文本财务数据层**：参考 `beancount-io`，设计一个 Agent 友好的纯文本财务数据格式，支持 LLM 直接解析与分析。
8. **调研：Agent Skill 的分发与版本管理机制**：研究 `agentic-awesome-skills` 的本地目录发现、Agent 自主选择与计划预览机制。
9. **加入 watchlist：`Vibe-Trading`、`TradingAgents`、`Financial-API`、`day-trader-skill`、`OpenBB`**：这些项目在 AI 交易、金融数据基础设施方向有持续参考价值。
10. **原型验证：多角色投研决策看板**：参考 `daily_stock_analysis`，构建一个“多源数据 → 多角色 LLM 分析 → 决策看板 → 定时推送”的投研 MVP。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| HKUDS/Vibe-Trading | 金融/交易类涨星最快，多智能体 + MCP 架构值得持续跟踪 |
| TauricResearch/TradingAgents | AI 多智能体金融研究的标杆项目，架构演进值得观察 |
| ZhuLinsen/daily_stock_analysis | AI 投研产品化范本，多市场数据 + LLM 看板流水线 |
| Hithink-Tech-Org/Financial-API | 官方金融数据服务，MCP 标准化接入的参考实现 |
| Jakeschincariol/day-trader-skill | 交易流程 Agent 技能化的先行者，垂直技能包形态值得关注 |
| openbq-org/OpenBB | 金融数据基础设施，AI Agent 友好的数据平台 |
| virattt/ai-hedge-fund | AI 多智能体投资经典项目，教学与架构参考价值高 |
| RitOnchain/opentick | 轻量级行情图表架构，极简自托管方向值得观察 |
| headroomlabs-ai/headroom | 上下文压缩对金融 AI Agent 有直接工程价值 |
| sickn33/agentic-awesome-skills | Agent 技能目录与选择机制，代表技能生态演进方向 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **1 日基线**：存在，`baseline_1d` 为 `2026-12-24.json`，与当前快照 `2026-12-25.json` 相差 1 天，1 日涨星数据可信度较高。
- **7 日基线**：存在，`baseline_7d` 为 `2026-12-18.json`，与当前快照相差 7 天，7 日涨星数据可信度较高。
- **采集失败**：部分项目（如 `opentick`、`rattle`、`rustyfiles`）的 `star_delta_7d` 为 `null`，说明这些项目在 7 日基线中不存在（多为近期新建项目），7 日涨星数据缺失。
- **样本偏差**：本次候选集存在显著的**关键词误匹配**问题。大量项目（如 `awesome-design-md`、`magnitude`、`opentv`、`awesome-selfhosted`、`build-your-own-x` 等）与金融/量化/交易无直接关系，仅因描述或 readme 中命中 `quant`、`backtest`、`trading bot`、`fintech` 等关键词被纳入。这导致 Top 榜单中真正与金融/交易相关的项目占比偏低，分析时需重点筛选 `category_guess` 包含 `ai_trading`、`quant_research`、`trading_infra`、`backtesting`、`risk_management` 的项目。
- **`star_delta_30d` 全部为 `null`**：本次数据未提供 30 日涨星基线，无法进行月度趋势分析。
- **风险等级说明**：`risk_level` 为“中”的项目多因命中 `crypto_related` 或 `trading_bot` 标记，但实际多为资源清单类项目，并非真实高风险交易系统。
