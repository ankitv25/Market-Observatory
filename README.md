# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-09T10:54:26-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 33/100 · as of 2026-12-08. This score is not a forecast probability.

The US equity benchmark median returned +0.08%, against +0.35% for developed ex-US and emerging-market ETFs. VIX changed -6.15%. High-yield ETF prices outpaced short Treasuries by 0.08 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**US equities.** The S&P 500 reached 7,257.08 on 2026-12-08, a move of +34.54 points (+0.48%) against 2026-12-07. Its six-month price change was -2.01% from 2026-06-08.

**Sector participation.** 4 of 11 reporting sector ETFs rose on 2026-12-08. Communication Services led at +1.69%; Materials finished at -1.14%.

**Equity style.** On 2026-12-08 large-cap growth (+0.50%) finished 0.08 percentage points ahead of large-cap value (+0.42%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $82.29/bbl on 2026-12-08, +0.70 dollars per barrel against its own 2026-12-07 close.

**US rates.** On 2026-12-08 the 2-year par yield was 4.83% and the 10-year was 5.01%. The 2s10s spread stood at +18 bp, changing by -4 bp versus 2026-12-07.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1633.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,257.08|+34.54|+0.48%|-2.01%|2026-12-08|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,026.11|+200.07|+0.84%|-7.34%|2026-12-08|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,691.38|+237.20|+0.90%|-9.26%|2026-12-08|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,738.80|+318.19|+0.63%|-0.09%|2026-12-08|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,716.49|-8.77|-0.32%|-4.87%|2026-12-08|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|159.55|+2.32|+1.48%|-13.37%|2026-12-08|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|111.77|+1.86|+1.69%|+0.61%|2026-12-08|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|117.19|-0.14|-0.12%|+1.56%|2026-12-08|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|91.98|-0.47|-0.51%|+10.73%|2026-12-08|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.66|+0.17|+0.27%|+7.42%|2026-12-08|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.37|+0.12|+0.21%|+8.47%|2026-12-08|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|185.10|-0.24|-0.13%|+21.26%|2026-12-08|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|166.77|-0.14|-0.08%|-3.95%|2026-12-08|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.13|-0.59|-1.14%|+2.34%|2026-12-08|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.07|-0.12|-0.27%|+0.09%|2026-12-08|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.72|-0.44|-1.00%|+0.46%|2026-12-08|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|724.36|+3.22|+0.45%|-2.01%|2026-12-08|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|217.78|+0.00|+0.00%|+4.90%|2026-12-08|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|108.65|+0.54|+0.50%|-11.65%|2026-12-08|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|257.24|+1.08|+0.42%|+8.42%|2026-12-08|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|270.49|-0.95|-0.35%|-4.79%|2026-12-08|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|65.92|+0.36|+0.55%|-16.31%|2026-12-08|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.09|+0.33|+0.61%|+1.18%|2026-12-08|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,173.87|-14.52|-0.23%|+1.84%|2026-12-08|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,951.70|-25.20|-0.23%|+5.58%|2026-12-08|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,012.33|+388.97|+0.65%|-6.27%|2026-12-08|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,443.29|-109.49|-0.49%|-8.64%|2026-12-09|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,963.35|+28.00|+0.11%|+11.71%|2026-12-09|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,425.10|+127.00|+0.36%|+2.74%|2026-12-08|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|150.69|+0.71|+0.47%|-2.73%|2026-12-08|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.55|+0.03|+0.03%|-1.29%|2026-12-08|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|58.42|+0.39|+0.67%|-11.15%|2026-12-08|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|82.29|+0.70|+0.86%|+2.62%|2026-12-08|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|90.75|+0.86|+0.96%|+6.93%|2026-12-08|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.61|+0.13|+3.74%|-18.96%|2026-12-08|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,797.10|+12.30|+0.32%|-14.90%|2026-12-08|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|45.35|+0.29|+0.64%|-35.77%|2026-12-08|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.58|+0.03|+0.61%|-15.31%|2026-12-08|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|453.50|-4.75|-1.04%|-1.57%|2026-12-08|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,261.50|+30.25|+0.42%|-3.74%|2026-12-08|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.98|-0.03|-0.03%|—|2026-12-08|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.7400|+0.1000|+0.10%|+4.69%|2026-12-08|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0871|+0.0050|+0.46%|-5.65%|2026-12-08|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.3320|-0.4080|-0.25%|+0.00%|2026-12-08|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2998|+0.0013|+0.10%|-2.53%|2026-12-08|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8523|-0.0013|-0.15%|+7.02%|2026-12-08|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.24|-0.01|-0.01%|-0.81%|2026-12-08|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.87|-0.10|-0.11%|-2.83%|2026-12-08|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|80.38|-0.25|-0.31%|-5.01%|2026-12-08|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.34|-0.02|-0.02%|-4.39%|2026-12-08|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.23|+0.02|+0.02%|-4.47%|2026-12-08|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.21|+0.05|+0.07%|-4.19%|2026-12-08|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.88|-0.13|-0.14%|-3.01%|2026-12-08|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.03|-0.25|-0.24%|-3.66%|2026-12-08|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.13|+0.18|+0.20%|-5.41%|2026-12-08|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.50|+0.01|+0.05%|+0.20%|2026-12-08|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.93|-0.32|-0.33%|+0.48%|2026-12-08|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|66.72|-0.33|-0.49%|+1.55%|2026-12-08|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.74|+0.11|+0.35%|+2.82%|2026-12-08|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|344.61|-1.77|-0.51%|-13.26%|2026-12-08|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|47,297.52|-105.91|-0.22%|-25.03%|2026-12-08|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|21.83|-1.43|-6.15%|+15.38%|2026-12-08|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-08 versus 2026-12-07.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.29%|+1|
|2M|4.36%|+0|
|3M|4.37%|+0|
|4M|4.47%|+1|
|6M|4.54%|+0|
|1Y|4.71%|+3|
|2Y|4.83%|+4|
|3Y|4.81%|+3|
|5Y|4.85%|+1|
|7Y|4.92%|+1|
|10Y|5.01%|+0|
|20Y|5.42%|+1|
|30Y|5.38%|+1|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
