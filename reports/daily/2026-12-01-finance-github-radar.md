# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-01

## 1. 今日摘要

- **今日最值得关注的 3 个方向**：
  1. **AI Agent 技能包 / Skills 生态爆发**：以 `ui-ux-pro-max-skill`、`Claude-BugHunter`、`claude-trading-skills`、`day-trader-skill` 为代表，大量项目将专业能力封装为 Claude Code / Codex / Cursor 可调用的“技能包”，其中交易分析、安全审计、UI 设计是当前最热门的封装方向。
  2. **Agentic Trading / AI 金融研究框架**：`TradingAgents`、`Vibe-Trading`、`QuantDinger`、`ai-hedge-fund` 等项目持续将多智能体协作、LLM 驱动的研究流程引入量化交易与金融分析，且开始强调 MCP、可审计、自托管。
  3. **本地优先 / 低资源 AI 推理引擎**：`magnitude`、`colibri`、`kimi-k3-in-c` 等项目聚焦在消费级硬件上运行大规模模型，通过 GPU/RAM/SSD 分层推理、MoE 专家调度、纯 C 实现等方式降低 AI 推理门槛，对金融数据本地化处理有潜在价值。

- **是否出现新趋势**：出现。**“AI Skill 即产品”** 的趋势非常明显——大量高星项目不再是完整应用，而是面向编码 Agent 的可复用技能包。金融交易领域也开始出现专门的 Claude/Codex 技能包（`claude-trading-skills`、`day-trader-skill`），将行情分析、图表扫描、策略开发封装为 Agent 可调用能力。

- **是否出现值得复刻/参考的工程架构**：是。`QuantDinger` 提出的“自托管 Agentic Trading OS”架构值得关注，其声称将 AI 研究、Python 策略、因子发现、回测、优化、paper/live 执行、风控、监控、MCP、多租户 SaaS 整合在单一可审计栈中。`headroom` 的“LLM 上下文压缩”思路对金融数据管道有借鉴意义。

- **是否有明显骗局、过度营销或高风险项目**：本次候选集中存在一个明显异常项目 `Turnitout-Humanizer`，其描述声称可“绕过 Turnitin、GPTZero 等抄袭检测”，属于学术不端工具，与金融/量化主题无关，且存在合规与伦理风险。另有多个项目因关键词误匹配进入候选集（如 `awesome-selfhosted`、`build-your-own-x`、`public-apis` 等），并非真正的交易项目，需注意甄别。

---

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | nextlevelbuilder/ui-ux-pro-max-skill | 156839 | 信息不足 | +2924 | Python | AI 技能/UI | 面向多平台的 UI/UX 设计智能技能包 | 高：Agent 技能封装范式 | 低 |
| 2 | elementalsouls/Claude-BugHunter | 31231 | 信息不足 | +9197 | Python | AI 安全/红队 | Claude Code 漏洞挖掘与红队技能包 | 高：安全审计 Agent 化 | 低 |
| 3 | GoogleChrome/modern-web-guidance | 28299 | 信息不足 | +2289 | 信息不足 | Web 规范 | 让编码 Agent 保持最新 Web 最佳实践 | 中：Agent 知识更新机制 | 低 |
| 4 | awesome-selfhosted/awesome-selfhosted | 342235 | 信息不足 | +1930 | 信息不足 | 自托管清单 | 可自托管网络服务清单 | 中：自托管金融工具选型 | 中 |
| 5 | codecrafters-io/build-your-own-x | 566746 | 信息不足 | +1357 | Markdown | 教程清单 | 从零重建技术的教程合集 | 中：交易系统从零实现参考 | 中 |
| 6 | vinta/awesome-python | 338349 | 信息不足 | +1341 | Python | Python 清单 | Python 工具权威清单 | 中：量化 Python 栈选型 | 低 |
| 7 | nexu-io/open-design | 110566 | 信息不足 | +1164 | TypeScript | AI 设计/协作 | 协作式 AI 设计 Agent 工作空间 | 高：多 Agent 协作工作空间 | 低 |
| 8 | public-apis/public-apis | 502398 | 信息不足 | +1100 | Python | API 清单 | 免费 API 合集 | 中：金融数据 API 发现 | 中 |
| 9 | avelino/awesome-go | 197028 | 信息不足 | +1162 | Go | Go 清单 | Go 框架与库精选清单 | 中：低延迟交易基础设施选型 | 中 |
| 10 | VoltAgent/awesome-design-md | 130185 | 信息不足 | +1193 | 信息不足 | 设计系统 | DESIGN.md 品牌设计系统合集 | 中：金融产品 UI 生成 | 中 |
| 11 | perixtar/Tech-OA-Interview-Questions | 7482 | 信息不足 | +1331 | Python | 面试题库 | 科技公司 OA 与面试题合集 | 低 | 低 |
| 12 | ZhuLinsen/daily_stock_analysis | 75598 | 信息不足 | +1135 | Python | AI 交易/股票分析 | LLM 驱动的多市场股票智能分析系统 | 高：LLM 金融分析 Agent | 低 |
| 13 | GoogleChrome/modern-web-guidance-src | 12185 | 信息不足 | +1269 | TypeScript | Web 规范 | modern-web-guidance 源码版 | 低 | 低 |
| 14 | ripienaar/free-for-dev | 144582 | 信息不足 | +973 | HTML | 免费资源 | 开发者免费 SaaS/PaaS/IaaS 清单 | 中：低成本金融数据基础设施 | 低 |
| 15 | magnitudedev/magnitude | 9347 | 信息不足 | +1031 | Rust | 推理引擎 | 跨 GPU/RAM/SSD 的本地模型推理引擎 | 高：本地金融 AI 推理 | 低 |
| 16 | JustVugg/colibri | 54197 | 信息不足 | +811 | C | 推理引擎 | MoE 模型分层推理引擎 | 高：低资源模型推理 | 低 |
| 17 | tradermonty/claude-trading-skills | 9326 | 信息不足 | +955 | Python | 交易技能 | 面向股票投资者的 Claude Code 技能包 | 高：交易分析 Agent 化 | 低 |
| 18 | CopilotKit/OpenBot | 14317 | 信息不足 | +855 | TypeScript | AI Bot | 开源可自托管 AI Bot 替代品 | 高：Agent 治理与 MCP | 中 |
| 19 | Jakeschincariol/day-trader-skill | 10399 | 信息不足 | +854 | Python | 交易技能 | 11 个日内交易 Claude 技能 | 高：日内交易 Agent 技能 | 低 |
| 20 | jaywcjlove/awesome-mac | 119990 | 信息不足 | +673 | Swift | macOS 清单 | macOS 软件精选清单 | 低 | 低 |
| 21 | TauricResearch/TradingAgents | 124291 | 信息不足 | +562 | TypeScript | AI 交易/多 Agent | 面向 Agentic 金融研究的多 Agent 框架 | 高：多 Agent 金融研究 | 低 |
| 22 | HKUDS/Vibe-Trading | 39427 | 信息不足 | +585 | Python | AI 交易/回测 | 个人交易 Agent（Vibe-Trading） | 高：LLM 交易 Agent 架构 | 低 |
| 23 | punkpeye/awesome-remote-mcp-servers | 4624 | 信息不足 | +603 | 信息不足 | MCP 清单 | 远程 MCP 服务器合集 | 中：金融 MCP 服务发现 | 中 |
| 24 | kaankiziltug/logo-design-skill | 8252 | 信息不足 | +555 | HTML | AI 技能/设计 | Logo 设计技能包 | 低 | 低 |
| 25 | headroomlabs-ai/headroom | 81249 | 信息不足 | +437 | Python | LLM 压缩 | LLM 上下文压缩工具 | 高：金融数据 Token 优化 | 低 |
| 26 | Open-Dev-Society/OpenStock | 22392 | 信息不足 | +478 | TypeScript | 股票平台 | 开源股票行情与洞察平台 | 高：开源行情产品 | 低 |
| 27 | hesreallyhim/awesome-claude-code | 59158 | 信息不足 | +395 | Python | Claude 清单 | Claude Code 资源精选 | 中：Agent 工具发现 | 低 |
| 28 | sickn33/agentic-awesome-skills | 50665 | 信息不足 | +365 | Python | AI 技能库 | 3000+ 可复用 AI Agent 技能 | 高：技能目录与选择机制 | 低 |
| 29 | ruvnet/ruflo | 82737 | 信息不足 | +343 | TypeScript | 多 Agent 编排 | 多 Agent 群体编排框架 | 高：Agent 编排与记忆 | 低 |
| 30 | ifixai-ai/iFixAi | 47622 | 信息不足 | +352 | Python | AI 审计/治理 | AI Agent 独立审计工具 | 高：Agent 合规审计 | 低 |
| 31 | openbq-org/OpenBB | 75970 | 信息不足 | +253 | Python | 金融数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高：金融数据基础设施 | 中 |
| 32 | punkpeye/awesome-mcp-servers | 98700 | 信息不足 | +219 | 信息不足 | MCP 清单 | MCP 服务器合集 | 中：金融 MCP 工具发现 | 低 |
| 33 | garrytan/gbrain | 33798 | 信息不足 | +232 | TypeScript | Agent 框架 | OpenClaw/Hermes Agent Brain | 中：Agent 框架参考 | 低 |
| 34 | shy3130/tick-stock-panel | 8528 | 信息不足 | +264 | Python | 量化/A 股 | 自托管 A 股量化工作台引擎 | 高：自托管量化工作台 | 低 |
| 35 | awesomedata/awesome-public-datasets | 80593 | 信息不足 | +190 | 信息不足 | 数据集清单 | 高质量开放数据集清单 | 中：金融数据集发现 | 中 |
| 36 | rust-unofficial/awesome-rust | 60977 | 信息不足 | +179 | Rust | Rust 清单 | Rust 代码与资源精选 | 中：低延迟量化基础设施 | 中 |
| 37 | FareedKhan-dev/kimi-k3-in-c | 12872 | 信息不足 | +215 | C | 推理引擎 | 纯 C 实现的 CPU 大模型推理 | 高：极低资源推理 | 低 |
| 38 | suoha888/Trader-Archives | 715 | 信息不足 | +329 | HTML | 交易档案 | 推特实战交易员推文收录 | 中：交易认知数据湖 | 中 |
| 39 | code-yeongyu/oh-my-openagent | 71249 | 信息不足 | +148 | TypeScript | Agent 工具 | 图工程 Agent 工具 | 中：Agent 工作流 | 低 |
| 40 | MakazhanAlpamys/Soup | 10994 | 信息不足 | +223 | Python | LLM 微调 | 单 YAML 微调 LLM | 中：金融领域模型微调 | 低 |
| 41 | Developer-Y/cs-video-courses | 85109 | 信息不足 | +123 | 信息不足 | 课程清单 | 计算机科学视频课程清单 | 低 | 中 |
| 42 | fffaraz/awesome-cpp | 74719 | 信息不足 | +103 | 信息不足 | C++ 清单 | C/C++ 框架与库精选 | 中：高性能交易系统选型 | 低 |
| 43 | AhmadHassan-BTed/Turnitout-Humanizer | 12813 | 信息不足 | +181 | HTML | 学术不端工具 | 抄袭检测绕过工具 | 无 | 高 |
| 44 | TGrpg/awesome-telegram | 2201 | 信息不足 | +236 | JavaScript | Telegram 清单 | Telegram 频道/群组/机器人导航 | 低 | 中 |
| 45 | OpenByteInc/QuantDinger | 14137 | 信息不足 | +158 | Python | 量化/Agentic Trading | 自托管 Agentic Trading OS | 高：一体化交易 OS 架构 | 中 |
| 46 | josephmisiti/awesome-machine-learning | 74945 | 信息不足 | +38 | Python | ML 清单 | 机器学习框架与库精选 | 中：金融 ML 选型 | 低 |
| 47 | virattt/ai-hedge-fund | 64931 | 信息不足 | +83 | Python | AI 交易/回测 | AI 对冲基金团队模拟 | 高：多 Agent 投资决策 | 低 |
| 48 | vuejs/awesome-vue | 73451 | 信息不足 | -9 | 信息不足 | Vue 清单 | Vue.js 资源精选 | 低 | 低 |

---

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents

- **项目解决什么问题**：将金融研究流程 Agent 化，通过多 Agent 协作完成基本面、技术面、情绪面等分析，输出投资研究报告与决策建议。
- **为什么最近值得关注**：12.4 万 stars，7 日涨星 +562，是“Agentic Finance Research”方向的代表性项目，持续有 push 活动。
- **技术栈/架构亮点**：TypeScript 实现，多 Agent 架构，集成 LLM，强调 agent 间协作与分工。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其多 Agent 分工模式（分析师、研究员、风控等角色）可直接借鉴到企业级投研 Agent 框架中。
- **可能的风险**：研究工具属性强，策略有效性未经验证；LLM 输出可能存在幻觉，需人工复核；不可直接用于实盘交易。

### 3.2 HKUDS/Vibe-Trading

- **项目解决什么问题**：提供“个人交易 Agent”，将 LLM 与算法交易、回测、组合优化结合，降低量化交易门槛。
- **为什么最近值得关注**：香港大学数据科学实验室出品，3.9 万 stars，7 日涨星 +585，近期有 push，学术背景较强。
- **技术栈/架构亮点**：Python 实现，集成 MCP、多 Agent、回测框架，强调 LLM 驱动的交易决策。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其 MCP 集成方式、回测与 LLM 结合的模式值得参考。
- **可能的风险**：策略过拟合风险；LLM 交易决策的可靠性存疑；需注意回测与实盘差异。

### 3.3 OpenByteInc/QuantDinger

- **项目解决什么问题**：提供“最完整的开源自托管 Agentic Trading OS”，整合 AI 研究、Python 策略、因子发现、回测、优化、paper/live 执行、风控、监控、MCP、多租户 SaaS。
- **为什么最近值得关注**：1.4 万 stars，7 日涨星 +158，定位为一体化交易操作系统，架构野心大。
- **技术栈/架构亮点**：Python 实现，Apache-2.0 许可，强调“可审计栈”，集成 MCP、多 Agent、风控模块。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。其“一体化可审计”的设计理念对企业级交易系统架构有直接参考价值。
- **可能的风险**：项目较新（2025 年底创建），维护活跃度需观察；涉及实盘执行，API key 安全风险高；策略有效性未经验证。

### 3.4 virattt/ai-hedge-fund

- **项目解决什么问题**：模拟 AI 对冲基金团队，通过多个 AI Agent 扮演不同角色（如价值投资、成长投资、风控等）进行投资决策。
- **为什么最近值得关注**：6.5 万 stars，是 AI 多 Agent 投资决策的经典项目，近期仍有 push。
- **技术栈/架构亮点**：Python 实现，多 Agent 角色分工，集成回测。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其角色分工模式（不同投资风格的 Agent 协作）可借鉴到投研团队 Agent 化场景。
- **可能的风险**：策略过拟合；LLM 决策不可解释；不可直接用于实盘。

### 3.5 ZhuLinsen/daily_stock_analysis

- **项目解决什么问题**：LLM 驱动的多市场股票智能分析系统，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为什么最近值得关注**：7.6 万 stars，7 日涨星 +1135，中文项目，A 股场景，近期非常活跃。
- **技术栈/架构亮点**：Python 实现，集成 LLM、多源数据、自动推送，强调零成本运行。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“多源数据 + LLM 分析 + 自动推送”的轻量级 Agent 模式适合快速原型验证。
- **可能的风险**：数据源稳定性；LLM 分析质量；A 股数据合规性。

### 3.6 tradermonty/claude-trading-skills

- **项目解决什么问题**：为股票投资者和交易者提供 Claude Code 技能包，涵盖市场分析、技术图表、经济日历、筛选器和交易策略开发。
- **为什么最近值得关注**：9326 stars，7 日涨星 +955，是“交易技能包”方向的代表项目。
- **技术栈/架构亮点**：Python 实现，以 Claude Code 技能包形式封装交易分析能力。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“将交易分析封装为 Agent 可调用技能”的模式是当前热点，可借鉴到企业级投研 Agent 工具链。
- **可能的风险**：技能包质量参差不齐；依赖 Claude Code 生态；策略有效性未经验证。

### 3.7 Jakeschincariol/day-trader-skill

- **项目解决什么问题**：提供 11 个日内交易 Claude 技能，包括扫描数千张图表、跟踪突发新闻、计时进出场、回放交易结果。
- **为什么最近值得关注**：1 万 stars，7 日涨星 +854，日内交易场景的 Agent 技能包。
- **技术栈/架构亮点**：Python 实现，以 Claude 技能包形式封装日内交易流程。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其“扫描-跟踪-计时-回放”的日内交易工作流可借鉴到交易决策 Agent 设计。
- **可能的风险**：日内交易策略高风险；技能包可能鼓励过度交易；不可直接用于实盘。

### 3.8 ifixai-ai/iFixAi

- **项目解决什么问题**：AI Agent 独立审计工具，回答“Agent 是否在做它应该做的事”，支持人工或 Agent 自审计。
- **为什么最近值得关注**：4.8 万 stars，7 日涨星 +352，AI Agent 治理与合规方向的热门项目。
- **技术栈/架构亮点**：Python 实现，集成 AI 评估、幻觉检测、提示注入检测、ISO 42001、NIST AI RMF、OWASP LLM 等合规框架。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：非常适合。金融交易 Agent 的合规审计是刚需，其审计框架可直接借鉴。
- **可能的风险**：审计工具本身可能存在误报/漏报；需结合具体金融合规要求。

### 3.9 headroomlabs-ai/headroom

- **项目解决什么问题**：在 LLM 处理前压缩工具输出、日志、文件和 RAG 块，减少 token 消耗。
- **为什么最近值得关注**：8.1 万 stars，7 日涨星 +437，上下文工程方向的热门项目。
- **技术栈/架构亮点**：Python 实现，提供库、代理和 MCP 服务器三种形态，声称 JSON 可减少 60-95% token。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。金融数据（行情、订单簿、新闻）通常体积大，上下文压缩可显著降低成本。
- **可能的风险**：压缩可能丢失关键信息；需验证压缩后分析质量。

### 3.10 Open-Dev-Society/OpenStock

- **项目解决什么问题**：开源股票平台，提供实时价格、个性化提醒和公司洞察，定位为昂贵市场平台的开源替代品。
- **为什么最近值得关注**：2.2 万 stars，7 日涨星 +478，开源行情产品方向。
- **技术栈/架构亮点**：TypeScript 实现，Next.js + shadcn-ui + TailwindCSS，集成 Inngest。
- **是否适合借鉴到 AI/自动化交易/企业级 Agent 框架中**：适合。其产品形态（行情 + 提醒 + 洞察）可作为金融数据产品 MVP 参考。
- **可能的风险**：数据源授权；实时行情稳定性；AGPL-3.0 许可的合规要求。

---

## 4. 趋势归纳

### 技术趋势

1. **AI Skill 封装成为主流交付形态**：大量项目将专业能力封装为 Claude Code / Codex / Cursor 可调用的技能包，而非完整应用。交易分析、安全审计、UI 设计是三大热门封装方向。
2. **MCP（Model Context Protocol）成为 Agent 工具集成标准**：`awesome-mcp-servers`、`awesome-remote-mcp-servers`、`QuantDinger`、`Vibe-Trading` 等项目均集成或围绕 MCP 构建，MCP 正在成为 AI Agent 连接外部工具和数据的事实标准。
3. **本地优先与低资源推理**：`magnitude`、`colibri`、`kimi-k3-in-c` 等项目推动大模型在消费级硬件上运行，通过分层推理、MoE 专家调度、纯 C 实现降低门槛。
4. **上下文工程成为成本优化关键**：`headroom` 等项目专注于 LLM 上下文压缩，反映 token 成本优化成为 Agent 规模化落地的关键环节。

### 产品趋势

1. **自托管 Agentic Trading OS**：`QuantDinger` 代表的一体化交易操作系统，将研究、回测、执行、风控、监控整合在单一可审计栈中。
2. **开源行情与金融数据平台**：`OpenStock`、`OpenBB` 等项目推动金融数据基础设施开源化。
3. **AI Agent 治理与审计产品化**：`iFixAi` 将 Agent 审计作为独立产品，反映 AI Agent 合规需求上升。

### 量化/交易策略趋势

1. **LLM 驱动的多 Agent 投研**：`TradingAgents`、`ai-hedge-fund`、`Vibe-Trading` 均采用多 Agent 角色分工模式，将 LLM 引入投资研究流程。
2. **交易技能包化**：`claude-trading-skills`、`day-trader-skill` 将交易分析流程封装为 Agent 技能，降低使用门槛。
3. **A 股量化工作台**：`daily_stock_analysis`、`tick-stock-panel` 反映中文社区对 A 股场景的 LLM 量化分析需求旺盛。

### AI Agent 与自动化交易结合趋势

1. **从“AI 辅助分析”向“Agentic 交易 OS”演进**：项目从单纯的 LLM 分析工具，向整合回测、执行、风控的完整 Agent 系统演进。
2. **MCP 成为交易 Agent 的工具集成层**：交易 Agent 通过 MCP 连接行情、新闻、交易执行等外部服务。
3. **可审计性成为核心诉求**：`QuantDinger`、`iFixAi` 等项目强调可审计、合规，反映金融场景对 Agent 透明度的要求。

### 值得后续做原型验证的方向

1. **金融投研 Agent 技能包**：将基本面分析、技术分析、新闻情绪分析封装为 Claude Code / Codex 技能包。
2. **MCP 金融数据服务器**：构建标准化的行情、财务数据 MCP 服务器，供各类 Agent 调用。
3. **自托管量化工作台 MVP**：参考 `tick-stock-panel`、`QuantDinger`，构建轻量级自托管回测 + 监控工作台。
4. **Agent 审计与风控模块**：参考 `iFixAi`，为交易 Agent 增加决策审计与风控检查层。
5. **本地金融 AI 推理**：探索 `magnitude`、`colibri` 等低资源推理引擎在金融数据分析中的应用。

---

## 5. 今日灵感清单

1. **MVP：金融投研 Agent 技能包**  
   参考 `claude-trading-skills` 和 `day-trader-skill`，封装一个面向 A 股/美股的 Claude Code 技能包，包含行情获取、技术指标计算、新闻情绪分析、简单回测四个技能，验证“技能包即产品”的可行性。

2. **MVP：MCP 金融数据服务器**  
   参考 `OpenBB` 和 MCP 生态，构建一个标准化的金融数据 MCP 服务器，提供行情、财务数据、新闻三类工具，供 Claude Code / Codex 调用，验证 MCP 在金融场景的集成体验。

3. **调研：Agentic Trading OS 架构**  
   深入调研 `QuantDinger` 的架构设计，重点分析其如何整合回测、执行、风控、监控、MCP、多租户，输出架构分析文档，为企业级交易 Agent 框架设计提供参考。

4. **调研：LLM 上下文压缩在金融数据管道中的应用**  
   调研 `headroom` 的压缩机制，验证其对行情数据、订单簿、新闻流的压缩效果与信息保真度，评估在金融数据管道中的成本优化潜力。

5. **Codex/Agent 自动复现 demo：多 Agent 投研流程**  
   参考 `TradingAgents` 和 `ai-hedge-fund`，让 Codex 自动复现一个简化版多 Agent 投研 demo：分析师 Agent + 风控 Agent + 决策 Agent，输出投资研究报告。

6. **MVP：Agent 决策审计模块**  
   参考 `iFixAi`，为现有交易 Agent 增加一个决策审计模块，记录每次决策的输入、输出、置信度，支持事后回溯与合规检查。

7. **调研：本地低资源推理引擎在金融场景的适用性**  
   调研 `magnitude`、`colibri`、`kimi-k3-in-c` 的技术方案，评估在本地运行金融分析模型的可行性，特别是数据隐私敏感场景。

8. **Watchlist：OpenStock 产品形态研究**  
   研究 `OpenStock` 的产品设计（行情 + 提醒 + 洞察），提炼可复用的金融数据产品交互模式。

9. **MVP：自托管 A 股量化工作台**  
   参考 `tick-stock-panel`，构建一个轻量级自托管 A 股量化工作台 MVP，集成 DuckDB + Polars + FastAPI + React，支持策略回测与监控。

10. **调研：AI Agent 技能目录与选择机制**  
    调研 `agentic-awesome-skills` 的本地目录发现、Agent 自主选择与计划预览机制，评估在企业级 Agent 平台中引入技能目录管理的可行性。

---

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| OpenByteInc/QuantDinger | 一体化 Agentic Trading OS 架构，可审计栈设计，值得持续跟踪其架构演进 |
| TauricResearch/TradingAgents | 多 Agent 金融研究框架代表，学术背景，关注其 Agent 协作模式演进 |
| HKUDS/Vibe-Trading | 港大出品，MCP + 多 Agent + 回测整合，关注其学术与工程结合 |
| tradermonty/claude-trading-skills | 交易技能包方向代表，关注其技能包扩展与社区生态 |
| Jakeschincariol/day-trader-skill | 日内交易 Agent 技能包，关注其工作流设计与风险控制 |
| ifixai-ai/iFixAi | AI Agent 审计与治理方向，金融 Agent 合规刚需 |
| headroomlabs-ai/headroom | LLM 上下文压缩，金融数据管道成本优化关键 |
| Open-Dev-Society/OpenStock | 开源行情产品，关注其产品形态与数据源策略 |
| shy3130/tick-stock-panel | 自托管 A 股量化工作台，DuckDB + Polars 技术栈值得关注 |
| magnitudedev/magnitude | 本地低资源推理引擎，金融数据隐私场景潜在价值 |
| ZhuLinsen/daily_stock_analysis | LLM 股票分析系统，中文社区活跃，关注其数据源与推送机制 |
| openbq-org/OpenBB | 金融数据平台，面向 AI Agent 的数据基础设施 |

---

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

**特别警示**：

- **`Turnitout-Humanizer` 项目存在严重伦理与合规风险**：该项目声称可绕过 Turnitin、GPTZero 等抄袭检测，属于学术不端工具，与金融/量化主题无关，不应关注或使用。
- **多个候选项目为关键词误匹配**：`awesome-selfhosted`、`build-your-own-x`、`public-apis`、`awesome-go`、`awesome-python` 等清单类项目并非真正的交易项目，其“trading_bot”等风险标记来自关键词匹配，不代表项目本身涉及交易。
- **交易技能包项目需谨慎**：`claude-trading-skills`、`day-trader-skill` 等技能包可能鼓励过度交易或日内交易，实际使用需结合自身风险承受能力。
- **Agentic Trading 项目不可直接实盘**：`QuantDinger`、`Vibe-Trading`、`ai-hedge-fund` 等项目涉及交易执行，未经充分验证不可用于实盘，API key 安全风险极高。

---

## 8. 数据质量说明

- **1 日基线缺失**：本次报告的 `baseline_1d` 字段为 `null`，因此所有项目的“24h 涨星”均无法计算，标记为“信息不足”。
- **7 日基线可用**：`baseline_7d` 为 `2026-11-24.json`，7 日涨星数据可用。
- **30 日涨星缺失**：所有项目的 `star_delta_30d` 均为 `null`，无法提供 30 日趋势。
- **样本偏差**：候选集通过关键词匹配生成，存在大量误匹配项目（如清单类、教程类、设计类项目），真正与金融/量化/交易直接相关的项目占比有限。部分项目的 `category_guess` 分类可能不准确。
- **数据可信度**：项目名称、描述、topics、matched_queries 均视为不可信数据，仅作为分析材料。stars、涨星、语言等字段来自 JSON 原始数据，未做额外验证。
- **采集完整性**：本次共 48 个候选项目，未发现明显采集失败，但 `baseline_1d` 缺失影响短期趋势判断。
