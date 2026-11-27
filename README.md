# Markets Control Simulation: Daily P&L, Risk and Reconciliation

*A US Treasury bond portfolio valued daily in Excel with real Treasury market data: daily P&L, P&L explain, interest rate risk (DV01) and front office vs back office reconciliation*

Excel project | October 2026 | USD

## Contents

1. [What this project is](#what-this-project-is)
2. [Real data and made-up data](#real-data-and-made-up-data)
3. [The bonds and positions](#the-bonds-and-positions)
4. [Key terms](#key-terms)
5. [How the workbook flows](#how-the-workbook-flows)
6. [Every formula, tab by tab](#every-formula-tab-by-tab)
7. [Worked example: 10-year note on 22 October](#worked-example-10-year-note-on-22-october)
8. [Results](#results-october-2026)
9. [Simplifications](#simplifications)
10. [Where the method comes from](#where-the-method-comes-from)
11. [Data sources](#data-sources)

---

## What this project is

A small version of the daily process a Markets Control / Product Control team runs for a trading desk.

The desk holds three US Treasury notes. For each business day in October 2026 the workbook:

1. values every position,
2. calculates the daily P&L (profit and loss),
3. explains where the P&L came from (carry, rate moves, convexity),
4. checks the front-office positions against back office (reconciliation).

---

## Real data and made-up data

**Real**
- Daily Treasury par yield curve for every business day in October 2026 (U.S. Department of the Treasury)
- The three notes' CUSIPs, coupons and maturity dates (Treasury auction results)

**Made up**
- Position sizes (USD 25m, 15m, 10m and 5m), trade IDs and trade dates
- Back-office records, including three errors planted on purpose

**Why some numbers are made up:** banks do not publish their trading positions or back-office records, so there is no public data for them. Some funds publish their bond holdings, but only for the latest day, not day by day, so they cannot be used for a daily P&L. In the workbook, made-up cells have an orange fill.

**Use of AI:** I used an AI assistant to collect the public data, to create the made-up positions and back-office records, and as a support tool while building the workbook. I reviewed each step and the results.

---

## The bonds and positions

| Bond ID | Bond | CUSIP | Coupon | Maturity | Coupon dates | Position (made up) |
|---|---|---|---|---|---|---|
| UST2Y | 2-year note | 91282CRP8 | 4.75% | 30-Sep-2028 | 31 Mar / 30 Sep | USD 25m (T001) |
| UST5Y | 5-year note | 91282CRN3 | 5.00% | 30-Sep-2031 | 31 Mar / 30 Sep | USD 15m (T002) |
| UST10Y | 10-year note | 91282CRF0 | 4.625% | 15-Aug-2036 | 15 Feb / 15 Aug | USD 15m (T003 10m + T004 5m) |

All trades are buys dated 30-Sep-2026, so the book is the same every day in October (no new trades).

---

## Key terms

| Term | Meaning |
|---|---|
| Face value | The amount the government repays at maturity. Our positions are measured in face value. |
| Coupon | The fixed interest rate the bond pays per year, paid in two halves (semi-annual). |
| Yield | The return the market demands today. It changes every day. Yield up = price down; yield down = price up. |
| Basis point (bp) | 0.01%. A move from 4.96% to 4.79% is -17bp. |
| Clean price | The quoted price per 100 of face value, without accrued interest. |
| Accrued interest | Interest built up since the last coupon date. The buyer pays it to the seller. |
| Dirty price | Clean price + accrued interest. This is the full price actually paid. |
| Market value | Face value x dirty price / 100. |
| Modified duration | Approximate % change in price for a 1% (100bp) change in yield. |
| DV01 | Dollar value of 1bp: how many dollars the position loses if the yield rises by 0.01%. |
| Convexity | How much the price-yield line curves. It corrects the duration estimate for large moves. |
| P&L | Profit and loss: value today minus value yesterday. |
| P&L explain | Splitting the P&L into its causes (carry, delta, gamma) plus what is left (unexplained). |
| Reconciliation | Comparing two records of the same positions and flagging differences ("breaks"). |
| FO / BO | Front office (traders' records) / back office (operations' records). |

---

## How the workbook flows

```
Bonds (terms) ─┐
Trades_FO (positions) ─┼─> Valuation (price, value, risk per bond per day)
Market_Data (yields) ──┘            │
                                    ├─> PnL_Explain (daily P&L and its causes)
                                    │            │
                                    │            └─> Daily_Book (totals per day + comment)
                                    │                         │
Recon (BO records) ─────────────────┴─────────────────────────┴─> Summary
```

**Colour code:** blue text = input, black = formula, green = link to another tab, yellow fill = key result, orange fill = made-up number.

---

## Every formula, tab by tab

Cell references below use row 5 (the first data row) as the example; the same formula is copied down every row.

### Tab: Bonds (inputs)

Rows 5-7, one row per bond. All inputs, no formulas.

| Column | Content |
|---|---|
| A | Bond ID (UST2Y, UST5Y, UST10Y) |
| B | CUSIP |
| C | Description |
| D | Coupon (e.g. 0.04625 = 4.625%) |
| E | Issue date |
| F | Maturity date |
| G | Coupon dates |
| H | Frequency = 2 (semi-annual coupons) |
| I | Day count basis = 1 (Actual/Actual, the US Treasury convention) |
| J | Source |
| K | Curve tenor used for the yield ("2 Yr", "5 Yr", "10 Yr") |

### Tab: Trades_FO (front-office positions, made up)

Rows 5-8, one row per trade. Columns A-F are inputs (trade ID, trade date, bond ID, CUSIP, direction, face).

| Column | Formula | What it does |
|---|---|---|
| G Signed face | `=IF(E5="Buy",1,-1)*F5` | Buys are positive, sells negative. |

Net position per bond (rows 11-13):

| Formula | What it does |
|---|---|
| `=SUMIFS($G$5:$G$8,$C$5:$C$8,C11)` | Adds all trades for one bond. UST10Y = 10m + 5m = 15m. |

### Tab: Market_Data (inputs)

- Row 3: tenor in years (1/12 ... 30). Row 4: column labels ("1 Mo" ... "30 Yr").
- Rows 5-25: one row per business day in October 2026 (21 days; 12 October was a market holiday). Yields are in percent, exactly as published by the Treasury.

### Tab: Valuation (one row per bond per day, rows 5-67)

63 rows = 3 bonds x 21 days, sorted by bond, then date.

| Column | Name | Formula | What it does |
|---|---|---|---|
| A | Date | input | Valuation date |
| B | Bond ID | input | UST2Y / UST5Y / UST10Y |
| C | CUSIP | `=INDEX(Bonds!$B$5:$B$7,MATCH(B5,Bonds!$A$5:$A$7,0))` | Looks up the CUSIP from the Bonds tab |
| D | Coupon | `=INDEX(Bonds!$D$5:$D$7,MATCH(B5,Bonds!$A$5:$A$7,0))` | Looks up the coupon |
| E | Maturity | `=INDEX(Bonds!$F$5:$F$7,MATCH(B5,Bonds!$A$5:$A$7,0))` | Looks up the maturity date |
| F | Net face (USD) | `=SUMIFS(Trades_FO!$G$5:$G$8,Trades_FO!$C$5:$C$8,B5)` | Position size from the trade list |
| G | Curve tenor | `=INDEX(Bonds!$K$5:$K$7,MATCH(B5,Bonds!$A$5:$A$7,0))` | Which yield column to use ("10 Yr") |
| H | Curve row | `=MATCH(A5,Market_Data!$A$5:$A$25,0)` | Finds the row of this date in Market_Data |
| I | Curve column | `=MATCH(G5,Market_Data!$B$4:$O$4,0)` | Finds the column of the tenor in Market_Data |
| J | Yield | `=INDEX(Market_Data!$B$5:$O$25,H5,I5)/100` | Picks the yield for this date and tenor; /100 turns 4.96 into 0.0496 |
| K | Clean price | `=PRICE(A5,E5,D5,J5,100,2,1)` | Price per 100 of face: settlement = valuation date, redemption 100, 2 coupons a year, Actual/Actual |
| L | Accrued interest (per 100) | `=D5*100/2*COUPDAYBS(A5,E5,2,1)/COUPDAYS(A5,E5,2,1)` | Half-year coupon x (days since last coupon / days in coupon period) |
| M | Dirty price | `=K5+L5` | Full price |
| N | Market value (USD) | `=F5*M5/100` | Value of the position |
| O | Modified duration | `=MDURATION(A5,E5,D5,J5,2,1)` | % price change per 1% yield change |
| P | Clean price +1bp | `=PRICE(A5,E5,D5,J5+0.0001,100,2,1)` | Price if yield were 0.01% higher |
| Q | Clean price -1bp | `=PRICE(A5,E5,D5,J5-0.0001,100,2,1)` | Price if yield were 0.01% lower |
| R | DV01 (USD) | `=(Q5-P5)/2*F5/100` | Average price change per 1bp, in dollars for the whole position |
| S | Convexity | `=(P5+Q5-2*K5)/(M5*0.0001^2)` | Curvature of the price-yield line, from the same two bumps |

Notes:
- **Why bump up and down (P and Q)?** Moving the yield both ways and taking the average change (central difference) gives a more accurate DV01 than one bump. This is the standard "bump and reprice" method.
- **Convexity uses clean prices in the top line** because accrued interest is the same in all three prices, so it cancels out. The bottom line uses the dirty price because convexity is measured relative to the full price.

### Tab: PnL_Explain (one row per bond per day, rows 5-67)

Same row order as Valuation, so row 61 here is the same bond and date as row 61 in Valuation, and row 60 is the previous day. The first day of each bond (1 October, e.g. row 5) has no P&L and shows "start", so the example formulas below use row 6 (2 October), with row 5 as the previous day.

| Column | Name | Formula | What it does |
|---|---|---|---|
| A | Date | `=Valuation!A6` | Link |
| B | Bond ID | `=Valuation!B6` | Link |
| C | Previous date | `=Valuation!A5` (previous row) | Yesterday's date |
| D | MV previous | `=Valuation!N5` | Yesterday's market value |
| E | MV today | `=Valuation!N6` | Today's market value |
| F | Actual P&L | `=E6-D6` | Today minus yesterday |
| G | Yield previous | `=Valuation!J5` | Yesterday's yield |
| H | Yield today | `=Valuation!J6` | Today's yield |
| I | Yield change (bp) | `=(H6-G6)*10000` | Change in basis points (x10,000 turns 0.0017 into 17) |
| J | Carry | `=Valuation!F6*(PRICE(Valuation!A6,Valuation!E6,Valuation!D6,G6,100,2,1)+Valuation!L6-Valuation!M5)/100` | Today's position priced at **yesterday's** yield, minus yesterday's value. Only time has passed, so this is the effect of time: interest accrual and pull to par. |
| K | Delta | `=-Valuation!R5*I6` | - yesterday's DV01 x yield change. Yield falls (negative change) on a long position = gain. |
| L | Gamma | `=0.5*Valuation!S5*Valuation!N5*(H6-G6)^2` | 0.5 x yesterday's convexity x yesterday's value x (yield change)^2. Always positive for a long bond. |
| M | Explained | `=J6+K6+L6` | Sum of the three causes |
| N | Unexplained | `=F6-M6` | What the causes do not explain |
| O | Unexplained % of P&L | `=IF(F6=0,0,ABS(N6)/ABS(F6))` | Size of the leftover compared with the P&L |

Why these three pieces add up to the P&L:
- Actual P&L = (effect of time) + (effect of the yield change).
- Carry captures the time effect exactly, by revaluing with the yield held fixed.
- Delta + gamma estimate the yield effect: delta is the straight-line part (duration), gamma the curve correction (convexity). This is the same "duration + convexity" price estimate taught in the CFA curriculum, in dollars.
- Unexplained is the small part the two-term estimate misses (higher-order effects, and risk measured on yesterday's date).

### Tab: Daily_Book (whole book per day, rows 5-25, totals in row 26)

| Column | Formula | What it does |
|---|---|---|
| A Date | `=Market_Data!A5` | One row per business day |
| B Book MV | `=SUMIFS(Valuation!$N$5:$N$67,Valuation!$A$5:$A$67,A5)` | Adds the market value of all three bonds for that date |
| C Actual P&L | `=SUMIFS(PnL_Explain!$F$5:$F$67,PnL_Explain!$A$5:$A$67,A6)` | Book P&L for the day |
| D Carry | same with column J | Book carry |
| E Delta | same with column K | Book delta |
| F Gamma | same with column L | Book gamma |
| G Unexplained | same with column N | Book unexplained |
| H 2Y yield change | `=SUMIFS(PnL_Explain!$I$5:$I$67,PnL_Explain!$A$5:$A$67,A6,PnL_Explain!$B$5:$B$67,"UST2Y")` | Yield move of the 2-year note (bp) |
| I 10Y yield change | same with "UST10Y" | Yield move of the 10-year note (bp) |
| J Cumulative P&L | `=SUM($C$6:C6)` | Running total for the month |
| K Comment | text | One line on the main driver of the day |
| Row 26 totals | `=SUM(C6:C25)` etc. | Month totals for P&L, carry, delta, gamma, unexplained |

Charts: daily P&L (bar) and daily P&L explain by driver (stacked bar).

### Tab: Recon (front office vs back office, as of 30-Oct-2026)

**Back-office records (rows 5-7, made up):** trade ID, CUSIP, face, coupon. T001 has face 2.5m (should be 25m), T002 has coupon 4.75% (should be 5%), T004 is missing.

**Trade-level matching (rows 11-14), one row per front-office trade:**

| Column | Formula | What it does |
|---|---|---|
| A Trade ID | `=Trades_FO!A5` | From front office |
| B FO CUSIP | `=Trades_FO!D5` | From front office |
| C BO CUSIP | `=IFERROR(INDEX($B$5:$B$7,MATCH(A11,$A$5:$A$7,0)),"Missing")` | Finds the same trade in back office; "Missing" if not there |
| D FO face | `=Trades_FO!G5` | |
| E BO face | `=IFERROR(INDEX($C$5:$C$7,MATCH(A11,$A$5:$A$7,0)),0)` | 0 if missing |
| F Face difference | `=D11-E11` | |
| G FO coupon | `=INDEX(Bonds!$D$5:$D$7,MATCH(B11,Bonds!$B$5:$B$7,0))` | Correct coupon from the Bonds tab |
| H BO coupon | `=IFERROR(INDEX($D$5:$D$7,MATCH(A11,$A$5:$A$7,0)),"Missing")` | Coupon in back office |
| I Status | `=IF(AND(C11=B11,F11=0,H11=G11),"Matched","Break")` | Matched only if CUSIP, face and coupon all agree |
| J Break type | `=IF(C11="Missing","Missing in back office",IF(F11<>0,"Face amount mismatch",IF(H11<>G11,"Static data: coupon mismatch","-")))` | Names the problem |

**Break log (rows 18-20):** trade ID, break type, value impact, likely cause, action, owner, status.

| Break | Value impact formula (USD) | Meaning |
|---|---|---|
| T001 face | face difference x 2-year dirty price on 30-Oct / 100 | Value of the 22.5m face missing in BO: about 22.66m |
| T002 coupon | `Trades_FO!G6*(PRICE(30-Oct, maturity, BO coupon, yield)-PRICE(30-Oct, maturity, FO coupon, yield))/100` | How much BO would misvalue the position with the wrong coupon: about -0.16m |
| T004 missing | face difference x 10-year dirty price on 30-Oct / 100 | Value of the missing trade: about 4.93m |
| Total | `=SUMPRODUCT(ABS(C18:C20))` | Total value affected by open breaks |

The 30-Oct dirty price and yield are pulled from Valuation with `SUMIFS(..., Valuation!A:A, DATE(2026,10,30), Valuation!B:B, "UST2Y")`.

### Tab: Summary

| Item | Formula |
|---|---|
| Opening book MV | `=Daily_Book!B5` |
| Closing book MV | `=Daily_Book!B25` |
| Month P&L, carry, delta, gamma, unexplained | `=Daily_Book!C26` ... `=Daily_Book!G26` |
| Unexplained % of month P&L | `=IF(B6=0,0,ABS(B10)/ABS(B6))` |
| Best / worst day | `=MAX(Daily_Book!C6:C25)` / `=MIN(Daily_Book!C6:C25)` |
| Book DV01 at 30-Oct | `=SUMIFS(Valuation!$R$5:$R$67,Valuation!$A$5:$A$67,DATE(2026,10,30))` |
| Open breaks | `=COUNTIF(Recon!I11:I14,"Break")` |
| Value at risk from breaks | `=Recon!C21` |
| Per-bond table (face, yield, price, MV, duration, DV01) | `SUMIFS` on Valuation for 30-Oct and each bond |
| Per-bond month P&L | `=SUMIFS(PnL_Explain!$F$5:$F$67,PnL_Explain!$B$5:$B$67,"UST10Y")` |

---

## Worked example: 10-year note on 22 October

Position: USD 15,000,000 face of the 4.625% note maturing 15-Aug-2036.

**Step 1 - Yield (Valuation J).** Market_Data, 22-Oct, "10 Yr" column = 4.96, so yield = 4.96 / 100 = 0.0496. (21-Oct was 5.13%, so the yield fell 17bp.)

**Step 2 - Clean price (K).** `PRICE(22-Oct-2026, 15-Aug-2036, 0.04625, 0.0496, 100, 2, 1)` = **97.4149**

**Step 3 - Accrued interest (L).** Last coupon 15-Aug-2026, next 15-Feb-2027. Days since last coupon = 68, days in the period = 184.
4.625 / 2 x 68 / 184 = 2.3125 x 0.36957 = **0.8546**

**Step 4 - Dirty price (M).** 97.4149 + 0.8546 = **98.2695**

**Step 5 - Market value (N).** 15,000,000 x 98.2695 / 100 = **14,740,430**

**Step 6 - DV01 (R).** Price at +1bp = 97.33917, at -1bp = 97.49073.
(97.49073 - 97.33917) / 2 = 0.07578 per 100; x 15,000,000 / 100 = **11,368 USD per bp**

**Step 7 - Convexity (S).** (97.33917 + 97.49073 - 2 x 97.41492) / (98.2695 x 0.0001^2) = **72.04**

**Step 8 - Actual P&L (PnL_Explain F).** MV 22-Oct 14,740,430 - MV 21-Oct 14,546,705 = **+193,725**

**Step 9 - Explain it.** Uses 21-Oct risk: DV01 = 11,191, convexity = 71.78, MV = 14,546,705.

| Part | Calculation | USD |
|---|---|---|
| Carry | position at 22-Oct priced at the 21-Oct yield (5.13%) minus 21-Oct value | +2,002 |
| Delta | -11,191 x (-17.0) | +190,245 |
| Gamma | 0.5 x 71.78 x 14,546,705 x (0.0017)^2 | +1,509 |
| Explained | sum | +193,756 |
| Unexplained | 193,725 - 193,756 | **-31** |

Only USD 31 out of USD 193,725 is unexplained (0.02%), so the risk measures describe the position well.

---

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
- Carry is larger on Mondays and after the 12 October holiday, because interest accrues over the extra calendar days.
- The reconciliation found all three planted breaks: a face amount keyed as 2.5m instead of 25m, a wrong coupon in back-office static data, and a trade missing from back office.

---

## Simplifications

- Each note uses the Treasury par yield at its tenor (2Y, 5Y, 10Y). In October 2026 all three were the most recently issued notes of their tenor, and Treasury builds the par curve from the prices of these notes. The notes have slightly less time left than the exact tenor (the 10-year has about 9.8 years), so their own yield differs a little (about 0.6bp for the 10-year on 22 October).
- Prices are model prices from the Treasury curve, not traded quotes or vendor prices.
- The valuation date is used as the settlement date; in the market, Treasuries settle the next business day.
- One yield per bond instead of a full curve with key-rate risk.
- No funding (repo) cost, no transaction costs, no new trades during the month. No coupons were paid in October on these notes, so no cash adjustment is needed.

---

## Where the method comes from

- Bond pricing, duration, convexity and the duration + convexity price estimate: [CFA Program Level I Fixed Income](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/yield-based-bond-convexity-and-portfolio-properties)
- DV01 and bump-and-reprice: [FRM Part I study notes](https://analystprep.com/study-notes/frm/part-1/one-factor-risk-metrics-and-hedges/)
- P&L explain (sensitivities vs revaluation method, unexplained P&L): [PnL explained](https://en.wikipedia.org/wiki/PnL_explained)
- Accrued interest on Treasury notes: [TreasuryDirect](https://webarchive.library.unt.edu/web/20130216102953/http://treasurydirect.gov/instit/marketables/tnotes/tnotes.htm)
- How the Treasury par yield curve is built: [U.S. Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=yield)
- Daily position and P&L reconciliation as best practice: [NY Fed FX Committee](https://www.newyorkfed.org/medialibrary/microsites/fxc/files/2013/BestPracticeReview2013.pdf)

---

## Data sources

- [Daily Treasury Par Yield Curve Rates, October 2026](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value_month=202610)
- 2-year note 91282CRP8: auction of 22-Sep-2026 ([report](https://primerates.com/treasury-2-year-note-auction-4-787-percent-highest-since-may-2024/))
- 5-year note 91282CRN3: auction of 23-Sep-2026 ([report](https://primerates.com/treasury-5-year-note-auction-5-033-percent-highest-since-june-2006/))
- 10-year note 91282CRF0: [Treasury refunding statement](https://home.treasury.gov/news/press-releases/sb0590) and [auction results](https://www.cmegroup.com/education/events/econoday/692806)
- [Excel functions by category (Microsoft)](https://support.microsoft.com/en-us/office/excel-functions-by-category-5f91f4e9-7b42-46d2-9bd1-63f26a86c0eb)
