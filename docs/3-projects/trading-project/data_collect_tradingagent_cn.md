---
title: TradingAgents-CN 数据采集接口返回字段分析
source:
  - src_code/TradingAgents-CN/tradingagents/dataflows/providers/base_provider.py
  - src_code/TradingAgents-CN/tradingagents/dataflows/providers/china/akshare.py
  - src_code/TradingAgents-CN/tradingagents/dataflows/providers/china/tushare.py
  - src_code/TradingAgents-CN/tradingagents/dataflows/providers/china/baostock.py
  - src_code/TradingAgents-CN/app/services/historical_data_service.py
  - src_code/TradingAgents-CN/app/services/financial_data_service.py
created: 2026-05-26
updated: 2026-05-26
tags:
  - 明缘交易系统
  - M1
  - 数据采集
  - TradingAgents-CN
---

# TradingAgents-CN 数据采集接口返回字段分析

本文梳理 `TradingAgents-CN` 中与 M1 数据采集相关的 Provider 接口、返回字段名称和字段含义，为明缘交易系统 M1 数据采集模块设计提供参考。

## 1. `get_stock_basic_info`

作用：获取股票基础档案信息。

对应数据：股票代码、名称、市场、行业、上市日期、交易所信息等。

主要实现：

- AKShare
- Tushare
- BaoStock

### 1.1 标准返回字段

| 字段 | 含义 |
|---|---|
| `code` | 股票代码，通常是 6 位代码，如 `000001` |
| `symbol` | 股票代码，很多地方与 `code` 相同 |
| `name` | 股票名称 |
| `full_symbol` | 带交易所后缀的完整代码，如 `000001.SZ`、`600000.SH` |
| `market_info` | 市场信息对象，包含市场、交易所、币种、时区等 |
| `industry` | 所属行业 |
| `area` | 所属地区 |
| `list_date` | 上市日期 |
| `data_source` | 数据来源，如 `akshare`、`tushare`、`baostock` |
| `data_version` | 数据结构版本 |
| `updated_at` | 数据更新时间 |

### 1.2 Tushare 额外字段

| 字段 | 含义 |
|---|---|
| `market` | 板块类型，如主板、创业板、科创板 |
| `is_hs` | 是否沪深港通标的 |
| `act_name` | 实际控制人名称 |
| `act_ent_type` | 实际控制人企业性质 |

### 1.3 `market_info` 内部字段

| 字段 | 含义 |
|---|---|
| `market` | 市场类型，如 `CN` |
| `exchange` | 交易所代码，如 `SSE`、`SZSE` |
| `exchange_name` | 交易所名称 |
| `currency` | 交易币种，如 `CNY` |
| `timezone` | 市场时区，如 `Asia/Shanghai` |

## 2. `get_stock_list`

作用：获取股票列表。

它可以理解为批量版 `get_stock_basic_info`。在 `base_provider.py` 中默认实现是：

```python
return await self.get_stock_basic_info()
```

但实际 AKShare、Tushare、BaoStock 都重写了这个方法。

### 2.1 常见返回字段

| 字段 | 含义 |
|---|---|
| `code` | 股票代码 |
| `symbol` | 股票代码 |
| `name` | 股票名称 |
| `full_symbol` | 完整股票代码 |
| `market_info` | 市场信息 |
| `industry` | 行业 |
| `area` | 地区 |
| `list_date` | 上市日期 |
| `data_source` | 数据来源 |

返回结构通常是：

```python
list[dict]
```

## 3. `get_stock_quotes`

作用：获取某只股票的最新行情快照。

它不是历史序列，而是“一条最新行情”。不同数据源的实时程度不同：AKShare 更接近实时或准实时，Tushare 和 BaoStock 的部分实现可能退化为最新日线。

### 3.1 标准返回字段

| 字段 | 含义 |
|---|---|
| `code` | 股票代码 |
| `symbol` | 股票代码 |
| `name` | 股票名称 |
| `full_symbol` | 完整股票代码 |
| `market` | 市场类型 |
| `market_info` | 市场信息 |
| `price` | 最新价，AKShare 中常用 |
| `close` | 当前价或收盘价 |
| `current_price` | 当前价，通常等于 `close` |
| `open` | 今日开盘价 |
| `high` | 今日最高价 |
| `low` | 今日最低价 |
| `pre_close` | 昨收价 |
| `change` | 涨跌额 |
| `change_percent` | 涨跌幅，AKShare 常用 |
| `pct_chg` | 涨跌幅，Tushare 或标准化后常用 |
| `volume` | 成交量 |
| `amount` | 成交额 |
| `trade_date` | 交易日期 |
| `timestamp` | 行情记录时间 |
| `updated_at` | 系统更新时间 |
| `data_source` | 数据来源 |
| `quote_source` | 行情接口来源，如 `stock_bid_ask_em`、`stock_zh_a_spot` |
| `last_sync` | 最近同步时间 |
| `sync_status` | 同步状态 |

### 3.2 估值类扩展字段

这些字段有时也会随行情快照返回：

| 字段 | 含义 |
|---|---|
| `turnover_rate` | 换手率 |
| `volume_ratio` | 量比 |
| `pe` | 市盈率 |
| `pe_ttm` | 滚动市盈率 |
| `pb` | 市净率 |
| `total_mv` | 总市值 |
| `circ_mv` | 流通市值 |

注意：这些字段不是完整财务数据，只是行情接口或每日基础数据顺带返回的估值快照。

## 4. `get_historical_data`

作用：获取历史 K 线数据。

返回的是 `DataFrame`，多行，每行是一根 K 线。

### 4.1 Provider 返回字段

| 字段 | 含义 |
|---|---|
| `date` | 日期 |
| `trade_date` | 交易日期，有些数据源使用这个字段 |
| `code` | 股票代码 |
| `full_symbol` | 完整股票代码 |
| `open` | 开盘价 |
| `high` | 最高价 |
| `low` | 最低价 |
| `close` | 收盘价 |
| `pre_close` / `preclose` | 前收盘价 |
| `volume` | 成交量 |
| `amount` | 成交额 |
| `change` | 涨跌额 |
| `pct_chg` / `change_percent` | 涨跌幅 |
| `amplitude` | 振幅 |
| `turnover` / `turnover_rate` | 换手率 |
| `adjustflag` | 复权标记 |
| `tradestatus` | 交易状态 |
| `isST` | 是否 ST |

### 4.2 入库后标准字段

保存到 `stock_daily_quotes` 时，`HistoricalDataService` 会标准化为：

| 字段 | 含义 |
|---|---|
| `symbol` | 股票代码 |
| `code` | 股票代码，兼容字段 |
| `full_symbol` | 完整股票代码 |
| `market` | 市场类型，如 `CN`、`HK`、`US` |
| `trade_date` | 交易日期 |
| `period` | 周期，如 `daily`、`weekly`、`monthly` |
| `data_source` | 数据来源 |
| `open` | 开盘价 |
| `high` | 最高价 |
| `low` | 最低价 |
| `close` | 收盘价 |
| `pre_close` | 前收盘价 |
| `volume` | 成交量 |
| `amount` | 成交额 |
| `change` | 涨跌额 |
| `pct_chg` | 涨跌幅 |
| `turnover_rate` | 换手率 |
| `volume_ratio` | 量比 |
| `pe` | 市盈率 |
| `pb` | 市净率 |
| `ps` | 市销率 |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |
| `version` | 数据版本 |

## 5. `get_financial_data`

作用：获取财务数据。

这个接口各数据源差异较大。

### 5.1 AKShare 返回结构

AKShare 返回的是多个数据集组成的字典：

| 字段 | 含义 |
|---|---|
| `main_indicators` | 主要财务指标 |
| `balance_sheet` | 资产负债表 |
| `income_statement` | 利润表 |
| `cash_flow` | 现金流量表 |

AKShare 后续入库时会提取部分关键指标：

| 字段 | 含义 |
|---|---|
| `revenue` | 营业收入 |
| `net_income` | 净利润 |
| `total_assets` | 总资产 |
| `total_equity` | 股东权益合计 |
| `roe` | 净资产收益率 |
| `debt_to_assets` | 资产负债率 |
| `total_liab` | 负债合计 |
| `cash_and_equivalents` | 货币资金 |

### 5.2 Tushare 返回结构

Tushare 返回标准化后的财务数据字典，包含：

| 字段 | 含义 |
|---|---|
| `income_statement` | 利润表 |
| `balance_sheet` | 资产负债表 |
| `cashflow_statement` | 现金流量表 |
| `financial_indicators` | 财务指标 |
| `main_business` | 主营业务构成 |

Tushare 财务指标简化接口返回：

| 字段 | 含义 |
|---|---|
| `symbol` | 股票代码 |
| `ts_code` | Tushare 完整代码 |
| `financial_indicators` | 财务指标列表 |
| `data_source` | 数据来源 |
| `updated_at` | 更新时间 |

### 5.3 BaoStock 返回结构

BaoStock 返回的是按能力分类的数据集：

| 字段 | 含义 |
|---|---|
| `profit_data` | 盈利能力数据 |
| `operation_data` | 营运能力数据 |
| `growth_data` | 成长能力数据 |
| `balance_data` | 偿债能力数据 |
| `cash_flow_data` | 现金流量数据 |

### 5.4 入库后财务数据标准字段

保存到 `stock_financial_data` 时，会统一补充：

| 字段 | 含义 |
|---|---|
| `code` | 股票代码 |
| `symbol` | 股票代码 |
| `full_symbol` | 完整股票代码 |
| `market` | 市场类型 |
| `report_period` | 报告期 |
| `report_type` | 报告类型，如 `quarterly`、`annual` |
| `data_source` | 数据来源 |
| `created_at` | 创建时间 |
| `updated_at` | 更新时间 |
| `version` | 数据版本 |

然后根据数据源继续追加对应财务字段。

## 6. `get_daily_basic`

这个接口不在 `base_provider.py` 中，但 Tushare Provider 有实现，和基本面字段密切相关。

作用：获取每日估值和交易基础指标。

### 6.1 返回字段

| 字段 | 含义 |
|---|---|
| `ts_code` | Tushare 完整股票代码 |
| `total_mv` | 总市值 |
| `circ_mv` | 流通市值 |
| `pe` | 市盈率 |
| `pb` | 市净率 |
| `turnover_rate` | 换手率 |
| `volume_ratio` | 量比 |
| `pe_ttm` | 滚动市盈率 |
| `pb_mrq` | 最新报告期市净率 |

这个接口更适合补 `pe`、`pb`、`market_cap` 这类估值字段。

## 7. 对明缘 M1 字段设计的建议

如果从 TradingAgents-CN 收敛成明缘 M1 的字段规范，可以按接口职责拆分。

### 7.1 基础信息接口

```python
get_stock_basic_info()
get_stock_list()
```

负责：

```text
symbol, code, name, full_symbol, market, exchange, currency, industry, area, list_date, source, updated_at
```

### 7.2 最新行情接口

```python
get_stock_quotes()
```

负责：

```text
open, high, low, close, current_price, pre_close, change, pct_change, volume, amount, turnover_rate, volume_ratio, trade_date, updated_at
```

可选携带：

```text
pe, pe_ttm, pb, total_mv, circ_mv
```

### 7.3 历史行情接口

```python
get_historical_data()
```

负责：

```text
trade_date, period, open, high, low, close, pre_close, volume, amount, change, pct_change, turnover_rate
```

### 7.4 财务接口

```python
get_financial_data()
```

负责：

```text
report_period, report_type, revenue, net_profit/net_income, roe, gross_margin, total_assets, total_liab, total_equity, cash_and_equivalents
```
## 8. 结论

`base_provider.py` 定义的是数据源 Provider 的基础合约，但不同数据源实际返回字段并不完全一致。TradingAgents-CN 通过 Provider 层和 Service 层逐步做字段标准化：

1. Provider 层负责对接第三方数据源并进行初步字段映射。
2. SyncService 负责批量同步、限速、重试和统计。
3. StorageService 负责入库前标准化、索引和 upsert。
4. QueryService 负责读取 MongoDB 并做兼容字段映射。

明缘 M1 不宜直接照搬全部字段，而应将接口职责收敛为基础信息、最新行情、历史行情、财务数据五类，并在模块规范中固定统一字段名称。
