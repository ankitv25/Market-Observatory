# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-02T05:51:25-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 50/100 · as of 2026-12-01. This score is not a forecast probability.

The US equity benchmark median returned +0.67%, against +0.84% for developed ex-US and emerging-market ETFs. VIX changed -12.30%. High-yield ETF prices trailed short Treasuries by 0.01 pp. The counterweight is small-cap and equal-weight participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Macro unavailable (HTTPError). Portfolio books unavailable (HTTPError). Awaiting a new source response for Brent crude

**US equities.** The S&P 500 reached 7,404.20 on 2026-12-01, a move of +59.47 points (+0.81%) against 2026-11-30. Its six-month price change was -2.58% from 2026-06-01.

**Sector participation.** 6 of 11 reporting sector ETFs rose on 2026-12-01. Technology led at +2.28%; Health Care finished at -1.37%.

**Equity style.** On 2026-12-01 large-cap growth (+1.82%) finished 1.68 percentage points ahead of large-cap value (+0.14%), measured by IWF and IWD.

**Energy.** The Jan 2027 WTI contract closed at $86.41/bbl on 2026-12-01, +4.01 dollars per barrel against its own 2026-11-30 close.

**US rates.** On 2026-11-30 the 2-year par yield was 4.74% and the 10-year was 4.93%. The 2s10s spread stood at +19 bp, changing by -6 bp versus 2026-11-27.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.166.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,404.20|+59.47|+0.81%|-2.58%|2026-12-01|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,800.05|+320.84|+1.31%|-8.44%|2026-12-01|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,523.77|+458.34|+1.69%|-9.80%|2026-12-01|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|50,935.33|+111.60|+0.22%|-0.28%|2026-12-01|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,766.06|+14.80|+0.54%|-4.81%|2026-12-01|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|165.54|+3.69|+2.28%|-15.44%|2026-12-01|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|110.89|+1.63|+1.49%|-4.08%|2026-12-01|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|121.41|+1.12|+0.93%|+2.72%|2026-12-01|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|90.52|-0.69|-0.76%|+10.35%|2026-12-01|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|63.09|+0.87|+1.40%|+10.10%|2026-12-01|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|56.84|-0.03|-0.05%|+10.52%|2026-12-01|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|180.79|-2.51|-1.37%|+22.29%|2026-12-01|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|170.02|+3.07|+1.84%|-1.38%|2026-12-01|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|51.70|-0.14|-0.27%|+1.53%|2026-12-01|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|43.56|-0.13|-0.30%|+0.67%|2026-12-01|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.89|+0.33|+0.76%|+1.83%|2026-12-01|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|739.05|+6.13|+0.84%|-2.57%|2026-12-01|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|218.59|+0.89|+0.41%|+4.48%|2026-12-01|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|113.31|+2.03|+1.82%|-12.01%|2026-12-01|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|257.15|+0.37|+0.14%|+8.29%|2026-12-01|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|275.52|+1.92|+0.70%|-4.66%|2026-12-01|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.30|+1.24|+1.91%|-16.32%|2026-12-01|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|54.90|+0.33|+0.60%|+1.68%|2026-12-01|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,137.36|+45.27|+0.74%|+1.70%|2026-12-01|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,785.40|+90.20|+0.84%|+4.32%|2026-12-01|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,632.73|+276.88|+0.46%|-9.14%|2026-12-02|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,663.35|-137.54|-0.60%|-12.96%|2026-12-02|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,670.00|-223.25|-0.86%|+9.31%|2026-12-02|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,991.80|+41.00|+0.12%|+0.74%|2026-12-01|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|152.93|+1.38|+0.91%|-3.88%|2026-12-01|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|101.00|+0.57|+0.57%|-3.29%|2026-12-01|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|60.42|+0.66|+1.10%|-13.78%|2026-12-01|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLF27.NYM/history/) · CLF27.NYM|86.41|+4.01|+4.87%|+9.56%|2026-12-01|
|[Brent crude](https://finance.yahoo.com/quote/BZF27.NYM/history/) · BZF27.NYM|95.66|+0.22|+0.23%|+15.34%|2026-11-30|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.48|+0.10|+3.02%|-22.90%|2026-12-01|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,627.70|-38.10|-1.04%|-21.28%|2026-12-01|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|43.27|-0.15|-0.34%|-44.14%|2026-12-01|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.59|+0.04|+0.75%|-17.74%|2026-12-01|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|460.50|+3.75|+0.82%|-5.49%|2026-12-01|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESZ26.CME/history/) · ESZ26.CME|7,415.25|+64.25|+0.87%|-4.19%|2026-12-01|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.69|-0.81|-0.76%|—|2026-12-01|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|104.7200|+0.3300|+0.32%|+5.56%|2026-12-01|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0883|-0.0050|-0.46%|-6.58%|2026-12-01|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|159.6110|+0.0500|+0.03%|+0.16%|2026-12-01|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.3041|-0.0055|-0.42%|-3.05%|2026-12-01|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8414|+0.0049|+0.58%|+7.62%|2026-12-01|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.13|-0.40|-0.49%|-1.07%|2026-12-01|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.52|-1.11|-1.21%|-3.88%|2026-12-01|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.88|-1.63|-2.00%|-6.54%|2026-12-01|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.32|-1.35|-1.28%|-5.15%|2026-12-01|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.85|-1.12|-1.08%|-5.58%|2026-12-01|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.24|-0.38|-0.50%|-4.51%|2026-12-01|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.59|-1.08|-1.18%|-3.95%|2026-12-01|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|102.98|-0.98|-0.94%|-3.70%|2026-12-01|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.89|-0.93|-1.02%|-6.37%|2026-12-01|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.48|+0.06|+0.29%|-0.15%|2026-12-01|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|94.98|-0.17|-0.18%|+0.95%|2026-12-01|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|66.42|+0.47|+0.71%|+1.05%|2026-12-01|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|32.16|+0.34|+1.07%|+2.78%|2026-12-01|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|330.62|-1.53|-0.46%|-19.61%|2026-12-01|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|59,621.58|+85.92|+0.14%|-16.40%|2026-12-01|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|19.26|-2.70|-12.30%|+20.00%|2026-12-01|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://www.federalreserve.gov/datadownload/Output.aspx?rel=H15&series=bf17364827e38702b42a58cf8eaa3f78&lastobs=300&from=&to=&filetype=csv&label=include&layout=seriescolumn) · 2026-11-30 versus 2026-11-27.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.28%|+1|
|3M|4.32%|-3|
|6M|4.50%|+4|
|1Y|4.64%|+3|
|2Y|4.74%|+5|
|3Y|4.74%|+2|
|5Y|4.76%|+2|
|7Y|4.83%|+1|
|10Y|4.93%|-1|
|20Y|5.35%|-1|
|30Y|5.31%|-2|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
