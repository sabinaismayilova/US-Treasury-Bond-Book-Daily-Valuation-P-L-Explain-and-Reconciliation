# US-Treasury-Bond-Book-Daily-Valuation-P-L-Explain-and-Reconciliation

Excel project | October 2026 | USD

## What this project is

A small version of the daily process a Markets Control / Product Control team runs for a trading desk.

The desk holds three US Treasury notes. For each business day in October 2026 I:

1. value the positions,
2. calculate the daily P&L,
3. explain where the P&L came from (carry, rate moves, convexity),
4. check the front-office positions against back office.

## Real data and made-up data

**Real**
- Daily Treasury par yield curve for October 2026 (U.S. Department of the Treasury)
- The three notes' CUSIPs, coupons and maturity dates (Treasury auction results)

**Made up**
- Position sizes (USD 25m, 15m, 10m and 5m), trade IDs and trade dates
- Back-office records, including three errors planted on purpose

**Why some numbers are made up:** banks do not publish their trading positions or back-office records, so there is no public data for them. Some funds publish their bond holdings, but only for the latest day, not day by day, so they cannot be used for a daily P&L. In the workbook, made-up cells have an orange fill.

**Use of AI:** I used an AI assistant to collect the public data, to create the made-up positions and back-office records, and as a support tool while building the workbook. I reviewed each step and the results.

## The bonds

| Bond | CUSIP | Coupon | Maturity | Position (made up) |
|---|---|---|---|---|
| 2-year note | 91282CRP8 | 4.75% | 30-Sep-2028 | USD 25m |
| 5-year note | 91282CRN3 | 5.00% | 30-Sep-2031 | USD 15m |
| 10-year note | 91282CRF0 | 4.625% | 15-Aug-2036 | USD 15m (two trades: 10m + 5m) |

## Workbook tabs

| Tab | What it does |
|---|---|
| Summary | Month-end results, P&L explain totals, risk, open breaks |
| Bonds | The three notes and their terms, with sources |
| Trades_FO | Front-office trades (made up); net position per bond |
| Market_Data | Treasury par yields for every business day in October 2026 |
| Valuation | Per bond per day: yield, clean price, accrued interest, dirty price, market value, modified duration, DV01, convexity |
| PnL_Explain | Per bond per day: actual P&L split into carry, delta, gamma and unexplained |
| Daily_Book | Daily totals for the whole book, with a short comment |
| Recon | Front office vs back office, with a break log |

## Method

1. **Yield:** each note uses the Treasury par yield for its tenor (2Y, 5Y, 10Y). In October 2026 all three were the most recently issued notes of their tenor, and Treasury builds the par curve from the prices of these notes. Simplification: the notes have slightly less time left than the exact tenor (the 10-year has about 9.8 years), so their own yield differs a little (about 0.6bp for the 10-year on 22 October).
2. **Price:** Excel `PRICE(date, maturity, coupon, yield, 100, 2, 1)`: semi-annual coupons, Actual/Actual day count (US Treasury convention). The valuation date is used as the settlement date to keep it simple; in the market, Treasuries settle the next business day.
3. **Accrued interest** per 100 = coupon x 100 / 2 x days since last coupon / days in the coupon period (`COUPDAYBS` / `COUPDAYS`), the TreasuryDirect formula. Dirty price = clean price + accrued interest. Market value = face x dirty price / 100.
4. **Risk:** modified duration with `MDURATION`. DV01 by bump and reprice: price at yield +1bp and -1bp, DV01 = (price at -1bp - price at +1bp) / 2 x face / 100. Convexity from the same two bumps.
5. **Daily P&L** = market value today - market value yesterday. No coupons were paid in October on these notes.
6. **P&L explain** (sensitivities method):
   - Carry = today's position valued at yesterday's yield - yesterday's value (time effect only, so weekends and holidays show more carry)
   - Delta = - yesterday's DV01 x change in yield (bp)
   - Gamma = 0.5 x yesterday's convexity x yesterday's market value x (change in yield)^2
   - Unexplained = actual P&L - (carry + delta + gamma)
7. **Reconciliation:** each front-office trade is matched to back office on CUSIP, face amount and coupon. Breaks are logged with value impact, likely cause, owner and status.

## Results (October 2026)

| Item | USD |
|---|---|
| Book value, 1 October | 54,368,317 |
| Book value, 30 October | 55,212,280 |
| Month P&L | +843,963 |
| of which carry | +210,554 |
| of which delta (rates) | +629,082 |
| of which gamma (convexity) | +4,552 |
| of which unexplained | -224 (0.03% of P&L) |
| Best day (22 Oct, 10Y yield -17bp) | +383,547 |
| Worst day (2 Oct) | -93,312 |
| Book DV01, 30 October | 22,489 |

- The book made money because Treasury yields fell during October (10-year from 5.24% to 4.94%) and the book is long bonds.
- Almost all of the P&L is explained by rate moves and carry; the unexplained amount is very small.
- The reconciliation found all three planted breaks: a face amount keyed as 2.5m instead of 25m, a wrong coupon in back-office static data, and a trade missing from back office.

## Simplifications

- Prices are model prices from the Treasury curve, not traded quotes or vendor prices.
- One yield per bond instead of a full curve with key-rate risk.
- No funding (repo) cost, no transaction costs, no new trades during the month.

## Where the method comes from

- Bond pricing, duration, convexity: [CFA Program Level I Fixed Income](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/yield-based-bond-convexity-and-portfolio-properties)
- DV01 and bump-and-reprice: [FRM Part I study notes](https://analystprep.com/study-notes/frm/part-1/one-factor-risk-metrics-and-hedges/)
- P&L explain (sensitivities vs revaluation, unexplained P&L): [PnL explained](https://en.wikipedia.org/wiki/PnL_explained)
- Accrued interest on Treasury notes: [TreasuryDirect](https://webarchive.library.unt.edu/web/20130216102953/http://treasurydirect.gov/instit/marketables/tnotes/tnotes.htm)
- How the Treasury par yield curve is built: [U.S. Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=yield)
- Daily position and P&L reconciliation as best practice: [NY Fed FX Committee](https://www.newyorkfed.org/medialibrary/microsites/fxc/files/2013/BestPracticeReview2013.pdf)

## Data sources

- [Daily Treasury Par Yield Curve Rates, October 2026](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value_month=202610)
- 2-year note 91282CRP8: auction of 22-Sep-2026 ([report](https://primerates.com/treasury-2-year-note-auction-4-787-percent-highest-since-may-2024/))
- 5-year note 91282CRN3: auction of 23-Sep-2026 ([report](https://primerates.com/treasury-5-year-note-auction-5-033-percent-highest-since-june-2006/))
- 10-year note 91282CRF0: [Treasury refunding statement](https://home.treasury.gov/news/press-releases/sb0590) and [auction results](https://www.cmegroup.com/education/events/econoday/692806)
- [Excel functions by category (Microsoft)](https://support.microsoft.com/en-us/office/excel-functions-by-category-5f91f4e9-7b42-46d2-9bd1-63f26a86c0eb)
