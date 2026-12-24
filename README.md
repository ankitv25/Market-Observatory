# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-24T10:44:21-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-on · evidence agreement 67/100 · as of 2026-12-23. This score is not a forecast probability.

The US equity benchmark median returned +0.63%, against +0.55% for developed ex-US and emerging-market ETFs. VIX changed -9.63%. High-yield ETF prices outpaced short Treasuries by 0.09 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Nikkei 225

**US equities.** The S&P 500 reached 7,378.44 on 2026-12-23, a move of +60.37 points (+0.82%) against 2026-12-22. Its six-month price change was +0.18% from 2026-06-23.

**Sector participation.** 11 of 11 reporting sector ETFs rose on 2026-12-23. Industrials led at +1.28%; Energy finished at +0.15%.

**Equity style.** On 2026-12-23 large-cap growth (+1.13%) finished 0.59 percentage points ahead of large-cap value (+0.54%), measured by IWF and IWD.

**Energy.** The Feb 2027 WTI contract closed at $81.29/bbl on 2026-12-23, -3.05 dollars per barrel against its own 2026-12-22 close.

**US rates.** On 2026-12-23 the 2-year par yield was 4.86% and the 10-year was 5.03%. The 2s10s spread stood at +17 bp, changing by +0 bp versus 2026-12-22.

**Macro backdrop.** The latest available MRS observation is 2026-11-30. Its regime is Neutral with a composite score of -0.0589.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,378.44|+60.37|+0.82%|+0.18%|2026-12-23|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|25,028.96|+282.98|+1.14%|-2.18%|2026-12-23|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,865.04|+336.78|+1.22%|-5.05%|2026-12-23|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,106.46|+325.23|+0.65%|-3.02%|2026-12-23|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,688.78|+11.91|+0.44%|-9.64%|2026-12-23|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|166.81|+2.07|+1.26%|-9.44%|2026-12-23|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|116.62|+0.39|+0.34%|+8.72%|2026-12-23|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|118.39|+0.31|+0.26%|+4.07%|2026-12-23|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|88.37|+0.41|+0.47%|+5.55%|2026-12-23|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|61.54|+0.09|+0.15%|+13.00%|2026-12-23|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|55.52|+0.27|+0.49%|+3.04%|2026-12-23|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|179.76|+1.22|+0.68%|+18.12%|2026-12-23|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|168.57|+2.13|+1.28%|-5.38%|2026-12-23|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|49.31|+0.42|+0.86%|-3.07%|2026-12-23|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.64|+0.40|+0.90%|+0.00%|2026-12-23|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.35|+0.26|+0.60%|-3.82%|2026-12-23|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|734.44|+5.74|+0.79%|+0.12%|2026-12-23|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|216.06|+1.54|+0.72%|+3.43%|2026-12-23|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|113.47|+1.27|+1.13%|-5.29%|2026-12-23|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|253.91|+1.37|+0.54%|+5.38%|2026-12-23|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|266.77|+1.19|+0.45%|-9.67%|2026-12-23|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|67.23|+0.66|+0.99%|-18.45%|2026-12-23|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.14|+0.42|+0.78%|+1.67%|2026-12-23|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,241.50|+68.47|+1.11%|+0.18%|2026-12-23|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,946.32|+38.92|+0.36%|+4.63%|2026-12-24|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,615.39|+418.76|+0.70%|-12.37%|2026-12-24|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,697.41|+103.92|+0.46%|-3.05%|2026-12-24|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,280.40|-245.60|-0.96%|+5.24%|2026-12-24|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,274.80|+322.60|+0.92%|+0.99%|2026-12-23|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|150.76|+1.19|+0.80%|-2.38%|2026-12-23|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|99.75|+0.65|+0.66%|-2.64%|2026-12-23|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|56.94|+0.25|+0.44%|-15.23%|2026-12-23|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLG27.NYM/history/) · CLG27.NYM|81.29|-3.05|-3.62%|+16.56%|2026-12-23|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|90.65|-3.25|-3.46%|+21.56%|2026-12-23|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.54|-0.04|-1.01%|-18.96%|2026-12-23|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,618.60|+11.30|+0.31%|-14.74%|2026-12-23|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|41.81|+0.46|+1.12%|-34.60%|2026-12-23|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.47|+0.02|+0.32%|-14.33%|2026-12-23|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|447.00|+4.25|+0.96%|-1.05%|2026-12-23|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESH27.CME/history/) · ESH27.CME|7,441.50|+58.00|+0.79%|-1.86%|2026-12-23|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.89|-0.09|-0.09%|-2.92%|2026-12-23|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|106.3700|+0.2600|+0.25%|+4.89%|2026-12-23|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0703|-0.0004|-0.03%|-6.34%|2026-12-23|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.6090|-0.0830|-0.05%|+0.02%|2026-12-23|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2798|+0.0020|+0.15%|-3.39%|2026-12-23|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8648|-0.0009|-0.10%|+6.93%|2026-12-23|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.08|+0.01|+0.01%|-1.09%|2026-12-23|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.75|-0.01|-0.01%|-3.58%|2026-12-23|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.89|+0.01|+0.01%|-7.32%|2026-12-23|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.24|+0.05|+0.05%|-4.28%|2026-12-23|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.03|+0.11|+0.11%|-5.40%|2026-12-23|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.20|+0.08|+0.11%|-4.59%|2026-12-23|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.83|+0.11|+0.12%|-3.72%|2026-12-23|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|101.49|+0.09|+0.09%|-5.38%|2026-12-23|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.93|+0.12|+0.13%|-6.58%|2026-12-23|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.47|+0.03|+0.15%|+0.64%|2026-12-23|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|96.93|+0.87|+0.91%|-0.95%|2026-12-23|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|65.13|+0.30|+0.46%|-1.85%|2026-12-23|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|32.00|+0.02|+0.06%|+4.68%|2026-12-23|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|331.31|+1.63|+0.49%|-12.19%|2026-12-23|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|46,998.79|-984.73|-2.05%|-25.00%|2026-12-23|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|15.68|-1.67|-9.63%|-19.55%|2026-12-23|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-23 versus 2026-12-22.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.35%|+1|
|2M|4.46%|+1|
|3M|4.46%|+1|
|4M|4.57%|+2|
|6M|4.66%|+1|
|1Y|4.75%|+1|
|2Y|4.86%|+1|
|3Y|4.86%|+1|
|5Y|4.87%|+1|
|7Y|4.93%|+1|
|10Y|5.03%|+1|
|20Y|5.45%|+1|
|30Y|5.42%|+1|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
