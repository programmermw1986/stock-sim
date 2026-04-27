# 量化交易系统 产品需求文档 (PRD)

> 版本: v1.0  
> 日期: 2026-04-27  
> 基于: sim_stock 股市数据接口系统  

---

## 1. 产品概述

### 1.1 产品定位

一套面向个人及小型机构量化投资者的全链路量化交易系统，覆盖 **策略研发 → 仿真验证 → 历史回测 → 实盘交易** 完整生命周期，降低量化交易门槛，提升策略研发效率。

### 1.2 核心价值

| 维度 | 价值 |
|------|------|
| 效率 | 策略研发到实盘部署一站式完成，无需切换多套工具 |
| 安全 | 仿真环境与实盘环境隔离，策略充分验证后再上实盘 |
| 灵活 | 插件化策略架构，支持 Python 编写自定义策略 |
| 可信 | 完整回测引擎，提供多维度绩效分析，避免过拟合 |

### 1.3 目标用户

- **量化开发者**：编写和测试交易策略的程序员
- **量化研究员**：分析因子、验证alpha的金融研究员
- **个人交易者**：希望用程序化方式执行交易的个人投资者
- **小型基金团队**：需要轻量级量化基础设施的小型私募/自营团队

---

## 2. 系统架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        用户层 (UI/API)                       │
│   Web Dashboard  │  CLI 工具  │  REST API  │  SDK           │
├─────────────────────────────────────────────────────────────┤
│                       应用服务层                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ 策略管理  │  │ 回测引擎  │  │ 仿真引擎  │  │ 实盘交易    │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ 行情服务  │  │ 风控服务  │  │ 绩效分析  │  │ 通知服务    │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                       数据层                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ 行情数据  │  │ 交易数据  │  │ 策略数据  │  │ 系统日志    │  │
│  │ (InfluxDB)│  │(PostgreSQL)│(PostgreSQL)│ (ClickHouse) │  │
│  └──────────┘  └──────────┘  └──────────┘  └────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                     基础设施层                               │
│  消息队列(Redis) │ 任务调度 │ 监控告警 │ 容器化部署          │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 模块依赖关系

```
DataSource (已有) ──► 行情服务 ──► 回测引擎
                    │            ──► 仿真引擎
                    │            ──► 实盘交易
                    │
策略引擎 ────────────► 回测引擎 / 仿真引擎 / 实盘交易
                                      │
风控服务 ◄────────────────────────────┘
```

### 2.3 与现有系统的关系

现有 `sim_stock` 系统已实现：
- `DataSource` 基类及 AkShare/TuShare 数据源适配
- `DataSourceManager` 数据源管理器
- `DataSourceFactory` 工厂模式注册机制
- `MarketType` 市场枚举 (A_SHARE / US_SHARE / HK_SHARE)
- 速率限制、重试机制、状态监控

本系统将在现有数据层之上构建策略引擎、回测引擎、仿真引擎和实盘交易四大核心模块。

---

## 3. 功能模块详细设计

### 3.1 策略引擎 (Strategy Engine)

#### 3.1.1 策略定义框架

```python
class BaseStrategy(ABC):
    """策略基类 - 所有用户策略必须继承此类"""

    name: str                    # 策略名称
    version: str                 # 策略版本
    description: str             # 策略描述
    markets: List[MarketType]    # 支持的市场
    timeframes: List[str]        # 支持的时间周期 (1m, 5m, 15m, 1h, 1d)
    params: Dict[str, ParamDef]  # 参数定义，支持类型/范围/默认值

    @abstractmethod
    def on_init(self, context: Context):
        """策略初始化 - 注册合约、设置变量"""

    @abstractmethod
    def on_bar(self, context: Context, bar: BarData):
        """K线回调 - 主逻辑入口"""

    def on_tick(self, context: Context, tick: TickData):
        """Tick回调 (可选)"""

    def on_order(self, context: Context, order: OrderData):
        """订单状态变更回调"""

    def on_trade(self, context: Context, trade: TradeData):
        """成交回调"""

    def on_stop(self, context: Context):
        """策略停止回调"""
```

#### 3.1.2 策略上下文 (Context)

| 属性 | 说明 |
|------|------|
| `context.portfolio` | 当前投资组合 (持仓、资金) |
| `context.broker` | 交易接口 (下单、撤单) |
| `context.data` | 数据接口 (行情查询) |
| `context.config` | 策略运行参数 |
| `context.logger` | 日志记录器 |
| `context.clock` | 当前时间 (回测时为模拟时间) |

#### 3.1.3 内置策略模板

| 模板 | 说明 | 适用场景 |
|------|------|----------|
| `MomentumStrategy` | 动量/趋势跟踪 | 趋势行情 |
| `MeanReversionStrategy` | 均值回归 | 震荡行情 |
| `PairsTradingStrategy` | 配对交易 | 统计套利 |
| `GridTradingStrategy` | 网格交易 | 震荡做市 |
| `FactorAlphaStrategy` | 多因子选股 | 选股型策略 |

#### 3.1.4 策略参数优化

| 功能 | 说明 |
|------|------|
| 网格搜索 | 全参数空间遍历 |
| 随机搜索 | 随机采样参数组合 |
| 贝叶斯优化 | 基于高斯过程的智能搜索 |
| 遗传算法 | 模拟进化的参数优化 |
| Walk-Forward | 滚动窗口样本外验证 |

---

### 3.2 回测引擎 (Backtesting Engine)

#### 3.2.1 核心流程

```
[加载策略] → [加载历史数据] → [事件循环] → [生成报告]
                              │
                 ┌────────────┴────────────┐
                 │  for each bar in data:  │
                 │  1. 推送行情到策略       │
                 │  2. 策略产生信号         │
                 │  3. 模拟撮合引擎         │
                 │  4. 更新账户状态         │
                 │  5. 记录交易/持仓快照    │
                 └─────────────────────────┘
```

#### 3.2.2 回测配置项

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `start_date` | str | 必填 | 回测起始日期 |
| `end_date` | str | 必填 | 回测结束日期 |
| `initial_capital` | float | 1,000,000 | 初始资金 |
| `benchmark` | str | "000300" | 基准指数 |
| `slippage_model` | enum | FIXED | 滑点模型: FIXED/PERCENTAGE/VOLUME_WEIGHTED |
| `slippage_value` | float | 0.0 | 滑点值 |
| `commission_model` | enum | FIXED_RATE | 手续费模型 |
| `commission_rate` | float | 0.0003 | 手续费率 (万三) |
| `min_commission` | float | 5.0 | 最低手续费 (元) |
| `stamp_tax_rate` | float | 0.001 | 印花税率 (千一，卖出) |
| `margin_rate` | float | 1.0 | 保证金比例 (期货) |
| `frequency` | str | "1d" | 数据频率: tick/1m/5m/15m/1h/1d |
| `fill_model` | enum | NEXT_BAR_OPEN | 撮合模型 |
| `allow_short` | bool | false | 是否允许做空 |
| `max_position_pct` | float | 1.0 | 单标的最大持仓比例 |

#### 3.2.3 撮合模型

| 模型 | 说明 | 适用场景 |
|------|------|----------|
| `NEXT_BAR_OPEN` | 以下一根K线开盘价成交 | 日线级别回测 (最常用) |
| `CURRENT_BAR_CLOSE` | 以当前K线收盘价成交 | 简化回测 |
| `NEXT_TICK` | 以下一个Tick成交 | 高频策略回测 |
| `LIMIT_ORDER` | 限价单模拟，价格触及时成交 | 精确模拟 |
| `VOLUME_WEIGHTED` | 基于成交量加权的成交模型 | 大资金回测 |

#### 3.2.4 回测报告

**收益指标：**

| 指标 | 说明 |
|------|------|
| 总收益率 | (期末净值 - 1) x 100% |
| 年化收益率 | 按实际交易日年化 |
| 超额收益 | 策略收益 - 基准收益 |
| 基准收益率 | 基准指数同期收益 |

**风险指标：**

| 指标 | 说明 |
|------|------|
| 最大回撤 | 净值曲线最高点到最低点的最大跌幅 |
| 最大回撤持续期 | 最大回撤恢复所需交易日数 |
| 年化波动率 | 日收益率标准差 x sqrt(252) |
| 下行波动率 | 仅计算负收益的波动率 |
| Beta | 策略相对于基准的系统性风险 |
| VaR(95%) | 95%置信度下的最大日损失 |

**风险调整收益：**

| 指标 | 说明 |
|------|------|
| Sharpe Ratio | (年化收益 - 无风险利率) / 年化波动率 |
| Sortino Ratio | (年化收益 - 无风险利率) / 下行波动率 |
| Calmar Ratio | 年化收益 / 最大回撤 |
| Information Ratio | 超额收益 / 跟踪误差 |

**交易统计：**

| 指标 | 说明 |
|------|------|
| 总交易次数 | 开仓/平仓对数 |
| 胜率 | 盈利交易次数 / 总交易次数 |
| 盈亏比 | 平均盈利 / 平均亏损 |
| 平均持仓周期 | 每笔交易平均持有天数 |
| 最大连续盈利次数 | - |
| 最大连续亏损次数 | - |
| 总手续费 | 回测期间累计手续费 |
| 总滑点成本 | 回测期间累计滑点成本 |

**可视化图表：**

| 图表 | 说明 |
|------|------|
| 净值曲线 | 策略净值 vs 基准净值 |
| 回撤曲线 | 时序回撤百分比 |
| 月度收益热力图 | 年 x 月的收益矩阵 |
| 持仓分布图 | 各标的持仓权重饼图 |
| 交易标记图 | K线图上标记买卖点 |

---

### 3.3 仿真引擎 (Paper Trading / Simulation)

#### 3.3.1 核心流程

```
[实时行情] → [策略引擎] → [信号生成] → [模拟撮合] → [虚拟账户更新]
     │                                        │
     │            ┌───────────────────────────┘
     │            ▼
     │     [风控检查] ── 通过 ──► [模拟报单]
     │            │
     │            └── 拒绝 ──► [记录风控日志]
     │
     └──► [行情数据存储] ──► [绩效实时计算]
```

#### 3.3.2 仿真环境配置

| 配置项 | 说明 |
|--------|------|
| 仿真账户初始资金 | 虚拟资金，默认100万 |
| 仿真市场 | A股/美股/港股 |
| 行情源 | 复用现有 DataSource (AkShare/TuShare) |
| 撮合方式 | 实时行情驱动模拟撮合 |
| 滑点模拟 | 可配置固定/百分比滑点 |
| 手续费模拟 | 与实盘一致的费率结构 |
| 涨跌停限制 | 模拟涨跌停无法成交 |

#### 3.3.3 仿真撮合规则

| 规则 | 说明 |
|------|------|
| 限价单 | 委托价格 <= 当前买一价(卖出) / >= 卖一价(买入) 时成交 |
| 市价单 | 以当前对手盘最优价格成交 |
| 部分成交 | 当挂单量 < 委托量时，先部分成交，余量挂单 |
| 涨跌停 | 涨停板无法买入，跌停板无法卖出 |
| 竞价阶段 | 不支持集合竞价阶段的报单 |
| 成交延迟 | 模拟真实网络延迟 (可配置 0~500ms) |

#### 3.3.4 仿真与回测的差异

| 维度 | 回测 | 仿真 |
|------|------|------|
| 数据 | 历史数据 | 实时数据 |
| 时间 | 压缩/加速 | 实时/真实时间 |
| 撮合 | 简化模型 | 更精确的模拟 |
| 并发 | 单策略串行 | 多策略并行 |
| 风控 | 不启用 | 启用 |
| 通知 | 不触发 | 触发实时通知 |
| 持久化 | 内存 | 数据库持久化 |
| 目的 | 策略验证 | 上线前最终验证 |

#### 3.3.5 仿真监控面板

| 面板 | 内容 |
|------|------|
| 账户概览 | 总资产/可用资金/持仓市值/当日盈亏 |
| 持仓列表 | 代码/名称/方向/数量/成本/浮盈/浮盈% |
| 委托列表 | 时间/代码/方向/价格/数量/状态 |
| 成交列表 | 时间/代码/方向/成交价/成交量/手续费 |
| 策略日志 | 策略输出的日志/信号记录 |
| 绩效曲线 | 实时净值/回撤/收益曲线 |
| 风控告警 | 触发的风控规则及告警信息 |

---

### 3.4 实盘交易 (Live Trading)

#### 3.4.1 券商对接架构

```
┌──────────────────────────────────────────────┐
│              BrokerAdapter (统一接口)          │
│  connect() / disconnect()                     │
│  submit_order() / cancel_order()              │
│  query_order() / query_position()             │
│  query_account() / query_trade()              │
├──────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐      │
│  │ CTP     │  │ XTP     │  │ 富途    │      │
│  │ (期货)  │  │ (A股)   │  │ (港美股)│      │
│  └─────────┘  └─────────┘  └─────────┘      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐      │
│  │ 恒生    │  │ 通达信  │  │ IB      │      │
│  │ (A股)   │  │ (A股)   │  │ (美股)  │      │
│  └─────────┘  └─────────┘  └─────────┘      │
└──────────────────────────────────────────────┘
```

#### 3.4.2 BrokerAdapter 接口定义

```python
class BrokerAdapter(ABC):
    """券商适配器基类"""

    @abstractmethod
    def connect(self, config: BrokerConfig) -> bool:
        """建立连接"""

    @abstractmethod
    def disconnect(self) -> None:
        """断开连接"""

    @abstractmethod
    def submit_order(self, order: OrderRequest) -> str:
        """提交订单，返回订单ID"""

    @abstractmethod
    def cancel_order(self, order_id: str) -> bool:
        """撤销订单"""

    @abstractmethod
    def query_order(self, order_id: str) -> OrderData:
        """查询订单状态"""

    @abstractmethod
    def query_position(self, stock_code: str = None) -> List[PositionData]:
        """查询持仓"""

    @abstractmethod
    def query_account(self) -> AccountData:
        """查询账户资金"""

    @abstractmethod
    def subscribe_quote(self, codes: List[str]) -> None:
        """订阅实时行情"""

    on_order_update: Callable[[OrderData], None]
    on_trade_update: Callable[[TradeData], None]
    on_quote_update: Callable[[QuoteData], None]
    on_connection_status: Callable[[ConnectionStatus], None]
```

#### 3.4.3 交易安全机制

| 机制 | 说明 |
|------|------|
| 环境隔离 | 模拟/实盘账户严格隔离，需二次确认切换 |
| 操作二次确认 | 实盘下单需手动确认或预授权白名单 |
| 风控前置 | 所有实盘订单必须经过风控检查后才能提交 |
| 单笔限额 | 单笔订单金额上限，防止误操作 |
| 日限额 | 每日累计交易金额上限 |
| 断线保护 | 连接断开时自动撤单、停止策略 |
| 异常熔断 | 策略异常时自动停止，防止失控交易 |
| 审计日志 | 所有操作留痕，不可篡改 |

#### 3.4.4 订单生命周期

```
PENDING_SUBMIT → SUBMITTED → ACCEPTED → PARTIAL_FILLED → FILLED
                                     │                    │
                                     ├→ REJECTED          ├→ CANCELLED
                                     │                    │
                                     └→ CANCEL_PENDING → CANCELLED
```

#### 3.4.5 实盘风控规则

| 规则 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| 单标的最大持仓比例 | 预警 | 20% | 超过触发预警 |
| 单标的最大持仓比例 | 禁止 | 30% | 超过拒绝下单 |
| 单日最大亏损比例 | 熔断 | 3% | 超过停止策略 |
| 最大回撤比例 | 熔断 | 10% | 超过停止策略 |
| 单笔最大金额 | 禁止 | 50万 | 超过拒绝下单 |
| 每日最大交易次数 | 禁止 | 100次 | 超过拒绝下单 |
| 涨跌停禁止交易 | 禁止 | 开启 | 涨跌停板不下单 |
| 开盘集合竞价禁止 | 禁止 | 开启 | 9:25前不下单 |
| 尾盘禁止开仓 | 预警 | 14:50 | 尾盘开仓需确认 |

---

### 3.5 风控服务 (Risk Management)

#### 3.5.1 风控架构

```
┌─────────────────────────────────────────┐
│            RiskManager                   │
│  ┌─────────────────────────────────┐    │
│  │         RuleEngine              │    │
│  │  ┌───────┐ ┌───────┐ ┌──────┐  │    │
│  │  │事前   │ │事中   │ │事后  │  │    │
│  │  │风控   │ │风控   │ │风控  │  │    │
│  │  └───────┘ └───────┘ └──────┘  │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │         AlertManager            │    │
│  │  邮件 │ 短信 │ 钉钉 │ WebSocket │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

#### 3.5.2 三级风控体系

| 级别 | 触发时机 | 说明 | 示例 |
|------|----------|------|------|
| 事前风控 | 下单前 | 拦截不合规订单 | 超限额、涨跌停、黑名单 |
| 事中风控 | 持仓中 | 实时监控持仓风险 | 回撤超限、集中度超标 |
| 事后风控 | 收盘后 | 日终风险报告和分析 | VaR计算、压力测试 |

#### 3.5.3 风控动作

| 动作 | 说明 |
|------|------|
| PASS | 通过，正常执行 |
| WARN | 预警，执行但记录告警 |
| REJECT | 拒绝，不执行该笔交易 |
| STOP | 熔断，停止策略所有交易 |
| LIQUIDATE | 强制平仓，按规则减仓 |

---

### 3.6 通知服务 (Notification)

| 通道 | 适用场景 | 延迟 |
|------|----------|------|
| WebSocket | Dashboard 实时推送 | < 100ms |
| 钉钉/企微机器人 | 交易信号、风控告警 | < 1s |
| 邮件 | 每日报告、周报 | 分钟级 |
| 短信 | 紧急风控告警 | < 5s |

通知事件类型：

| 事件 | 级别 | 通道 |
|------|------|------|
| 订单成交 | INFO | WebSocket |
| 策略信号 | INFO | WebSocket + 钉钉 |
| 风控预警 | WARN | WebSocket + 钉钉 + 邮件 |
| 风控熔断 | CRITICAL | 全通道 (含短信) |
| 连接断开 | ERROR | 钉钉 + 邮件 |
| 每日结算报告 | INFO | 邮件 |

---

## 4. 数据模型设计

### 4.1 核心数据实体

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Strategy   │────<│   Backtest   │────<│  TradeRecord │
│  (策略定义)  │     │  (回测任务)  │     │  (交易记录)  │
└─────────────┘     └─────────────┘     └─────────────┘
       │                   │                    │
       ▼                   ▼                    ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ StrategyParam│     │ BacktestResult│    │  Position    │
│ (策略参数)   │     │ (回测结果)   │     │  (持仓)      │
└─────────────┘     └─────────────┘     └─────────────┘
                          │
                          ▼
                    ┌─────────────┐
                    │ Performance │
                    │ (绩效指标)  │
                    └─────────────┘

┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Account    │────<│   Order      │────<│   Trade      │
│  (账户)      │     │  (委托单)    │     │  (成交)      │
└─────────────┘     └─────────────┘     └─────────────┘
       │
       ▼
┌─────────────┐
│ RiskRule     │
│ (风控规则)   │
└─────────────┘
```

### 4.2 关键表结构

**accounts 表：**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| name | VARCHAR(64) | 账户名称 |
| type | ENUM | PAPER / LIVE |
| broker | VARCHAR(32) | 券商标识 |
| initial_capital | DECIMAL | 初始资金 |
| available | DECIMAL | 可用资金 |
| frozen | DECIMAL | 冻结资金 |
| created_at | TIMESTAMP | 创建时间 |

**orders 表：**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| account_id | UUID | 关联账户 |
| strategy_id | UUID | 关联策略 |
| stock_code | VARCHAR(16) | 证券代码 |
| direction | ENUM | BUY / SELL |
| order_type | ENUM | MARKET / LIMIT |
| price | DECIMAL | 委托价格 |
| volume | INT | 委托数量 |
| filled_volume | INT | 已成交数量 |
| status | ENUM | 订单状态 |
| created_at | TIMESTAMP | 委托时间 |

**trades 表：**

| 字段 | 类型 | 说明 |
|------|------|------|
| id | UUID | 主键 |
| order_id | UUID | 关联委托 |
| price | DECIMAL | 成交价格 |
| volume | INT | 成交数量 |
| commission | DECIMAL | 手续费 |
| slippage | DECIMAL | 滑点成本 |
| traded_at | TIMESTAMP | 成交时间 |

---

## 5. API 设计

### 5.1 REST API 概览

**策略管理：**

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/strategies | 策略列表 |
| POST | /api/v1/strategies | 创建策略 |
| GET | /api/v1/strategies/{id} | 策略详情 |
| PUT | /api/v1/strategies/{id} | 更新策略 |
| DELETE | /api/v1/strategies/{id} | 删除策略 |
| POST | /api/v1/strategies/{id}/validate | 校验策略代码 |

**回测管理：**

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/v1/backtests | 创建回测任务 |
| GET | /api/v1/backtests/{id} | 回测状态/结果 |
| GET | /api/v1/backtests/{id}/report | 回测报告 |
| GET | /api/v1/backtests/{id}/trades | 回测交易明细 |
| GET | /api/v1/backtests/{id}/equity-curve | 净值曲线数据 |
| DELETE | /api/v1/backtests/{id} | 取消/删除回测 |

**仿真交易：**

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/v1/simulations | 启动仿真 |
| GET | /api/v1/simulations/{id} | 仿真状态 |
| POST | /api/v1/simulations/{id}/stop | 停止仿真 |
| GET | /api/v1/simulations/{id}/positions | 仿真持仓 |
| GET | /api/v1/simulations/{id}/orders | 仿真委托 |
| GET | /api/v1/simulations/{id}/performance | 仿真绩效 |

**实盘交易：**

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/accounts | 账户列表 |
| POST | /api/v1/accounts/{id}/connect | 连接券商 |
| POST | /api/v1/accounts/{id}/disconnect | 断开券商 |
| GET | /api/v1/accounts/{id}/positions | 实盘持仓 |
| GET | /api/v1/accounts/{id}/orders | 实盘委托 |
| POST | /api/v1/orders | 提交订单 |
| DELETE | /api/v1/orders/{id} | 撤销订单 |
| GET | /api/v1/accounts/{id}/performance | 实盘绩效 |

**风控管理：**

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/risk/rules | 风控规则列表 |
| POST | /api/v1/risk/rules | 创建风控规则 |
| PUT | /api/v1/risk/rules/{id} | 更新风控规则 |
| GET | /api/v1/risk/alerts | 风控告警历史 |

### 5.2 WebSocket 推送

| 频道 | 说明 |
|------|------|
| `ws://host/ws/quote` | 实时行情推送 |
| `ws://host/ws/order` | 订单状态变更推送 |
| `ws://host/ws/trade` | 成交回报推送 |
| `ws://host/ws/risk` | 风控告警推送 |
| `ws://host/ws/strategy` | 策略日志/信号推送 |

---

## 6. 策略生命周期管理

### 6.1 策略研发到实盘的完整流程

```
[编写策略] → [语法校验] → [单元测试] → [历史回测] → [参数优化]
                                                          │
                                                          ▼
[实盘运行] ← [实盘部署] ← [风控配置] ← [仿真验证] ← [Walk-Forward]
     │
     ├─► [实时监控] → [绩效追踪] → [策略评估]
     │                                │
     │                          ┌─────┴─────┐
     │                          │ 绩效达标   │ 绩效恶化
     │                          ▼           ▼
     │                     [继续运行]   [降仓/停止]
     │
     └─► [定期复盘] → [策略迭代]
```

### 6.2 各阶段通过标准

| 阶段 | 通过条件 |
|------|----------|
| 回测 | Sharpe > 1.0, 最大回撤 < 20%, 胜率 > 40%, 交易次数 > 30 |
| 参数优化 | 样本外Sharpe衰减 < 30%, 无明显过拟合迹象 |
| 仿真 (>= 2周) | 实际表现与回测偏差 < 20%, 无异常交易行为 |
| 实盘 (试运行) | 先用 10% 资金运行 2 周，确认稳定后再加仓 |

---

## 7. 非功能性需求

### 7.1 性能要求

| 指标 | 要求 |
|------|------|
| 回测速度 | 日线级别 10 年数据 < 30 秒 |
| 行情延迟 | 实时行情端到端 < 500ms |
| 下单延迟 | 信号产生到订单提交 < 200ms |
| 并发回测 | 支持 <= 5 个回测任务并行 |
| 仿真策略并发 | 支持 <= 10 个策略同时运行 |
| 实盘策略并发 | 支持 <= 5 个策略同时运行 |

### 7.2 可靠性要求

| 指标 | 要求 |
|------|------|
| 系统可用性 | 99.9% (交易时段) |
| 数据完整性 | 行情数据零丢失 |
| 故障恢复 | 进程级故障 < 10s 恢复 |
| 断线重连 | 自动重连，间隔 1/2/4/8s 退避 |
| 数据备份 | 每日全量备份 + 实时 WAL |

### 7.3 安全要求

| 要求 | 实现方式 |
|------|----------|
| 身份认证 | JWT Token + API Key |
| 权限控制 | RBAC 角色模型 |
| 传输加密 | HTTPS / WSS |
| 敏感数据 | 券商密码加密存储 (AES-256) |
| 操作审计 | 所有交易操作不可删除日志 |
| IP 白名单 | 可选，限制 API 访问来源 |

---

## 8. 技术选型

### 8.1 后端技术栈

| 组件 | 选型 | 说明 |
|------|------|------|
| 语言 | Python 3.11+ | 生态丰富，量化社区主流 |
| Web 框架 | FastAPI | 高性能异步，自动生成 API 文档 |
| 任务队列 | Celery + Redis | 回测等异步任务调度 |
| 时序数据库 | InfluxDB | 行情数据存储 |
| 关系数据库 | PostgreSQL | 交易/策略/账户数据 |
| 缓存 | Redis | 行情缓存、会话管理 |
| 消息总线 | Redis Pub/Sub | 进程间事件通信 |
| 进程管理 | Supervisor / Systemd | 策略进程守护 |

### 8.2 前端技术栈

| 组件 | 选型 | 说明 |
|------|------|------|
| 框架 | React + TypeScript | 主流、生态丰富 |
| 图表 | ECharts / TradingView | 金融图表专用 |
| UI 库 | Ant Design | 企业级组件库 |
| 状态管理 | Zustand | 轻量级状态管理 |
| 实时通信 | WebSocket (native) | 行情/订单推送 |

### 8.3 部署架构

| 组件 | 选型 | 说明 |
|------|------|------|
| 容器化 | Docker + Docker Compose | 开发和小规模部署 |
| 编排 | Kubernetes (可选) | 生产环境弹性扩缩 |
| 反向代理 | Nginx | SSL 终结、负载均衡 |
| 监控 | Prometheus + Grafana | 系统指标监控 |
| 日志 | ELK / ClickHouse | 集中日志管理 |

---

## 9. 项目规划

### 9.1 里程碑规划

| 阶段 | 周期 | 目标 | 交付物 |
|------|------|------|--------|
| P0 - 基础框架 | 4 周 | 策略引擎 + 回测引擎 | BaseStrategy、回测核心、绩效报告 |
| P1 - 仿真交易 | 3 周 | 仿真引擎 + 监控面板 | 仿真撮合、Web Dashboard 基础版 |
| P2 - 实盘对接 | 4 周 | 券商适配 + 风控服务 | CTP/XTP 适配器、风控引擎 |
| P3 - 产品化 | 3 周 | API + SDK + 部署 | REST API、Python SDK、Docker 部署 |
| P4 - 增强 | 持续 | 参数优化 + 高级功能 | 优化引擎、压力测试、多策略组合 |

### 9.2 P0 阶段详细拆解

| 任务 | 优先级 | 工期 | 依赖 |
|------|--------|------|------|
| BaseStrategy 框架设计 | P0 | 3d | - |
| Context / Portfolio 模型 | P0 | 2d | BaseStrategy |
| BarData / TickData 数据模型 | P0 | 2d | - |
| 回测引擎核心循环 | P0 | 5d | BaseStrategy + DataSource |
| 撮合引擎 (NEXT_BAR_OPEN) | P0 | 3d | 回测引擎 |
| 手续费/滑点计算 | P0 | 2d | 撮合引擎 |
| 绩效指标计算 | P0 | 3d | 回测引擎 |
| 回测报告生成 (JSON) | P0 | 2d | 绩效指标 |
| 内置策略模板 x2 | P1 | 3d | BaseStrategy |
| 回测报告可视化 | P1 | 5d | 绩效指标 |
| 单元测试 + 集成测试 | P0 | 持续 | 各模块 |

---

## 10. 目标项目结构

```
sim_stock/
├── src/
│   ├── __init__.py
│   ├── manager.py              # 数据源管理器 (已有)
│   ├── sources/                # 数据源 (已有)
│   │   ├── base.py
│   │   ├── akshare_source.py
│   │   └── tushare_source.py
│   ├── strategy/               # 策略引擎 (新增)
│   │   ├── __init__.py
│   │   ├── base.py             # BaseStrategy 基类
│   │   ├── context.py          # Context / Portfolio
│   │   ├── models.py           # BarData / TickData / OrderData
│   │   ├── loader.py           # 策略加载器
│   │   └── templates/          # 内置策略模板
│   │       ├── momentum.py
│   │       ├── mean_reversion.py
│   │       └── grid_trading.py
│   ├── backtest/               # 回测引擎 (新增)
│   │   ├── __init__.py
│   │   ├── engine.py           # 回测主引擎
│   │   ├── matcher.py          # 撮合引擎
│   │   ├── account.py          # 模拟账户
│   │   ├── cost.py             # 手续费/滑点模型
│   │   └── report.py           # 绩效报告生成
│   ├── simulation/             # 仿真引擎 (新增)
│   │   ├── __init__.py
│   │   ├── engine.py           # 仿真主引擎
│   │   ├── matcher.py          # 仿真撮合
│   │   └── monitor.py          # 仿真监控
│   ├── trading/                # 实盘交易 (新增)
│   │   ├── __init__.py
│   │   ├── broker_base.py      # BrokerAdapter 基类
│   │   ├── order_manager.py    # 订单管理器
│   │   ├── position_manager.py # 持仓管理器
│   │   └── adapters/           # 券商适配器
│   │       ├── ctp_adapter.py
│   │       └── xtp_adapter.py
│   ├── risk/                   # 风控服务 (新增)
│   │   ├── __init__.py
│   │   ├── manager.py          # 风控管理器
│   │   ├── rules.py            # 风控规则引擎
│   │   └── alert.py            # 告警服务
│   ├── notification/           # 通知服务 (新增)
│   │   ├── __init__.py
│   │   └── manager.py          # 通知管理器
│   └── api/                    # API 服务 (新增)
│       ├── __init__.py
│       ├── app.py              # FastAPI 应用
│       ├── routes/
│       │   ├── strategy.py
│       │   ├── backtest.py
│       │   ├── simulation.py
│       │   ├── trading.py
│       │   └── risk.py
│       └── ws.py               # WebSocket 服务
├── web/                        # 前端 (新增)
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Backtest.tsx
│   │   │   ├── Simulation.tsx
│   │   │   └── Trading.tsx
│   │   └── components/
│   ├── package.json
│   └── tsconfig.json
├── tests/
│   ├── unit/
│   ├── integration/
│   └── stability_test.py       # (已有)
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── docs/
│   └── PRD_量化交易系统.md     # 本文档
├── requirements.txt
└── README.md
```

---

## 11. 风险与应对

| 风险 | 影响 | 概率 | 应对措施 |
|------|------|------|----------|
| 行情数据源不稳定 | 回测/仿真受阻 | 中 | 多数据源热备 + 本地缓存 |
| 券商API变更 | 实盘交易中断 | 低 | 适配器抽象层隔离变更 |
| 策略过拟合 | 实盘表现远差于回测 | 高 | Walk-Forward + 样本外验证 |
| 系统故障导致误交易 | 资金损失 | 低 | 风控前置 + 断线保护 + 熔断机制 |
| 并发竞态 | 持仓/资金数据不一致 | 中 | 乐观锁 + 事务 + 事件溯源 |
| 前端性能 | 大量K线渲染卡顿 | 中 | 数据分页 + WebWorker + Canvas 渲染 |

---

## 附录 A: 术语表

| 术语 | 说明 |
|------|------|
| Alpha | 超额收益，策略超越基准的部分 |
| Sharpe Ratio | 风险调整后收益指标 |
| 回撤 (Drawdown) | 从净值峰值到谷值的跌幅 |
| 撮合 (Matching) | 买卖订单配对成交的过程 |
| 滑点 (Slippage) | 预期成交价与实际成交价的差异 |
| 印花税 | A股卖出时收取的千分之一税费 |
| CTP | 综合交易平台，期货通用交易接口 |
| XTP | 中泰证券极速交易平台，A股通用接口 |
| Walk-Forward | 滚动前进验证，防止过拟合的参数优化方法 |
| VaR | Value at Risk，一定置信度下的最大可能损失 |

## 附录 B: 竞品参考

| 产品 | 定位 | 可借鉴点 |
|------|------|----------|
| vnpy | Python 开源量化框架 | 事件驱动架构、CTP适配器 |
| zipline | Quantopian 回测框架 | Pipeline 因子计算、回测引擎 |
| backtrader | Python 回测框架 | 灵活的策略定义API |
| 聚宽 (JoinQuant) | 量化研究平台 | 在线IDE、丰富数据 |
| 米筐 (RiceQuant) | 量化研究平台 | 回测报告可视化 |
| wonderTrader | C++ 高频框架 | 低延迟架构设计 |
