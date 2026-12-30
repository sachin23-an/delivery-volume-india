# Research Rules (written before looking at any result)

**Working title:** Real Buyers or Day Traders? Delivery Volume and Stock Returns in India, 2003-2026
**Author:** Sachin Kumar
**Version:** 1.0, 30 December 2026

This file fixes the questions, data, tests and pass marks before the main results are calculated. Results will be reported whether they support the idea or not. Any later change goes in the change log at the end, with the date and the reason.

## 1. Question

NSE reports how much of each stock's daily volume ends in delivery (shares kept) rather than being closed out the same day.

Does unusually high delivery predict higher returns, and does the effect survive trading costs?

## 2. What is already known

- An earlier project (NSE Alpha) used delivery data from 2020 onwards and found it useful. **Data from 2020 onwards is therefore not a clean test.**
- No relation between delivery and returns has been examined for 2003 to June 2019. **This is the main test period.**
- Before writing this file, only data quality was checked: whether files exist, the yearly level of delivery, and whether splits can be detected.

| Period | Dates | Role |
|---|---|---|
| Main | Jan 2003 to Jun 2019 | Decides the hypotheses |
| Gap | Jul 2019 to Dec 2019 | Reported separately, decides nothing |
| Later | Jan 2020 to Dec 2026 | Shows whether the effect continued; not a clean test |

## 3. Data

- Daily NSE price files and NSE security-wise delivery files, EQ series only.
- Every stock listed on each date is included, so companies that later delisted stay in the sample.
- **Universe:** at each month-end, the 300 stocks with the highest median daily traded value over the past 60 trading days, price of at least Rs 10, and at least 50 trading days of data in those 60. ETFs are removed.
- **Splits and bonuses:** NSE corporate action files from 2010. Before 2010, an opening price more than 22% below the previous close is treated as a possible split or bonus. It is adjusted if the ratio is within 5% of 1/2, 1/3, 1/4, 1/5, 1/10, 2/3, 3/4, 2/5 or 3/5. Otherwise that stock-week is removed.
- Check of the gap rule on 2017-18, 500 most traded stocks each day: it caught 71 of 72 large splits and bonuses. It cannot detect small bonuses.
- **Delisting:** the last traded price is used. A second run assumes a further 30% loss.
- Returns exclude dividends.

## 4. Signal

Delivery % = deliverable quantity / traded quantity.

**Abnormal delivery** = log(average delivery % over the last 5 trading days) minus log(average delivery % over the 60 trading days before those 5).

This compares each stock with its own normal level. There is one signal definition, with no tuning.

**Timing:** the signal is calculated after the close on the last trading day of each week. Trades happen at the next trading day's open and are held until the open after the next weekly signal.

## 5. Hypotheses

**H1 (main): stocks with unusually high delivery earn higher returns over the next week.**

- Test A: sort the 300 stocks into 5 equal groups each week. Measure the equal-weighted return of the top group minus the bottom group.
- Test B: weekly Fama-MacBeth regression of next-week return on abnormal delivery with the controls in section 6.

**H2: price moves on low delivery reverse more than price moves on high delivery.**

- Test: add (past 5-day return x abnormal delivery) to the regression in Test B. H2 predicts a positive coefficient.

**Side question (not a main claim): did the effect change after SEBI's peak margin rules?**

- The rules were phased in from December 2020 to September 2021. COVID and the retail trading boom overlap with this period, so the comparison is descriptive and will not be called causal.

## 6. Controls

Past 5-day return, 12-month return skipping the latest month, 60-day volatility, 60-day market beta, log traded value, and abnormal turnover (same formula as abnormal delivery, using traded value).

Daily market capitalisation is not in these files, so log traded value stands in for size. This is a limitation.

Signals and controls are converted to weekly cross-sectional ranks scaled from -0.5 to 0.5.

## 7. Pass marks

Newey-West standard errors with 4 weekly lags. Main period only.

| Result | Rule |
|---|---|
| H1 supported | Tests A and B both positive, both with t of at least 3 |
| H1 suggestive | Both positive, both with t of at least 2, but not both at 3 |
| H1 contradicted | Both negative, both with t of -2 or lower |
| H1 not supported | Anything else |

H2 uses the same marks on its one coefficient. The higher bar of 3 is used because many signals have been tested in finance and some look good by luck.

## 8. Can it be traded?

- Costs per side: 0.10%, 0.20% (main case) and 0.30%, plus the break-even cost.
- Overnight short selling is restricted in the Indian cash market, so the long-short result measures information, not a ready strategy.
- The practical test is **long-only**: the top group minus the equal-weighted average of all 300 stocks, after costs.
- It is called tradable only if the long-only excess return after 0.20% per side is positive with t of at least 2.
- Turnover and capacity at 1% of daily traded value will also be reported.

## 9. Robustness checks (fixed list)

1. Holding period of 20 trading days instead of one week
2. Top 100 stocks only
3. Value-weighted by traded value
4. Sub-periods: 2003-08, 2009-14, 2015 to June 2019
5. Only 2010 to June 2019, where official corporate action files exist
6. Extra 30% loss on delisting
7. Entry one day later
8. Placebo: shuffle the signal across stocks within each week, 1,000 times

All eight will be reported. None can turn a failed main test into a pass.

## 10. What would prove the idea wrong

- H1 fails the marks in section 7.
- The effect disappears once abnormal turnover and past returns are controlled for. Delivery would then add nothing new.
- The result sits inside the middle 95% of the placebo results.
- The effect exists but does not survive costs. The paper will then say it is real but not tradable.

## 11. Openness

- Code will be public. Raw NSE files will not be re-uploaded; download code will be provided.
- AI tools were used to help write this plan and the code. The author is responsible for checking all of it.
- The paper will be released as a working paper. It is not peer reviewed.

## Change log

| Date | Change | Reason | Before or after seeing results |
|---|---|---|---|
| 30 Dec 2026 | Version 1.0 | First version | Before |
