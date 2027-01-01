# Model 1: the 2-year after inflation

**Script:** [01-real-2-year.pine](01-real-2-year.pine). **Goes with:** [Lesson 1](../lessons/01-real-rates.md).

**What it answers:** how tight is the 2-year once you take inflation out, and does the answer change with the inflation you pick?

## Put it on a chart

1. In TradingView, open a chart of `TVC:US02Y` on the daily or weekly timeframe.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.
3. In the settings, switch **What to show** between the real 2-year and the curve.

## How to read it

| Line | What it is | Dec 31, 2026 |
|---|---|---|
| Blue | 2-year minus core CPI | 2.05% |
| Orange | 2-year minus core PCE | 1.57% |
| Green | 5-year inflation-protected yield, the market's own real rate | 2.72% (Dec 30) |
| Grey | Zero. Below it, lenders lose to inflation | |

- **All three rising:** money is getting tighter whichever way you look at it.
- **Green well above orange, as now:** the market expects inflation to fall. Watch which one moves to close the gap.
- **Blue and orange jump on the first day of a month:** that's a new inflation number, not a market move.

The curve view shows the 30-year yield minus the 2-year, 60bps at the close. The grey line at 25bps is the level below which, he says, new highs in the 2-year have often marked the end of the move. We test that in [Lesson 3](../lessons/03-yield-curve.md).

## When it misleads

- **History looks slightly smarter than it was.** TradingView shows each month's inflation from the start of the next month, but CPI comes out one to two weeks later and PCE about three to four weeks later. Fine for learning, wrong for backtesting.
- **Green covers five years, the others two, and it arrives a day late.** Compare direction more than exact levels.
- **Don't compare it with stocks on a stock chart.** The bond day ends after the stock day, so TradingView can pair today's stock move with yesterday's yield. That makes real links vanish.
- **It doesn't say "buy" or "sell".** It tells you which argument about rates the data supports.

## Change something

Set **Curve level to watch** to 0 and switch to the curve view on a weekly chart. Each dip below the line is an inverted curve. What happened to the economy in the year or two after each one?
