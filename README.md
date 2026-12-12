# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-11T23:54:06-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 17/100 · as of 2026-12-11. This score is not a forecast probability.

The US equity benchmark median returned +0.01%, against +0.23% for developed ex-US and emerging-market ETFs. VIX changed -11.36%. High-yield ETF prices outpaced short Treasuries by 0.09 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**US equities.** The S&P 500 reached 7,066.17 on 2026-12-11, a move of +19.60 points (+0.28%) against 2026-12-10. Its six-month price change was -4.44% from 2026-06-11.

**Sector participation.** 6 of 11 reporting sector ETFs rose on 2026-12-11. Communication Services led at +1.32%; Energy finished at -4.81%.

**Equity style.** On 2026-12-11 large-cap growth (+1.17%) finished 1.67 percentage points ahead of large-cap value (-0.50%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $81.91/bbl on 2026-12-10, -0.10 dollars per barrel against its own 2026-12-09 close.

**US rates.** On 2026-12-11 the 2-year par yield was 4.74% and the 10-year was 4.88%. The 2s10s spread stood at +14 bp, changing by -1 bp versus 2026-12-10.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1628.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,066.17|+19.60|+0.28%|-4.44%|2026-12-11|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|23,587.96|+253.62|+1.09%|-8.61%|2026-12-11|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,312.85|+332.73|+1.28%|-10.64%|2026-12-11|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|48,993.90|-154.69|-0.31%|-3.65%|2026-12-11|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,646.16|-6.87|-0.26%|-9.41%|2026-12-11|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|156.07|+1.87|+1.21%|-14.81%|2026-12-11|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|110.98|+1.45|+1.32%|-1.02%|2026-12-11|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|115.27|+0.91|+0.80%|-0.89%|2026-12-11|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|89.28|-0.63|-0.70%|+4.70%|2026-12-11|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|58.82|-2.97|-4.81%|+2.98%|2026-12-11|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|54.31|-0.36|-0.66%|+3.21%|2026-12-11|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|179.46|-0.18|-0.10%|+16.46%|2026-12-11|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|163.53|+1.07|+0.66%|-6.63%|2026-12-11|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|49.86|+0.11|+0.22%|-2.66%|2026-12-11|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.57|+0.20|+0.46%|-3.01%|2026-12-11|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|41.81|-1.07|-2.50%|-5.09%|2026-12-11|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|705.29|+1.79|+0.25%|-4.40%|2026-12-11|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|211.91|-0.34|-0.16%|+1.03%|2026-12-11|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|106.77|+1.23|+1.17%|-12.17%|2026-12-11|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|248.58|-1.25|-0.50%|+3.67%|2026-12-11|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|263.25|-0.88|-0.33%|-9.35%|2026-12-11|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|63.92|-0.16|-0.25%|-19.85%|2026-12-11|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|52.56|+0.17|+0.32%|-2.62%|2026-12-11|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,075.43|-45.53|-0.74%|+0.30%|2026-12-11|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,790.90|-86.40|-0.79%|+4.73%|2026-12-11|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|57,564.61|-2,249.43|-3.76%|-10.36%|2026-12-11|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,227.41|-197.02|-0.88%|-8.34%|2026-12-11|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,921.80|+202.35|+0.79%|+11.92%|2026-12-11|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,711.97|-133.73|-0.38%|+0.12%|2026-12-11|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|146.69|+0.24|+0.16%|-5.87%|2026-12-11|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|98.44|-0.06|-0.06%|-6.01%|2026-12-11|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|57.30|+0.30|+0.53%|-15.11%|2026-12-11|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|81.91|-0.10|-0.12%|+2.02%|2026-12-10|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|90.18|+0.48|+0.54%|+6.29%|2026-12-10|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.97|+0.33|+8.94%|-10.37%|2026-12-10|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,745.80|-56.00|-1.47%|-11.39%|2026-12-10|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|44.32|-1.57|-3.42%|-33.49%|2026-12-10|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.55|-0.11|-1.86%|-14.59%|2026-12-10|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|446.50|-9.00|-1.98%|-3.25%|2026-12-10|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,053.00|-211.25|-2.91%|-4.72%|2026-12-10|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|106.45|+0.03|+0.03%|—|2026-12-10|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|105.6700|+1.0200|+0.97%|+5.72%|2026-12-10|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0762|-0.0130|-1.19%|-6.71%|2026-12-11|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.5600|+0.4660|+0.29%|+0.64%|2026-12-11|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2908|-0.0143|-1.09%|-3.40%|2026-12-11|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8651|+0.0116|+1.36%|+8.14%|2026-12-11|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.43|+0.11|+0.14%|-0.80%|2026-12-11|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.73|+0.21|+0.23%|-2.77%|2026-12-11|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|81.78|+0.23|+0.28%|-4.88%|2026-12-11|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.90|-0.05|-0.05%|-4.29%|2026-12-11|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.79|+0.04|+0.04%|-4.85%|2026-12-11|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.12|+0.17|+0.22%|-4.78%|2026-12-11|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.72|+0.21|+0.23%|-2.96%|2026-12-11|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.65|-0.01|-0.01%|-4.12%|2026-12-11|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.09|-0.06|-0.07%|-6.42%|2026-12-11|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.49|+0.04|+0.20%|+0.24%|2026-12-11|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.86|+0.43|+0.46%|-2.82%|2026-12-11|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|64.55|-0.64|-0.98%|-3.44%|2026-12-11|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.55|-0.14|-0.44%|+2.64%|2026-12-11|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|340.79|+2.65|+0.78%|-11.79%|2026-12-11|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|46,876.63|-3,543.50|-7.03%|-23.71%|2026-12-10|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|23.25|-2.98|-11.36%|+19.60%|2026-12-11|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-11 versus 2026-12-10.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.29%|+0|
|2M|4.38%|+0|
|3M|4.37%|+1|
|4M|4.47%|+0|
|6M|4.55%|+1|
|1Y|4.69%|-1|
|2Y|4.74%|-4|
|3Y|4.72%|-3|
|5Y|4.73%|-5|
|7Y|4.80%|-4|
|10Y|4.88%|-5|
|20Y|5.30%|-5|
|30Y|5.26%|-4|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
