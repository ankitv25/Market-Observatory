# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-04T18:59:05-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-off · evidence agreement 67/100 · as of 2026-12-04. This score is not a forecast probability.

The US equity benchmark median returned -0.84%, against -1.39% for developed ex-US and emerging-market ETFs. VIX changed +17.39%. High-yield ETF prices trailed short Treasuries by 0.15 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Euro STOXX 50, Nikkei 225, Hang Seng, Nifty 50

**US equities.** The S&P 500 reached 7,297.07 on 2026-12-04, a move of -108.91 points (-1.47%) against 2026-12-03. Its six-month price change was -3.79% from 2026-06-04.

**Sector participation.** 5 of 11 reporting sector ETFs rose on 2026-12-04. Health Care led at +1.57%; Technology finished at -3.76%.

**Equity style.** On 2026-12-04 large-cap growth (-2.80%) finished 2.60 percentage points behind large-cap value (-0.21%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $84.36/bbl on 2026-12-03, -2.63 dollars per barrel against its own 2026-12-02 close.

**US rates.** On 2026-12-03 the 2-year par yield was 4.86% and the 10-year was 5.08%. The 2s10s spread stood at +22 bp, changing by +1 bp versus 2026-12-02.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1633.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,297.07|-108.91|-1.47%|-3.79%|2026-12-04|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,186.78|-586.24|-2.37%|-9.85%|2026-12-04|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,895.39|-715.60|-2.59%|-11.55%|2026-12-04|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,760.79|-396.08|-0.77%|-1.55%|2026-12-04|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,772.90|-5.80|-0.21%|-5.53%|2026-12-04|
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
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,201.54|-19.47|-0.31%|+1.61%|2026-12-04|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,976.26|+49.76|+0.46%|+5.95%|2026-12-04|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,944.73|-1,665.17|-2.70%|-11.15%|2026-12-04|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,272.52|-264.10|-1.17%|-11.80%|2026-12-04|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,698.90|+50.40|+0.20%|+9.75%|2026-12-04|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,458.83|-12.77|-0.04%|+0.69%|2026-12-04|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|151.38|-1.97|-1.28%|-4.87%|2026-12-04|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.56|-0.45|-0.44%|-3.23%|2026-12-04|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|59.13|-1.42|-2.35%|-14.43%|2026-12-04|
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
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|52,760.89|-6,107.10|-10.37%|-17.58%|2026-12-03|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|21.67|+3.21|+17.39%|+40.71%|2026-12-04|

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
