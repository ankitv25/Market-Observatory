# Market Observatory

**[Open the live dashboard →](https://ankitv25.github.io/Market-Observatory/)**

![Market Observatory · US market edition](assets/banner.svg)

[Full project plan](docs/PROJECT_PLAN.md) · [Research brief](docs/Market-Observatory-Research.pdf) · [Milestones](https://github.com/ankitv25/Market-Observatory/milestones)

**[Market tape](#market-tape) · [Sector rotation](#sector-rotation) · [Treasury curve](#treasury-curve) · [Research notebook](dashboard/RESEARCH.md) · [Cadence log](CADENCE.md) · [Work log](WORKLOG.md)**

Edition compiled **2026-12-23T04:07:49-05:00** · 62 market instruments · dated observations below. Prices and changes use each instrument’s own feed and session. Percentages use unrounded prices.

## The daily reading

**Market assessment:** mixed · evidence agreement 33/100 · as of 2026-12-22. This score is not a forecast probability.

The US equity benchmark median returned -0.56%, against -0.50% for developed ex-US and emerging-market ETFs. VIX changed +2.06%. High-yield ETF prices trailed short Treasuries by 0.08 pp. The counterweight is us sector participation.

[Assessment rules](docs/METHODOLOGY.md#market-intelligence-and-historical-story) · [Pipeline execution records](runs/)

**Source status.** Awaiting a new source response for S&P 500, Nasdaq Composite, Nasdaq 100, Dow Industrials, Russell 2000, Technology, Communication Services, Consumer Discretionary, Consumer Staples, Energy, Financials, Health Care, Industrials, Materials, Real Estate, Utilities, US large cap, Equal-weight S&P 500, US large-cap growth, US large-cap value, US small cap, US momentum, US quality, Euro STOXX 50, FTSE 100, Nifty 50, S&P/TSX Composite, All-country equity, Developed ex-US/Canada, Emerging markets, Short Treasuries, Intermediate Treasuries, Long Treasuries, Inflation-linked Treasuries, Investment-grade credit, High-yield credit, Agency mortgages, Municipal bonds, EM dollar debt, Senior loans, Listed real estate, Listed infrastructure, Managed futures, Physical gold ETF, Cboe VIX

**US equities.** The S&P 500 reached 7,318.07 on 2026-12-22, a move of -31.09 points (-0.42%) against 2026-12-21. Its six-month price change was -2.07% from 2026-06-22.

**Sector participation.** 9 of 11 reporting sector ETFs rose on 2026-12-22. Energy led at +1.49%; Technology finished at -2.28%.

**Equity style.** On 2026-12-22 large-cap growth (-1.28%) finished 1.60 percentage points behind large-cap value (+0.32%), measured by IWF and IWD.

**Energy.** The Feb 2027 WTI contract closed at $84.34/bbl on 2026-12-22, +2.67 dollars per barrel against its own 2026-12-21 close.

**US rates.** On 2026-12-22 the 2-year par yield was 4.85% and the 10-year was 5.02%. The 2s10s spread stood at +17 bp, changing by +1 bp versus 2026-12-21.

**Macro backdrop.** The latest available MRS observation is 2026-10-31. Its regime is Neutral with a composite score of 0.1687.

## Market tape

| Instrument | Last | Δ units | Δ % | 6 months | Observation |
|---|---:|---:|---:|---:|---|
|**Indices**||||||
|[S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) · ^GSPC|7,318.07|-31.09|-0.42%|-2.07%|2026-12-22|
|[Nasdaq Composite](https://finance.yahoo.com/quote/%5EIXIC/history/) · ^IXIC|24,745.98|-271.30|-1.08%|-5.43%|2026-12-22|
|[Nasdaq 100](https://finance.yahoo.com/quote/%5ENDX/history/) · ^NDX|27,528.26|-369.66|-1.33%|-9.29%|2026-12-22|
|[Dow Industrials](https://finance.yahoo.com/quote/%5EDJI/history/) · ^DJI|49,781.23|-18.60|-0.04%|-3.74%|2026-12-22|
|[Russell 2000](https://finance.yahoo.com/quote/%5ERUT/history/) · ^RUT|2,676.87|-18.79|-0.70%|-10.90%|2026-12-22|
|**Sectors**||||||
|[Technology](https://finance.yahoo.com/quote/XLK/history/) · XLK|164.74|-3.85|-2.28%|-14.26%|2026-12-22|
|[Communication Services](https://finance.yahoo.com/quote/XLC/history/) · XLC|116.23|+1.00|+0.87%|+8.77%|2026-12-22|
|[Consumer Discretionary](https://finance.yahoo.com/quote/XLY/history/) · XLY|118.08|+0.54|+0.46%|+2.73%|2026-12-22|
|[Consumer Staples](https://finance.yahoo.com/quote/XLP/history/) · XLP|87.96|+0.70|+0.80%|+7.03%|2026-12-22|
|[Energy](https://finance.yahoo.com/quote/XLE/history/) · XLE|61.45|+0.90|+1.49%|+13.67%|2026-12-22|
|[Financials](https://finance.yahoo.com/quote/XLF/history/) · XLF|55.25|+0.30|+0.55%|+2.89%|2026-12-22|
|[Health Care](https://finance.yahoo.com/quote/XLV/history/) · XLV|178.54|+0.48|+0.27%|+18.98%|2026-12-22|
|[Industrials](https://finance.yahoo.com/quote/XLI/history/) · XLI|166.44|-0.31|-0.19%|-8.45%|2026-12-22|
|[Materials](https://finance.yahoo.com/quote/XLB/history/) · XLB|48.89|+0.04|+0.08%|-5.29%|2026-12-22|
|[Real Estate](https://finance.yahoo.com/quote/XLRE/history/) · XLRE|44.24|+0.30|+0.68%|+0.50%|2026-12-22|
|[Utilities](https://finance.yahoo.com/quote/XLU/history/) · XLU|43.09|+0.25|+0.58%|-3.64%|2026-12-22|
|**Styles**||||||
|[US large cap](https://finance.yahoo.com/quote/SPY/history/) · SPY|728.70|-2.78|-0.38%|-2.11%|2026-12-22|
|[Equal-weight S&P 500](https://finance.yahoo.com/quote/RSP/history/) · RSP|214.52|-0.27|-0.13%|+2.34%|2026-12-22|
|[US large-cap growth](https://finance.yahoo.com/quote/IWF/history/) · IWF|112.20|-1.45|-1.28%|-7.85%|2026-12-22|
|[US large-cap value](https://finance.yahoo.com/quote/IWD/history/) · IWD|252.54|+0.81|+0.32%|+3.70%|2026-12-22|
|[US small cap](https://finance.yahoo.com/quote/IWM/history/) · IWM|265.58|-2.01|-0.75%|-10.93%|2026-12-22|
|[US momentum](https://finance.yahoo.com/quote/MTUM/history/) · MTUM|66.57|-0.75|-1.11%|-22.87%|2026-12-22|
|[US quality](https://finance.yahoo.com/quote/QUAL/history/) · QUAL|53.72|-0.13|-0.24%|-0.44%|2026-12-22|
|**Global**||||||
|[Euro STOXX 50](https://finance.yahoo.com/quote/%5ESTOXX50E/history/) · ^STOXX50E|6,173.03|+12.77|+0.21%|-2.19%|2026-12-22|
|[FTSE 100](https://finance.yahoo.com/quote/%5EFTSE/history/) · ^FTSE|10,802.32|+48.82|+0.45%|+3.49%|2026-12-22|
|[Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) · ^N225|60,196.63|-1,242.13|-2.02%|-13.74%|2026-12-23|
|[Hang Seng](https://finance.yahoo.com/quote/%5EHSI/history/) · ^HSI|22,593.49|+378.69|+1.70%|-3.18%|2026-12-23|
|[Nifty 50](https://finance.yahoo.com/quote/%5ENSEI/history/) · ^NSEI|25,465.20|-97.35|-0.38%|+5.65%|2026-12-22|
|[S&P/TSX Composite](https://finance.yahoo.com/quote/%5EGSPTSE/history/) · ^GSPTSE|34,952.24|-4.36|-0.01%|-0.14%|2026-12-22|
|[All-country equity](https://finance.yahoo.com/quote/ACWI/history/) · ACWI|149.57|-0.57|-0.38%|-5.09%|2026-12-22|
|[Developed ex-US/Canada](https://finance.yahoo.com/quote/EFA/history/) · EFA|99.10|+0.47|+0.48%|-5.24%|2026-12-22|
|[Emerging markets](https://finance.yahoo.com/quote/EEM/history/) · EEM|56.69|-0.85|-1.48%|-20.39%|2026-12-22|
|**Futures**||||||
|[WTI crude](https://finance.yahoo.com/quote/CLG27.NYM/history/) · CLG27.NYM|84.34|+2.67|+3.27%|+20.59%|2026-12-22|
|[Brent crude](https://finance.yahoo.com/quote/BZG27.NYM/history/) · BZG27.NYM|93.90|+3.29|+3.63%|+25.42%|2026-12-22|
|[Natural gas](https://finance.yahoo.com/quote/NGF27.NYM/history/) · NGF27.NYM|3.58|+0.08|+2.29%|-19.63%|2026-12-22|
|[Gold](https://finance.yahoo.com/quote/GCG27.CMX/history/) · GCG27.CMX|3,607.30|-28.60|-0.79%|-16.09%|2026-12-22|
|[Silver](https://finance.yahoo.com/quote/SIH27.CMX/history/) · SIH27.CMX|41.35|-0.96|-2.27%|-38.76%|2026-12-22|
|[Copper](https://finance.yahoo.com/quote/HGH27.CMX/history/) · HGH27.CMX|5.45|-0.03|-0.52%|-17.43%|2026-12-22|
|[Corn](https://finance.yahoo.com/quote/ZCH27.CBT/history/) · ZCH27.CBT|442.75|-6.00|-1.34%|-2.48%|2026-12-22|
|[S&P 500 E-mini](https://finance.yahoo.com/quote/ESH27.CME/history/) · ESH27.CME|7,383.50|-31.25|-0.42%|-3.98%|2026-12-22|
|[10Y Treasury note](https://finance.yahoo.com/quote/ZNH27.CBT/history/) · ZNH27.CBT|105.98|+0.00|+0.00%|-2.71%|2026-12-22|
|**FX**||||||
|[US Dollar Index](https://finance.yahoo.com/quote/DX-Y.NYB/history/) · DX-Y.NYB|106.1600|-0.1300|-0.12%|+5.27%|2026-12-21|
|[EUR/USD](https://finance.yahoo.com/quote/EURUSD%3DX/history/) · EURUSD=X|1.0707|+0.0026|+0.24%|-6.60%|2026-12-22|
|[USD/JPY](https://finance.yahoo.com/quote/JPY%3DX/history/) · JPY=X|161.6920|+0.0010|+0.00%|+0.16%|2026-12-22|
|[GBP/USD](https://finance.yahoo.com/quote/GBPUSD%3DX/history/) · GBPUSD=X|1.2778|-0.0005|-0.04%|-3.25%|2026-12-22|
|[USD/CHF](https://finance.yahoo.com/quote/CHF%3DX/history/) · CHF=X|0.8657|-0.0026|-0.30%|+7.15%|2026-12-22|
|**Credit**||||||
|[Short Treasuries](https://finance.yahoo.com/quote/SHY/history/) · SHY|81.07|+0.02|+0.02%|-1.03%|2026-12-22|
|[Intermediate Treasuries](https://finance.yahoo.com/quote/IEF/history/) · IEF|90.76|+0.04|+0.04%|-3.45%|2026-12-22|
|[Long Treasuries](https://finance.yahoo.com/quote/TLT/history/) · TLT|79.88|-0.10|-0.13%|-7.21%|2026-12-22|
|[Inflation-linked Treasuries](https://finance.yahoo.com/quote/TIP/history/) · TIP|104.19|+0.11|+0.11%|-4.36%|2026-12-22|
|[Investment-grade credit](https://finance.yahoo.com/quote/LQD/history/) · LQD|102.92|-0.05|-0.05%|-5.39%|2026-12-22|
|[High-yield credit](https://finance.yahoo.com/quote/HYG/history/) · HYG|76.12|-0.04|-0.05%|-4.78%|2026-12-22|
|[Agency mortgages](https://finance.yahoo.com/quote/MBB/history/) · MBB|90.72|+0.06|+0.07%|-3.75%|2026-12-22|
|[Municipal bonds](https://finance.yahoo.com/quote/MUB/history/) · MUB|101.40|-0.46|-0.45%|-5.52%|2026-12-22|
|[EM dollar debt](https://finance.yahoo.com/quote/EMB/history/) · EMB|89.81|+0.12|+0.13%|-6.84%|2026-12-22|
|[Senior loans](https://finance.yahoo.com/quote/BKLN/history/) · BKLN|20.44|-0.01|-0.05%|+0.39%|2026-12-22|
|**Alternatives**||||||
|[Listed real estate](https://finance.yahoo.com/quote/VNQ/history/) · VNQ|96.06|+0.62|+0.65%|-0.55%|2026-12-22|
|[Listed infrastructure](https://finance.yahoo.com/quote/IGF/history/) · IGF|64.82|+0.45|+0.71%|-2.34%|2026-12-22|
|[Managed futures](https://finance.yahoo.com/quote/DBMF/history/) · DBMF|31.98|-0.01|-0.03%|+3.29%|2026-12-22|
|[Physical gold ETF](https://finance.yahoo.com/quote/GLD/history/) · GLD|329.68|-1.61|-0.49%|-14.28%|2026-12-22|
|[Bitcoin](https://finance.yahoo.com/quote/BTC-USD/history/) · BTC-USD|47,983.52|+2,999.20|+6.67%|-24.97%|2026-12-22|
|[Cboe VIX](https://finance.yahoo.com/quote/%5EVIX/history/) · ^VIX|17.35|+0.35|+2.06%|+0.41%|2026-12-22|

## Sector rotation

![Daily US sector proxy returns](assets/sectors.svg)

## Treasury curve

![US Treasury par yields](assets/curve.svg)

[US Treasury par yields](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) · 2026-12-22 versus 2026-12-21.

| Maturity | Yield | Δ bp |
|---|---:|---:|
|1M|4.34%|+3|
|2M|4.45%|+0|
|3M|4.45%|+0|
|4M|4.55%|+1|
|6M|4.65%|+0|
|1Y|4.74%|-2|
|2Y|4.85%|-1|
|3Y|4.85%|-1|
|5Y|4.86%|+0|
|7Y|4.92%|-1|
|10Y|5.02%|+0|
|20Y|5.44%|+0|
|30Y|5.41%|+0|

## Edition record

[Quality and source notes](dashboard/SOURCES.md) · [Archived editions](editions/) · [Refresh runs](https://github.com/ankitv25/Market-Observatory/actions/workflows/refresh.yml) · [Methodology](docs/METHODOLOGY.md)

For interactive charts, filters and source detail, download [the self-contained HTML reader](dashboard/observatory.html) using GitHub’s **Download raw file** button and open it locally. Each refresh run also provides the reader as an artifact.
