# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-03T13:56:17-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 50/100 · as of 2026-12-02. This score is not a forecast probability.

The US equity benchmark median returned +0.25%, against +0.05% for developed ex-US and emerging-market ETFs. VIX changed -4.57%. High-yield ETF prices outpaced short Treasuries by 0.14 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Hang Seng, Nifty 50

**US equities.** The S&P 500 reached 7,401.26 on 2026-12-02, a move of -2.94 points (-0.04%) against 2026-12-01. Its six-month price change was -2.74% from 2026-06-02.

**Sector participation.** 7 of 11 reporting sector ETFs rose on 2026-12-02. Health Care led at +1.69%; Technology finished at -0.89%.

**Equity style.** On 2026-12-02 large-cap growth (-0.57%) finished 1.08 percentage points behind large-cap value (+0.51%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $86.99/bbl on 2026-12-02, +0.58 dollars per barrel against its own 2026-12-01 close.

**US rates.** On 2026-12-01 the 2-year par yield was 4.84% and the 10-year was 5.06%. The 2s10s spread stood at +22 bp, changing by +3 bp versus 2026-11-30.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1662.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,401.26|-2.94|-0.04%|-2.74%|2026-12-02|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,689.01|-111.04|-0.45%|-8.88%|2026-12-02|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,367.56|-156.21|-0.57%|-10.74%|2026-12-02|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|51,257.32|+321.99|+0.63%|-0.10%|2026-12-02|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,781.24|+15.18|+0.55%|-5.14%|2026-12-02|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|164.07|-1.47|-0.89%|-17.22%|2026-12-02|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|110.57|-0.32|-0.29%|-2.64%|2026-12-02|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|121.36|-0.05|-0.04%|+3.21%|2026-12-02|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|91.67|+1.15|+1.27%|+12.02%|2026-12-02|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|63.64|+0.55|+0.87%|+9.80%|2026-12-02|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|57.21|+0.37|+0.65%|+11.17%|2026-12-02|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|183.84|+3.05|+1.69%|+25.57%|2026-12-02|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|170.88|+0.86|+0.51%|-1.90%|2026-12-02|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.56|-0.14|-0.27%|+0.08%|2026-12-02|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.79|+0.23|+0.53%|+0.69%|2026-12-02|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|44.50|+0.61|+1.39%|+1.37%|2026-12-02|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|738.86|-0.19|-0.03%|-2.73%|2026-12-02|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|219.62|+1.03|+0.47%|+4.56%|2026-12-02|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|112.66|-0.65|-0.57%|-12.18%|2026-12-02|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|258.45|+1.30|+0.51%|+7.99%|2026-12-02|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|276.97|+1.45|+0.53%|-5.04%|2026-12-02|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.35|+0.05|+0.08%|-18.60%|2026-12-02|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.77|-0.13|-0.24%|+1.53%|2026-12-02|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,221.01|+10.42|+0.17%|+2.77%|2026-12-03|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,926.52|+2.42|+0.02%|+5.75%|2026-12-03|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,632.73|+276.88|+0.46%|-9.14%|2026-12-02|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,536.62|-126.73|-0.56%|-12.08%|2026-12-03|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,648.50|-21.50|-0.08%|+9.58%|2026-12-03|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,408.10|+416.30|+1.19%|+0.68%|2026-12-02|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|153.10|+0.17|+0.11%|-4.29%|2026-12-02|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.86|+0.86|+0.85%|-3.01%|2026-12-02|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|59.96|-0.46|-0.76%|-15.31%|2026-12-02|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|86.99|+0.58|+0.67%|+9.24%|2026-12-02|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|95.33|+0.54|+0.57%|+12.48%|2026-12-02|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.55|+0.07|+1.92%|-20.89%|2026-12-02|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,679.50|+51.80|+1.43%|-20.38%|2026-12-02|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|44.72|+1.45|+3.36%|-42.50%|2026-12-02|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.67|+0.08|+1.49%|-17.99%|2026-12-02|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|464.75|+4.25|+0.92%|-3.43%|2026-12-02|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,414.75|-0.50|-0.01%|-4.33%|2026-12-02|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.52|-0.17|-0.16%|—|2026-12-02|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.8400|+0.1200|+0.11%|+5.66%|2026-12-02|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0858|-0.0024|-0.22%|-6.68%|2026-12-02|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.7100|+1.0990|+0.69%|+0.67%|2026-12-02|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3015|-0.0026|-0.20%|-3.30%|2026-12-02|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8470|+0.0056|+0.67%|+7.75%|2026-12-02|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.11|-0.02|-0.02%|-1.10%|2026-12-02|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.41|-0.11|-0.12%|-4.06%|2026-12-02|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.80|-0.08|-0.10%|-6.83%|2026-12-02|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.06|-0.26|-0.25%|-5.37%|2026-12-02|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.91|+0.06|+0.06%|-5.52%|2026-12-02|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.33|+0.09|+0.12%|-4.47%|2026-12-02|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.48|-0.11|-0.12%|-4.08%|2026-12-02|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.20|+0.22|+0.21%|-3.64%|2026-12-02|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.88|-0.01|-0.01%|-6.63%|2026-12-02|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.50|+0.02|+0.10%|-0.05%|2026-12-02|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.42|+0.44|+0.46%|+0.95%|2026-12-02|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|67.19|+0.77|+1.16%|+0.76%|2026-12-02|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|32.20|+0.04|+0.12%|+2.52%|2026-12-02|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|335.41|+4.79|+1.45%|-18.58%|2026-12-02|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|58,867.99|-753.59|-1.26%|-11.75%|2026-12-02|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|18.38|-0.88|-4.57%|+16.55%|2026-12-02|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://www.federalreserve.gov/datadownload/Output.aspx?rel=H15&series=bf17364827e38702b42a58cf8eaa3f78&lastobs=300&from=&to=&filetype=csv&label=include&layout=seriescolumn) · 2026-12-01 versus 2026-11-30.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.30%|+2|
|3M|4.32%|+0|
|6M|4.52%|+2|
|1Y|4.69%|+5|
|2Y|4.84%|+10|
|3Y|4.85%|+11|
|5Y|4.89%|+13|
|7Y|4.96%|+13|
|10Y|5.06%|+13|
|20Y|5.46%|+11|
|30Y|5.41%|+10|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
