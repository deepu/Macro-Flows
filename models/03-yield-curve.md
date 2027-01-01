# Model 3: the yield curve

**Script:** [03-yield-curve.pine](03-yield-curve.pine). **Goes with:** [Lesson 3](../lessons/03-yield-curve.md).

**What it answers:** is the curve getting flatter or steeper, and which end is doing it?

## Put it on a chart

1. In TradingView, open a daily or weekly chart of `TVC:US02Y`.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

The height of each bar is the 30-year yield minus the 2-year. The color shows what has happened over the last 20 bars, about a month on a daily chart:

| Color | Pattern | Trader name | Days in the last 250 |
|---|---|---|---|
| Orange | Flatter, yields rising | Bear flattener | 106 |
| Blue | Flatter, yields falling | Bull flattener | 34 |
| Yellow | Steeper, yields rising | Bear steepener | 38 |
| Green | Steeper, yields falling | Bull steepener | 17 |
| Grey | No clear move | | 55 |

**On December 31, 2026:** 60bps, and yellow. Over the month the 2-year rose 12bps and the 30-year rose 17bps.

- **Orange returning** is what his call for more flattening would look like.
- **Green after a long orange stretch** often means the Fed has turned to cutting.
- **The grey line at 25bps** is his warning level. Our own test backs it over a year, but not over three months.

## When it misleads

- **The color depends on the window.** One day can be orange inside a yellow month, as on December 31. Change the window before you trust a color.
- **It can't tell you why the long end moved.** Growth, inflation and the term premium all look the same here.
- **A flat curve isn't a timer.** It was inverted for most of 2022 to 2024 and no recession followed.

## Change something

Switch the long end to the 10-year, use a weekly chart and set the window to 13 bars, about three months. Find 2007, 2011, 2022 and 2023. Do the colors match the table in Lesson 3?
