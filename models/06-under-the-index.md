# Model 6: under the index

**Script:** [06-under-the-index.pine](06-under-the-index.pine). **Goes with:** [Lesson 6](../lessons/06-rotation.md).

**What it answers:** is money leaving stocks, or just moving between them?

## Put it on a chart

1. In TradingView, open a **daily chart of `SP:SPX`**.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

The height of each bar is the number of sectors, out of 11, that rose over the last 20 trading days. The color is the pattern:

| Color | Pattern | Index | Most sectors |
|---|---|---|---|
| Green | Broad rise | Up | Up |
| Yellow | Narrow rise | Up | Down |
| Blue | Rotation | Down | Up |
| Orange | Broad fall | Down | Down |

**On December 31, 2026:** orange, with 1 sector of 11 up. The S&P 500 was down 1.8%, the average stock down 2.9% and technology down 0.7%.

- **Blue turning to orange,** as in December: the shelter has stopped working.
- **Yellow for a long time:** the index depends on very few companies.
- **The average stock doing worse than the index:** the weakness is broad, even if the headline looks mild.

## When it misleads

- **It counts sectors, not how far they moved.** Six sectors up by 0.1% still counts as "most".
- **The edge is sharp.** One sector moving from +0.1% to -0.1% can change the color. Look at the numbers in the table too.
- **The window matters.** Over the last quarter, 2026 ended as a rotation. Over the last 20 days, it was a broad fall. Both are true.
- **Dividends are left out.** That slightly understates steady sectors like utilities.

## Change something

Set the window to 60 days. Does the pattern on December 31 change? Which version would you have wanted to know about?
