# daily_stock_analysis 数据采集层分析

## 一、整体架构

数据采集采用 **策略模式 (Strategy Pattern)** + **自动故障切换 (Failover)**，位于 [data_provider/](../../src_code/daily_stock_analysis/data_provider/__init__.py)。

```
                    ┌─────────────────────┐
                    │  StockAnalysisPipeline │  ← 分析流水线（调用方）
                    │  / MarketReview      │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  DataFetcherManager  │  ← 策略管理器（核心调度）
                    │  (base.py)          │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
   ┌──────▼──────┐   ┌────────▼────────┐   ┌───────▼───────┐
   │EfinanceFetcher│  │ AkshareFetcher  │   │TushareFetcher │  ...
   │ Priority 0   │   │ Priority 1      │   │ Priority -1~2 │
   └──────────────┘   └─────────────────┘   └───────────────┘
```

**7 个数据源 + 2 个辅助模块**，按优先级从高到低串联。管理器遍历数据源直到获取成功，所有源失败则抛出 `DataFetchError`。

---

## 二、核心接口

所有接口由 `DataFetcherManager`（[base.py:471](../../src_code/daily_stock_analysis/data_provider/base.py#L471)）统一暴露：

| 接口方法 | 返回类型 | 用途 |
|---|---|---|
| `get_daily_data(code, start, end, days)` | `Tuple[DataFrame, str]` | **日线K线数据**（OHLCV + 技术指标） |
| `get_realtime_quote(code)` | `Optional[UnifiedRealtimeQuote]` | **实时行情**（价格/量比/换手率/估值） |
| `get_chip_distribution(code)` | `Optional[ChipDistribution]` | **筹码分布**（获利比例/集中度） |
| `get_fundamental_context(code, budget)` | `Dict[str, Any]` | **基本面聚合**（7大块） |
| `get_stock_name(code)` | `Optional[str]` | **股票中文名称** |
| `get_main_indices(region)` | `List[Dict]` | **主要指数实时行情** |
| `get_market_stats()` | `Dict[str, Any]` | **市场涨跌统计**（涨跌家数/成交额） |
| `get_sector_rankings(n)` | `Tuple[List, List]` | **板块涨跌榜**（领涨/领跌前N） |
| `get_belong_boards(code)` | `List[Dict]` | **股票所属板块** |
| `prefetch_realtime_quotes(codes)` | `int` | **批量预取实时行情**（分析前优化） |
| `prefetch_stock_names(codes)` | `None` | **批量预取名称** |

---

## 三、接口字段详解 — 每个接口的具体字段、含义与数据源

### 接口 1：日线K线数据 `get_daily_data(stock_code, days=30)`

#### 标准化输出字段（8列 + 4个计算指标）

| 标准字段 | 类型 | 含义 | 单位 |
|---|---|---|---|
| `date` | datetime | 交易日期 | — |
| `open` | float | 开盘价（前复权） | 元 |
| `high` | float | 最高价（前复权） | 元 |
| `low` | float | 最低价（前复权） | 元 |
| `close` | float | 收盘价（前复权） | 元 |
| `volume` | float | 成交量 | 股 |
| `amount` | float | 成交额 | 元 |
| `pct_chg` | float | 涨跌幅 | % |

#### 自动计算的技术指标（[base.py:428](../../src_code/daily_stock_analysis/data_provider/base.py#L428-L456)）

| 计算字段 | 含义 | 算法 |
|---|---|---|
| `ma5` | 5日均线 | `close.rolling(5).mean()` |
| `ma10` | 10日均线 | `close.rolling(10).mean()` |
| `ma20` | 20日均线 | `close.rolling(20).mean()` |
| `volume_ratio` | 量比（放量倍数） | `volume / avg_volume_5.shift(1)`，当日成交量除以前5日均量（shift 1 避免未来函数），含义接近"放量倍数"而非分时量比 |

#### 各数据源原始列名映射

每个 Fetcher 的 `_normalize_data()` 负责将原始列名映射为标准列名。

**EfinanceFetcher**（东方财富 `push2his.eastmoney.com`，klt=101日线，fqt=1前复权）：

| 原始列名（中文） | 标准列名 | 含义 |
|---|---|---|
| `日期` | `date` | 交易日 |
| `开盘` | `open` | 开盘价 |
| `收盘` | `close` | 收盘价 |
| `最高` | `high` | 最高价 |
| `最低` | `low` | 最低价 |
| `成交量` | `volume` | 成交量（股） |
| `成交额` | `amount` | 成交额（元） |
| `涨跌幅` | `pct_chg` | 涨跌幅（%） |
| `股票代码` | `code` | 代码（附加列） |
| `股票名称` | `name` | 名称（附加列） |

**AkshareFetcher**（akshare `stock_zh_a_hist` 等）：

| 原始列名（中文） | 标准列名 |
|---|---|
| `日期` | `date` |
| `开盘` | `open` |
| `收盘` | `close` |
| `最高` | `high` |
| `最低` | `low` |
| `成交量` | `volume` |
| `成交额` | `amount` |
| `涨跌幅` | `pct_chg` |

**TushareFetcher**（`daily` / `fund_daily`，A股需单位换算）：

| 原始列名 | 标准列名 | 备注 |
|---|---|---|
| `trade_date` | `date` | 格式YYYYMMDD→YYYY-MM-DD |
| `open` | `open` | 同名 |
| `high` | `high` | 同名 |
| `low` | `low` | 同名 |
| `close` | `close` | 同名 |
| `vol` | `volume` | **×100**（手→股，仅A股类接口） |
| `amount` | `amount` | **×1000**（千元→元，仅A股类接口） |
| `pct_chg` | `pct_chg` | 同名 |

**YfinanceFetcher**（Yahoo Finance，美股主力）：

| 原始列名 | 标准列名 | 备注 |
|---|---|---|
| `Date` | `date` | 索引重置为列 |
| `Open` | `open` | — |
| `High` | `high` | — |
| `Low` | `low` | — |
| `Close` | `close` | — |
| `Volume` | `volume` | — |
| (计算) | `pct_chg` | `close.pct_change() * 100`，不在原始数据中 |
| — | `amount` | Yahoo不提供成交额，填None |

**LongbridgeFetcher**（长桥 OpenAPI，美股/港股）：

| 原始字段 | 标准列名 | 备注 |
|---|---|---|
| `timestamp` | `date` | 时间戳→日期 |
| `open` | `open` | — |
| `high` | `high` | — |
| `low` | `low` | — |
| `close` | `close` | — |
| `volume` | `volume` | — |
| `turnover` | `amount` | 成交额 |
| (计算) | `pct_chg` | `close.pct_change() * 100` |

**BaostockFetcher** / **PytdxFetcher**：类似映射模式，各自标准化为标准8列。

---

### 接口 2：实时行情 `get_realtime_quote(stock_code)` → `UnifiedRealtimeQuote`

#### 统一返回结构全部字段

| 字段 | 类型 | 含义 | 单位/格式 |
|---|---|---|---|
| `code` | str | 股票代码 | 如 `600519` |
| `name` | str | 股票中文名称 | 如 `贵州茅台` |
| `source` | enum | 数据来源标识 | `RealtimeSource` 枚举 |
| `price` | float | **最新成交价** | 元 |
| `change_pct` | float | **涨跌幅** | %，正数上涨，负数下跌 |
| `change_amount` | float | **涨跌额** | 元，`price - pre_close` |
| `volume` | int | **成交量** | 手（A股）/ 股（美股） |
| `amount` | float | **成交额** | 元 |
| `volume_ratio` | float | **量比** | 当日每分钟均量 / 前5日每分钟均量，>1放量，<1缩量 |
| `turnover_rate` | float | **换手率** | %，`成交量 / 流通股本 × 100`，衡量交易活跃度 |
| `amplitude` | float | **振幅** | %，`(high - low) / pre_close × 100`，反映日内波动 |
| `open_price` | float | **开盘价** | 元 |
| `high` | float | **最高价** | 元 |
| `low` | float | **最低价** | 元 |
| `pre_close` | float | **昨收价** | 元 |
| `pe_ratio` | float | **市盈率（动态）** | 倍数，`总市值 / 最近四个季度净利润` |
| `pb_ratio` | float | **市净率** | 倍数，`总市值 / 净资产` |
| `total_mv` | float | **总市值** | 元，`最新价 × 总股本` |
| `circ_mv` | float | **流通市值** | 元，`最新价 × 流通股本` |
| `change_60d` | float | **60日涨跌幅** | % |
| `high_52w` | float | **52周最高价** | 元 |
| `low_52w` | float | **52周最低价** | 元 |

#### 各数据源字段可用性矩阵

✅ = 直接提供 &nbsp; △ = 计算得出 &nbsp; ❌ = 不提供 (None)

| 字段 | 东财<br>(efinance) | 东财EM<br>(akshare) | 新浪<br>(直连) | 腾讯<br>(直连) | Tushare<br>(Pro) | Tushare<br>(旧版) | Yfinance<br>(美股) | Longbridge<br>(US/HK) |
|---|---|---|---|---|---|---|---|---|
| `price` | ✅ 最新价 | ✅ 最新价 | ✅ fields[3] | ✅ fields[3] | ✅ price | ✅ price | ✅ lastPrice | ✅ last_done |
| `name` | ✅ 股票名称 | ✅ 名称 | ✅ fields[0] | ✅ fields[1] | ✅ name | ✅ name | ✅ shortName | ✅ name_cn |
| `change_pct` | ✅ 涨跌幅 | ✅ 涨跌幅 | △ price-pre_close | ✅ fields[32] | ✅ pct_chg | △ 计算 | △ 计算 | △ 计算 |
| `change_amount` | ✅ 涨跌额 | ✅ 涨跌额 | △ 计算 | ✅ fields[31] | ✅ change | △ 计算 | △ 计算 | △ 计算 |
| `volume` | ✅ 成交量 | ✅ 成交量 | ✅ fields[8] | ✅ fields[6] | ✅ vol | ✅ volume÷100 | ✅ lastVolume | ✅ volume |
| `amount` | ✅ 成交额 | ✅ 成交额 | ✅ fields[9] | ✅ fields[37] | ✅ amount | ✅ amount | ❌ | ✅ turnover |
| `volume_ratio` | ✅ 量比 | ✅ 量比 | ❌ | ❌ | ❌ | ❌ | ❌ | △ 历史数据计算 |
| `turnover_rate` | ✅ 换手率 | ✅ 换手率 | ❌ | ✅ fields[38] | ✅ turnover_ratio | ❌ | ❌ | △ circ_shares计算 |
| `amplitude` | ✅ 振幅 | ✅ 振幅 | ❌ | ❌ | ❌ | ❌ | △ 计算 | △ 计算 |
| `open_price` | ✅ 开盘 | ✅ 今开 | ✅ fields[1] | ✅ fields[5] | ✅ open | ✅ open | ✅ open | ✅ open |
| `high` | ✅ 最高 | ✅ 最高 | ✅ fields[4] | ✅ fields[33] | ✅ high | ✅ high | ✅ dayHigh | ✅ high |
| `low` | ✅ 最低 | ✅ 最低 | ✅ fields[5] | ✅ fields[34] | ✅ low | ✅ low | ✅ dayLow | ✅ low |
| `pre_close` | ❌ | ❌ | ✅ fields[2] | ✅ fields[4] | ✅ pre_close | ✅ pre_close | ✅ previousClose | ✅ prev_close |
| `pe_ratio` | ✅ 市盈率 | ✅ 市盈率-动态 | ❌ | ❌ | ✅ pe | ❌ | ❌ | △ eps_ttm计算 |
| `pb_ratio` | ❌ | ✅ 市净率 | ❌ | ❌ | ✅ pb | ❌ | ❌ | △ bps计算 |
| `total_mv` | ✅ 总市值 | ✅ 总市值 | ❌ | ❌ | ✅ total_mv | ❌ | ✅ marketCap | △ total_shares计算 |
| `circ_mv` | ✅ 流通市值 | ✅ 流通市值 | ❌ | ❌ | ❌ | ❌ | ❌ | △ circulating计算 |
| `change_60d` | ❌ | ✅ 60日涨跌幅 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `high_52w` | ❌ | ✅ 52周最高 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `low_52w` | ❌ | ✅ 52周最低 | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

**关键差异总结**：
- **东财系（efinance/akshare_em）**：字段最全，是实时行情的主力数据源，但需要全量拉取5200+股票，通过10分钟缓存优化
- **新浪**：轻量级，单股票查询，只有基础价格+成交量，无估值指标和量比
- **腾讯**：轻量级，有换手率，无量比和估值指标
- **Tushare Pro**：需要积分，字段较全，有PE/PB/总市值，无量比
- **Yfinance（美股）**：基础价格+成交量，不提供成交额/市盈率等
- **Longbridge（美股/港股）**：提供原始行情+静态信息，换手率/PE/PB/市值由代码计算

**跨源字段补充**（[base.py:1294-1323](../../src_code/daily_stock_analysis/data_provider/base.py#L1294-L1323)）：
当一个源缺少数关键字段时，自动尝试从次要源补充。补充目标字段列表：`volume_ratio`, `turnover_rate`, `pe_ratio`, `pb_ratio`, `total_mv`, `circ_mv`, `amplitude`。

---

### 接口 3：筹码分布 `get_chip_distribution(stock_code)` → `ChipDistribution`

代码定义：[realtime_types.py:181](../../src_code/daily_stock_analysis/data_provider/realtime_types.py#L181-L217)

#### 返回字段

| 字段 | 类型 | 含义 | 来源原始列名 |
|---|---|---|---|
| `code` | str | 股票代码 | — |
| `date` | str | 数据日期 | `日期` |
| `source` | str | 数据源标识 | `"akshare"` |
| `profit_ratio` | float | **获利比例** | `获利比例` |
| | | 当前价之上无套牢盘的筹码占比，0~1。>0.9=获利盘极高，<0.3=套牢盘极高 | |
| `avg_cost` | float | **平均成本**（元） | `平均成本` |
| | | 全体持仓者的加权平均买入成本 | |
| `cost_90_low` | float | **90%筹码成本下限**（元） | `90成本-低` |
| `cost_90_high` | float | **90%筹码成本上限**（元） | `90成本-高` |
| `concentration_90` | float | **90%筹码集中度** | `90集中度` |
| | | `(cost_90_high - cost_90_low) / (cost_90_high + cost_90_low)`，越小越集中。<0.08=高度集中，0.08~0.15=较集中，>0.25=较分散 | |
| `cost_70_low` | float | **70%筹码成本下限**（元） | `70成本-低` |
| `cost_70_high` | float | **70%筹码成本上限**（元） | `70成本-高` |
| `concentration_70` | float | **70%筹码集中度** | `70集中度` |
| | | 同上公式，70%区间 | |

#### 数据源

| 数据源 | 接口 | 覆盖 |
|---|---|---|
| **AkshareFetcher** | `ak.stock_cyq_em(symbol)` | A股（仅个股，不含ETF/港股/美股） |
| **TushareFetcher** | Tushare Pro 筹码接口 | A股 |

**限制**：ETF、指数、港股、美股均无筹码分布数据，接口直接返回None。带独立熔断器：2次失败→冷却10分钟。

---

### 接口 4：基本面聚合 `get_fundamental_context(stock_code, budget_seconds)`

代码定义：[base.py:1965-2266](../../src_code/daily_stock_analysis/data_provider/base.py#L1965-L2266)

返回一个包含7个块的字典，每块结构为 `{status, coverage, source_chain, errors, data}`。

#### 4.1 valuation — 估值块

来源：实时行情（东财efinance/akshare_em），无额外API调用。

| 字段 | 含义 | 说明 |
|---|---|---|
| `pe_ratio` | 市盈率（动态） | 总市值/最近四个季度净利润 |
| `pb_ratio` | 市净率 | 总市值/净资产 |
| `total_mv` | 总市值（元） | 最新价×总股本 |
| `circ_mv` | 流通市值（元） | 最新价×流通股本 |

#### 4.2 growth — 成长性块

来源：AkShare 财务指标接口（`stock_financial_abstract` / `stock_financial_analysis_indicator`）

| 字段 | 含义 | 原始列名关键词 |
|---|---|---|
| `revenue_yoy` | **营业收入同比增长率**（%） | `营业收入同比` / `营收同比` / `收入同比` |
| | 反映公司营收规模扩张速度，正值增长负值萎缩 | |
| `net_profit_yoy` | **归母净利润同比增长率**（%） | `净利润同比` / `净利同比` |
| `roe` | **净资产收益率 ROE**（%） | `净资产收益率` / `ROE` |
| | 衡量公司为股东赚钱的效率，>15%较优秀 | |
| `gross_margin` | **毛利率**（%） | `毛利率` |
| | 销售收入减销售成本后占收入的比例，反映产品竞争力 | |

#### 4.3 earnings — 业绩块

来源：AkShare 多个接口（财务指标/业绩预告/业绩快报/分红明细）

| 子块 | 字段 | 含义 | 来源接口 |
|---|---|---|---|
| `financial_report` | `report_date` | 报告截止日期 | `stock_financial_abstract` 等 |
| | `revenue` | 营业总收入（元） | |
| | `net_profit_parent` | 归母净利润（元） | |
| | `operating_cash_flow` | 经营活动产生的现金流量净额（元） | |
| | `roe` | 净资产收益率（%） | |
| `forecast_summary` | (文本) | 业绩预告摘要（最长200字） | `stock_yjyg_em` / `stock_yjbb_em` |
| `quick_report_summary` | (文本) | 业绩快报摘要（最长200字） | `stock_yjkb_em` |
| `dividend` | `events[]` | 最近5次分红事件列表 | `stock_fhps_detail_em` 等 |
| | `events[].event_date` | 事件日期 | |
| | `events[].cash_dividend_per_share` | 每股现金红利（税前，元） | |
| | `events[].ex_dividend_date` | 除权除息日 | |
| | `events[].record_date` | 股权登记日 | |
| | `events[].announcement_date` | 公告日期 | |
| | `events[].is_pre_tax` | 是否为税前（固定true） | |
| | `ttm_event_count` | 最近12个月内分红事件次数 | |
| | `ttm_cash_dividend_per_share` | **最近12个月累计每股现金红利**（元） | |
| | `ttm_dividend_yield_pct` | **TTM股息率**（%），= ttm_cash_dividend / latest_price × 100 | |

分红数据解析逻辑（[fundamental_adapter.py:107-128](../../src_code/daily_stock_analysis/data_provider/fundamental_adapter.py#L107-L128)）：
- 优先匹配"每股派息"等直接字段
- 若无直接值，从分配方案文本中正则解析（如"10派15元"→每股1.5元）
- 排除"税后"方案（仅保留税前）

#### 4.4 institution — 机构持仓块

来源：AkShare（`stock_institute_hold` / `stock_gdfx_top_10_em` / `stock_zh_a_gdhs_detail_em`）

| 字段 | 含义 | 原始列名关键词 |
|---|---|---|
| `institution_holding_change` | 机构持股变化（%） | `增减` / `变化` / `持股变化` |
| `top10_holder_change` | Top10股东持股变化（%） | `增减` / `变化` |

#### 4.5 capital_flow — 资金流向块

来源：AkShare（`stock_individual_fund_flow` / `stock_sector_fund_flow_rank`）

| 子块 | 字段 | 含义 | 原始列名关键词 |
|---|---|---|---|
| `stock_flow` | `main_net_inflow` | **主力净流入**（元） | `主力净流入` / `净流入` / `净额` |
| | | 当日超大单+大单的净买入额，正值资金流入负值流出 | |
| | `inflow_5d` | 5日资金净流入（元） | `5日` / `五日` |
| | `inflow_10d` | 10日资金净流入（元） | `10日` / `十日` |
| `sector_rankings` | `top[]` | 资金净流入排名前N板块 | `板块` / `行业` + `净流入` |
| | `top[].name` | 板块名称 | |
| | `top[].net_inflow` | 板块主力净流入（元） | |
| | `bottom[]` | 资金净流出排名前N板块 | |

#### 4.6 dragon_tiger — 龙虎榜块

来源：AkShare（`stock_lhb_stock_statistic_em` / `stock_lhb_detail_em` / `stock_lhb_jgmmtj_em`）

| 字段 | 含义 |
|---|---|
| `is_on_list` | 近20天内是否上过龙虎榜（bool） |
| `recent_count` | 近20天上榜次数（int） |
| `latest_date` | 最近一次上榜日期（ISO格式字符串） |

龙虎榜表示当日涨跌幅偏离值达±7%或换手率达20%等异动股票，上榜意味着有大资金进出。

#### 4.7 boards — 板块榜块

来源：各Fetcher的 `get_sector_rankings(n=5)`

| 子块 | 字段 | 含义 |
|---|---|---|
| `top[]` | `name` | 领涨板块名称 |
| | `code`（可选） | 板块代码 |
| | `type`（可选） | 板块类型（行业/概念/地域） |
| `bottom[]` | 同上 | 领跌板块 |

---

### 接口 5：市场指数 `get_main_indices(region="cn")`

#### 返回字段（每个指数一个dict）

| 字段 | 含义 | 单位 |
|---|---|---|
| `code` | 指数代码 | 如 `000001`（上证） |
| `name` | 指数中文名称 | 如 `上证指数` |
| `current` | 最新点位 | 点 |
| `change` | 涨跌点数 | 点，`current - prev_close` |
| `change_pct` | 涨跌幅 | % |
| `open` | 开盘点位 | 点 |
| `high` | 最高点位 | 点 |
| `low` | 最低点位 | 点 |
| `prev_close` | 昨日收盘点位 | 点 |
| `volume` | 成交量 | — |
| `amount` | 成交额 | 元 |
| `amplitude` | 振幅 | %，`(high - low) / prev_close × 100` |

#### 覆盖的指数列表（[tickflow_fetcher.py:37-44](../../src_code/daily_stock_analysis/data_provider/tickflow_fetcher.py#L37-L44)）

| 代码 | 名称 | 市场 |
|---|---|---|
| `000001` (000001.SH) | 上证指数 | 上海 |
| `399001` (399001.SZ) | 深证成指 | 深圳 |
| `399006` (399001.SZ) | 创业板指 | 深圳 |
| `000688` (000688.SH) | 科创50 | 上海 |
| `000016` (000016.SH) | 上证50 | 上海 |
| `000300` (000300.SH) | 沪深300 | 沪深 |

#### 数据源优先级

| 优先级 | A股 | 美股 |
|---|---|---|
| 1 | **TickFlowFetcher** — TickFlow quotes API，A股指数专用 | — |
| 2 | **AkshareFetcher** — `ak.stock_zh_index_spot_sina`（新浪指数接口） | — |
| 3 | **EfinanceFetcher** — 东方财富指数行情 | — |
| 4 | **TushareFetcher** — `index_daily`（使用最近收盘价，非实时） | — |
| 美股 | — | **YfinanceFetcher** — US indices via yf.Ticker |

---

### 接口 6：市场涨跌统计 `get_market_stats()`

#### 返回字段

| 字段 | 类型 | 含义 |
|---|---|---|
| `up_count` | int | **上涨家数** |
| `down_count` | int | **下跌家数** |
| `flat_count` | int | **平盘家数** |
| `limit_up_count` | int | **涨停家数**（含ST 5%/ 普通10%/ 科创创业板20%） |
| `limit_down_count` | int | **跌停家数** |
| `total_amount` | float | **两市总成交额**（亿元） |

#### 计算方法（[tickflow_fetcher.py:248-341](../../src_code/daily_stock_analysis/data_provider/tickflow_fetcher.py#L248-L341) / [akshare_fetcher.py:1659](../../src_code/daily_stock_analysis/data_provider/akshare_fetcher.py#L1659)）

1. 获取全市场股票实时行情DataFrame（5200+行）
2. 逐行比较 `最新价` vs `昨收`：`>`为上涨，`<`为下跌，`==`为平盘
3. 涨停判断：`最新价 ≈ 昨收 × (1 + 涨跌停幅度)`，容差处理
4. 涨跌停幅度根据代码和名称判断：ST股5%、688/300代码20%、其他10%
5. 成交额累加并转换为亿元

#### 数据源优先级

| 优先级 | 数据源 | 接口 |
|---|---|---|
| 1 | **TickFlowFetcher** | TickFlow `CN_Equity_A` 标的池行情 |
| 2 | **AkshareFetcher** | `ak.stock_zh_a_spot_em`（东财全量） |
| 3 | **AkshareFetcher** | `ak.stock_zh_a_spot`（新浪全量，东财失败后） |
| 4 | 其他Fetcher | 各源自己的市场统计实现 |

---

### 接口 7：板块涨跌榜 `get_sector_rankings(n=5)`

#### 返回字段（每个板块一个dict）

| 字段 | 含义 | 备注 |
|---|---|---|
| `name` | 板块名称 | 如 `半导体`、`白酒` |
| `code`（可选） | 板块代码 | 东财/同花顺行业代码 |
| `type`（可选） | 板块类型 | `行业` / `概念` / `地域` |
| `change_pct`（可选） | 涨跌幅 | 部分源提供 |

#### 数据源遍历顺序

`AkshareFetcher` → `EfinanceFetcher` → `TushareFetcher`，按优先级逐一尝试，各源返回格式经 `_normalize_belong_boards()` 统一。

---

### 接口 8：股票所属板块 `get_belong_boards(stock_code)`

#### 返回字段

| 字段 | 含义 |
|---|---|
| `name` | 板块名称 |
| `code`（可选） | 板块代码 |
| `type`（可选） | 板块类型（行业/概念/地域） |

#### 数据源

当前由 `EfinanceFetcher.get_belong_board()`（[efinance_fetcher.py:1090](../../src_code/daily_stock_analysis/data_provider/efinance_fetcher.py#L1090)）实现，通过东方财富API获取个股所属的行业板块、概念板块、地域板块列表。仅A股支持。

---

## 四、数据源与优先级

| 优先级 | Fetcher | 数据来源 | 覆盖市场 | 核心能力 |
|---|---|---|---|---|
| **-1** (有Token) | `TushareFetcher` | Tushare Pro | CN A股/ETF/HK | 全功能（日线/实时/筹码/板块） |
| **0** | `EfinanceFetcher` | 东方财富 (efinance库) | CN A股/ETF | 日线/实时/指数/市场统计/板块排行 |
| **1** | `AkshareFetcher` | 东财/新浪/腾讯 (akshare库) | CN A股/ETF/HK | 全功能（日线/实时/筹码/指数/板块） |
| **2** | `PytdxFetcher` | 通达信直连 | CN A股 | 日线/实时/名称 |
| **2** (无Token) | `TushareFetcher` | Tushare Pro (不可用) | CN | — |
| **3** | `BaostockFetcher` | 证券宝 | CN A股 | 日线/名称/股票列表 |
| **4** | `YfinanceFetcher` | Yahoo Finance + Stooq兜底 | 全球（含美股） | 日线/实时/美股指数 |
| **5** | `LongbridgeFetcher` | 长桥 OpenAPI | US/HK | 日线/实时/名称 |
| **99** (特殊) | `TickFlowFetcher` | TickFlow API | CN A股指数 | 指数行情/市场统计（仅market review） |

**优先级动态调整**：
- 配置 `TUSHARE_TOKEN` 后，TushareFetcher 优先级自动提升为 **-1**（最高）
- 可通过 `EFINANCE_PRIORITY` / `AKSHARE_PRIORITY` 等环境变量手动覆盖各源优先级

**市场路由规则**（[base.py:950-998](../../src_code/daily_stock_analysis/data_provider/base.py#L950-L998)）：
- **美股**：Longbridge（如有凭据）→ YFinance，不经过 CN 数据源
- **港股**：Akshare → Longbridge
- **A股/ETF**：按优先级全量尝试

---

## 五、重要数据流程

### 1. 个股分析流程 (`StockAnalysisPipeline.analyze_stock`, [pipeline.py:235](../../src_code/daily_stock_analysis/src/core/pipeline.py#L235))

```
Step 0: 获取股票名称 → get_stock_name()（轻量缓存路径）
Step 1: 获取实时行情 → get_realtime_quote()（自动故障切换 + 字段补充）
Step 2: 获取筹码分布 → get_chip_distribution()（带熔断保护）
Step 2.5: 获取基本面 → get_fundamental_context()
         ├─ valuation → 实时行情PE/PB
         ├─ growth → AkShare 财务指标
         ├─ earnings → AkShare 业绩 + 分红
         ├─ institution → AkShare 机构持股
         ├─ capital_flow → 个股资金流向 + 板块排名
         ├─ dragon_tiger → 龙虎榜信号
         └─ boards → 板块涨跌榜
Step 3: 趋势分析（StockTrendAnalyzer，基于日线技术指标）
Step 4: 多维度新闻搜索（SearchService）
Step 5: AI综合分析（GeminiAnalyzer / Agent模式）
```

### 2. 日线数据获取流程 (`fetch_and_save_stock_data`, [pipeline.py:179](../../src_code/daily_stock_analysis/src/core/pipeline.py#L179))

```
1. 获取股票名称 → get_stock_name(code)
2. 断点续传检查 → 如果DB已有最新交易日数据则跳过
3. fetch: fetcher_manager.get_daily_data(code, days=30)
   └─ 内部：遍历数据源直到成功
      └─ fetcher.get_daily_data()
         ├─ _fetch_raw_data() → 从具体源获取原始K线数据
         ├─ _normalize_data() → 标准化为8列
         ├─ _clean_data() → 类型转换/空值处理/按日期排序
         └─ _calculate_indicators() → MA5/MA10/MA20/量比
4. db.save_daily_data() → 持久化到SQLite
```

### 3. 大盘复盘流程 (`run_market_review`, [market_review.py:49](../../src_code/daily_stock_analysis/src/core/market_review.py#L49))

```
1. 获取主要指数行情 → get_main_indices(region)
   ├─ TickFlow（优先）→ 各Fetcher遍历
2. 获取市场涨跌统计 → get_market_stats()
   ├─ TickFlow（优先）→ 各Fetcher遍历
3. 获取板块涨跌榜 → get_sector_rankings(n=5)
   ├─ 各Fetcher遍历（Akshare → Tushare → Efinance）
4. 新闻搜索 → SearchService
5. AI复盘分析 → MarketAnalyzer
```

### 4. 批量分析预取优化 (`prefetch_realtime_quotes`, [base.py:1044](../../src_code/daily_stock_analysis/data_provider/base.py#L1044))

当分析股票数 ≥ 5 且使用全量数据源（efinance/akshare_em/tushare）时：

1. 用第一只股票触发一次全市场拉取
2. 全市场数据自动填充内存缓存（TTL 10分钟）
3. 后续每只股票直接命中缓存，避免5200+股票的逐个请求

若使用轻量源（sina/tencent），则跳过预取（每只股票独立查询即可）。

---

## 六、防封禁与稳定性机制

| 机制 | 实现位置 | 参数 |
|---|---|---|
| **随机Jitter休眠** | `BaseFetcher.random_sleep()` | 1.0-3.0秒随机 |
| **User-Agent轮换** | 各Fetcher | 5个UA随机切换 |
| **指数退避重试** | tenacity库（efinance/akshare） | 最大3次，指数等待 |
| **熔断器 (CircuitBreaker)** | `realtime_types.py` | 实时行情: 3次失败→5分钟冷却；筹码: 2次失败→10分钟冷却 |
| **超时控制** | `_run_with_timeout()` | 线程执行 + 超时强杀 + 工作池限制 |
| **全市场缓存** | `_realtime_cache` | TTL 10分钟，避免重复拉取 |
| **基本面缓存** | `_fundamental_cache` | 可配置TTL + 预算分桶避免低预算污染 |
| **东财NID Token补丁** | `patch/eastmoney_patch.py` | 可选启用，绕过东财反爬 |
| **异常链展开** | `unwrap_exception()` / `summarize_exception()` | 稳定日志摘要，方便排障 |

---

## 七、配置开关

关键环境变量控制数据采集行为（详见 `.env.example` 和 `src/config.py`）：

| 配置项 | 作用 |
|---|---|
| `TUSHARE_TOKEN` | Tushare Pro凭证，配置后优先级自动提升至-1 |
| `REALTIME_SOURCE_PRIORITY` | 实时行情源优先级（如 `tencent,akshare_sina,efinance,akshare_em,tushare`） |
| `ENABLE_REALTIME_QUOTE` | 是否启用实时行情（禁用时用历史收盘价降级） |
| `ENABLE_CHIP_DISTRIBUTION` | 是否启用筹码分布 |
| `ENABLE_FUNDAMENTAL_PIPELINE` | 是否启用基本面聚合 |
| `FUNDAMENTAL_STAGE_TIMEOUT_SECONDS` | 基本面总时间预算 |
| `FUNDAMENTAL_FETCH_TIMEOUT_SECONDS` | 单次获取超时 |
| `FUNDAMENTAL_CACHE_TTL_SECONDS` | 基本面缓存有效期 |
| `PREFETCH_REALTIME_QUOTES` | 是否在分析前批量预取实时行情 |
| `EFINANCE_PRIORITY` / `AKSHARE_PRIORITY` 等 | 可覆盖各数据源默认优先级 |
| `PYTDX_HOST` / `PYTDX_PORT` / `PYTDX_SERVERS` | 自定义通达信服务器 |
| `ENABLE_EASTMONEY_PATCH` | 是否启用东财NID补丁 |
| `EFINANCE_CALL_TIMEOUT` | efinance库调用超时秒数 |
| `TICKFLOW_API_KEY` | TickFlow API密钥 |
| `LONGBRIDGE_APP_KEY` / `LONGBRIDGE_APP_SECRET` | 长桥OpenAPI凭证 |

---

## 八、关键代码文件索引

| 文件 | 职责 |
|---|---|
| [data_provider/base.py](../../src_code/daily_stock_analysis/data_provider/base.py) | `BaseFetcher` 抽象基类 + `DataFetcherManager` 策略管理器（核心调度） |
| [data_provider/efinance_fetcher.py](../../src_code/daily_stock_analysis/data_provider/efinance_fetcher.py) | 东方财富数据源（Priority 0，默认首选） |
| [data_provider/akshare_fetcher.py](../../src_code/daily_stock_analysis/data_provider/akshare_fetcher.py) | AkShare多源数据（东财/新浪/腾讯，Priority 1） |
| [data_provider/tushare_fetcher.py](../../src_code/daily_stock_analysis/data_provider/tushare_fetcher.py) | Tushare Pro数据源（有Token时Priority -1） |
| [data_provider/pytdx_fetcher.py](../../src_code/daily_stock_analysis/data_provider/pytdx_fetcher.py) | 通达信直连（Priority 2） |
| [data_provider/baostock_fetcher.py](../../src_code/daily_stock_analysis/data_provider/baostock_fetcher.py) | 证券宝（Priority 3） |
| [data_provider/yfinance_fetcher.py](../../src_code/daily_stock_analysis/data_provider/yfinance_fetcher.py) | Yahoo Finance + Stooq兜底（Priority 4，美股主力） |
| [data_provider/longbridge_fetcher.py](../../src_code/daily_stock_analysis/data_provider/longbridge_fetcher.py) | 长桥OpenAPI（Priority 5，美股/港股兜底） |
| [data_provider/tickflow_fetcher.py](../../src_code/daily_stock_analysis/data_provider/tickflow_fetcher.py) | TickFlow（仅大盘复盘，Priority 99） |
| [data_provider/fundamental_adapter.py](../../src_code/daily_stock_analysis/data_provider/fundamental_adapter.py) | 基本面适配器（财务指标/资金流向/龙虎榜） |
| [data_provider/realtime_types.py](../../src_code/daily_stock_analysis/data_provider/realtime_types.py) | `UnifiedRealtimeQuote` / `ChipDistribution` / `CircuitBreaker` |
| [data_provider/us_index_mapping.py](../../src_code/daily_stock_analysis/data_provider/us_index_mapping.py) | 美股指数代码映射 |
| [src/core/pipeline.py](../../src_code/daily_stock_analysis/src/core/pipeline.py) | `StockAnalysisPipeline` 主流程（调用数据采集层） |
| [src/core/market_review.py](../../src_code/daily_stock_analysis/src/core/market_review.py) | 大盘复盘流程（调用市场面数据采集） |
| [src/config.py](../../src_code/daily_stock_analysis/src/config.py) | 配置管理单例（读取.env中的所有开关） |
| [patch/eastmoney_patch.py](../../src_code/daily_stock_analysis/patch/eastmoney_patch.py) | 东财NID Token + User-Agent补丁 |
