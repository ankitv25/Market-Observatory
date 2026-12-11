# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-11T15:10:18-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-off · evidence agreement 83/100 · as of 2026-12-10. This score is not a forecast probability.

The US equity benchmark median returned -2.95%, against -3.32% for developed ex-US and emerging-market ETFs. VIX changed +26.53%. High-yield ETF prices trailed short Treasuries by 0.56 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError).

**US equities.** The S&P 500 reached 7,046.57 on 2026-12-10, a move of -211.50 points (-2.91%) against 2026-12-09. Its six-month price change was -3.03% from 2026-06-10.

**Sector participation.** 0 of 11 reporting sector ETFs rose on 2026-12-10. Consumer Staples led at -1.62%; Technology finished at -4.15%.

**Equity style.** On 2026-12-10 large-cap growth (-3.29%) finished 0.64 percentage points behind large-cap value (-2.65%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $81.91/bbl on 2026-12-10, -0.10 dollars per barrel against its own 2026-12-09 close.

**US rates.** On 2026-12-10 the 2-year par yield was 4.78% and the 10-year was 4.93%. The 2s10s spread stood at +15 bp, changing by +1 bp versus 2026-12-09.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1628.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,046.57|-211.50|-2.91%|-3.03%|2026-12-10|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|23,334.34|-729.04|-3.03%|-7.29%|2026-12-10|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|25,980.12|-872.32|-3.25%|-8.87%|2026-12-10|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|49,148.59|-1,586.58|-3.13%|-1.54%|2026-12-10|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,653.03|-81.83|-2.99%|-6.43%|2026-12-10|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|154.20|-6.67|-4.15%|-12.70%|2026-12-10|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|109.53|-1.81|-1.63%|-1.33%|2026-12-10|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|114.36|-2.35|-2.01%|+0.77%|2026-12-10|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|89.91|-1.48|-1.62%|+5.17%|2026-12-10|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|61.79|-1.03|-1.64%|+6.08%|2026-12-10|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|54.67|-1.53|-2.72%|+4.67%|2026-12-10|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|179.64|-4.17|-2.27%|+17.53%|2026-12-10|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|162.46|-6.12|-3.63%|-4.24%|2026-12-10|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|49.75|-2.03|-3.92%|+0.30%|2026-12-10|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.37|-0.83|-1.88%|-3.60%|2026-12-10|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|42.88|-0.84|-1.92%|-2.55%|2026-12-10|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|703.50|-21.25|-2.93%|-3.02%|2026-12-10|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|212.25|-6.01|-2.75%|+2.77%|2026-12-10|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|105.54|-3.59|-3.29%|-11.82%|2026-12-10|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|249.83|-6.81|-2.65%|+6.20%|2026-12-10|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|264.13|-8.31|-3.05%|-6.35%|2026-12-10|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|64.08|-2.34|-3.52%|-15.94%|2026-12-10|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|52.39|-1.72|-3.18%|-1.30%|2026-12-10|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,075.43|-45.53|-0.74%|+0.30%|2026-12-11|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,790.92|-86.38|-0.79%|+4.73%|2026-12-11|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,814.04|+459.05|+0.77%|-6.80%|2026-12-10|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,424.43|-18.86|-0.08%|-8.13%|2026-12-10|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,719.45|-243.90|-0.94%|+10.79%|2026-12-10|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,845.70|-833.50|-2.34%|+2.03%|2026-12-10|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|146.45|-4.52|-2.99%|-3.80%|2026-12-10|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|98.50|-3.30|-3.24%|-3.02%|2026-12-10|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|57.00|-2.00|-3.39%|-11.85%|2026-12-10|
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
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0892|+0.0026|+0.24%|-5.58%|2026-12-10|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.0940|+0.3600|+0.22%|+0.44%|2026-12-10|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3050|+0.0034|+0.26%|-2.41%|2026-12-10|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8534|-0.0024|-0.28%|+6.78%|2026-12-10|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.32|+0.04|+0.05%|-0.76%|2026-12-10|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.52|+0.26|+0.28%|-2.32%|2026-12-10|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|81.55|+0.48|+0.59%|-3.92%|2026-12-10|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.95|+0.21|+0.20%|-3.90%|2026-12-10|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.75|+0.09|+0.09%|-4.08%|2026-12-10|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|75.95|-0.39|-0.51%|-4.43%|2026-12-10|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.51|+0.24|+0.26%|-2.56%|2026-12-10|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.66|-0.36|-0.35%|-3.89%|2026-12-10|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.15|-0.29|-0.32%|-5.45%|2026-12-10|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.45|-0.06|-0.29%|+0.15%|2026-12-10|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.43|-1.85|-1.92%|-3.33%|2026-12-10|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|65.19|-1.42|-2.13%|-1.30%|2026-12-10|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.69|+0.20|+0.64%|+2.89%|2026-12-10|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|338.14|-14.57|-4.13%|-9.73%|2026-12-10|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|46,876.63|-3,543.50|-7.03%|-23.71%|2026-12-10|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|26.23|+5.50|+26.53%|+18.05%|2026-12-10|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-10 versus 2026-12-09.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.29%|-1|
|2M|4.38%|+3|
|3M|4.36%|-2|
|4M|4.47%|-1|
|6M|4.54%|+0|
|1Y|4.70%|+0|
|2Y|4.78%|+0|
|3Y|4.75%|+1|
|5Y|4.78%|+0|
|7Y|4.84%|+0|
|10Y|4.93%|+1|
|20Y|5.35%|+0|
|30Y|5.30%|-1|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
