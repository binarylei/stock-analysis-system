---
title: M1 数据契约设计规范（任务一）
source:
  - specs/M1_data/data.spec.md
  - specs/M1_data/W3任务清单.md
created: 2026-05-31
updated: 2026-05-31
tags:
  - 明缘交易系统
  - M1
  - 数据采集
  - 任务一
  - 数据契约
---

# 任务一：数据契约设计规范

## 1. 定位与边界

任务一负责**数据标准和接口契约**——定义数据长什么样、怎么调用、返回什么。

## 2. Use Case（4 个查询场景）

| #   | 名称       | 触发者          | 输入                                             | 输出                   | 异常                    |
| --- | -------- | ------------ | ---------------------------------------------- | -------------------- | --------------------- |
| UC1 | 获取股票基础信息 | M3 / M5 / M6 | `code` + `market`                              | `dict`               | 无此股票 → `None`         |
| UC2 | 获取历史行情数据 | M3 / M5 / M6 | `code` + `market` + `period` + `start` + `end` | `DataFrame`          | 日期范围无数据 → 空 DataFrame |
| UC3 | 获取最新行情快照 | 定时采集任务       | `code` + `market`                              | `dict`               | 无快照 → `None`          |
| UC4 | 获取财务数据   | M3 / M5      | `code` + `market` + 可选 `report_period`         | `dict` 或 `DataFrame` | 无数据 → `None`          |

## 3. 查询时序图

![[Pasted image 20260531191744.png|608]]

关键设计点：

- 无数据返回 `None` 或空 DataFrame，不抛异常。
- 数据时效性通过返回字段（`trade_date`、`updated_at`、`sync_status`）表达，不在方法名上承诺。

## 4. 功能点

### 4.1 股票代码与市场模型标准化

| 决策项 | 内容 |
|--------|------|
| A 股 full_symbol | `{6位代码}.{SZ\|SH}`，如 `000001.SZ`、`600000.SH` |
| 港股 full_symbol | `{代码}.HK`，如 `00700.HK` |
| market_info 结构 | `{market, exchange, exchange_name, currency, timezone}` |
| market 枚举 | `CN` / `HK` / `US` |
| exchange 枚举 | `SSE` / `SZSE` / `SEHK` |
| 代码标准化规则 | 去前缀（sz/sh/ah 等）→ 补齐 6 位 → 统一大写 |

### 4.2 四个数据 Schema

#### 4.2.1 基础信息 `stock_basic_info`

| 字段 | 类型 | 必填 | 含义 | 示例 |
|------|------|------|------|------|
| `code` | `str` | 是 | 6 位股票代码 | `000001` |
| `symbol` | `str` | 是 | 股票代码 | `000001` |
| `name` | `str` | 是 | 股票中文名称 | `平安银行` |
| `full_symbol` | `str` | 是 | 带交易所后缀的完整代码 | `000001.SZ` |
| `market_info` | `dict` | 是 | 市场信息对象 | 见 4.1 |
| `industry` | `str` | 否 | 所属行业 | `银行` |
| `area` | `str` | 否 | 所属地区 | `深圳` |
| `list_date` | `str` | 否 | 上市日期，`YYYY-MM-DD` | `1991-04-03` |
| `data_source` | `str` | 是 | 数据来源 | `akshare` |
| `data_version` | `int` | 否 | 数据结构版本 | `1` |
| `updated_at` | `str` | 是 | 数据更新时间（ISO 8601） | `2026-05-31T14:30:00Z` |

#### 4.2.2 最新行情 `market_quotes`

| 字段 | 类型 | 必填 | 含义 | 示例 |
|------|------|------|------|------|
| `code` | `str` | 是 | 6 位股票代码 | `000001` |
| `symbol` | `str` | 是 | 股票代码 | `000001` |
| `name` | `str` | 否 | 股票名称 | `平安银行` |
| `full_symbol` | `str` | 是 | 完整股票代码 | `000001.SZ` |
| `market` | `str` | 是 | 市场类型 | `CN` |
| `market_info` | `dict` | 否 | 市场信息对象 | 见 4.1 |
| `close` | `float` | 是 | 当前价 / 收盘价 | `12.65` |
| `open` | `float` | 是 | 今日开盘价 | `12.50` |
| `high` | `float` | 是 | 今日最高价 | `12.80` |
| `low` | `float` | 是 | 今日最低价 | `12.40` |
| `pre_close` | `float` | 否 | 昨收价 | `12.55` |
| `change` | `float` | 否 | 涨跌额 | `0.10` |
| `pct_chg` | `float` | 否 | 涨跌幅（百分数数值） | `0.80` |
| `volume` | `float` | 是 | 成交量（股） | `50000000` |
| `amount` | `float` | 是 | 成交额（元） | `632500000` |
| `trade_date` | `str` | 是 | 交易日期，`YYYY-MM-DD` | `2026-05-31` |
| `timestamp` | `str` | 否 | 行情记录时间（ISO 8601） | `2026-05-31T14:35:01Z` |
| `data_source` | `str` | 是 | 数据来源 | `akshare` |
| `quote_source` | `str` | 否 | 行情接口来源 | `stock_zh_a_spot` |
| `sync_status` | `str` | 否 | 同步状态 | `success` |
| `updated_at` | `str` | 是 | 数据更新时间（ISO 8601） | `2026-05-31T14:30:00Z` |

兼容口径说明：

- `close` 为主字段，表示当前价或收盘价。`price` 和 `current_price` 作为内部别名，对外统一使用 `close`。
- 成交量和成交额统一单位：成交量单位为股，成交额单位为元。

#### 4.2.3 历史行情 `stock_history_quotes`

| 字段 | 类型 | 必填 | 含义 | 示例 |
|------|------|------|------|------|
| `symbol` | `str` | 是 | 股票代码 | `000001` |
| `code` | `str` | 是 | 6 位股票代码 | `000001` |
| `full_symbol` | `str` | 是 | 完整股票代码 | `000001.SZ` |
| `market` | `str` | 是 | 市场类型 | `CN` |
| `trade_date` | `str` | 是 | 交易日期，`YYYY-MM-DD` | `2026-05-31` |
| `period` | `str` | 是 | 周期 | `daily` / `weekly` / `monthly` |
| `data_source` | `str` | 是 | 数据来源 | `akshare` |
| `open` | `float` | 是 | 开盘价 | `12.50` |
| `high` | `float` | 是 | 最高价 | `12.80` |
| `low` | `float` | 是 | 最低价 | `12.40` |
| `close` | `float` | 是 | 收盘价 | `12.65` |
| `pre_close` | `float` | 否 | 前收盘价 | `12.55` |
| `volume` | `float` | 是 | 成交量（股） | `50000000` |
| `amount` | `float` | 是 | 成交额（元） | `632500000` |
| `change` | `float` | 否 | 涨跌额 | `0.10` |
| `pct_chg` | `float` | 否 | 涨跌幅（百分数数值） | `0.80` |
| `turnover_rate` | `float` | 否 | 换手率（百分数数值） | `1.50` |
| `volume_ratio` | `float` | 否 | 量比 | `1.20` |
| `pe` | `float` | 否 | 市盈率 | `8.50` |
| `pb` | `float` | 否 | 市净率 | `1.20` |
| `ps` | `float` | 否 | 市销率 | `2.10` |
| `created_at` | `str` | 否 | 入库时间（ISO 8601） | `2026-05-31T14:30:00Z` |
| `updated_at` | `str` | 否 | 更新时间（ISO 8601） | `2026-05-31T14:30:00Z` |
| `version` | `int` | 否 | 数据版本 | `1` |

周期说明：MVP 优先实现 `daily`。`weekly` 和 `monthly` 保留字段和接口语义，不作为首轮强制实现。

#### 4.2.4 财务数据 `stock_financial_data`

| 字段 | 类型 | 必填 | 含义 | 示例 |
|------|------|------|------|------|
| `code` | `str` | 是 | 6 位股票代码 | `000001` |
| `symbol` | `str` | 是 | 股票代码 | `000001` |
| `full_symbol` | `str` | 是 | 完整股票代码 | `000001.SZ` |
| `market` | `str` | 是 | 市场类型 | `CN` |
| `report_period` | `str` | 是 | 报告期 | `20250331` |
| `report_type` | `str` | 否 | 报告类型 | `quarterly` / `annual` |
| `data_source` | `str` | 是 | 数据来源 | `akshare` |
| `revenue` | `float` | 否 | 营业收入 | `50000000000` |
| `net_income` | `float` | 否 | 净利润 | `10000000000` |
| `total_assets` | `float` | 否 | 总资产 | `500000000000` |
| `total_equity` | `float` | 否 | 股东权益合计 | `100000000000` |
| `roe` | `float` | 否 | 净资产收益率（百分数数值） | `12.50` |
| `debt_to_assets` | `float` | 否 | 资产负债率（百分数数值） | `80.00` |
| `total_liab` | `float` | 否 | 负债合计 | `400000000000` |
| `cash_and_equivalents` | `float` | 否 | 货币资金 | `50000000000` |
| `pe` | `float` | 否 | 市盈率 | `8.50` |
| `pb` | `float` | 否 | 市净率 | `1.20` |
| `total_mv` | `float` | 否 | 总市值 | `200000000000` |
| `circ_mv` | `float` | 否 | 流通市值 | `150000000000` |
| `income_statement` | `list[dict]` | 否 | 利润表子文档 | — |
| `balance_sheet` | `list[dict]` | 否 | 资产负债表子文档 | — |
| `cashflow_statement` | `list[dict]` | 否 | 现金流量表子文档 | — |
| `financial_indicators` | `list[dict]` | 否 | 财务指标子文档 | — |
| `created_at` | `str` | 否 | 入库时间（ISO 8601） | `2026-05-31T14:30:00Z` |
| `updated_at` | `str` | 否 | 更新时间（ISO 8601） | `2026-05-31T14:30:00Z` |
| `version` | `int` | 否 | 数据版本 | `1` |

MVP 优先实现 8 个核心指标：`revenue`、`net_income`、`total_assets`、`total_equity`、`roe`、`debt_to_assets`、`total_liab`、`cash_and_equivalents`。三表子文档结构保留字段但不作为一期强制实现。

### 4.3 数据清洗规则

所有数据在入库前必须经过以下清洗：

| #   | 清洗项   | 规则                 | 示例                        |            |       |
| --- | ----- | ------------------ | ------------------------- | ---------- | ----- |
| 1   | 代码标准化 | 去前缀、补齐 6 位，统一大写    | `sz000001` → `000001`     |            |       |
| 2   | 日期统一  | 转 `YYYY-MM-DD` 字符串 | `20240530` → `2024-05-30` |            |       |
| 3   | 数值转换  | 强转 float，失败填 NaN   | `"12.65"` → `12.65`       |            |       |
| 4   | 成交量单位 | 手 → 股（×100）        | `12345` → `1234500`       |            |       |
| 5   | 成交额单位 | 统一为元               | —                         |            |       |
| 6   | 百分号去除 | 去 `%` 转 float      | `"1.61%"` → `1.61`        |            |       |
| 7   | 空字符串  | `""` → `None`      | —                         |            |       |
| 8   | 负成交量  | 标记异常，不入库           | `volume < 0`              |            |       |
| 9   | 极端涨跌幅 | A 股 `              | pct_chg                   | > 20` 标记异常 | 入库但标注 |

### 4.4 错误分类枚举

| 错误类型 | 含义 | 典型场景 |
|---------|------|---------|
| `NETWORK_ERROR` | 网络不可达 | DNS 解析失败、连接拒绝 |
| `TIMEOUT` | 请求超时 | API 响应超过超时阈值 |
| `EMPTY_RESPONSE` | 接口返回空 | 非交易日、股票停牌、无数据 |
| `SCHEMA_CHANGED` | 返回字段变化 | 第三方 API 字段名/类型变更 |
| `MISSING_FIELD` | 关键字段缺失 | 某股票缺少必填字段 |
| `INVALID_VALUE` | 数值异常 | 负成交量、极端涨跌幅 |
| `DUPLICATE_RECORD` | 重复记录 | 同一天同一源多条数据 |
| `DATABASE_ERROR` | 数据库错误 | MongoDB 写入失败、连接断开 |
| `CONFIG_ERROR` | 配置错误 | API Key 未设置、cron 格式错误 |
| `UNKNOWN_ERROR` | 未分类错误 | 不在以上分类中的异常 |

任务一定义枚举值和语义，任务二在日志、重试、告警中复用。

## 5. 多数据源适配层

### 5.1 分层架构

适配层位于第三方数据源和统一字段模型之间，负责消除不同数据源在字段名、数据类型、单位、日期格式上的差异。下游查询接口和采集任务只依赖统一字段模型，不直接调用第三方 SDK。

![[Pasted image 20260531191458.png|355]]

三层职责：

- **第三方层**：纯粹的数据拉取，返回原始 DataFrame 或 dict。
- **适配层**：把原始数据转成统一字段模型的标准格式。不做重试、不做 fallback 切换、不做任务状态记录。
- **接口层**：对外暴露查询，只认统一字段模型。

### 5.2 Provider 抽象约定

每个数据源 Adapter 适配第三方接口，保证上游无差别调用。

```
原始 API 调用 → 字段名映射 → 值转换 → 单位转换 → 补标准元数据 → 返回
```

补标准元数据：`data_source`、`market`、`full_symbol`、`updated_at` 等调用方不传但 Schema 要求必填的字段，由 Provider 在最后一步统一补上。

### 5.3 三套标准化规则

#### 5.3.1 字段名映射

每个 Adapter 在代码中维护一份"原始字段名 → 标准字段名"的映射字典。以 AKShare 日线为例：

| 原始字段（AKShare） | 标准字段 |
|-------------------|---------|
| `日期` | `trade_date` |
| `开盘` | `open` |
| `收盘` | `close` |
| `最高` | `high` |
| `最低` | `low` |
| `成交量` | `volume` |
| `成交额` | `amount` |
| `涨跌幅` | `pct_chg` |
| `换手率` | `turnover_rate` |

以 Tushare 日线为例：

| 原始字段（Tushare）   | 标准字段            |
| --------------- | --------------- |
| `trade_date`    | `trade_date`    |
| `open`          | `open`          |
| `close`         | `close`         |
| `high`          | `high`          |
| `low`           | `low`           |
| `vol`           | `volume`        |
| `amount`        | `amount`        |
| `pct_chg`       | `pct_chg`       |
| `turnover_rate` | `turnover_rate` |

映射字典以 Python dict 形式维护在各 Adapter 类内部，不抽到外部配置文件。字段变更时直接修改对应 Adapter 的映射字典即可。

#### 5.3.2 值转换

在字段映射之后，对所有字段的值做规则化处理：

- **日期类**（`trade_date`、`list_date`、`report_period`）：统一转为 `YYYY-MM-DD` 字符串。输入可能为 `20240530`、`2024-05-30`、`2024/5/30` 等，统一解析。
- **数值类**（`open`、`close`、`volume`、`pct_chg` 等）：`pd.to_numeric(errors="coerce")` 强转 float，失败填 `NaN`；百分数字符串先去掉 `%` 再转。
- **文本类**（`code`、`name`、`industry` 等）：代码去前缀、补齐 6 位、统一大写；空字符串 `""` → `None`。

值转换规则与 4.3 节数据清洗规则保持一致，适配层直接复用清洗函数，不在两处重复实现。

#### 5.3.3 单位转换

在值转换之后，对已知单位差异的字段做统一：

| 字段 | 来源 | 原始单位 | 标准单位 | 转换 |
|------|------|---------|---------|------|
| `volume` | Tushare | 手 | 股 | × 100 |
| `volume` | AKShare | 股 | 股 | 不转换 |
| `amount` | Tushare | 千元 | 元 | × 1000 |
| `amount` | AKShare | 元 | 元 | 不转换 |

单位转换规则写在各 Adapter 内部，不做全局推断——只有明确知道单位差异的源才配转换。

### 5.4 数据源注册与优先级（一期 Fallback）

四种数据类型，每种可挂多个数据源，按优先级排列：

| 数据类型 | 主源（P0） | 备用源（P1） | 备用源（P2） |
|---------|-----------|------------|------------|
| 基础信息 | AKShare | Tushare | — |
| 最新行情 | AKShare | — | — |
| 历史日线 | AKShare | Tushare | BaoStock |
| 财务数据 | AKShare | Tushare | — |

注册中心 `AdapterRegistry` 维护"数据类型 → Adapter 列表"的映射。查询时按优先级逐个尝试：主源成功即返回；主源失败（抛 `NETWORK_ERROR` 或 `TIMEOUT`）则自动尝试 P1 源，以此类推。所有源都失败则向上抛异常。

一期只做优先级 fallback。多源交叉验证（同时调多个源比对差异）留到后续版本。

### 5.5 适配层错误处理

适配层只处理自己能处理的错误，处理不了的向上传递：

| 错误场景    | 适配层处理                   | 向上传递                                 |
| ------- | ----------------------- | ------------------------------------ |
| API 不可达 | 不处理                     | 抛 `NETWORK_ERROR`，由调度层决定重试或 fallback |
| 返回字段缺失  | 缺失字段填 `None`，记录 WARNING | 不抛异常，数据继续流转                          |
| 返回字段新增  | 忽略未知字段                  | 不抛异常                                 |
| 字段类型不匹配 | 尝试强转，失败填 `NaN`          | 不抛异常                                 |
| 返回空数据   | 返回空 DataFrame           | 由上游判断是正常（非交易日）还是异常                   |
| 日期解析失败  | 该字段填 `None`，记录 WARNING  | 不抛异常                                 |

原则：**适配层不做重试，不做 fallback 切换，不做任务状态记录**。它只做数据转换。重试和 fallback 是调度层（任务二）的职责。

---

## 6. 查询接口

### 6.1 接口总览

| # | 方法名 | 中文名 | 入参 | 返回值 |
|---|--------|--------|------|--------|
| I1 | `get_basic` | 获取股票基础信息 | `code: str`, `market: str` | `dict \| None` |
| I2 | `get_history` | 获取历史行情数据 | `code: str`, `market: str`, `period: str`, `start?: str`, `end?: str`, `fields?: list[str]` | `DataFrame` |
| I3 | `get_quote` | 获取最新行情快照 | `code: str`, `market: str` | `dict \| None` |
| I4 | `get_financial` | 获取财务数据 | `code: str`, `market: str`, `report_period?: str` | `dict \| DataFrame \| None` |

### 6.2 接口行为约定

- 方法名描述数据类型，不承诺时效性——`get_quote` 返回最新可用行情快照，新鲜度通过 `trade_date` 和 `sync_status` 字段表达。
- 无数据时返回 `None` 或空 DataFrame，不抛异常。
- 四个查询接口走统一链路：标准化入参 → 经过适配层从数据源拉取或读 MongoDB 缓存 → 返回统一字段模型的数据。
- 调用方不感知底层数据源差异，只看到标准字段。

### 6.3 接口详情

#### I1：`get_basic(code, market)`

- 对应集合 `stock_basic_info`，Schema 见 4.2.1 节。
- 返回单只股票的基础信息 dict：名称、行业、上市日期、market_info 等。
- 无此股票时返回 `None`。

#### I2：`get_history(code, market, period, start?, end?, fields?)`

- 对应集合 `stock_history_quotes`，Schema 见 4.2.3 节。
- `period` 取值：`daily` / `weekly` / `monthly`。MVP 优先支持 `daily`。
- `start` 和 `end` 为 `YYYY-MM-DD` 格式字符串。不传 `start` 默认取近一年；不传 `end` 默认取到最新交易日。
- `fields` 为可选字段列表，不传返回全部字段。
- 日期范围内无数据返回空 DataFrame。

#### I3：`get_quote(code, market)`

- 对应集合 `market_quotes`，Schema 见 4.2.2 节。
- 返回最新一条行情快照 dict：当前价、涨跌幅、成交量、`sync_status` 等。
- 无快照返回 `None`。

#### I4：`get_financial(code, market, report_period?)`

- 对应集合 `stock_financial_data`，Schema 见 4.2.4 节。
- 不传 `report_period`：返回最新一期财务数据 dict。
- 传入 `report_period`：返回指定报告期的一条或多条数据 DataFrame。
- 无财务数据返回 `None`。

### 6.4 结构体

| 结构体 | 字段 | 用途 |
|--------|------|------|
| `MarketInfo` | `market: str`, `exchange: str`, `exchange_name: str`, `currency: str`, `timezone: str` | 嵌入基础信息和行情返回结果 |

---






对股票分析 抽象成一些方法
投资组合 A股数据 日线/财务数据
输入股票参数，判断组合怎么样，是否跑赢大盘  
马戈维思，

同花顺api，每天的数据，
数据落地规范 万德 股票数据 杨家伟  同花顺/东方财富1w
choice下载