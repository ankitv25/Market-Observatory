# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-22T12:27:46-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 50/100 · as of 2026-12-21. This score is not a forecast probability.

The US equity benchmark median returned +0.49%, against +0.93% for developed ex-US and emerging-market ETFs. VIX changed -2.24%. High-yield ETF prices outpaced short Treasuries by 0.23 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError). Awaiting a new source response for Nikkei 225, Hang Seng

**US equities.** The S&P 500 reached 7,349.16 on 2026-12-21, a move of +47.83 points (+0.66%) against 2026-12-18. Its six-month price change was -2.02% from 2026-06-18.

**Sector participation.** 6 of 11 reporting sector ETFs rose on 2026-12-21. Communication Services led at +1.09%; Consumer Staples finished at -2.11%.

**Equity style.** On 2026-12-21 large-cap growth (+0.74%) finished 0.23 percentage points ahead of large-cap value (+0.52%), measured by IWF and IWD.

**Energy.** The Feb 2027 WTI contract closed at $81.67/bbl on 2026-12-21, +0.98 dollars per barrel against its own 2026-12-18 close.

**US rates.** On 2026-12-21 the 2-year par yield was 4.86% and the 10-year was 5.02%. The 2s10s spread stood at +16 bp, changing by -1 bp versus 2026-12-18.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1687.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,349.16|+47.83|+0.66%|-2.02%|2026-12-21|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|25,017.28|+129.10|+0.52%|-5.66%|2026-12-21|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,897.92|+71.16|+0.26%|-8.25%|2026-12-21|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|49,799.83|+225.20|+0.45%|-3.42%|2026-12-21|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,695.66|+8.49|+0.32%|-9.53%|2026-12-21|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|168.59|+0.32|+0.19%|-11.94%|2026-12-21|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|115.23|+1.24|+1.09%|+5.28%|2026-12-21|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|117.54|-0.13|-0.11%|+0.32%|2026-12-21|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|87.26|-1.88|-2.11%|+4.75%|2026-12-21|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|60.55|+0.50|+0.83%|+12.61%|2026-12-21|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|54.95|+0.04|+0.07%|+2.58%|2026-12-21|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|178.06|+0.02|+0.01%|+19.18%|2026-12-21|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|166.75|+0.77|+0.46%|-7.83%|2026-12-21|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|48.85|-0.11|-0.22%|-5.71%|2026-12-21|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.94|-0.36|-0.81%|+0.18%|2026-12-21|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|42.84|-0.13|-0.30%|-4.29%|2026-12-21|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|731.48|+4.09|+0.56%|-2.04%|2026-12-21|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|214.79|-0.25|-0.12%|+2.30%|2026-12-21|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|113.65|+0.84|+0.74%|-7.74%|2026-12-21|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|251.73|+1.30|+0.52%|+3.94%|2026-12-21|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|267.59|+0.78|+0.29%|-9.47%|2026-12-21|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|67.32|+0.06|+0.09%|-20.45%|2026-12-21|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|53.85|+0.11|+0.20%|-0.23%|2026-12-21|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,173.03|+12.77|+0.21%|-2.19%|2026-12-22|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,802.32|+48.82|+0.45%|+3.49%|2026-12-22|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|61,013.60|-425.16|-0.69%|-15.67%|2026-12-22|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,230.68|+15.88|+0.07%|-6.47%|2026-12-22|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,465.20|-97.35|-0.38%|+5.65%|2026-12-22|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,956.60|+177.30|+0.51%|-0.04%|2026-12-21|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|150.14|+1.13|+0.76%|-4.82%|2026-12-21|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|98.63|+0.97|+0.99%|-5.54%|2026-12-21|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|57.54|+0.49|+0.86%|-18.72%|2026-12-21|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLG27.NYM/history/) · CLG27.NYM|81.67|+0.98|+1.21%|+14.72%|2026-12-21|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|90.61|+0.59|+0.66%|+18.90%|2026-12-21|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.50|-0.07|-2.02%|-21.74%|2026-12-21|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,635.90|-42.00|-1.14%|-16.27%|2026-12-21|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|42.31|-0.83|-1.93%|-38.03%|2026-12-21|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.48|+0.03|+0.60%|-17.25%|2026-12-21|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|448.75|+7.50|+1.70%|-1.97%|2026-12-21|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESH27.CME/history/) · ESH27.CME|7,414.75|+42.75|+0.58%|-3.88%|2026-12-21|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.98|-0.22|-0.21%|-3.07%|2026-12-21|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|106.1600|-0.1300|-0.12%|+5.27%|2026-12-21|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0681|-0.0050|-0.47%|-6.79%|2026-12-21|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.6910|+0.1950|+0.12%|+0.25%|2026-12-21|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2783|-0.0009|-0.07%|-3.17%|2026-12-21|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8683|+0.0015|+0.17%|+7.87%|2026-12-21|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.05|-0.06|-0.07%|-1.15%|2026-12-21|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.72|-0.23|-0.25%|-3.86%|2026-12-21|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.98|-0.36|-0.45%|-7.80%|2026-12-21|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.08|-0.15|-0.14%|-4.85%|2026-12-21|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.97|-0.23|-0.22%|-5.59%|2026-12-21|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.16|+0.12|+0.16%|-4.81%|2026-12-21|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.66|-0.33|-0.36%|-4.04%|2026-12-21|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|101.86|-0.35|-0.34%|-5.10%|2026-12-21|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.69|-0.03|-0.03%|-7.28%|2026-12-21|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.45|-0.11|-0.54%|-0.05%|2026-12-21|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.44|-0.52|-0.54%|-0.13%|2026-12-21|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|64.37|+0.38|+0.59%|-3.00%|2026-12-21|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.99|-0.03|-0.09%|+3.46%|2026-12-21|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|331.29|-2.70|-0.81%|-14.42%|2026-12-21|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|44,984.32|-1,422.01|-3.06%|-28.86%|2026-12-21|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|17.00|-0.39|-2.24%|+3.66%|2026-12-21|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-21 versus 2026-12-18.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.31%|+0|
|2M|4.45%|+1|
|3M|4.45%|+3|
|4M|4.54%|+2|
|6M|4.65%|+4|
|1Y|4.76%|+2|
|2Y|4.86%|+5|
|3Y|4.86%|+4|
|5Y|4.86%|+4|
|7Y|4.93%|+5|
|10Y|5.02%|+4|
|20Y|5.44%|+3|
|30Y|5.41%|+4|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
