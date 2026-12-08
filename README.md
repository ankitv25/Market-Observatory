# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-08T09:56:27-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-off · evidence agreement 100/100 · as of 2026-12-07. This score is not a forecast probability.

The US equity benchmark median returned -1.37%, against -0.95% for developed ex-US and emerging-market ETFs. VIX changed +7.34%. High-yield ETF prices trailed short Treasuries by 0.26 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError).

**US equities.** The S&P 500 reached 7,222.54 on 2026-12-07, a move of -74.53 points (-1.02%) against 2026-12-04. Its six-month price change was -2.18% from 2026-06-05.

**Sector participation.** 1 of 11 reporting sector ETFs rose on 2026-12-07. Communication Services led at +1.74%; Technology finished at -2.23%.

**Equity style.** On 2026-12-07 large-cap growth (-1.74%) finished 1.30 percentage points behind large-cap value (-0.43%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $81.59/bbl on 2026-12-07, -1.56 dollars per barrel against its own 2026-12-04 close.

**US rates.** On 2026-12-07 the 2-year par yield was 4.79% and the 10-year was 5.01%. The 2s10s spread stood at +22 bp, changing by +0 bp versus 2026-12-04.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1633.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,222.54|-74.53|-1.02%|-2.18%|2026-12-07|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|23,826.04|-360.74|-1.49%|-7.33%|2026-12-07|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,454.18|-441.21|-1.64%|-8.65%|2026-12-07|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,420.61|-340.18|-0.67%|-0.88%|2026-12-07|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,725.26|-47.65|-1.72%|-3.82%|2026-12-07|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|157.23|-3.58|-2.23%|-12.80%|2026-12-07|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|109.91|+1.88|+1.74%|-1.58%|2026-12-07|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|117.33|-2.62|-2.18%|+2.15%|2026-12-07|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|92.45|-0.17|-0.18%|+10.80%|2026-12-07|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.49|-0.42|-0.67%|+8.36%|2026-12-07|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.25|-0.20|-0.35%|+7.55%|2026-12-07|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|185.34|-0.04|-0.02%|+21.13%|2026-12-07|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|166.91|-3.74|-2.19%|-4.17%|2026-12-07|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.72|-0.87|-1.65%|+2.15%|2026-12-07|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.19|-0.17|-0.38%|-1.14%|2026-12-07|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|44.16|-0.25|-0.56%|-0.43%|2026-12-07|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|721.14|-6.94|-0.95%|-2.22%|2026-12-07|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|217.78|-2.00|-0.91%|+4.79%|2026-12-07|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|108.11|-1.91|-1.74%|-11.88%|2026-12-07|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|256.16|-1.11|-0.43%|+8.35%|2026-12-07|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|271.44|-4.36|-1.58%|-3.63%|2026-12-07|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|65.56|-1.57|-2.34%|-14.43%|2026-12-07|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|53.76|-0.40|-0.74%|+0.89%|2026-12-07|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,188.39|-13.15|-0.21%|+2.08%|2026-12-07|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,976.90|+0.60|+0.01%|+5.87%|2026-12-07|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,012.33|+388.97|+0.65%|-6.27%|2026-12-08|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,552.78|+200.92|+0.90%|-8.53%|2026-12-08|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,935.35|+14.15|+0.05%|+12.16%|2026-12-08|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,298.10|-160.70|-0.45%|+2.57%|2026-12-07|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|149.98|-1.40|-0.92%|-2.86%|2026-12-07|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.52|-0.04|-0.04%|-0.72%|2026-12-07|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|58.03|-1.10|-1.86%|-10.16%|2026-12-07|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|81.59|-1.56|-1.88%|+4.31%|2026-12-07|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|89.89|-1.74|-1.90%|+8.26%|2026-12-07|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.48|-0.11|-2.99%|-22.68%|2026-12-07|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,784.80|+1.50|+0.04%|-15.21%|2026-12-07|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|45.06|-1.06|-2.30%|-36.65%|2026-12-07|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.55|-0.11|-1.93%|-14.98%|2026-12-07|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|458.25|-2.00|-0.43%|-0.70%|2026-12-07|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,231.25|-73.75|-1.01%|-3.93%|2026-12-07|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|106.02|+0.14|+0.13%|—|2026-12-07|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.6400|-0.2600|-0.25%|+4.57%|2026-12-07|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0822|+0.0008|+0.08%|-6.81%|2026-12-07|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.7400|-0.1950|-0.12%|+0.47%|2026-12-07|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2985|+0.0019|+0.15%|-3.29%|2026-12-07|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8536|+0.0007|+0.09%|+8.20%|2026-12-07|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.25|+0.01|+0.01%|-0.75%|2026-12-07|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.97|+0.09|+0.10%|-2.83%|2026-12-07|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|80.63|+0.12|+0.15%|-5.21%|2026-12-07|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.36|+0.15|+0.14%|-4.48%|2026-12-07|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.21|-0.03|-0.03%|-4.59%|2026-12-07|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.16|-0.19|-0.25%|-4.12%|2026-12-07|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.01|-0.02|-0.02%|-2.91%|2026-12-07|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.28|-0.27|-0.26%|-3.45%|2026-12-07|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.95|-0.10|-0.11%|-5.71%|2026-12-07|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.49|+0.00|+0.00%|+0.15%|2026-12-07|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|96.25|-0.39|-0.40%|-0.56%|2026-12-07|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|67.05|-0.01|-0.01%|+1.31%|2026-12-07|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.63|-0.19|-0.60%|+3.16%|2026-12-07|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|346.38|-0.53|-0.15%|-12.58%|2026-12-07|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|47,403.43|+994.48|+2.14%|-25.04%|2026-12-07|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|23.26|+1.59|+7.34%|+8.14%|2026-12-07|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-07 versus 2026-12-04.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.28%|+0|
|2M|4.36%|+2|
|3M|4.37%|+3|
|4M|4.46%|+2|
|6M|4.54%|+3|
|1Y|4.68%|+1|
|2Y|4.79%|+0|
|3Y|4.78%|-3|
|5Y|4.84%|-1|
|7Y|4.91%|+0|
|10Y|5.01%|+0|
|20Y|5.41%|-1|
|30Y|5.37%|+0|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
