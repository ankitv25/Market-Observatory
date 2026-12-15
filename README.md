# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-15T08:22:47-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-off · evidence agreement 67/100 · as of 2026-12-14. This score is not a forecast probability.

The US equity benchmark median returned -1.06%, against -1.20% for developed ex-US and emerging-market ETFs. VIX changed +5.85%. High-yield ETF prices trailed short Treasuries by 0.05 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**US equities.** The S&P 500 reached 6,984.58 on 2026-12-14, a move of -81.59 points (-1.15%) against 2026-12-11. Its six-month price change was -6.01% from 2026-06-12.

**Sector participation.** 2 of 11 reporting sector ETFs rose on 2026-12-14. Utilities led at +0.81%; Communication Services finished at -1.92%.

**Equity style.** On 2026-12-14 large-cap growth (-1.29%) finished 0.39 percentage points behind large-cap value (-0.90%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $77.52/bbl on 2026-12-14, +0.32 dollars per barrel against its own 2026-12-11 close.

**US rates.** On 2026-12-14 the 2-year par yield was 4.72% and the 10-year was 4.86%. The 2s10s spread stood at +14 bp, changing by +0 bp versus 2026-12-11.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1628.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|6,984.58|-81.59|-1.15%|-6.01%|2026-12-14|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|23,308.75|-279.21|-1.18%|-9.97%|2026-12-14|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|25,951.63|-361.22|-1.37%|-12.43%|2026-12-14|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|48,499.55|-494.33|-1.01%|-5.28%|2026-12-14|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,620.58|-25.58|-0.97%|-10.99%|2026-12-14|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|153.19|-2.88|-1.85%|-17.10%|2026-12-14|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|108.85|-2.13|-1.92%|-2.51%|2026-12-14|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|115.43|+0.16|+0.14%|-1.00%|2026-12-14|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|89.05|-0.23|-0.26%|+3.76%|2026-12-14|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|58.28|-0.54|-0.92%|+1.27%|2026-12-14|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|53.66|-0.65|-1.20%|+0.60%|2026-12-14|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|178.40|-1.06|-0.59%|+15.99%|2026-12-14|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|162.15|-1.38|-0.84%|-7.96%|2026-12-14|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|49.10|-0.76|-1.52%|-5.90%|2026-12-14|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.54|-0.03|-0.07%|-4.01%|2026-12-14|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|42.15|+0.34|+0.81%|-5.34%|2026-12-14|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|697.43|-7.86|-1.11%|-5.98%|2026-12-14|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|210.23|-1.68|-0.79%|-0.67%|2026-12-14|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|105.39|-1.38|-1.29%|-13.34%|2026-12-14|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|246.34|-2.24|-0.90%|+1.74%|2026-12-14|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|260.92|-2.33|-0.89%|-10.93%|2026-12-14|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|63.29|-0.63|-0.99%|-21.96%|2026-12-14|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|51.82|-0.74|-1.41%|-4.44%|2026-12-14|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,075.15|-0.28|-0.00%|-1.82%|2026-12-14|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,757.70|-33.20|-0.31%|+2.73%|2026-12-14|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|58,198.21|-485.35|-0.83%|-16.04%|2026-12-15|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,126.36|-206.01|-0.92%|-10.93%|2026-12-15|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,900.60|-30.90|-0.12%|+8.58%|2026-12-15|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,394.00|-318.00|-0.92%|-1.56%|2026-12-14|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|144.99|-1.70|-1.16%|-7.34%|2026-12-14|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|97.53|-0.91|-0.92%|-7.13%|2026-12-14|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|56.46|-0.84|-1.47%|-16.82%|2026-12-14|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|77.52|+0.32|+0.41%|+1.45%|2026-12-14|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|84.78|+0.01|+0.01%|+4.82%|2026-12-14|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.94|-0.03|-0.81%|-10.25%|2026-12-14|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,689.60|-54.10|-1.45%|-14.86%|2026-12-14|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|42.12|-1.56|-3.58%|-39.75%|2026-12-14|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.31|-0.16|-2.85%|-20.52%|2026-12-14|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|445.00|+1.00|+0.23%|-2.09%|2026-12-14|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|6,991.75|-77.00|-1.09%|-7.53%|2026-12-14|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|106.91|+0.17|+0.16%|—|2026-12-14|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|105.9200|+0.4100|+0.39%|+6.19%|2026-12-14|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0785|+0.0023|+0.21%|-6.83%|2026-12-14|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.4100|-0.1500|-0.09%|+0.80%|2026-12-14|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2917|+0.0010|+0.07%|-3.70%|2026-12-14|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8626|-0.0024|-0.28%|+8.50%|2026-12-14|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.45|+0.02|+0.02%|-0.76%|2026-12-14|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|92.03|+0.30|+0.33%|-2.28%|2026-12-14|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|82.34|+0.56|+0.68%|-4.00%|2026-12-14|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|105.15|+0.25|+0.24%|-4.07%|2026-12-14|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|104.00|+0.21|+0.20%|-4.60%|2026-12-14|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.10|-0.02|-0.03%|-4.80%|2026-12-14|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.95|+0.23|+0.25%|-2.57%|2026-12-14|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.55|-0.10|-0.10%|-4.20%|2026-12-14|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.10|+0.01|+0.01%|-6.50%|2026-12-14|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.50|+0.01|+0.05%|+0.34%|2026-12-14|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.82|-0.04|-0.04%|-3.75%|2026-12-14|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|64.54|-0.01|-0.02%|-4.10%|2026-12-14|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.55|+0.00|+0.00%|+2.37%|2026-12-14|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|335.36|-5.43|-1.59%|-13.24%|2026-12-14|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|45,696.64|-1,889.13|-3.97%|-30.46%|2026-12-14|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|24.61|+1.36|+5.85%|+39.20%|2026-12-14|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-14 versus 2026-12-11.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.29%|+0|
|2M|4.39%|+1|
|3M|4.39%|+2|
|4M|4.50%|+3|
|6M|4.58%|+3|
|1Y|4.69%|+0|
|2Y|4.72%|-2|
|3Y|4.70%|-2|
|5Y|4.70%|-3|
|7Y|4.76%|-4|
|10Y|4.86%|-2|
|20Y|5.28%|-2|
|30Y|5.24%|-2|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
