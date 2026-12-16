# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-16T18:28:35-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-on · evidence agreement 67/100 · as of 2026-12-16. This score is not a forecast probability.

The US equity benchmark median returned +1.00%, against +0.89% for developed ex-US and emerging-market ETFs. VIX changed -6.42%. High-yield ETF prices outpaced short Treasuries by 0.01 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Euro STOXX 50, Nikkei 225, Hang Seng, Nifty 50

**US equities.** The S&P 500 reached 6,974.08 on 2026-12-16, a move of +80.62 points (+1.17%) against 2026-12-15. Its six-month price change was -7.15% from 2026-06-16.

**Sector participation.** 8 of 11 reporting sector ETFs rose on 2026-12-16. Technology led at +2.99%; Consumer Discretionary finished at -0.29%.

**Equity style.** On 2026-12-16 large-cap growth (+1.90%) finished 1.56 percentage points ahead of large-cap value (+0.34%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $76.08/bbl on 2026-12-15, -1.44 dollars per barrel against its own 2026-12-14 close.

**US rates.** On 2026-12-16 the 2-year par yield was 4.71% and the 10-year was 4.90%. The 2s10s spread stood at +19 bp, changing by +2 bp versus 2026-12-15.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1687.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|6,974.08|+80.62|+1.17%|-7.15%|2026-12-16|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|23,448.50|+342.07|+1.48%|-11.10%|2026-12-16|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,252.68|+524.20|+2.04%|-12.40%|2026-12-16|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|47,916.42|+202.91|+0.43%|-7.85%|2026-12-16|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,606.77|+21.22|+0.82%|-11.31%|2026-12-16|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|156.54|+4.54|+2.99%|-16.04%|2026-12-16|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|108.80|+0.79|+0.73%|-3.13%|2026-12-16|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|113.33|-0.33|-0.29%|-4.33%|2026-12-16|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|87.72|-0.18|-0.20%|+2.49%|2026-12-16|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|57.19|+0.23|+0.40%|+3.31%|2026-12-16|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|53.17|+0.36|+0.68%|-2.17%|2026-12-16|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|176.34|+0.45|+0.26%|+15.30%|2026-12-16|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|160.12|+0.93|+0.58%|-10.97%|2026-12-16|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|47.94|-0.06|-0.13%|-9.07%|2026-12-16|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.76|+0.25|+0.57%|-2.97%|2026-12-16|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|41.96|+0.07|+0.17%|-6.88%|2026-12-16|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|696.15|+7.58|+1.10%|-7.22%|2026-12-16|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|208.96|+1.52|+0.73%|-1.51%|2026-12-16|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|106.22|+1.98|+1.90%|-13.89%|2026-12-16|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|242.44|+0.81|+0.34%|-0.21%|2026-12-16|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|258.54|+1.97|+0.77%|-11.48%|2026-12-16|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|64.29|+1.71|+2.73%|-21.13%|2026-12-16|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|51.55|+0.71|+1.40%|-5.31%|2026-12-16|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|5,948.72|-59.58|-0.99%|-4.93%|2026-12-16|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,496.61|-108.29|-1.02%|+0.02%|2026-12-16|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|58,033.11|-165.10|-0.28%|-16.38%|2026-12-16|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|21,956.81|-169.55|-0.77%|-10.36%|2026-12-16|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,666.70|-233.90|-0.90%|+6.99%|2026-12-16|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,241.10|+20.20|+0.06%|-3.25%|2026-12-16|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|143.66|+1.15|+0.81%|-8.69%|2026-12-16|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|95.67|-0.15|-0.16%|-8.28%|2026-12-16|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|55.85|+1.06|+1.93%|-18.63%|2026-12-16|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|76.08|-1.44|-1.86%|+2.94%|2026-12-15|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|83.17|-1.61|-1.90%|+6.30%|2026-12-15|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.85|-0.09|-2.21%|-11.77%|2026-12-15|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,738.10|+48.50|+1.31%|-15.96%|2026-12-15|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|43.33|+1.22|+2.88%|-39.97%|2026-12-15|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.32|+0.01|+0.13%|-21.09%|2026-12-15|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|443.75|-1.25|-0.28%|-2.58%|2026-12-15|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|6,899.00|-92.75|-1.33%|-10.30%|2026-12-15|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|107.08|+0.17|+0.16%|—|2026-12-15|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|105.7200|-0.2000|-0.19%|+6.11%|2026-12-15|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0743|-0.0042|-0.39%|-7.41%|2026-12-15|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.7620|+0.3520|+0.22%|+1.13%|2026-12-15|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2849|-0.0069|-0.53%|-4.47%|2026-12-15|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8666|+0.0040|+0.46%|+9.15%|2026-12-15|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.50|+0.00|+0.00%|-0.77%|2026-12-16|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.79|-0.38|-0.41%|-2.89%|2026-12-16|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|81.64|-0.69|-0.84%|-5.28%|2026-12-16|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.92|-0.15|-0.14%|-4.41%|2026-12-16|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.65|-0.42|-0.40%|-5.01%|2026-12-16|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.08|+0.01|+0.01%|-4.94%|2026-12-16|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.74|-0.28|-0.30%|-3.13%|2026-12-16|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.70|+0.14|+0.14%|-4.17%|2026-12-16|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.06|+0.03|+0.03%|-6.84%|2026-12-16|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.54|+0.04|+0.20%|+0.20%|2026-12-16|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.84|+0.22|+0.23%|-3.28%|2026-12-16|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|62.62|-0.35|-0.56%|-6.16%|2026-12-16|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.80|+0.36|+1.15%|+3.82%|2026-12-16|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|335.09|-4.04|-1.19%|-15.73%|2026-12-16|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|44,234.39|-1,462.25|-3.20%|-33.27%|2026-12-15|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|23.77|-1.63|-6.42%|+44.85%|2026-12-16|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-16 versus 2026-12-15.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.30%|+0|
|2M|4.40%|+1|
|3M|4.39%|+0|
|4M|4.50%|+1|
|6M|4.58%|+0|
|1Y|4.69%|+2|
|2Y|4.71%|+4|
|3Y|4.70%|+4|
|5Y|4.73%|+7|
|7Y|4.80%|+7|
|10Y|4.90%|+6|
|20Y|5.33%|+6|
|30Y|5.30%|+6|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
