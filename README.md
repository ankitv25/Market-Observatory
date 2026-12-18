# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-18T00:13:09-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-on · evidence agreement 83/100 · as of 2026-12-17. This score is not a forecast probability.

The US equity benchmark median returned +2.77%, against +2.38% for developed ex-US and emerging-market ETFs. VIX changed -14.26%. High-yield ETF prices outpaced short Treasuries by 0.41 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Communication Services, Real Estate, US momentum, US quality, Managed futures

**US equities.** The S&P 500 reached 7,196.60 on 2026-12-17, a move of +222.52 points (+3.19%) against 2026-12-16. Its six-month price change was -3.01% from 2026-06-17.

**Sector participation.** 11 of 11 reporting sector ETFs rose on 2026-12-17. Technology led at +5.71%; Consumer Staples finished at +0.34%.

**Equity style.** On 2026-12-17 large-cap growth (+4.62%) finished 2.73 percentage points ahead of large-cap value (+1.89%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $81.51/bbl on 2026-12-17, +3.17 dollars per barrel against its own 2026-12-16 close.

**US rates.** On 2026-12-17 the 2-year par yield was 4.81% and the 10-year was 4.99%. The 2s10s spread stood at +18 bp, changing by -1 bp versus 2026-12-16.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1687.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,196.60|+222.52|+3.19%|-3.01%|2026-12-17|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,420.18|+971.68|+4.14%|-6.15%|2026-12-17|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,406.29|+1,153.61|+4.39%|-7.63%|2026-12-17|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|48,973.79|+1,057.37|+2.21%|-4.89%|2026-12-17|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,667.86|+61.09|+2.34%|-8.57%|2026-12-17|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|165.48|+8.94|+5.71%|-10.94%|2026-12-17|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|111.12|+2.32|+2.13%|+1.76%|2026-12-17|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|115.36|+2.03|+1.79%|-0.11%|2026-12-17|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|88.02|+0.30|+0.34%|+5.19%|2026-12-17|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|58.69|+1.50|+2.62%|+7.35%|2026-12-17|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|54.25|+1.08|+2.03%|+0.37%|2026-12-17|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|177.80|+1.46|+0.83%|+17.97%|2026-12-17|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|163.64|+3.52|+2.20%|-8.89%|2026-12-17|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|48.47|+0.53|+1.11%|-6.82%|2026-12-17|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.21|+0.45|+1.03%|+0.55%|2026-12-17|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|42.72|+0.76|+1.81%|-3.91%|2026-12-17|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|719.14|+22.99|+3.30%|-2.94%|2026-12-17|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|212.57|+3.61|+1.73%|+1.71%|2026-12-17|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|111.13|+4.91|+4.62%|-8.61%|2026-12-17|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|247.02|+4.58|+1.89%|+2.76%|2026-12-17|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|264.92|+6.38|+2.47%|-8.61%|2026-12-17|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.79|+2.50|+3.89%|-18.62%|2026-12-17|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|52.96|+1.41|+2.74%|-1.22%|2026-12-17|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,051.28|+102.56|+1.72%|-3.95%|2026-12-17|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,596.30|+99.70|+0.95%|+0.83%|2026-12-17|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,765.96|+1,732.85|+2.99%|-14.50%|2026-12-17|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|21,872.67|-84.14|-0.38%|-10.03%|2026-12-17|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,660.25|-6.45|-0.03%|+6.54%|2026-12-17|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,530.10|+289.00|+0.84%|-1.69%|2026-12-17|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|147.54|+3.88|+2.70%|-5.31%|2026-12-17|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|97.34|+1.67|+1.75%|-6.21%|2026-12-17|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|57.53|+1.68|+3.01%|-16.09%|2026-12-17|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|81.51|+3.17|+4.05%|+13.35%|2026-12-17|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|89.66|+3.48|+4.04%|+17.66%|2026-12-17|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.61|-0.29|-7.44%|-18.08%|2026-12-17|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,734.60|+95.80|+2.63%|-16.62%|2026-12-17|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|43.72|+1.95|+4.68%|-39.93%|2026-12-17|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.48|+0.19|+3.55%|-18.63%|2026-12-17|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|441.50|+3.75|+0.86%|-4.64%|2026-12-17|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,196.25|+224.00|+3.21%|-4.81%|2026-12-17|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|106.25|-0.48|-0.45%|—|2026-12-17|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|106.0500|-0.5700|-0.53%|+5.95%|2026-12-17|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0672|-0.0088|-0.82%|-8.08%|2026-12-17|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|162.1440|+0.3510|+0.22%|+1.08%|2026-12-17|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2760|-0.0080|-0.62%|-4.96%|2026-12-17|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8726|+0.0046|+0.53%|+10.03%|2026-12-17|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.36|-0.14|-0.17%|-0.64%|2026-12-17|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.17|-0.62|-0.68%|-3.03%|2026-12-17|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|80.58|-1.06|-1.30%|-6.66%|2026-12-17|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.55|-0.37|-0.35%|-4.11%|2026-12-17|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.45|-0.20|-0.19%|-4.89%|2026-12-17|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.26|+0.18|+0.24%|-4.35%|2026-12-17|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.27|-0.47|-0.51%|-3.10%|2026-12-17|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.52|-0.18|-0.18%|-4.17%|2026-12-17|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.99|-0.07|-0.08%|-6.53%|2026-12-17|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.55|+0.01|+0.05%|+0.39%|2026-12-17|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.91|+1.07|+1.13%|+0.31%|2026-12-17|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|63.45|+0.83|+1.33%|-3.83%|2026-12-17|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.90|+0.10|+0.31%|+4.01%|2026-12-17|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|339.19|+4.10|+1.22%|-12.71%|2026-12-17|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|43,988.54|-245.86|-0.56%|-32.94%|2026-12-16|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|20.38|-3.39|-14.26%|+10.52%|2026-12-17|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-17 versus 2026-12-16.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.31%|+1|
|2M|4.44%|+4|
|3M|4.40%|+1|
|4M|4.52%|+2|
|6M|4.60%|+2|
|1Y|4.73%|+4|
|2Y|4.81%|+10|
|3Y|4.81%|+11|
|5Y|4.82%|+9|
|7Y|4.89%|+9|
|10Y|4.99%|+9|
|20Y|5.41%|+8|
|30Y|5.38%|+8|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
