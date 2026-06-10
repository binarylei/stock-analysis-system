# 任务二：采集执行链路

## 主流程概览

### 概要流程图

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=OTQxMTZmY2QxYTUyYjU4ODU2NzhhYWU0NzZhZGEyMTJfMjJhZjRkZTQyZDQzNGIzOWQ5Njg1NGY4MDU5Y2U1ZmZfSUQ6NzY0NTgyMjk2NzczMzA0NjIxMF8xNzgwMjExMTQxOjE3ODAyOTc1NDFfVjM)

## 定时采集

### 任务注册清单

| 任务code                  | 描述                        | 触发方式            | 市场     | 备注  |
| ----------------------- | ------------------------- | --------------- | ------ | --- |
| basics\_sync            | 基础信息综合同步（按照扩展，支持fallback） | 每日 02:30        | A股<br> |     |
| akshare\_basic\_info    | AKShare 基础信息              | 每日 03:00        |        |     |
| akshare\_quotes         | AKShare 实时行情              | 交易日 9\-15点/30分钟 |        |     |
| akshare\_historical     | AKShare 历史 K 线            | 交易日17:00        |        |     |
| akshare\_financial      | AKShare 财务数据              | 每周日04:00        |        |     |
| akshare\_status\_check  | AKShare 健康检查              | 每30分钟           |        |     |
| hk\_basic\_info\_sync   | 港股基础信息                    | 当前代码获取，缓存       | 港股     |     |
| hk\_daily\_quotes\_sync | 港股日 K 线                   |                 |        |     |
| hk\_quotes\_sync        | 港股实时行情                    |                 |        |     |
| check\_zombie\_tasks    | 僵尸任务检测                    | 每 5 分钟          | 内部     |     |

### 任务执行流程示例

以 \`basics\_sync\`为例：

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=NDVhNmIzNTE2MTk0MDljOWFlNTAwYWVlYjI5OWZjZDJfNWM5NmQ4MjQzYTU4MGJjYzVmMjhhZTNlNzU1ZTRmMjdfSUQ6NzY0NTkyMjI2Mzg2MjEwMjk4MF8xNzgwMjExMTQxOjE3ODAyOTc1NDFfVjM)

### 增量采集策略

|数据类型|增量逻辑|
|---|---|
|基础信息<br>|全量拉取股票列表 → upsert 写入（新股票插入，已有股票更新字段）|
|最新行情|每次全量拉取全市场行情 → upsert 写入 `market\_quotes`（覆盖最新快照）|
|历史 K 线|查询 MongoDB 已有最新日期 → 从最新日期\+1天开始拉取 → 追加写入|
|财务数据|按报告期查询已有记录 → 只拉取新报告期数据 → 追加写入|

### 交易日感知

行情和历史数据采集需感知交易日，避免在非交易日无效请求：

|时间|是否执行|
|---|---|
|周一至周五|正常执行|
|周六/周日|跳过|
|休市时段（非 9:00\-15:00）|行情采集自动跳过|

### 补采机制

#### 初始化补采

|数据类型|补采范围|
|---|---|
|A 股基础信息|全部|
|A 股历史 K 线|默认近 365 天|
|A 股财务数据|近 5 年|
|港股基础信息|全部|
|港股历史 K 线|默认近 365 天|

#### 行情接口轮换补采

AKShare 东方财富 、 AKShare 新浪财经

#### 手动补采（接口）

```Python
# API 方式
POST /api/scheduler/jobs/{job_id}/trigger  

# 接口定义按股票/日期范围补采
mingyuan.data.backfill(code="000001", market="CN", start="2025-01-01", end="2025-05-30") -> SyncResult
```

## 数据存储

### 存储架构

```Plaintext
MongoDB 
  │
  ├── stock_basic_info        ← 股票基础信息
  ├── stock_basic_info_hk     ← 港股基础信息
  ├── market_quotes           ← 最新行情快照
  ├── market_quotes_hk        ← 港股最新行情快照
  ├── stock_daily_quotes      ← 历史K线（百万级，A股）
  ├── stock_daily_quotes_hk   ← 港股历史K线
  ├── stock_financial_data    ← 财务三表+指标（十万级，A股）
  ├── stock_financial_data_hk ← 港股财务数据
  ├── sync_status             ← 采集任务状态
  ├── data_sync_logs          ← 采集日志
  ├── scheduler_executions    ← 调度器执行记录
  └── scheduler_metadata      ← 调度器元数据
```

### 集合与 spec 字段要求的映射

|spec 数据类型|MongoDB 集合|spec 字段要求|对应现有模型|
|---|---|---|---|
|股票基础信息|`stock\_basic\_info`|`code`, `symbol`, `name`, `full\_symbol`, `market\_info`, `industry`, `area`, `list\_date`, `data\_source`, `data\_version`, `updated\_at`|`StockBasicInfoExtended`|
|最新行情|`market\_quotes`|`code`, `symbol`, `name`, `full\_symbol`, `market`, `price`/`close`, `open`, `high`, `low`, `pre\_close`, `change`, `pct\_chg`, `volume`, `amount`, `trade\_date`, `timestamp`, `data\_source`, `updated\_at`|`MarketQuotesExtended`|
|历史行情|`stock\_daily\_quotes`|`symbol`, `code`, `full\_symbol`, `market`, `trade\_date`, `period`, `data\_source`, `open`, `high`, `low`, `close`, `pre\_close`, `volume`, `amount`, `change`, `pct\_chg`, `turnover\_rate`, `volume\_ratio`, `pe`, `pb`, `ps`, `created\_at`, `updated\_at`, `version`|`StockDailyQuote`|
|财务数据|`stock\_financial\_data`|`code`, `symbol`, `full\_symbol`, `market`, `report\_period`, `report\_type`, `data\_source`, `revenue`, `net\_income`, `total\_assets`, `total\_equity`, `roe`, `debt\_to\_assets`, `total\_liab`, `cash\_and\_equivalents` \+ 子文档|`StockFinancialData`|
|任务状态|`sync\_status`|`job`, `data\_type`, `status`, `started\_at`, `finished\_at`, `total\_count`, `success\_count`, `error\_count`, `message`|`SyncStats`|
|采集日志|`data\_sync\_logs`|`task\_id`, `data\_type`, `data\_source`, `start\_time`, `end\_time`, `status`, `total\_records`, `success\_records`, `failed\_records`, `error\_message`|`DataSyncLog`|

### 数据清洗规则（写入前）

所有数据在写入 MongoDB 前必须经过以下清洗：

|清洗项|规则|示例|
|---|---|---|
|股票代码标准化|去前缀、补齐 6 位|`sz000001` → `000001`|
|日期格式统一|`YYYY\-MM\-DD` 字符串|`20240530` → `2024\-05\-30`|
|数值类型转换|`pd\.to\_numeric\(errors=\&\#34;coerce\&\#34;\)` → `float`|`\&\#34;12\.65\&\#34;` → `12\.65`|
|成交量单位统一|手 → 股（×100）||
|成交额单位统一|统一为元|适用所有数据源|
|百分号去除|`\&\#34;1\.61%\&\#34;` → `1\.61`|`pct\_chg`, `turnover\_rate`|
|空字符串 → None|`\&\#34;\&\#34;` → `None`|适用于所有字段|
|负成交量检查|`volume \&lt; 0` → 标记异常|日志告警，不入库|
|极端涨跌幅检查|`\|pct\_chg\| \&gt; 20` \(A股\) → 标记异常|日志告警，仍入库但标注|

## 质量检查

### 检查体系总览

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=OTk1Zjg4NDQyNjg0N2NmZGI3MTg2NzhkYzBjM2Q3MzNfMzY1OWExMzg4ZjMwOTZjZjgzMDYwNjM5YjliZDA1NDlfSUQ6NzY0NTkyOTg0NTUyODIwMjE5Ml8xNzgwMjExMTQxOjE3ODAyOTc1NDFfVjM)

### 数据完整性检查

|检查项|阈值|判定逻辑|
|---|---|---|
|数据为空/错误|—|数据为空字符串、含\&\#34;错误\&\#34;/\&\#34;获取失败\&\#34; → 不完整|
|无法解析|—|无法解析为 DataFrame 或无日期列 → 不完整|
|数据量不足|\&lt; 预期的 50%|`completeness\_ratio = 实际行数 / 预期交易日数\(总天数×0\.7\)`|
|最新交易日缺失|—|`data\_end\_date \&lt; latest\_trade\_date` → 不完整|
|数据缺口过多|\&gt; 预期的 10%|相邻两条记录间隔 \&gt; 3 天 → 计入缺口|

输出：`\(is\_complete: bool, message: str, details: dict\)`

```Python
# details 字段
{
    "symbol": "000001",
    "data_rows": 245,
    "expected_rows": 252,
    "missing_days": 3,
    "has_latest_trade_date": True,
    "latest_date_in_data": "2025-05-30",
    "latest_trade_date": "2025-05-30",
    "completeness_ratio": 0.972
}
```

### 数据源健康检查

三个数据源各有独立的定时健康检查：

```Plaintext
AKShare 健康检查  → 每小时 :30 → 验证 API 可达性
```

### 质量指标看板

|指标|数据来源|计算方式|
|---|---|---|
|基础信息覆盖率|`stock\_basic\_info`|有数据股票数 / 全市场股票数|
|行情日期连续性|`stock\_daily\_quotes`|`completeness\_ratio`|
|采集成功率|`sync\_status`|`success\_count / total\_count`|
|采集失败数|`sync\_status`|`error\_count`|
|接口空返回次数|`data\_sync\_logs`|`status=failed` 且 `error\_type=EMPTY\_RESPONSE`|
|数据源异常次数|`data\_sync\_logs`|`status=failed` 且 `error\_type=NETWORK\_ERROR` 或 `TIMEOUT`|

## 日志与错误

### 日志规范

#### 日志格式

日志内容使用英文，结构化记录。M1 一期日志字段：

|字段|含义|示例|
|---|---|---|
|`timestamp`|日志产生时间|`2025\-05\-30T14:35:01\.234Z`|
|`level`|日志级别|`INFO` / `WARNING` / `ERROR`|
|`module`|模块名|`M1\_data` / `mingyuan\.data`|
|`market`|市场类型|`CN` / `HK`|
|`symbol`|标准化股票代码|`000001`|
|`task\_id`|采集任务 ID|`basics\_sync\_20250530\_063000`|
|`data\_source`|数据源名称|`akshare` / `tushare`|
|`event`|当前事件|`sync\_start` / `sync\_success` / `sync\_failed`|
|`status`|任务状态|`success` / `failed` / `skipped`|
|`duration\_ms`|执行耗时\(毫秒\)|`15234`|
|`error\_type`|错误类型|`NETWORK\_ERROR` / `TIMEOUT`|
|`error\_message`|英文错误描述|`AKShare API returned empty response`|

#### 日志级别使用

|级别|场景|
|---|---|
|`DEBUG`|请求参数、原始返回数据片段、中间计算值|
|`INFO`|任务开始/结束、采集数量统计、数据源切换|
|`WARNING`|数据部分缺失、字段缺失、限流等待、数据源降级|
|`ERROR`|接口调用失败、写入失败、数据源不可用、异常数据|

#### 日志输出与轮转

```Plaintext
日志目录: logs/
  ├── m1_data.log       ← 应用日志（INFO+）
  ├── m1_error.log      ← 错误日志（WARNING+）
  └── m1_debug.log      ← 调试日志（DEBUG+，仅开发环境）

轮转策略:
  - 单文件最大 10MB → 自动切割
  - 保留最近 5 个备份
  - 生产环境支持 JSON 格式输出（便于日志收集系统解析）
```

### 关键事件日志

|事件|级别|必须包含的字段|
|---|---|---|
|`sync\_start`|INFO|`task\_id`, `data\_source`, `market`, `data\_type`|
|`sync\_progress`|INFO|`task\_id`, `processed`, `total`, `duration\_ms`|
|`sync\_success`|INFO|`task\_id`, `total\_count`, `success\_count`, `duration\_ms`|
|`sync\_failed`|ERROR|`task\_id`, `error\_type`, `error\_message`, `data\_source`|
|`source\_fallback`|WARNING|`from\_source`, `to\_source`, `reason`|
|`rate\_limit\_wait`|WARNING|`data\_source`, `wait\_seconds`|
|`data\_quality\_warning`|WARNING|`symbol`, `field`, `value`, `reason`|
|`connection\_error`|ERROR|`target` \(MongoDB/Redis/API\), `error\_message`|

### 错误分类

|错误类型|说明|典型场景|默认处理策略|
|---|---|---|---|
|`NETWORK\_ERROR`|网络不可达|DNS 解析失败、连接拒绝|指数退避重试（最多 3 次）|
|`TIMEOUT`|请求超时|API 响应超过超时阈值|重试 1 次，仍失败则 fallback|
|`EMPTY\_RESPONSE`|接口返回空|非交易日、股票停牌、无数据|记录日志，标记 skipped|
|`SCHEMA\_CHANGED`|返回字段变化|第三方 API 字段名/类型变更|告警，尝试适配，失败则 fallback|
|`MISSING\_FIELD`|关键字段缺失|某股票缺少必填字段|该字段填 None，记录 warning|
|`INVALID\_VALUE`|数值异常|负成交量、极端涨跌幅|标记异常，不入库或入库标注|
|`DUPLICATE\_RECORD`|重复记录|同一天同一源多条数据|保留最新一条|
|`DATABASE\_ERROR`|数据库错误|MongoDB 写入失败、连接断开|重试 3 次，仍失败则任务失败|
|`CONFIG\_ERROR`|配置错误|API Key 未设置、cron 格式错误|阻止启动或跳过该任务|
|`UNKNOWN\_ERROR`|未分类错误|不在以上分类中的异常|记录完整堆栈，标记 failed|

### 失败处理分层

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=Mzg4YWVkNmMxMzNlZDBiN2EwZTkwODliYjUwZTYzNjFfZDc1Y2Y1Y2EyODZiMTZiZGRjMDNhZjE5NGRjMzY4N2RfSUQ6NzY0NTkzNDk1MjcyMjIyMjA0NF8xNzgwMjExMTQxOjE3ODAyOTc1NDFfVjM)

### 监控与告警

#### 健康检查端点

|端点|用途|
|---|---|
|`GET /api/health`|基础健康检查（MongoDB 连通性）|
|`GET /api/healthz`|K8s liveness probe|
|`GET /api/readyz`|K8s readiness probe（含数据源状态）|
|`GET /api/scheduler/health`|调度器健康状态|

#### 告警规则建议

|告警条件|严重级别|建议动作|
|---|---|---|
|连续 3 次采集任务全部失败|严重|钉钉/邮件通知开发者|
|数据源连续不可用超过 1 小时|严重|通知 \+ 自动切换备用源|
|关键字段缺失率超过 10%|警告|记录日志，纳入日报|
|僵尸任务数量 \&gt; 5|警告|自动清理 \+ 记录日志|
|单次采集耗时超过 30 分钟|警告|记录性能日志|

## 任务拆分与初步排期

### 任务拆分

#### Phase 1: 存储与写入基础（第1周）

|编号|任务|
|---|---|
|T2\-01|MongoDB集合设计|
|T2\-02|代码框架代价|
|T2\-03|数据采集脚本初始化|
|T2\-04|数据采集基础配置|

#### Phase 2: 调度与采集链路（第2周）

|编号|任务|
|---|---|
|T2\-05|APScheduler调度框架搭建|
|T2\-06|A 股基础信息定时采集|
|T2\-07|A 股最新行情定时采集|
|T2\-08|A 股历史 K 线定时采集|
|T2\-09|A 股财务数据定时采集|
|T2\-10|港股定时采集|

#### Phase 3: 补采与容错（第3周）

|编号|任务|
|---|---|
|T2\-11|初始化补采流程|
|T2\-12|多数据源 Fallback|
|T2\-13|手动补采 CLI/API|
|T2\-14|速率限制器集成|
|T2\-15|失败重试与僵尸任务清理|

#### Phase 4: 质量检查与日志（第 4 周）

|编号|任务|
|---|---|
|T2\-16|数据完整性检查器|
|T2\-17|跨数据源一致性检查|
|T2\-18|结构化日志系统|
|T2\-19|错误分类与恢复|
|T2\-20|健康检查端点|

