---
title: M1 数据采集模块规范
source:
  - docs/3-projects/trading-project/M1模块功能清单.md
  - docs/1-inbox/trading-project/M1 量化交易软件数据采集模块需求-韩乔.docx
  - src_code/TradingAgents-CN
created: 2026-05-26
updated: 2026-05-26
tags:
  - 明缘交易系统
  - M1
  - 数据采集
  - 模块规范
---

# M1 数据采集模块规范

## 1. 模块定位

M1 是明缘智能化投资决策系统的数据采集底座，负责从外部财经数据源获取、清洗、校验、标准化并落地结构化数据，为 M3 AI 分析、M5 策略回测、M6 可视化和后续全链路运行提供统一可靠的数据服务。

M1 不做 AI 分析、不做新闻语义处理、不做交易决策、不做前端展示，只提供稳定、标准、可复用的数据输入。

## 2. 模块目标

M1 一期目标是参考 `TradingAgents-CN` 的现有实现，搭建覆盖 A 股和港股的结构化数据底座。

核心目标：

1. 跑通 A 股和港股基础数据、行情数据、核心基本面数据采集。
2. 建立统一的跨市场字段模型。
3. 使用 MongoDB 存储核心数据。
4. 提供稳定的 Python 包接口供下游模块调用。
5. 支持初始化采集、每日增量采集和手动补采。
6. 提供基础数据质量检查、采集日志和错误分类。
7. 支持 Docker Compose 环境部署。

## 3. 核心范围

M1 核心范围包括：

- 数据源管理
- 基础数据采集
- 行情数据采集
- 基本面数据采集
- 数据清洗与标准化
- MongoDB 数据存储
- 数据服务接口
- 采集任务调度
- 数据质量与可观测性

## 4. 不属于 M1 的功能

以下功能不放入 M1：

1. 新闻抓取，归 M2。
2. 公告抓取，归 M2。
3. 实时检索，归 M2。
4. 订阅分发，归 M2 或 M7。
5. AI 情感分析，归 M3。
6. LLM 分析报告生成，归 M3。
7. Agent 决策，归 M4。
8. 策略回测，归 M5。
9. 前端展示，归 M6。
10. 部署平台和通知系统，归 M7。
11. 实盘交易接口。
12. 秒级高频行情。
13. 完整三大财务报表仓库。
14. 复杂 Web 配置后台。
15. 用户权限、操作审计和企业级任务中心。
16. 资金流采集。TradingAgents-CN 当前未提供正式的资金流 Provider、同步服务和入库集合，M1 一期不采集。

## 5. 市场范围

### 5.1 P0/P1 核心市场

- A 股
- 港股

### 5.2 保留适配市场

- 美股接口可保留或迁移基础封装。
- 美股不纳入一期核心稳定性测试。
- 美股不作为 M1 第一阶段验收硬指标。

## 6. 数据源规范

### 6.1 主数据源

A 股主数据源：

- AKShare

港股数据源：

- 优先参考 `TradingAgents-CN` 现有港股 provider 与外盘数据服务。

### 6.2 备选与预留数据源

- Tushare：预留接口，后续可作为补充源或交叉验证源。
- mootdx：适合更实时行情，MVP 暂不实现。
- yfinance / Finnhub / Alpha Vantage：可保留美股接口适配，不做核心验收。

### 6.3 数据源适配原则

不同数据源必须通过适配层统一：

- 字段命名
- 数据类型
- 日期格式
- 市场标识
- 股票代码格式
- 异常处理
- 空数据处理

下游模块不得直接依赖 AKShare、Tushare 或其他第三方数据源的原始返回结构。

## 7. 数据采集规格

### 7.1 股票基础信息

M1 应采集：

- `code`：股票代码，通常是 6 位代码，如 `000001`。
- `symbol`：股票代码，TradingAgents-CN 中很多地方与 `code` 相同。
- `name`：股票名称。
- `full_symbol`：带交易所后缀的完整代码，如 `000001.SZ`、`600000.SH`。
- `market_info`：市场信息对象，包含市场、交易所、币种、时区等。
- `industry`：所属行业。
- `area`：所属地区。
- `list_date`：上市日期。
- `data_source`：数据来源，如 `akshare`、`tushare`、`baostock`。
- `data_version`：数据结构版本。
- `updated_at`：数据更新时间。

Tushare 数据源可额外采集：

- `market`：板块类型，如主板、创业板、科创板。
- `is_hs`：是否沪深港通标的。
- `act_name`：实际控制人名称。
- `act_ent_type`：实际控制人企业性质。

`market_info` 应包含：

- `market`：市场类型，如 `CN`。
- `exchange`：交易所代码，如 `SSE`、`SZSE`。
- `exchange_name`：交易所名称。
- `currency`：交易币种，如 `CNY`。
- `timezone`：市场时区，如 `Asia/Shanghai`。

股票代码应统一为：

- A 股：`000001.SZ`、`600000.SH`
- 港股：`00700.HK`

### 7.2 最新行情数据

M1 应采集：

- A 股最新行情快照。
- 港股最新行情快照。

最新行情快照字段：

- `code`
- `symbol`
- `name`
- `full_symbol`
- `market`
- `market_info`
- `price`
- `close`
- `current_price`
- `open`
- `high`
- `low`
- `pre_close`
- `change`
- `change_percent`
- `pct_chg`
- `volume`
- `amount`
- `trade_date`
- `timestamp`
- `updated_at`
- `data_source`
- `quote_source`
- `last_sync`
- `sync_status`

最新行情可选携带估值类扩展字段：

- `turnover_rate`
- `volume_ratio`
- `pe`
- `pe_ttm`
- `pb`
- `total_mv`
- `circ_mv`

一期最新行情支持准实时或手动刷新，不追求秒级实时。不同数据源实时程度不同：AKShare 更接近实时或准实时；Tushare 和 BaoStock 的部分实现可能退化为最新日线。

### 7.3 历史行情数据

M1 应采集：

- A 股日线历史行情。
- A 股周线历史行情。
- A 股月线历史行情。
- 港股日线历史行情。

历史行情 Provider 返回字段：

- `date`
- `trade_date`
- `code`
- `full_symbol`
- `open`
- `high`
- `low`
- `close`
- `pre_close` / `preclose`
- `volume`
- `amount`
- `change`
- `pct_chg` / `change_percent`
- `amplitude`
- `turnover` / `turnover_rate`
- `adjustflag`
- `tradestatus`
- `isST`

历史行情入库后应标准化为：

- `symbol`
- `code`
- `full_symbol`
- `market`
- `trade_date`
- `period`
- `data_source`
- `open`
- `high`
- `low`
- `close`
- `pre_close`
- `volume`
- `amount`
- `change`
- `pct_chg`
- `turnover_rate`
- `volume_ratio`
- `pe`
- `pb`
- `ps`
- `created_at`
- `updated_at`
- `version`

### 7.4 财务数据

M1 应采集：

- AKShare 财务数据：主要财务指标、资产负债表、利润表、现金流量表。
- Tushare 财务数据：利润表、资产负债表、现金流量表、财务指标、主营业务构成。
- BaoStock 财务数据：盈利能力、营运能力、成长能力、偿债能力、现金流量数据。

财务数据入库后统一补充：

- `code`
- `symbol`
- `full_symbol`
- `market`
- `report_period`
- `report_type`
- `data_source`
- `created_at`
- `updated_at`
- `version`

AKShare 入库时会提取的关键指标：

- `revenue`
- `net_income`
- `total_assets`
- `total_equity`
- `roe`
- `debt_to_assets`
- `total_liab`
- `cash_and_equivalents`

### 7.5 每日估值与交易基础指标

Tushare Provider 额外实现 `get_daily_basic`，可采集：

- `ts_code`
- `total_mv`
- `circ_mv`
- `pe`
- `pb`
- `turnover_rate`
- `volume_ratio`
- `pe_ttm`
- `pb_mrq`

这些字段用于补充 `pe`、`pb`、`total_mv`、`circ_mv` 等估值字段。

### 7.6 当前不采集的数据

TradingAgents-CN 当前没有正式实现资金流采集，因此 M1 一期不采集以下字段：

- `net_inflow`
- `main_net_inflow`
- `large_order_inflow`

如后续要做资金流，应单独立项，不放入 M1 一期采集范围。

## 8. 统一字段模型

统一字段模型用于约束 M1 对下游模块输出的数据结构。不同数据源的原始字段必须先转换为统一字段，再进入数据库或对外接口。

### 8.1 通用基础字段

| 字段           | 含义      | 建议类型       | 口径说明                                              |
| ------------ | ------- | ---------- | ------------------------------------------------- |
| `code`       | 股票代码  | `str`      | 通常是 6 位代码，如 `000001` |
| `symbol`     | 股票代码 | `str`      | TradingAgents-CN 中很多地方与 `code` 相同 |
| `full_symbol` | 完整股票代码 | `str` | 带交易所后缀的完整代码，如 `000001.SZ`、`600000.SH`、`00700.HK` |
| `name`       | 股票名称    | `str`      | 股票中文名称或市场通用名称                                     |
| `market_info` | 市场信息 | `dict` | 包含 `market`、`exchange`、`exchange_name`、`currency`、`timezone` |
| `industry`   | 所属行业    | `str`      | 优先使用数据源行业分类，后续可统一行业口径                             |
| `area` | 所属地区 | `str` | Tushare、AKShare、BaoStock 可提供或补充 |
| `list_date` | 上市日期 | `date` | 统一输出为 `YYYY-MM-DD` |
| `data_source` | 数据来源 | `str` | 如 `akshare`、`tushare`、`baostock` |
| `data_version` | 数据结构版本 | `int` | 用于后续字段迁移和兼容 |
| `updated_at` | 数据更新时间  | `datetime` | 系统采集或更新该记录的时间                                     |

### 8.2 最新行情字段

| 字段 | 含义 | 建议类型 | 口径说明 |
|---|---|---|---|
| `code` | 股票代码 | `str` | 与基础字段一致 |
| `symbol` | 股票代码 | `str` | 与基础字段一致 |
| `name` | 股票名称 | `str` | 行情快照中可携带 |
| `full_symbol` | 完整股票代码 | `str` | 与基础字段一致 |
| `market` | 市场类型 | `str` | 如 `CN`、`HK`、`US` |
| `market_info` | 市场信息 | `dict` | 可携带交易所、币种、时区 |
| `price` | 最新价 | `float` | AKShare 中常用字段 |
| `close` | 当前价或收盘价 | `float` | 最新行情中可表示当前价 |
| `current_price` | 当前价 | `float` | 通常等于 `close` |
| `open` | 今日开盘价 | `float` | 最新交易日开盘价 |
| `high` | 今日最高价 | `float` | 最新交易日最高价 |
| `low` | 今日最低价 | `float` | 最新交易日最低价 |
| `pre_close` | 昨收价 | `float` | 用于计算涨跌额和涨跌幅 |
| `change` | 涨跌额 | `float` | 当前价格相对前收盘价的变化金额 |
| `change_percent` | 涨跌幅 | `float` | AKShare 常用字段 |
| `pct_chg` | 涨跌幅 | `float` | Tushare 或标准化后常用字段 |
| `volume` | 成交量 | `float` | 需统一单位，Tushare 手数需转换为股 |
| `amount` | 成交额 | `float` | 需统一为元或对应币种金额 |
| `trade_date` | 交易日期 | `date` | 行情所属交易日，不等同于采集时间 |
| `timestamp` | 行情记录时间 | `datetime` | 行情快照时间 |
| `data_source` | 数据来源 | `str` | 如 `akshare`、`tushare`、`baostock` |
| `quote_source` | 行情接口来源 | `str` | 如 `stock_bid_ask_em`、`stock_zh_a_spot` |
| `last_sync` | 最近同步时间 | `datetime` | Provider 同步时间 |
| `sync_status` | 同步状态 | `str` | 如 `success` |
| `updated_at` | 数据更新时间 | `datetime` | 系统采集或更新该记录的时间 |

### 8.3 历史行情字段

| 字段 | 含义 | 建议类型 | 口径说明 |
|---|---|---|---|
| `symbol` | 股票代码 | `str` | 与基础字段一致 |
| `code` | 股票代码 | `str` | 兼容字段 |
| `full_symbol` | 完整股票代码 | `str` | 与基础字段一致 |
| `market` | 市场类型 | `str` | 如 `CN`、`HK`、`US` |
| `trade_date` | 交易日期 | `date` | K 线所属日期 |
| `period` | 周期 | `str` | `daily`、`weekly`、`monthly` |
| `data_source` | 数据来源 | `str` | 如 `akshare`、`tushare`、`baostock` |
| `open` | 开盘价 | `float` | 当前周期的开盘价 |
| `high` | 最高价 | `float` | 当前周期的最高价 |
| `low` | 最低价 | `float` | 当前周期的最低价 |
| `close` | 收盘价 | `float` | 当前周期的收盘价 |
| `pre_close` | 前收盘价 | `float` | 用于计算涨跌额和涨跌幅 |
| `volume` | 成交量 | `float` | 需统一单位 |
| `amount` | 成交额 | `float` | 需统一为元或对应币种金额 |
| `change` | 涨跌额 | `float` | 当前收盘价相对前收盘价的变化金额 |
| `pct_chg` | 涨跌幅 | `float` | 建议使用百分数数值 |
| `turnover_rate` | 换手率 | `float` | 可由部分数据源提供 |
| `volume_ratio` | 量比 | `float` | 可由部分数据源提供 |
| `pe` | 市盈率 | `float` | 可由部分历史行情或基础指标补充 |
| `pb` | 市净率 | `float` | 可由部分历史行情或基础指标补充 |
| `ps` | 市销率 | `float` | 可由部分数据源提供 |
| `created_at` | 创建时间 | `datetime` | 入库创建时间 |
| `updated_at` | 数据更新时间 | `datetime` | 系统采集或更新该记录的时间 |
| `version` | 数据版本 | `int` | 用于后续字段迁移和兼容 |

### 8.4 财务字段

| 字段 | 含义 | 建议类型 | 口径说明 |
|---|---|---|---|
| `code` | 股票代码 | `str` | 兼容字段 |
| `symbol` | 股票代码 | `str` | 与基础字段一致 |
| `full_symbol` | 完整股票代码 | `str` | 与基础字段一致 |
| `market` | 市场类型 | `str` | 如 `CN`、`HK`、`US` |
| `report_period` | 报告期 | `str` | 如 `20250331` |
| `report_type` | 报告类型 | `str` | 如 `quarterly`、`annual` |
| `data_source` | 数据来源 | `str` | 如 `akshare`、`tushare`、`baostock` |
| `revenue` | 营业收入 | `float` | AKShare 入库时会提取 |
| `net_income` | 净利润 | `float` | AKShare 入库时会提取 |
| `total_assets` | 总资产 | `float` | AKShare 入库时会提取 |
| `total_equity` | 股东权益合计 | `float` | AKShare 入库时会提取 |
| `roe` | 净资产收益率 | `float` | AKShare 入库时会提取 |
| `debt_to_assets` | 资产负债率 | `float` | AKShare 入库时会提取或计算 |
| `total_liab` | 负债合计 | `float` | AKShare 入库时会提取 |
| `cash_and_equivalents` | 货币资金 | `float` | AKShare 入库时会提取 |
| `income_statement` | 利润表 | `list[dict]` | Tushare 财务数据结构之一 |
| `balance_sheet` | 资产负债表 | `list[dict]` | AKShare、Tushare 财务数据结构之一 |
| `cashflow_statement` | 现金流量表 | `list[dict]` | Tushare 财务数据结构之一 |
| `financial_indicators` | 财务指标 | `list[dict]` | Tushare 财务数据结构之一 |
| `main_business` | 主营业务构成 | `list[dict]` | Tushare 可选数据 |
| `profit_data` | 盈利能力数据 | `dict` | BaoStock 财务数据结构之一 |
| `operation_data` | 营运能力数据 | `dict` | BaoStock 财务数据结构之一 |
| `growth_data` | 成长能力数据 | `dict` | BaoStock 财务数据结构之一 |
| `balance_data` | 偿债能力数据 | `dict` | BaoStock 财务数据结构之一 |
| `cash_flow_data` | 现金流量数据 | `dict` | BaoStock 财务数据结构之一 |
| `created_at` | 创建时间 | `datetime` | 入库创建时间 |
| `updated_at` | 更新时间 | `datetime` | 系统采集或更新该记录的时间 |
| `version` | 数据版本 | `int` | 用于后续字段迁移和兼容 |

### 8.5 每日估值与交易基础字段

| 字段              | 含义             | 建议类型    | 口径说明                     |
| --------------- | -------------- | ------- | ------------------------ |
| `ts_code`       | Tushare 完整股票代码 | `str`   | 如 `000001.SZ`            |
| `total_mv`      | 总市值            | `float` | Tushare `daily_basic` 字段 |
| `circ_mv`       | 流通市值           | `float` | Tushare `daily_basic` 字段 |
| `pe`            | 市盈率            | `float` | Tushare `daily_basic` 字段 |
| `pb`            | 市净率            | `float` | Tushare `daily_basic` 字段 |
| `turnover_rate` | 换手率            | `float` | Tushare `daily_basic` 字段 |
| `volume_ratio`  | 量比             | `float` | Tushare `daily_basic` 字段 |
| `pe_ttm`        | 滚动市盈率          | `float` | Tushare `daily_basic` 字段 |
| `pb_mrq`        | 最新报告期市净率       | `float` | Tushare `daily_basic` 字段 |

## 9. 存储规范

一期主存储采用 MongoDB。

建议集合优先参考 TradingAgents-CN 已使用的集合：

- `stock_basic_info`：股票基础信息
- `market_quotes`：最新行情快照
- `stock_daily_quotes`：历史 K 线行情，包含日线、周线、月线
- `stock_financial_data`：财务数据和核心财务指标
- `sync_tasks`：采集任务状态
- `sync_logs`：采集日志

Docker 环境下，MongoDB 数据目录必须使用 volume 持久化，避免容器重建导致数据丢失。

Redis 一期后置，不作为必要依赖。后续可用于任务进度、短期缓存和同步状态。

## 10. Python 接口规格

M1 对外优先提供 Python 包接口，包名建议为：

```python
mingyuan.data
```

核心接口：

```python
mingyuan.data.get_stock(
    code: str,
    market: str,
    start: str | None = None,
    end: str | None = None,
    fields: list[str] | None = None,
) -> DataFrame

mingyuan.data.get_realtime(
    code: str,
    market: str,
) -> dict

mingyuan.data.get_financial(
    code: str,
    market: str,
) -> DataFrame | dict

mingyuan.data.get_data_bundle(
    code: str,
    market: str,
    start: str | None = None,
    end: str | None = None,
) -> DataBundle
```

采集类接口：

```python
mingyuan.data.sync_basic(market: str | None = None) -> SyncResult

mingyuan.data.sync_daily(
    market: str | None = None,
    date: str | None = None,
) -> SyncResult

mingyuan.data.backfill(
    code: str,
    market: str,
    start: str,
    end: str,
) -> SyncResult
```

## 11. DataBundle 规格

`DataBundle` 是 M1 交付给 M3 的主要组合数据对象。

建议包含：

- 股票基础信息
- 历史行情
- 最新行情
- 核心基本面
- 数据来源
- 数据更新时间
- 数据质量摘要

示例结构：

```python
class DataBundle:
    symbol: str
    market: str
    basic: dict
    daily: DataFrame
    realtime: dict | None
    financial: dict | DataFrame | None
    quality: dict
    source: list[str]
    updated_at: str
```

### 11.1 DataBundle 字段说明

| 字段 | 含义 |
|---|---|
| `symbol` | 标准化股票代码 |
| `market` | 市场类型 |
| `basic` | 股票基础信息，如名称、行业、交易所、币种 |
| `daily` | 历史日线行情数据 |
| `realtime` | 最新行情数据，可为空 |
| `financial` | 核心基本面和估值数据，可为空 |
| `quality` | 数据质量摘要，如缺失率、最新交易日、数据源状态 |
| `source` | 本次数据包涉及的数据源列表 |
| `updated_at` | 数据包生成或最后更新的时间 |

## 12. 任务调度规格

M1 应支持三类运行任务：

1. 初始化采集
   首次运行时采集基础信息、历史行情、最新行情和核心基本面。

2. 每日增量采集
   每个交易日更新 A 股和港股行情、基本面变化数据。

3. 手动补采
   支持开发者按股票、市场、日期范围触发补采。

调度方式：

- 一期使用命令行脚本 + APScheduler。
- 后续可交给 M7 统一调度。
- 不做复杂任务队列。

## 13. 配置规范

配置来源：

- `.env`：数据源 Key、MongoDB 地址、日志级别等敏感或环境相关配置。
- YAML：市场开关、采集频率、数据源优先级、请求限速等业务配置。
- Docker 环境变量：容器部署时覆盖运行配置。

配置要求：

- API Key 不得写入代码仓库。
- 不依赖本机绝对路径。
- 支持 Docker Compose 启动。
- 支持按市场启用或关闭采集。
- 支持配置请求间隔与重试次数。

## 14. 数据清洗与质量规范

M1 必须处理：

- 日期格式统一
- 股票代码标准化
- 数值字段类型转换
- 百分号、单位、空字符串处理
- 空值处理
- 重复记录处理
- 异常价格检查
- 负成交量检查
- 极端涨跌幅检查
- 同一股票同一日期冲突记录检查

质量检查指标：

- 股票基础信息覆盖率
- 行情日期连续性
- 关键字段缺失率
- 采集成功率
- 采集失败数
- 采集跳过数
- 接口空返回次数
- 数据源异常次数

## 15. 日志与错误规范

日志内容使用英文。

日志至少包含：

| 字段 | 含义 |
|---|---|
| `timestamp` | 日志产生时间 |
| `level` | 日志级别，如 `INFO`、`WARNING`、`ERROR` |
| `module` | 模块名，M1 固定为 `M1_data` 或 `mingyuan.data` |
| `market` | 市场类型 |
| `symbol` | 标准化股票代码，可为空 |
| `task_id` | 采集任务 ID |
| `data_source` | 数据源名称 |
| `event` | 当前事件，如 `sync_start`、`sync_success`、`sync_failed` |
| `status` | 任务状态，如 `success`、`failed`、`skipped` |
| `duration_ms` | 执行耗时，单位毫秒 |
| `error_type` | 错误类型 |
| `error_message` | 英文错误描述 |

错误分类：

- `NETWORK_ERROR`
- `TIMEOUT`
- `EMPTY_RESPONSE`
- `SCHEMA_CHANGED`
- `MISSING_FIELD`
- `INVALID_VALUE`
- `DUPLICATE_RECORD`
- `DATABASE_ERROR`
- `CONFIG_ERROR`
- `UNKNOWN_ERROR`

## 16. 部署规格

M1 一期部署方式：

- Docker Compose
- `m1-worker`
- `mongodb`

MongoDB、日志和缓存目录应使用 Docker volume 持久化。

Redis 一期不作为强依赖，后续需要任务进度或短期缓存时再加入。

## 17. 测试规格

M1 至少包含：

1. 单元测试
   - 股票代码标准化
   - 字段清洗
   - 日期处理
   - 数值转换
   - 数据源适配

2. 接口测试
   - `get_stock`
   - `get_realtime`
   - `get_financial`
   - `get_data_bundle`

3. 集成测试
   - AKShare A 股采集
   - 港股行情采集
   - MongoDB 写入与读取
   - 初始化采集
   - 每日增量采集
   - 手动补采

4. 稳定性测试
   - 连续 7 天采集验证
   - 重点覆盖 A 股和港股
   - 美股不纳入核心稳定性测试

## 18. 验收标准

M1 阶段验收标准：

| 标准 | 指标 |
|---|---|
| 能跑通 | A 股和港股基础数据、行情数据能成功采集并入库 |
| 能查询 | 下游可通过 `mingyuan.data` 接口读取标准化数据 |
| 格式统一 | A 股和港股使用统一字段模型 |
| 可补采 | 支持按股票和日期范围手动补采 |
| 可增量 | 支持每日增量更新 |
| 可追踪 | 有采集日志、任务状态和失败原因 |
| 可部署 | 可通过 Docker Compose 启动 MongoDB 和 M1 worker |
| 可降级 | 数据源失败时有重试、跳过或错误记录 |
| 可测试 | 核心接口有测试覆盖 |
| 不越界 | 不包含新闻、AI 分析、Agent 决策、回测和前端功能 |

## 19. MVP 范围

M1 MVP 建议只做：

1. A 股基础信息。
2. A 股日线行情。
3. A 股最新行情。
4. A 股核心估值和基本面。
5. 港股基础信息。
6. 港股日线行情。
7. 港股最新行情。
8. MongoDB 存储。
9. `get_stock`、`get_realtime`、`get_financial`、`get_data_bundle`。
10. 初始化采集、每日增量采集、手动补采。
11. 基础质量检查和英文结构化日志。

## 20. 后续待确认问题

1. A 股和港股是否共用同一套 MongoDB 集合，还是按市场拆分集合？
2. MongoDB 集合设计是直接迁移 `TradingAgents-CN`，还是字段兼容但重新精简命名？
3. Redis 是否完全后置，还是 M1 一期就保留任务进度能力？
4. 港股基本面哪些字段可以稳定获取？
5. `DataBundle` 是否作为 M1 到 M3 的唯一标准交付对象？
6. M1 到 M5/M6 是否直接使用轻量查询接口，而不是完整 `DataBundle`？
