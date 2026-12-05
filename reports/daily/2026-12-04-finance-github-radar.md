# GitHub 金融/量化/自动化交易开源项目雷达 - 2026-12-04

## 1. 今日摘要

- **今日最值得关注的 3 个方向**
  1. **AI Agent Skills 生态爆发**：以 `ui-ux-pro-max-skill`、`100x-engineer-skill`、`day-trader-skill`、`claude-trading-skills` 为代表，Claude Code / Codex / Cursor 的“技能包”模式正在快速标准化，交易与投研场景开始被拆解为可复用 skill。
  2. **Agentic 投研与交易工作台**：`TradingAgents`、`Vibe-Trading`、`daily_stock_analysis`、`tick-stock-panel`、`Vibe-Research` 等项目显示，LLM 多智能体正在从“聊天问答”走向“研究、回测、监控、推送”的完整工作流。
  3. **本地优先与推理基础设施**：`colibri`、`magnitude`、`RustingStrata`、`tela` 等项目反映本地 GPU/RAM/SSD 分层推理、低资源 LLM 部署成为热点，对量化研究中的私有模型部署有直接借鉴意义。

- **是否出现新趋势**
  出现。候选集中大量项目围绕“Agent Skill / DESIGN.md / MCP server / 本地推理”展开，说明 GitHub 当前热度已从单一交易策略库转向 **AI Agent 能力封装与编排层**。金融/量化项目更多以“研究工具”形态出现，而非直接可运行交易机器人。

- **是否出现值得复刻/参考的工程架构**
  有。`QuantDinger` 提出“自托管 Agentic Trading OS”的模块化架构（研究、策略、回测、优化、模拟/实盘、风控、监控、MCP、多租户 SaaS）；`TradingAgents` 提供多智能体金融研究框架；`headroom` 提供面向 Agent 的 token 压缩层，适合高频行情/日志/RAG 场景降本。

- **是否有明显骗局、过度营销或高风险项目**
  候选集中存在明显噪声项目，例如 `Turnitout-Humanizer` 被错误匹配进金融/风控分类，其描述涉及学术抄袭规避，与金融科技无关，且存在合规与伦理风险。另有多个 `awesome-*` 列表类项目因关键词误命中进入候选，不应视为交易系统。未发现明确骗局，但需警惕“vibe-trading”“day-trader-skill”等营销化命名背后的策略有效性风险。

## 2. 今日 Top 项目表

| 排名 | 项目 | stars | 24h 涨星 | 7d 涨星 | 语言 | 主题/分类 | 一句话说明 | 灵感价值 | 风险等级 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VoltAgent/awesome-design-md | 133808 | +1623 | +4320 | 无 | 设计系统/Agent UI | DESIGN.md 文件集合，供编码 Agent 生成匹配 UI | 中 | 中 |
| 2 | nextlevelbuilder/ui-ux-pro-max-skill | 158900 | +668 | +3584 | Python | AI Skill/UI | 多平台 UI/UX 设计智能 skill | 中 | 低 |
| 3 | elementalsouls/Claude-BugHunter | 35444 | +956 | +8946 | Python | 安全/红队 | Claude Code 漏洞挖掘与红队 skill 包 | 高 | 低 |
| 4 | DeadInternetStudios/100x-engineer-skill | 4335 | +335 | +3139 | JavaScript | Agent Skill/形式化验证 | 将提示词转为形式化验证的生产级代码 | 高 | 低 |
| 5 | awesome-selfhosted/awesome-selfhosted | 343285 | +353 | +2075 | 无 | 自托管列表 | 可自托管网络服务列表 | 低 | 中 |
| 6 | GoogleChrome/modern-web-guidance | 29152 | +211 | +2002 | 无 | Web 最佳实践 | 为编码 Agent 提供最新 Web 最佳实践 | 中 | 低 |
| 7 | codecrafters-io/build-your-own-x | 567514 | +241 | +1451 | Markdown | 教程列表 | 从零复刻主流技术 | 低 | 中 |
| 8 | TauricResearch/TradingAgents | 125331 | +706 | +1360 | TypeScript | AI 交易/多智能体 | 面向 Agentic 金融研究的多智能体框架 | 高 | 低 |
| 9 | public-apis/public-apis | 503014 | +184 | +1149 | Python | API 列表 | 免费 API 集合 | 低 | 中 |
| 10 | avelino/awesome-go | 197631 | +216 | +1207 | Go | Go 资源列表 | Go 框架与库精选 | 低 | 中 |
| 11 | nexu-io/open-design | 111094 | +201 | +1163 | TypeScript | 协作设计/Agent | 本地优先协作 AI 设计工作区 | 中 | 低 |
| 12 | JustVugg/colibri | 54798 | +248 | +1003 | C | 本地推理 | GPU/RAM/NVMe 分层 MoE 推理引擎 | 高 | 低 |
| 13 | GoogleChrome/modern-web-guidance-src | 12641 | +127 | +1127 | TypeScript | Web 最佳实践 | 同上源码版 | 中 | 低 |
| 14 | ZhuLinsen/daily_stock_analysis | 76034 | +178 | +959 | Python | AI 投研/多市场 | LLM 驱动多市场股票分析系统 | 高 | 低 |
| 15 | Jakeschincariol/day-trader-skill | 11015 | +155 | +1077 | Python | 日内交易/Claude Skill | 11 个日内交易 Claude skills | 中 | 低 |
| 16 | tradermonty/claude-trading-skills | 9814 | +159 | +1045 | Python | 交易/Claude Skill | 股票投资者 Claude Code skills | 中 | 低 |
| 17 | ripienaar/free-for-dev | 144825 | +75 | +849 | HTML | 免费资源列表 | SaaS/PaaS/IaaS 免费层列表 | 低 | 低 |
| 18 | CopilotKit/OpenBot | 14709 | +84 | +866 | TypeScript | Agent 编排 | 开源可自托管 AI Bot 替代方案 | 高 | 中 |
| 19 | punkpeye/awesome-remote-mcp-servers | 4924 | +100 | +619 | 无 | MCP 列表 | 远程 MCP server 集合 | 中 | 中 |
| 20 | jaywcjlove/awesome-mac | 120242 | +85 | +528 | Swift | macOS 软件列表 | macOS 软件精选 | 低 | 低 |
| 21 | magnitudedev/magnitude | 9745 | +83 | +627 | Rust | 本地推理 | 跨 GPU/RAM/SSD 的本地推理引擎 | 高 | 低 |
| 22 | HKUDS/Vibe-Trading | 39658 | +78 | +544 | Python | AI 交易/多智能体 | “Vibe-Trading”个人交易 Agent | 高 | 低 |
| 23 | kaankiziltug/logo-design-skill | 8542 | +79 | +585 | HTML | Agent Skill/设计 | Logo 设计 skill | 低 | 低 |
| 24 | headroomlabs-ai/headroom | 81518 | +59 | +483 | Python | Token 压缩 | LLM 前压缩工具输出/日志/RAG | 高 | 低 |
| 25 | hesreallyhim/awesome-claude-code | 59408 | +68 | +450 | Python | Claude Code 资源 | Claude Code 资源精选 | 中 | 低 |
| 26 | sickn33/agentic-awesome-skills | 50845 | +46 | +382 | Python | Agent Skills | 3000+ 可复用 AI Agent skills | 中 | 低 |
| 27 | rossant/awesome-math | 17170 | +132 | +158 | Python | 数学资源 | 数学资源精选 | 低 | 低 |
| 28 | ruvnet/ruflo | 82878 | +47 | +306 | TypeScript | 多智能体编排 | Agent harness/多智能体 swarm | 高 | 低 |
| 29 | vinta/awesome-python | 338043 | -770 | +420 | Python | Python 资源 | Python 工具精选 | 低 | 低 |
| 30 | perixtar/Tech-OA-Interview-Questions | 7611 | +23 | +515 | Python | 面试题库 | 科技公司 OA/面试题 | 低 | 低 |
| 31 | punkpeye/awesome-mcp-servers | 98826 | +43 | +239 | 无 | MCP 列表 | MCP server 集合 | 中 | 低 |
| 32 | garrytan/gbrain | 33908 | +50 | +236 | TypeScript | Agent Brain | OpenClaw/Hermes Agent Brain | 中 | 低 |
| 33 | openbq-org/OpenBB | 76068 | +43 | +258 | Python | 金融数据平台 | 面向分析师/量化/AI Agent 的开放数据平台 | 高 | 中 |
| 34 | shy3130/tick-stock-panel | 8667 | +33 | +303 | Python | A 股量化工作台 | 自托管 A 股策略+监控+回测引擎 | 高 | 低 |
| 35 | awesome-dsh-plugin/awesome-dsh-plugin | 26218 | +75 | 无 | JavaScript | DeepSeek 插件 | DeepSeek Harness 插件列表 | 低 | 低 |
| 36 | microsoft/BitNet | 42687 | +80 | +174 | C++ | 1-bit LLM 推理 | 1-bit LLM 官方推理框架 | 高 | 低 |
| 37 | rust-unofficial/awesome-rust | 61088 | +31 | +202 | Rust | Rust 资源 | Rust 代码与资源精选 | 低 | 中 |
| 38 | bangtutorial/bang-motion | 3514 | +41 | +393 | HTML | 动效 Skill | 浏览器动效 Agent skill | 低 | 低 |
| 39 | RustingStudio/RustingStrata | 727 | +59 | +197 | Rust | 本地推理 | 纯 Rust GGUF 推理引擎 | 高 | 低 |
| 40 | simonlin1212/Vibe-Research | 4158 | +33 | +255 | TypeScript | 投研工作台 | A/美/港股投研工作台 | 高 | 低 |
| 41 | sfumato-ai/tela | 472 | +333 | 无 | C++ | 本地推理 | MiniMax-H3 裸机 CUDA 推理引擎 | 中 | 低 |
| 42 | AhmadHassan-BTed/Turnitout-Humanizer | 12904 | +35 | +194 | HTML | 学术规避工具 | 抄袭规避/相似度移除工具 | 低 | 中 |
| 43 | awesomedata/awesome-public-datasets | 80667 | +28 | +123 | 无 | 数据集列表 | 高质量开放数据集 | 中 | 中 |
| 44 | fffaraz/awesome-cpp | 74777 | +23 | +112 | 无 | C++ 资源 | C/C++ 框架与库精选 | 低 | 低 |
| 45 | code-yeongyu/oh-my-openagent | 71329 | +12 | +168 | TypeScript | Agent 编排 | 图工程/Agent 编排工具 | 中 | 低 |
| 46 | OpenByteInc/QuantDinger | 14215 | +23 | +176 | Python | Agentic Trading OS | 自托管 Agentic 交易操作系统 | 高 | 中 |
| 47 | virattt/ai-hedge-fund | 64990 | +22 | +112 | Python | AI 对冲基金 | AI 对冲基金团队模拟 | 高 | 低 |
| 48 | Developer-Y/cs-video-courses | 85124 | +7 | +115 | 无 | CS 课程 | 计算机科学视频课程 | 低 | 中 |
| 49 | josephmisiti/awesome-machine-learning | 74968 | +8 | +41 | Python | ML 资源 | 机器学习框架与库精选 | 低 | 低 |
| 50 | chenzifan1995/gnn-credit-fraud-networks | 963 | +125 | +450 | Python | 图神经网络/风控 | GNN 信用风险与欺诈检测框架 | 高 | 低 |
| 51 | vuejs/awesome-vue | 73446 | 0 | -12 | 无 | Vue 资源 | Vue.js 资源精选 | 低 | 低 |

## 3. 重点项目深度分析

### 3.1 TauricResearch/TradingAgents
- **解决什么问题**：将金融研究流程拆解为多个 LLM Agent，覆盖市场分析、情绪、新闻、策略生成等环节，形成“Agentic Finance Research”框架。
- **为什么值得关注**：24h 涨星 +706，总 star 125331，是候选集中金融 AI 方向热度最高的项目之一；TypeScript 实现，Apache-2.0。
- **技术栈/架构亮点**：多智能体协作、LLM 驱动研究流水线，适合作为企业级投研 Agent 的参考架构。
- **是否适合借鉴**：适合。可借鉴其多 Agent 分工、研究结论聚合、风险提示生成等模式，用于内部投研助手或研报自动生成。
- **可能风险**：研究工具属性强，不应直接用于实盘；LLM 输出存在幻觉风险；金融合规需人工复核。

### 3.2 HKUDS/Vibe-Trading
- **解决什么问题**：以“个人交易 Agent”为定位，融合算法交易、回测、多智能体、MCP 等能力。
- **为什么值得关注**：HKUDS 出品，Python/MIT，24h +78，7d +544，总 star 39658；命名“Vibe-Trading”反映当前 AI 交易产品化趋势。
- **技术栈/架构亮点**：Python、多智能体、MCP、回测模块，适合研究 AI Agent 与交易策略结合。
- **是否适合借鉴**：适合作为原型参考，尤其是 Agent 如何调用回测与策略模块。
- **可能风险**：策略有效性未验证；“vibe”式营销可能掩盖回测过拟合；不建议直接实盘。

### 3.3 ZhuLinsen/daily_stock_analysis
- **解决什么问题**：LLM 驱动的多市场股票智能分析，整合多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。
- **为什么值得关注**：总 star 76034，7d +959，Python/MIT，A 股场景明确，中文项目，适合国内投研工作流参考。
- **技术栈/架构亮点**：多源数据接入、LLM 分析、看板与推送，体现“数据工程 + LLM + 自动化”组合。
- **是否适合借鉴**：适合。可复刻其“定时采集—LLM 分析—推送”的轻量投研流水线。
- **可能风险**：数据源稳定性、新闻时效性、LLM 分析偏差；需注意 A 股数据合规。

### 3.4 OpenByteInc/QuantDinger
- **解决什么问题**：自托管 Agentic Trading OS，覆盖 AI 研究、Python 策略、因子发现、回测、优化、模拟/实盘多资产执行、风控、监控、MCP、多租户 SaaS。
- **为什么值得关注**：架构描述完整，Apache-2.0，Python，7d +176，总 star 14215；是候选集中少见的“全栈交易操作系统”项目。
- **技术栈/架构亮点**：模块化、可审计、MCP 集成、多租户，适合企业级交易平台架构参考。
- **是否适合借鉴**：适合。可重点研究其模块边界、风控与监控设计、MCP 接口。
- **可能风险**：涉及实盘执行与多资产，风险较高；需审查 API key 管理、权限隔离、策略回测真实性；不建议直接运行。

### 3.5 virattt/ai-hedge-fund
- **解决什么问题**：模拟 AI 对冲基金团队，多个 Agent 扮演不同角色进行投资决策。
- **为什么值得关注**：总 star 64990，Python/MIT，是 AI 多智能体投资决策的经典参考项目。
- **技术栈/架构亮点**：多 Agent 角色分工、决策流水线，适合研究 Agent 协作模式。
- **是否适合借鉴**：适合作为教学与原型参考，尤其是 Agent 角色设计与决策聚合。
- **可能风险**：研究/教育属性强，策略不可直接实盘；存在过拟合与幸存者偏差风险。

### 3.6 openbq-org/OpenBB
- **解决什么问题**：面向分析师、量化与 AI Agent 的开放数据平台，覆盖股票、期权、加密、固定收益、宏观等数据。
- **为什么值得关注**：总 star 76068，Python，7d +258；是金融数据基础设施的重要开源项目。
- **技术栈/架构亮点**：统一数据接口、多资产覆盖、AI/量化友好，适合作为数据层底座。
- **是否适合借鉴**：适合。可用于构建内部数据平台或 Agent 数据工具。
- **可能风险**：数据许可与合规需注意；部分数据源可能需付费或受限。

### 3.7 shy3130/tick-stock-panel
- **解决什么问题**：自托管、零运维的 A 股“自建策略 + 监控 + 回测”量化工作台，LLM 驱动策略定制、个股分析与复盘。
- **为什么值得关注**：Python/MIT，7d +303，总 star 8667；技术栈包含 DuckDB、Polars、FastAPI、React，数据工程思路清晰。
- **技术栈/架构亮点**：DuckDB + Polars 本地分析、FastAPI 服务、React 前端、插件化扩展，适合中小型量化工作台。
- **是否适合借鉴**：适合。可复刻其本地数据栈与插件化设计。
- **可能风险**：A 股数据合规、策略过拟合、自托管运维复杂度。

### 3.8 headroomlabs-ai/headroom
- **解决什么问题**：在 LLM 前压缩工具输出、日志、文件、RAG 分块，降低 token 消耗，同时保持答案质量。
- **为什么值得关注**：总 star 81518，Python/Apache-2.0，7d +483；对金融场景中大量行情、日志、研报文本处理有直接价值。
- **技术栈/架构亮点**：库、代理、MCP server 三种形态，支持 JSON 60-95% token 压缩。
- **是否适合借鉴**：适合。可用于高频日志、行情快照、RAG 文档的 token 降本。
- **可能风险**：压缩可能损失关键信息，金融场景需验证压缩后决策一致性。

### 3.9 JustVugg/colibri 与 magnitudedev/magnitude
- **解决什么问题**：本地分层推理引擎，将 MoE 模型热专家放 GPU、温专家放 RAM、冷专家从 NVMe 流式加载，降低大模型部署门槛。
- **为什么值得关注**：colibri 总 star 54798，C/Apache-2.0；magnitude 总 star 9745，Rust/Apache-2.0。本地推理对金融数据隐私与合规场景重要。
- **技术栈/架构亮点**：GPU/RAM/SSD 分层、CUDA/Vulkan、C/Rust 实现，适合私有化部署。
- **是否适合借鉴**：适合。可用于私有量化研究环境中的本地 LLM 部署。
- **可能风险**：硬件兼容性、推理性能波动、维护活跃度需观察。

### 3.10 chenzifan1995/gnn-credit-fraud-networks
- **解决什么问题**：用 GNN 建模金融网络中的信用风险与欺诈检测，包含合成数据生成、PyTorch Geometric 模型、训练流水线与 CI/测试。
- **为什么值得关注**：24h +125，7d +450，总 star 963，虽小但方向明确，是候选集中少见的图神经网络风控项目。
- **技术栈/架构亮点**：GraphSAGE、GAT、PyTorch Lightning、可复现实验框架。
- **是否适合借鉴**：适合。可复刻其“合成数据—GNN 建模—训练—测试”风控研究流水线。
- **可能风险**：合成数据与真实金融网络分布差异；模型可解释性不足；合规要求高。

## 4. 趋势归纳

- **技术趋势**
  - Agent Skills 标准化：Claude Code / Codex / Cursor 的 skill 包成为新的分发单元，交易、设计、安全、研究等场景均出现 skill 化封装。
  - 本地推理与分层部署：GPU/RAM/SSD 分层推理、1-bit LLM、纯 Rust/C++ 推理引擎兴起，反映隐私与成本驱动。
  - MCP 生态扩张：MCP server 列表、远程 MCP、Agent 编排项目大量出现，工具调用层正在标准化。
  - Token 压缩与上下文工程：面向 Agent 的 token 优化成为独立赛道。

- **产品趋势**
  - “Vibe”化命名与个人 Agent 产品：Vibe-Trading、Vibe-Research 等项目将复杂投研流程包装为个人 Agent 工作台。
  - 自托管与本地优先：QuantDinger、tick-stock-panel、OpenBot 等项目强调自托管、可审计、本地优先。
  - 投研工作台一体化：从数据采集、LLM 分析、回测、监控到推送，形成闭环产品。

- **量化/交易策略趋势**
  - 多智能体投研：TradingAgents、ai-hedge-fund、Vibe-Trading 均采用多 Agent 分工。
  - 回测与策略开发 skill 化：day-trader-skill、claude-trading-skills 将交易流程拆解为可复用 skill。
  - 因子发现与策略定制 LLM 化：QuantDinger、tick-stock-panel 强调 LLM 驱动策略定制。

- **AI Agent 与自动化交易结合趋势**
  - 从“聊天问答”走向“研究—回测—监控—执行”的完整 Agent 工作流。
  - MCP 成为 Agent 连接行情、数据、交易接口的标准协议。
  - 风控与监控被纳入 Agentic Trading OS 架构，但多数项目仍以研究工具为主。

- **值得后续做原型验证的方向**
  - 基于 MCP 的金融数据 Agent 工具层。
  - 本地 DuckDB/Polars + LLM 的轻量投研工作台。
  - Agent skill 化的回测与策略开发流程。
  - GNN 在信用风险与欺诈网络中的应用。

## 5. 今日灵感清单

1. **MVP：本地投研快报 Agent**  
   用 DuckDB/Polars 存储本地行情，结合 LLM 定时生成个股/行业快报并推送，参考 `daily_stock_analysis` 与 `tick-stock-panel`。

2. **MVP：MCP 金融数据网关**  
   封装 OpenBB 或公开数据源为 MCP server，让 Claude Code/Codex 可直接查询行情、财务、宏观数据，参考 `OpenBB` 与 `awesome-mcp-servers`。

3. **调研：Agent Skills 的交易场景封装**  
   拆解 `day-trader-skill`、`claude-trading-skills` 的 skill 结构，提炼“扫描—信号—回测—复盘”的标准 skill 模板。

4. **调研：Token 压缩在金融日志场景的效果**  
   用 `headroom` 对行情日志、研报 RAG 分块做压缩，验证 token 降本与决策一致性。

5. **原型：多智能体投研决策流水线**  
   参考 `TradingAgents` 与 `ai-hedge-fund`，用 Codex/Claude 搭建“宏观—行业—个股—风控”多 Agent 投研 demo。

6. **原型：GNN 欺诈网络检测**  
   复刻 `gnn-credit-fraud-networks` 的合成数据—GraphSAGE/GAT—训练流水线，用于内部风控研究。

7. **调研：本地分层推理部署**  
   测试 `colibri` 或 `magnitude` 在本地 GPU/RAM/SSD 环境运行 MoE 模型，评估私有化量化研究可行性。

8. **MVP：自托管交易研究 OS 的最小闭环**  
   参考 `QuantDinger` 架构，先实现“数据—回测—监控”三模块，不接实盘，仅做研究闭环。

9. **调研：形式化验证与 Agent 代码生成**  
   研究 `100x-engineer-skill` 的形式化验证思路，评估在交易策略代码生成中的可行性。

10. **Watchlist：OpenBot 与 ruflo**  
    关注 Agent 编排与治理框架，评估其用于企业级 Agent 工作流的可能性。

## 6. Watchlist 建议

| 项目 | 加入原因 |
|---|---|
| TauricResearch/TradingAgents | 多智能体金融研究框架，热度高，架构参考价值大 |
| HKUDS/Vibe-Trading | AI 交易 Agent 产品化样本，适合观察 Agent 与交易结合 |
| OpenByteInc/QuantDinger | 自托管 Agentic Trading OS，模块化架构值得跟踪 |
| openbq-org/OpenBB | 金融数据基础设施，适合作为数据层底座 |
| shy3130/tick-stock-panel | A 股本地量化工作台，DuckDB/Polars 数据栈清晰 |
| headroomlabs-ai/headroom | Token 压缩对金融 Agent 降本有直接价值 |
| JustVugg/colibri | 本地分层推理，适合私有化 LLM 部署 |
| magnitudedev/magnitude | Rust 本地推理引擎，性能与隐私方向 |
| chenzifan1995/gnn-credit-fraud-networks | GNN 风控研究框架，方向明确 |
| CopilotKit/OpenBot | 开源可自托管 Agent 编排，适合企业级 Agent 参考 |
| ruvnet/ruflo | 多智能体 swarm 编排，适合复杂工作流研究 |
| virattt/ai-hedge-fund | AI 多智能体投资决策经典参考 |

## 7. 风险提醒

> 风险提醒：本报告只用于开源项目观察和工程灵感收集，不构成投资建议。不要直接运行未知 trading bot，不要输入真实交易所 API Key，不要将 GitHub star 或短期涨星视为收益信号。自动交易、杠杆、马丁、网格和套利类项目可能存在重大资金风险、合规风险和安全风险。

## 8. 数据质量说明

- **基线情况**：本次报告提供 `baseline_1d`（2026-12-03）与 `baseline_7d`（2026-11-27），1 日与 7 日涨星数据基本可用。
- **缺失字段**：多数项目 `star_delta_30d` 为 null，无法进行 30 日趋势分析；部分项目 `star_delta_7d` 为 null（如 `awesome-dsh-plugin`、`tela`），7 日涨星信息不足。
- **样本偏差**：候选集包含大量 `awesome-*` 列表类项目，因关键词误命中进入金融/量化候选，实际与交易系统相关性较低；`Turnitout-Humanizer` 等噪声项目被错误分类，需人工过滤。
- **分类可信度**：`category_guess` 与 `risk_flags` 为自动推断结果，存在误分类，例如 `modern-web-guidance` 被归为 risk_management，实际为 Web 最佳实践项目。
- **数据采集**：未发现明确采集失败，但 `star_delta_1d` 存在负值（如 `awesome-python` -770），可能反映基线快照波动或数据修正，需谨慎解读。
