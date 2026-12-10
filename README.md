# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-09T23:59:50-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-on · evidence agreement 83/100 · as of 2026-12-09. This score is not a forecast probability.

The US equity benchmark median returned +0.34%, against +0.62% for developed ex-US and emerging-market ETFs. VIX changed -5.04%. High-yield ETF prices outpaced short Treasuries by 0.12 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError).

**US equities.** The S&P 500 reached 7,258.07 on 2026-12-09, a move of +0.99 points (+0.01%) against 2026-12-08. Its six-month price change was -1.74% from 2026-06-09.

**Sector participation.** 5 of 11 reporting sector ETFs rose on 2026-12-09. Materials led at +1.27%; Health Care finished at -0.70%.

**Equity style.** On 2026-12-09 large-cap growth (+0.44%) finished 0.68 percentage points ahead of large-cap value (-0.23%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $82.29/bbl on 2026-12-08, +0.70 dollars per barrel against its own 2026-12-07 close.

**US rates.** On 2026-12-09 the 2-year par yield was 4.78% and the 10-year was 4.92%. The 2s10s spread stood at +14 bp, changing by -4 bp versus 2026-12-08.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1633.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,258.07|+0.99|+0.01%|-1.74%|2026-12-09|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,063.38|+37.27|+0.16%|-6.29%|2026-12-09|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|26,852.44|+161.06|+0.60%|-7.67%|2026-12-09|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,735.17|-3.63|-0.01%|-0.27%|2026-12-09|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,734.85|+18.36|+0.68%|-4.61%|2026-12-09|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|160.87|+1.32|+0.83%|-11.01%|2026-12-09|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|111.34|-0.43|-0.38%|-0.13%|2026-12-09|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|116.71|-0.48|-0.41%|+0.72%|2026-12-09|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|91.39|-0.59|-0.64%|+8.67%|2026-12-09|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.82|+0.16|+0.26%|+9.46%|2026-12-09|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.20|-0.17|-0.30%|+7.13%|2026-12-09|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|183.81|-1.29|-0.70%|+18.92%|2026-12-09|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|168.58|+1.81|+1.09%|-4.00%|2026-12-09|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.78|+0.65|+1.27%|+1.99%|2026-12-09|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.20|+0.13|+0.29%|-1.71%|2026-12-09|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.72|+0.00|+0.00%|-0.59%|2026-12-09|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|724.75|+0.39|+0.05%|-1.67%|2026-12-09|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|218.26|+0.48|+0.22%|+4.34%|2026-12-09|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|109.13|+0.48|+0.44%|-10.56%|2026-12-09|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|256.64|-0.60|-0.23%|+7.75%|2026-12-09|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|272.44|+1.95|+0.72%|-4.41%|2026-12-09|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.42|+0.50|+0.76%|-14.75%|2026-12-09|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.11|+0.02|+0.04%|+1.08%|2026-12-09|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,210.30|+36.43|+0.59%|+2.65%|2026-12-09|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,978.20|+26.50|+0.24%|+7.34%|2026-12-09|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|59,354.99|-657.34|-1.10%|-9.27%|2026-12-09|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,443.29|-109.49|-0.49%|-8.64%|2026-12-09|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,963.35|+28.00|+0.11%|+11.71%|2026-12-09|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,679.24|+254.14|+0.72%|+3.68%|2026-12-09|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|150.97|+0.28|+0.19%|-2.35%|2026-12-09|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.80|+0.25|+0.25%|-1.07%|2026-12-09|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|59.00|+0.58|+0.99%|-10.36%|2026-12-09|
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
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0866|-0.0005|-0.05%|-5.75%|2026-12-09|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|160.7340|+0.4020|+0.25%|+0.35%|2026-12-09|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3016|+0.0018|+0.14%|-2.38%|2026-12-09|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8558|+0.0035|+0.41%|+7.22%|2026-12-09|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.28|+0.04|+0.05%|-0.81%|2026-12-09|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.26|+0.39|+0.43%|-2.69%|2026-12-09|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|81.07|+0.69|+0.86%|-4.76%|2026-12-09|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.74|+0.40|+0.38%|-4.19%|2026-12-09|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.66|+0.43|+0.42%|-4.38%|2026-12-09|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.34|+0.13|+0.17%|-4.12%|2026-12-09|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.27|+0.39|+0.43%|-2.79%|2026-12-09|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.02|-0.01|-0.01%|-3.76%|2026-12-09|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.44|+0.31|+0.34%|-5.47%|2026-12-09|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.51|+0.01|+0.05%|+0.20%|2026-12-09|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|96.28|+0.35|+0.36%|-1.42%|2026-12-09|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|66.61|-0.11|-0.16%|+0.94%|2026-12-09|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.49|-0.25|-0.79%|+2.31%|2026-12-09|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|352.71|+8.10|+2.35%|-9.74%|2026-12-09|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|47,297.52|-105.91|-0.22%|-25.03%|2026-12-08|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|20.73|-1.10|-5.04%|+4.33%|2026-12-09|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-09 versus 2026-12-08.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.30%|+1|
|2M|4.35%|-1|
|3M|4.38%|+1|
|4M|4.48%|+1|
|6M|4.54%|+0|
|1Y|4.70%|-1|
|2Y|4.78%|-5|
|3Y|4.74%|-7|
|5Y|4.78%|-7|
|7Y|4.84%|-8|
|10Y|4.92%|-9|
|20Y|5.35%|-7|
|30Y|5.31%|-7|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
