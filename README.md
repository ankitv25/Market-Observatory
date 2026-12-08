# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-07T20:58:39-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** insufficient evidence · evidence agreement 33/100 · as of 2026-12-07. This score is not a forecast probability.

Only 2 of six domains are eligible, or a required equity and risk-confirmation pair is incomplete.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError). Awaiting a new source response for Euro STOXX 50, FTSE 100, Nifty 50

**US equities.** The S&P 500 reached 7,222.54 on 2026-12-07, a move of -74.53 points (-1.02%) against 2026-12-04. Its six-month price change was -2.18% from 2026-06-05.

**Sector participation.** 5 of 11 reporting sector ETFs rose on 2026-12-04. Health Care led at +1.57%; Technology finished at -3.76%.

**Equity style.** On 2026-12-04 large-cap growth (-2.80%) finished 2.60 percentage points behind large-cap value (-0.21%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $83.15/bbl on 2026-12-04, -1.21 dollars per barrel against its own 2026-12-03 close.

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
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|160.81|-6.28|-3.76%|-16.75%|2026-12-04|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|108.03|-0.60|-0.55%|-4.49%|2026-12-04|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|119.95|-0.82|-0.68%|+2.29%|2026-12-04|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|92.62|+0.92|+1.00%|+12.90%|2026-12-04|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.91|+0.08|+0.13%|+7.08%|2026-12-04|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.45|-0.15|-0.27%|+8.16%|2026-12-04|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|185.38|+2.86|+1.57%|+21.90%|2026-12-04|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|170.65|-1.65|-0.96%|-3.13%|2026-12-04|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|52.59|+0.39|+0.75%|+1.88%|2026-12-04|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.36|+0.47|+1.07%|-0.09%|2026-12-04|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|44.41|-0.24|-0.54%|+1.07%|2026-12-04|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|728.08|-11.10|-1.50%|-3.83%|2026-12-04|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|219.78|-0.16|-0.07%|+4.25%|2026-12-04|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|110.02|-3.17|-2.80%|-13.25%|2026-12-04|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|257.27|-0.53|-0.21%|+6.74%|2026-12-04|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|275.80|-0.91|-0.33%|-5.55%|2026-12-04|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|67.13|-0.77|-1.13%|-17.60%|2026-12-04|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.16|-0.51|-0.93%|-0.32%|2026-12-04|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,188.39|-13.15|-0.21%|+2.08%|2026-12-07|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,976.93|+0.63|+0.01%|+5.87%|2026-12-07|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,944.73|-1,665.17|-2.70%|-11.15%|2026-12-04|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,272.52|-264.10|-1.17%|-11.80%|2026-12-04|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,921.20|+222.30|+0.87%|+10.93%|2026-12-07|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,298.12|-160.68|-0.45%|+2.57%|2026-12-07|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|151.38|-1.97|-1.28%|-4.87%|2026-12-04|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.56|-0.45|-0.44%|-3.23%|2026-12-04|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|59.13|-1.42|-2.35%|-14.43%|2026-12-04|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|83.15|-1.21|-1.43%|+5.12%|2026-12-04|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|91.63|-1.31|-1.41%|+9.28%|2026-12-04|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.58|-0.07|-2.05%|-21.46%|2026-12-04|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,783.30|+12.40|+0.33%|-17.86%|2026-12-04|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|46.12|-0.26|-0.56%|-39.41%|2026-12-04|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.66|-0.04|-0.70%|-16.51%|2026-12-04|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|460.25|-4.75|-1.02%|-1.39%|2026-12-04|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,305.00|-110.50|-1.49%|-5.50%|2026-12-04|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.88|+0.38|+0.36%|—|2026-12-04|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.9000|-0.1400|-0.13%|+5.52%|2026-12-04|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0822|+0.0008|+0.08%|-6.81%|2026-12-07|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.7400|-0.1950|-0.12%|+0.47%|2026-12-07|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2985|+0.0019|+0.15%|-3.29%|2026-12-07|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8536|+0.0007|+0.09%|+8.20%|2026-12-07|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.24|+0.14|+0.17%|-0.96%|2026-12-04|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.88|+0.49|+0.54%|-3.44%|2026-12-04|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|80.51|+0.64|+0.80%|-5.84%|2026-12-04|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.21|+0.31|+0.30%|-5.07%|2026-12-04|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.24|+0.27|+0.26%|-5.15%|2026-12-04|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.35|+0.02|+0.03%|-4.36%|2026-12-04|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.03|+0.49|+0.54%|-3.38%|2026-12-04|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.55|+0.16|+0.15%|-3.40%|2026-12-04|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.05|+0.33|+0.37%|-6.30%|2026-12-04|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.49|-0.02|-0.10%|-0.05%|2026-12-04|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|96.64|+0.92|+0.96%|+0.56%|2026-12-04|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|67.06|+0.10|+0.15%|+0.51%|2026-12-04|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.82|-0.25|-0.78%|+1.69%|2026-12-04|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|346.91|+4.09|+1.19%|-15.65%|2026-12-04|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|46,408.95|+3,390.61|+7.88%|-23.75%|2026-12-06|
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
