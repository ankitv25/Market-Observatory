# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-29T14:56:57-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 33/100 · as of 2026-12-28. This score is not a forecast probability.

The US equity benchmark median returned -0.25%, against -0.50% for developed ex-US and emerging-market ETFs. VIX changed +4.12%. High-yield ETF prices trailed short Treasuries by 0.09 pp.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for Nikkei 225, Hang Seng, Nifty 50 Observations older than four calendar days: ^GSPTSE

**US equities.** The S&P 500 reached 7,418.97 on 2026-12-28, a move of -11.96 points (-0.16%) against 2026-12-24. Its six-month price change was +0.88% from 2026-06-26.

**Sector participation.** 4 of 11 reporting sector ETFs rose on 2026-12-28. Energy led at +0.35%; Communication Services finished at -0.87%.

**Equity style.** On 2026-12-28 large-cap growth (-0.37%) finished 0.28 percentage points behind large-cap value (-0.09%), measured by IWF and IWD.

**Energy.** The Feb 2027 WTI contract closed at $79.89/bbl on 2026-12-28, -1.04 dollars per barrel against its own 2026-12-24 close.

**US rates.** On 2026-12-28 the 2-year par yield was 4.85% and the 10-year was 5.04%. The 2s10s spread stood at +19 bp, changing by +0 bp versus 2026-12-24.

**Macro backdrop.** The latest available MRS observation is 2026-11-30. Its regime is Neutral with a composite score of -0.0589.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,418.97|-11.96|-0.16%|+0.88%|2026-12-28|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|25,090.63|-96.52|-0.38%|-0.82%|2026-12-28|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,924.63|-78.88|-0.28%|-4.10%|2026-12-28|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,481.92|-57.23|-0.11%|-2.69%|2026-12-28|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,692.19|-9.21|-0.34%|-10.56%|2026-12-28|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|167.34|-0.22|-0.13%|-7.60%|2026-12-28|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|117.00|-1.03|-0.87%|+10.19%|2026-12-28|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|118.51|-0.50|-0.42%|+3.62%|2026-12-28|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|89.29|+0.28|+0.31%|+5.41%|2026-12-28|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.30|+0.22|+0.35%|+15.71%|2026-12-28|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|55.98|-0.12|-0.21%|+4.50%|2026-12-28|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|181.35|-0.13|-0.07%|+13.10%|2026-12-28|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|169.66|+0.00|+0.00%|-6.37%|2026-12-28|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|49.87|+0.14|+0.28%|-3.35%|2026-12-28|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|45.18|+0.01|+0.02%|-0.13%|2026-12-28|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.63|-0.06|-0.14%|-5.56%|2026-12-28|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|738.58|-1.65|-0.22%|+1.32%|2026-12-28|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|217.72|-0.13|-0.06%|+3.52%|2026-12-28|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|113.78|-0.42|-0.37%|-4.42%|2026-12-28|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|255.89|-0.23|-0.09%|+5.41%|2026-12-28|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|267.21|-0.86|-0.32%|-10.88%|2026-12-28|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|67.49|+0.03|+0.04%|-17.12%|2026-12-28|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.59|+0.02|+0.04%|+2.20%|2026-12-28|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,296.88|+6.24|+0.10%|+1.05%|2026-12-29|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,945.47|+7.47|+0.07%|+4.40%|2026-12-29|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,755.81|+808.54|+1.35%|-12.54%|2026-12-29|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,496.09|+112.54|+0.50%|-2.30%|2026-12-29|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,274.85|-115.80|-0.46%|+5.55%|2026-12-29|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|35,460.30|+185.50|+0.53%|+2.08%|2026-12-24|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|151.28|-0.67|-0.44%|-1.94%|2026-12-28|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|100.21|-0.41|-0.41%|-2.27%|2026-12-28|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|56.77|-0.34|-0.60%|-15.51%|2026-12-28|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLG27.NYM/history/) · CLG27.NYM|79.89|-1.04|-1.29%|+18.87%|2026-12-28|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|90.15|-0.65|-0.72%|+25.96%|2026-12-28|
|[Natural gas](https://finance.yahoo.com/quote/NGG27.NYM/history/) · NGG27.NYM|2.77|-0.35|-11.33%|-30.81%|2026-12-28|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,603.10|-43.60|-1.20%|-14.00%|2026-12-28|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|41.89|-0.86|-2.01%|-31.31%|2026-12-28|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.45|-0.06|-1.09%|-14.47%|2026-12-28|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|437.50|-8.25|-1.85%|-4.16%|2026-12-28|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESH27.CME/history/) · ESH27.CME|7,480.25|-14.00|-0.19%|-0.83%|2026-12-28|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.86|-0.03|-0.03%|-3.75%|2026-12-28|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|106.4000|+0.3400|+0.32%|+4.97%|2026-12-28|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0698|+0.0024|+0.22%|-5.84%|2026-12-28|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.9070|+0.0980|+0.06%|+0.06%|2026-12-28|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2786|+0.0036|+0.28%|-3.05%|2026-12-28|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8625|-0.0029|-0.34%|+6.41%|2026-12-28|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.12|-0.01|-0.01%|-1.30%|2026-12-28|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.72|-0.01|-0.01%|-4.54%|2026-12-28|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.67|+0.00|+0.00%|-8.80%|2026-12-28|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.19|+0.07|+0.07%|-5.02%|2026-12-28|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.92|-0.12|-0.12%|-6.01%|2026-12-28|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.29|-0.08|-0.10%|-4.43%|2026-12-28|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.79|-0.06|-0.07%|-4.36%|2026-12-28|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|101.98|+0.22|+0.22%|-5.22%|2026-12-28|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.89|-0.07|-0.08%|-6.89%|2026-12-28|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.45|-0.04|-0.20%|+0.74%|2026-12-28|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|98.08|+0.04|+0.04%|-0.60%|2026-12-28|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|65.45|-0.29|-0.44%|-2.92%|2026-12-28|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|32.00|+0.10|+0.31%|+5.75%|2026-12-28|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|329.02|-3.42|-1.03%|-11.94%|2026-12-28|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|48,965.03|-271.96|-0.55%|-17.75%|2026-12-28|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|15.43|+0.61|+4.12%|-16.19%|2026-12-28|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-28 versus 2026-12-24.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.36%|+1|
|2M|4.49%|+1|
|3M|4.50%|+4|
|4M|4.57%|+0|
|6M|4.64%|-2|
|1Y|4.75%|-2|
|2Y|4.85%|+0|
|3Y|4.85%|+0|
|5Y|4.87%|+1|
|7Y|4.94%|+1|
|10Y|5.04%|+0|
|20Y|5.47%|+1|
|30Y|5.44%|+1|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
