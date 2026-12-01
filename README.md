# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-11-30T23:36:48-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** risk-on · evidence agreement 67/100 · as of 2026-11-30. This score is not a forecast probability.

The US equity benchmark median returned +0.34%, against +1.38% for developed ex-US and emerging-market ETFs. VIX changed -7.77%. High-yield ETF prices outpaced short Treasuries by 0.12 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**US equities.** The S&P 500 reached 7,344.73 on 2026-11-30, a move of +47.24 points (+0.65%) against 2026-11-27. Its six-month price change was -3.10% from 2026-05-29.

**Sector participation.** 5 of 11 reporting sector ETFs rose on 2026-11-30. Communication Services led at +1.66%; Consumer Staples finished at -1.59%.

**Equity style.** On 2026-11-30 large-cap growth (+1.80%) finished 2.26 percentage points ahead of large-cap value (-0.46%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $83.08/bbl on 2026-11-27, -0.60 dollars per barrel against its own 2026-11-25 close.

**US rates.** On 2026-11-27 the 2-year par yield was 4.69% and the 10-year was 4.94%. The 2s10s spread stood at +25 bp, changing by +1 bp versus 2026-11-25.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.166.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,344.73|+47.24|+0.65%|-3.10%|2026-11-30|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,479.21|+349.71|+1.45%|-9.24%|2026-11-30|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,065.43|+339.04|+1.27%|-10.77%|2026-11-30|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,823.73|+48.79|+0.10%|-0.41%|2026-11-30|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,751.26|+0.96|+0.03%|-5.76%|2026-11-30|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|161.85|+1.70|+1.06%|-15.27%|2026-11-30|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|109.26|+1.78|+1.66%|-5.56%|2026-11-30|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|120.29|+0.32|+0.27%|-0.48%|2026-11-30|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|91.21|-1.47|-1.59%|+10.01%|2026-11-30|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|62.22|+0.55|+0.89%|+10.53%|2026-11-30|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.87|-0.29|-0.51%|+10.26%|2026-11-30|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|183.30|-0.90|-0.49%|+22.63%|2026-11-30|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|166.95|+1.39|+0.84%|-3.57%|2026-11-30|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.84|-0.31|-0.59%|+1.35%|2026-11-30|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.69|-0.45|-1.02%|-0.68%|2026-11-30|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.56|-0.17|-0.39%|-1.94%|2026-11-30|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|732.92|+4.60|+0.63%|-3.11%|2026-11-30|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|217.70|-0.68|-0.31%|+4.25%|2026-11-30|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|111.28|+1.97|+1.80%|-12.96%|2026-11-30|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|256.78|-1.18|-0.46%|+7.91%|2026-11-30|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|273.60|-0.19|-0.07%|-5.79%|2026-11-30|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|65.06|+1.68|+2.65%|-17.60%|2026-11-30|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.57|-0.10|-0.18%|+1.29%|2026-11-30|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,092.09|+2.89|+0.05%|+0.69%|2026-11-30|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,695.20|-3.60|-0.03%|+2.75%|2026-11-30|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,070.75|+1,359.64|+2.32%|-9.44%|2026-11-30|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,902.43|+207.66|+0.92%|-9.05%|2026-11-30|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|26,150.55|+543.35|+2.12%|+11.05%|2026-11-30|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,950.81|+110.91|+0.32%|+0.52%|2026-11-30|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|151.55|+0.97|+0.64%|-4.41%|2026-11-30|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|100.43|-0.09|-0.09%|-4.17%|2026-11-30|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|59.76|+1.66|+2.86%|-12.89%|2026-11-30|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|83.08|-0.60|-0.72%|+8.15%|2026-11-27|
|[Brent crude](https://finance.yahoo.com/quote/BZF27.NYM/history/) · BZF27.NYM|95.44|+0.83|+0.88%|+14.90%|2026-11-27|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.49|-0.17|-4.57%|-19.67%|2026-11-27|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,668.50|+103.90|+2.91%|-19.90%|2026-11-27|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|43.70|+3.16|+7.81%|-43.30%|2026-11-27|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.60|+0.18|+3.30%|-14.85%|2026-11-27|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|463.00|+6.50|+1.42%|-5.94%|2026-11-27|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,308.25|+112.50|+1.56%|-4.65%|2026-11-27|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|106.53|-0.55|-0.51%|—|2026-11-27|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.0100|+0.3400|+0.33%|+4.84%|2026-11-27|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0933|-0.0039|-0.35%|-6.18%|2026-11-30|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|159.5610|+0.2800|+0.18%|+0.18%|2026-11-30|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3096|-0.0011|-0.08%|-2.59%|2026-11-30|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8366|+0.0021|+0.25%|+6.75%|2026-11-30|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.53|-0.09|-0.11%|-0.94%|2026-11-30|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|91.63|-0.03|-0.03%|-3.19%|2026-11-30|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|81.51|+0.24|+0.30%|-4.96%|2026-11-30|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|105.67|+0.00|+0.00%|-4.98%|2026-11-30|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|103.97|-0.03|-0.03%|-4.93%|2026-11-30|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.62|+0.01|+0.01%|-4.59%|2026-11-30|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|91.67|-0.10|-0.11%|-3.29%|2026-11-30|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|103.96|+0.01|+0.01%|-3.00%|2026-11-30|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|90.82|-0.32|-0.35%|-5.82%|2026-11-30|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.42|-0.01|-0.05%|-0.24%|2026-11-30|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|95.15|-1.09|-1.13%|-0.57%|2026-11-30|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|65.95|-0.05|-0.08%|-0.98%|2026-11-30|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.82|+0.16|+0.51%|+2.65%|2026-11-30|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|332.15|-2.25|-0.67%|-20.37%|2026-11-30|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|59,959.48|+638.06|+1.08%|-18.28%|2026-11-29|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|21.96|-1.85|-7.77%|+43.34%|2026-11-30|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://www.federalreserve.gov/datadownload/Output.aspx?rel=H15&series=bf17364827e38702b42a58cf8eaa3f78&lastobs=300&from=&to=&filetype=csv&label=include&layout=seriescolumn) · 2026-11-27 versus 2026-11-25.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.27%|+0|
|3M|4.35%|+1|
|6M|4.46%|+2|
|1Y|4.61%|+5|
|2Y|4.69%|+8|
|3Y|4.72%|+8|
|5Y|4.74%|+9|
|7Y|4.82%|+8|
|10Y|4.94%|+9|
|20Y|5.36%|+8|
|30Y|5.33%|+9|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
