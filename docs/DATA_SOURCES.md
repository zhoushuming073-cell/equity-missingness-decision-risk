# Quantitative Research Data Sources | 量化科研数据源

整理日期：2026-12-09

本目录是数据获取入口与研究适用性说明，不代表已下载、已获授权、已完成质量审计或已通过研究数据门禁。当前研究协议不因此改变。

## Data catalog

| 数据源 | 官方入口 | 数据与用途 | 获取方式 / 关键限制 |
| --- | --- | --- | --- |
| Yahoo Finance | [Website](https://finance.yahoo.com/) / [yfinance](https://github.com/ranaroussi/yfinance) | 股票、ETF历史行情 | yfinance 为非官方开源客户端；覆盖、复权、退市及历史证券总体需独立核验；遵守数据使用条款 |
| Alpaca | [Market Data API](https://docs.alpaca.markets/docs/about-market-data-api) | 美股日频、分钟行情及交易数据 | API；不同权限、feed 与历史覆盖不同；记录 feed、adjustment、asof 和查询时间 |
| WRDS | [WRDS](https://wrds-www.wharton.upenn.edu/) | 学术数据库访问平台 | 通常需要学校或机构订阅；学校权限尚未确认 |
| CRSP | [CRSP](https://www.crsp.org/) | 美国股票历史收益、退市、证券标识及共同基金数据 | 通常付费；核验具体产品、退市收益口径、基金份额类别和授权范围 |
| Compustat | [S&P Global Compustat](https://www.spglobal.com/marketintelligence/en/solutions/compustat) | 公司财务、基本面数据 | 通常付费；使用实际披露可得日期而非仅财报期末日期，区分重述数据 |
| SEC EDGAR | [Search](https://www.sec.gov/edgar/search/) / [Developer resources](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | 10-K、10-Q、8-K、公司申报及 XBRL | 公开；遵守 SEC fair access 政策；保存 filing acceptance time、CIK 和 accession number |
| FRED | [FRED](https://fred.stlouisfed.org/) / [API](https://fred.stlouisfed.org/docs/api/fred/) | 利率、通胀、宏观经济变量 | 公开访问；API 通常需 key；各序列授权不同 |
| ALFRED | [ALFRED](https://alfred.stlouisfed.org/) | 宏观数据历史版本 | 核验 vintage date 和实际发布时间，避免使用未来修订值 |
| Kenneth French Data Library | [Data library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | Fama–French 因子、动量、49行业组合等 | 公开下载；检查单位、缺失值编码、组合定义及数据版本；行业组合不是完整股票或基金总体 |
| Open Source Asset Pricing | [Project](https://www.openassetpricing.com/) / [Code](https://github.com/OpenSourceAP/CrossSection) | 横截面收益预测信号、因子组合、论文复现 | 查阅数据及代码许可；区分已构造的因子与原始证券数据，核验信号时点 |
| NYSE TAQ | [Historical data](https://www.nyse.com/market-data/historical) | 逐笔交易、报价、市场微观结构 | 通常需要付费或机构访问；具体产品覆盖不同，不默认具有完整深度订单簿 |

## Existing infrastructure

- [Stock Radar](https://github.com/zhoushuming073-cell/stock-radar) — 已有本地 Alpaca / DuckDB 美股研究基础设施。
- [Research Infrastructure v1](https://github.com/zhoushuming073-cell/stock-radar/blob/main/docs/RESEARCH_INFRASTRUCTURE_V1.md) — 既有冻结数据基础设施与使用边界。
- [Research protocol](RESEARCH_PROTOCOL.docx) — 本仓库正式研究协议；数据使用必须遵守其中的阶段门禁。

## Acquisition priorities

1. 先复用已有冻结日频行情及其审计证据，不重复扩建数据库。
2. 使用 Kenneth French 和 Open Source Asset Pricing 做公开基准、因子复现与受控实验；它们不能替代历史证券总体。
3. 对照 SEC EDGAR 核验证券身份、历史事件与披露时点；单靠 EDGAR 也不能重建完整历史可交易总体。
4. 向学校咨询 WRDS / CRSP / Compustat 权限；需要研究真实幸存者偏差时，必须额外获得可审计的历史总体及退出记录。
5. 宏观数据研究使用 FRED/ALFRED；高频 TAQ 暂非当前日频课题的必要输入。

## Research data contract

每次获取至少记录 source、dataset、version/vintage、retrieved_at、coverage_start/end、frequency、timezone、identifier、adjustment、availability_time、license、checksum 与已知缺口。

- 严格区分幸存者偏差、事后资产选择偏差、前视偏差及数据缺失。
- 当前可交易列表不能代替历史时点证券总体；不能将缺失行情直接填为零收益。
- 不将退市、停牌、未上市、供应商缺失及未知资格混为一类。
- 原始商业数据、API 密钥、私密映射及本地数据库不提交公共 GitHub；仅公开允许再分发的材料、下载说明与可复现代码。
- 本文是资源索引，不是数据质量验收报告；链接、订阅权限和具体产品覆盖应在实际获取时再次核验。

## Literature discovery (supplementary)

[Google Scholar](https://scholar.google.com/) · [SSRN](https://www.ssrn.com/) · [arXiv quantitative finance](https://arxiv.org/list/q-fin/recent) · [NBER](https://www.nber.org/) · [Zotero](https://www.zotero.org/) · [Connected Papers](https://www.connectedpapers.com/)
