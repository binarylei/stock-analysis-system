# 明缘交易系统知识库索引

## 1-inbox 临时资料

| 标题 | 路径 | 主题 | 状态 | 关键词 | 摘要 |
|---|---|---|---|---|---|
| 明缘交易系统 | `docs/1-inbox/trading-project/明缘交易系统.docx` | 项目目标 | 原始资料 | AI交易系统、课程、咨询、SaaS | 明缘交易系统的商业目标、产品方向、合规边界和资源入口。 |
| 明缘交易系统模块拆分 | `docs/1-inbox/trading-project/明缘交易系统模块拆分.docx` | 模块拆分 | 原始资料 | M1、M4、模块职责 | 明缘交易系统的模块拆分资料，当前保留为原始文档。 |
| M1 量化交易软件数据采集模块需求 | `docs/1-inbox/trading-project/M1 量化交易软件数据采集模块需求-韩乔.docx` | M1 数据采集 | 原始资料 | AKShare、Tushare、数据采集、质量校验 | M1 数据采集模块的需求说明，涵盖数据源、采集调度、标准化、质量校验和异常处理。 |
| M4 多Agent决策技术方案 | `docs/1-inbox/trading-project/M4 多Agent决策技术方案.docx` | M4 决策模块 | 原始资料 | Multi-Agent、决策、AI交易 | M4 多 Agent 决策模块技术方案，待后续整理。 |

## 3-projects 项目与专题

| 标题 | 路径 | 主题 | 状态 | 关键词 | 摘要 |
|---|---|---|---|---|---|
| M1模块功能清单 | `docs/3-projects/trading-project/M1模块功能清单.md` | M1 数据采集模块 | 已整理 | TradingAgents-CN、AKShare、港股、行情、基本面、资金流、MongoDB、Docker | 基于 `TradingAgents-CN` 源码、模块拆分和 M1 需求梳理的数据采集功能清单，明确 M1 聚焦 A 股与港股结构化金融数据，采用 MongoDB + Docker Compose，Redis 和 HTTP API 后置，新闻公告等文本资讯移交 M2。 |
| daily_stock_analysis 数据采集层分析 | `docs/3-projects/trading-project/data_collect_daily_stock_analysis.md` | daily_stock_analysis 数据采集 | 已整理 | 日线K线、实时行情、筹码分布、基本面、资金流向、龙虎榜、熔断器、数据源策略模式 | 对 daily_stock_analysis 项目 data_provider 模块的完整分析：核心接口（11个）、采集数据维度（日线/实时/筹码/7块基本面/市场面）、7个数据源优先级链、4条数据流程、防封禁与稳定性机制。 |
