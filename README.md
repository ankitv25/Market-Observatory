# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-04T15:49:43-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 17/100 · as of 2026-12-03. This score is not a forecast probability.

The US equity benchmark median returned -0.01%, against +0.57% for developed ex-US and emerging-market ETFs. VIX changed +0.44%. High-yield ETF prices outpaced short Treasuries by 0.01 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Nikkei 225, Hang Seng, Nifty 50

**US equities.** The S&P 500 reached 7,405.98 on 2026-12-03, a move of +4.72 points (+0.06%) against 2026-12-02. Its six-month price change was -1.96% from 2026-06-03.

**Sector participation.** 6 of 11 reporting sector ETFs rose on 2026-12-03. Technology led at +1.84%; Communication Services finished at -1.75%.

**Equity style.** On 2026-12-03 large-cap growth (+0.47%) finished 0.72 percentage points ahead of large-cap value (-0.25%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $84.36/bbl on 2026-12-03, -2.63 dollars per barrel against its own 2026-12-02 close.

**US rates.** On 2026-12-03 the 2-year par yield was 4.86% and the 10-year was 5.08%. The 2s10s spread stood at +22 bp, changing by +1 bp versus 2026-12-02.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1662.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,405.98|+4.72|+0.06%|-1.96%|2026-12-03|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,773.02|+84.01|+0.34%|-7.75%|2026-12-03|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,610.99|+243.43|+0.89%|-9.68%|2026-12-03|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|51,156.87|-100.45|-0.20%|+0.93%|2026-12-03|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,778.70|-2.54|-0.09%|-3.97%|2026-12-03|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|167.09|+3.02|+1.84%|-14.85%|2026-12-03|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|108.63|-1.94|-1.75%|-3.08%|2026-12-03|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|120.77|-0.59|-0.49%|+3.46%|2026-12-03|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|91.70|+0.03|+0.03%|+11.61%|2026-12-03|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.83|-0.81|-1.27%|+7.02%|2026-12-03|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.60|-0.61|-1.07%|+11.26%|2026-12-03|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|182.52|-1.32|-0.72%|+23.70%|2026-12-03|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|172.30|+1.42|+0.83%|-1.01%|2026-12-03|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|52.20|+0.64|+1.24%|+1.10%|2026-12-03|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.89|+0.10|+0.23%|+0.87%|2026-12-03|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|44.65|+0.15|+0.34%|+2.15%|2026-12-03|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|739.18|+0.32|+0.04%|-2.00%|2026-12-03|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|219.94|+0.32|+0.15%|+5.11%|2026-12-03|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|113.19|+0.53|+0.47%|-10.61%|2026-12-03|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|257.80|-0.65|-0.25%|+7.73%|2026-12-03|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|276.71|-0.26|-0.09%|-3.81%|2026-12-03|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|67.90|+1.55|+2.34%|-17.57%|2026-12-03|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.67|-0.10|-0.18%|+1.41%|2026-12-03|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,201.54|-19.47|-0.31%|+1.61%|2026-12-04|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,976.26|+49.76|+0.46%|+5.95%|2026-12-04|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,944.73|-1,665.17|-2.70%|-11.15%|2026-12-04|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,272.52|-264.10|-1.17%|-11.80%|2026-12-04|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,698.90|+50.40|+0.20%|+9.75%|2026-12-04|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,471.60|+63.50|+0.18%|+1.93%|2026-12-03|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|153.35|+0.25|+0.16%|-3.34%|2026-12-03|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|102.01|+0.15|+0.15%|-2.03%|2026-12-03|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|60.55|+0.59|+0.98%|-13.40%|2026-12-03|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|84.36|-2.63|-3.02%|+4.21%|2026-12-03|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|92.94|-2.39|-2.51%|+8.56%|2026-12-03|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.66|+0.11|+3.01%|-18.56%|2026-12-03|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,770.90|+91.40|+2.48%|-17.44%|2026-12-03|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|46.38|+1.66|+3.71%|-38.86%|2026-12-03|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.70|+0.03|+0.44%|-15.57%|2026-12-03|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|465.00|+0.25|+0.05%|-2.05%|2026-12-03|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,415.50|+0.75|+0.01%|-3.69%|2026-12-03|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.50|-0.02|-0.01%|—|2026-12-03|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|105.0400|+0.2000|+0.19%|+5.54%|2026-12-03|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0844|-0.0014|-0.13%|-6.69%|2026-12-03|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.5780|-0.1320|-0.08%|+0.38%|2026-12-03|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3017|+0.0002|+0.02%|-3.25%|2026-12-03|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8483|+0.0013|+0.15%|+7.62%|2026-12-03|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.10|-0.01|-0.01%|-1.06%|2026-12-03|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.39|-0.02|-0.02%|-3.84%|2026-12-03|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.87|+0.07|+0.09%|-6.38%|2026-12-03|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|103.90|-0.16|-0.15%|-5.35%|2026-12-03|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.97|+0.06|+0.06%|-5.20%|2026-12-03|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.33|+0.00|+0.00%|-4.20%|2026-12-03|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.54|+0.06|+0.07%|-3.79%|2026-12-03|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.39|+0.19|+0.18%|-3.38%|2026-12-03|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.72|-0.16|-0.18%|-6.44%|2026-12-03|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.51|+0.01|+0.05%|+0.00%|2026-12-03|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.72|+0.30|+0.31%|+1.39%|2026-12-03|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|66.96|-0.23|-0.34%|+1.00%|2026-12-03|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|32.07|-0.13|-0.40%|+2.07%|2026-12-03|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|342.82|+7.41|+2.21%|-15.95%|2026-12-03|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|52,760.89|-6,107.10|-10.37%|-17.58%|2026-12-03|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|18.46|+0.08|+0.44%|+14.94%|2026-12-03|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-03 versus 2026-12-02.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.29%|+0|
|2M|4.35%|+5|
|3M|4.34%|+1|
|4M|4.45%|+0|
|6M|4.52%|+0|
|1Y|4.71%|-1|
|2Y|4.86%|+0|
|3Y|4.89%|+1|
|5Y|4.92%|+1|
|7Y|4.99%|+1|
|10Y|5.08%|+1|
|20Y|5.47%|+1|
|30Y|5.42%|+0|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
