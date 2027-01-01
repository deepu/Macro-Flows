# Model 9: bond prices

**Script:** [09-bond-prices.pine](09-bond-prices.pine). **Goes with:** [Lesson 9](../lessons/09-bond-prices.md).

**What it answers:** if you'd bought a government bond a year ago, how would you have done?

## Put it on a chart

1. In TradingView, open a **daily chart of `TVC:US02Y`**.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

Each line shows the result, interest included, of buying that bond a year earlier and holding it until that day.

| Dec 31, 2026 | 2-year | 10-year | 30-year |
|---|---|---|---|
| Price lost per 1-point rise in yield | 1.9% | 7.7% | 14.5% |
| Result over the last year | +2.0% | -3.5% | -6.1% |

- **All three lines above zero:** a good year to lend.
- **The 30-year far below the others:** yields have been rising, and length has been punished.
- **The 30-year far above the others:** yields have been falling.

## When it misleads

- **It counts trading days, not calendar dates.** The lesson measures from December 31, 2025 and gets -3.2% and -5.7%. The model looks back 252 bars and lands on a slightly different day.
- **It's an estimate.** It assumes the bond ends the year at the yield for its original length. That matters most for the 2-year, which is really a 1-year bond by then.
- **Real funds differ.** They hold many bonds, charge fees and keep replacing old bonds with new ones.

## Change something

On a weekly chart, set the holding period to 52. Find 2022 and 2020. What did the 30-year line do in each?
