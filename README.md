# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-31T17:44:43-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-off · evidence agreement 67/100 · as of 2026-12-31. This score is not a forecast probability.

The US equity benchmark median returned -0.90%, against -0.17% for developed ex-US and emerging-market ETFs. VIX changed +5.17%. High-yield ETF prices trailed short Treasuries by 0.37 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError). Awaiting a new source response for Hang Seng, Nifty 50

**US equities.** The S&P 500 reached 7,265.61 on 2026-12-31, a move of -65.83 points (-0.90%) against 2026-12-30. Its six-month price change was -3.12% from 2026-06-30.

**Sector participation.** 1 of 11 reporting sector ETFs rose on 2026-12-31. Energy led at +0.11%; Industrials finished at -1.49%.

**Equity style.** On 2026-12-31 large-cap growth (-1.07%) finished 0.40 percentage points behind large-cap value (-0.67%), measured by IWF and IWD.

**Energy.** The Feb 2027 WTI contract closed at $76.36/bbl on 2026-12-30, -2.57 dollars per barrel against its own 2026-12-29 close.

**US rates.** On 2026-12-31 the 2-year par yield was 4.98% and the 10-year was 5.21%. The 2s10s spread stood at +23 bp, changing by +0 bp versus 2026-12-30.

**Macro backdrop.** The latest available MRS observation is 2026-11-30. Its regime is Neutral with a composite score of -0.0593.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,265.61|-65.83|-0.90%|-3.12%|2026-12-31|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,493.17|-236.65|-0.96%|-6.56%|2026-12-31|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,264.36|-290.82|-1.06%|-9.95%|2026-12-31|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|49,520.78|-441.73|-0.88%|-5.35%|2026-12-31|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,621.44|-23.74|-0.90%|-13.32%|2026-12-31|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|162.99|-2.26|-1.37%|-14.45%|2026-12-31|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|113.92|-0.58|-0.51%|+6.34%|2026-12-31|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|116.83|-0.85|-0.72%|-0.38%|2026-12-31|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|87.88|-0.22|-0.25%|+5.79%|2026-12-31|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.74|+0.07|+0.11%|+18.13%|2026-12-31|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|54.90|-0.53|-0.96%|+2.41%|2026-12-31|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|179.66|-1.04|-0.58%|+13.24%|2026-12-31|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|165.39|-2.50|-1.49%|-10.71%|2026-12-31|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|48.92|-0.21|-0.43%|-3.76%|2026-12-31|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.70|-0.59|-1.33%|-0.75%|2026-12-31|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|42.62|-0.38|-0.88%|-6.00%|2026-12-31|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|723.41|-6.20|-0.85%|-3.13%|2026-12-31|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|213.32|-2.06|-0.96%|+0.26%|2026-12-31|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|110.72|-1.20|-1.07%|-10.83%|2026-12-31|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|252.09|-1.71|-0.67%|+3.98%|2026-12-31|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|259.94|-2.51|-0.96%|-13.48%|2026-12-31|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.59|-0.65|-0.97%|-22.31%|2026-12-31|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|53.45|-0.49|-0.91%|-2.57%|2026-12-31|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,311.32|+14.44|+0.23%|-0.27%|2026-12-30|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,960.29|+11.69|+0.11%|+4.41%|2026-12-31|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|61,060.46|+304.65|+0.50%|-12.85%|2026-12-30|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,773.48|+49.67|+0.22%|-0.47%|2026-12-31|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,309.90|+231.25|+0.92%|+6.05%|2026-12-31|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,173.12|-145.78|-0.41%|+0.91%|2026-12-31|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|148.71|-1.17|-0.78%|-5.26%|2026-12-31|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|99.09|-0.42|-0.42%|-4.61%|2026-12-31|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|56.42|+0.05|+0.09%|-17.53%|2026-12-31|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLG27.NYM/history/) · CLG27.NYM|76.36|-2.57|-3.26%|+12.84%|2026-12-30|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|87.03|-2.34|-2.62%|+20.57%|2026-12-30|
|[Natural gas](https://finance.yahoo.com/quote/NGG27.NYM/history/) · NGG27.NYM|2.75|-0.02|-0.65%|-30.59%|2026-12-30|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,533.60|-30.60|-0.86%|-14.45%|2026-12-30|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|40.57|-0.90|-2.18%|-33.77%|2026-12-30|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.48|+0.04|+0.81%|-14.66%|2026-12-30|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|444.00|-1.75|-0.39%|-1.55%|2026-12-30|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESH27.CME/history/) · ESH27.CME|7,391.50|-63.50|-0.85%|-3.88%|2026-12-30|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.81|+0.11|+0.10%|-3.48%|2026-12-30|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|107.0000|+0.1900|+0.18%|+5.74%|2026-12-30|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0629|-0.0047|-0.44%|-6.94%|2026-12-30|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|162.7360|+0.1530|+0.09%|+0.50%|2026-12-30|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2732|-0.0046|-0.36%|-3.94%|2026-12-30|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8679|+0.0032|+0.37%|+7.47%|2026-12-30|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|80.92|-0.23|-0.28%|-1.45%|2026-12-31|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|89.62|-0.92|-1.02%|-5.23%|2026-12-31|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|77.79|-1.38|-1.74%|-9.99%|2026-12-31|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|103.46|-0.51|-0.49%|-5.46%|2026-12-31|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|101.57|-1.10|-1.07%|-6.88%|2026-12-31|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|75.58|-0.50|-0.66%|-5.49%|2026-12-31|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|89.61|-0.95|-1.05%|-5.19%|2026-12-31|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.12|-0.49|-0.48%|-5.11%|2026-12-31|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|88.62|-0.76|-0.85%|-8.11%|2026-12-31|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.42|-0.04|-0.20%|+0.25%|2026-12-31|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.81|-1.29|-1.34%|-1.68%|2026-12-31|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|64.18|-0.70|-1.08%|-3.63%|2026-12-31|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|30.73|+0.23|+0.75%|+0.39%|2026-12-31|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|326.88|+4.65|+1.44%|-11.27%|2026-12-31|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|49,938.20|+1,905.12|+3.97%|-14.72%|2026-12-30|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|17.69|+0.87|+5.17%|+7.54%|2026-12-31|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-31 versus 2026-12-30.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.37%|+4|
|2M|4.41%|-3|
|3M|4.46%|+0|
|4M|4.56%|+1|
|6M|4.66%|+4|
|1Y|4.82%|+8|
|2Y|4.98%|+15|
|3Y|5.00%|+16|
|5Y|5.04%|+17|
|7Y|5.12%|+17|
|10Y|5.21%|+15|
|20Y|5.62%|+12|
|30Y|5.59%|+12|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
