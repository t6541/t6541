# 币安现货量化工具说明（BinanceSpotQuant）

本机另有配套的一套本地币安现货实盘量化软件，位于 `C:\Users\Administrator\Documents\BinanceSpotQuant`，与本仓库的 CodexQuantBot 相互独立。本文仅作说明，实际使用前请阅读该目录下的 `README.md`。

## 功能概览

- **双模式币安 API 客户端**：`tunnel` 模式经 Chrome CDP（9222）隧道访问锁定域名，适合无法直连 `api.binance.com` 的网络；`direct` 模式直连币安现货 REST。公共行情接口不签名，私有接口使用 HMAC-SHA256 签名。
- **5 个内置策略**：`qt_trend`（趋势）、`grid`（现货网格）、`ma_cross`、`rsi_reversion`、`bollinger_breakout`，统一输出 0–1 目标仓位权重，支持每策略独立参数编辑与校验。
- **回测与 HTML 报告**：事件驱动回测，含手续费、滑点、ATR/百分比止盈止损、日亏与回撤熔断；生成自包含 HTML 报告（资金曲线、回撤、买卖点、月度收益、成交明细）。
- **风控**：单笔下单金额、最大层数、最大并发持仓、共享资金池、日亏损熔断、最大回撤熔断、冷却时间等。
- **Tkinter 桌面界面**：币种勾选、策略参数表格、启停控制、持仓与日志查看、API 密钥绑定（DPAPI 加密保存）。
- **exe 打包**：PyInstaller onedir 产物位于 `dist\BinanceSpotQuant\BinanceSpotQuant.exe`，可双击直接打开界面。

## 启动方式

```powershell
cd C:\Users\Administrator\Documents\BinanceSpotQuant
.\.venv\Scripts\python.exe -m bsq doctor                         # 检查依赖、隧道与凭据
.\.venv\Scripts\python.exe scripts\start_tunnel.py               # 如使用 tunnel 模式先启动 Chrome 9222
.\.venv\Scripts\python.exe -m bsq check --config configs\live_conservative.json   # 只读连通性检查
.\.venv\Scripts\python.exe -m bsq gui --config configs\live_conservative.json     # 打开桌面界面
.\.venv\Scripts\python.exe -m bsq live --config configs\live_conservative.json    # 观察模式（默认不下单）
```

实盘下单需显式加 `--enable-trading` 并输入 `LIVE` 确认；GUI 中需勾选实盘并二次确认。

## 注意事项

- 该软件**只做实盘，没有模拟盘或 testnet**；实盘前先用 `check` 做只读验证，并从小资金开始。
- API 密钥只授予「读取 + 现货交易」，**不要开启提现权限**；凭据仅从环境变量或 Windows DPAPI 文件读取，切勿写入仓库或日志。
- 小资金下单需留意交易所最小名义额：持仓市值跌破 `MIN_NOTIONAL` 时止损卖单可能被拒。
- `trading_enabled` 默认 `false`；交易状态与日志保存在本地 `state\`、`logs\` 目录。
