# Model 4: stocks and yields

**Script:** [04-stocks-and-yields.pine](04-stocks-and-yields.pine). **Goes with:** [Lesson 4](../lessons/04-stocks-and-yields.md).

**What it answers:** are stocks and the 2-year moving together right now, and would bonds have cushioned the bad days?

## Put it on a chart

1. In TradingView, open a **daily chart of `TVC:US02Y`**. This matters: on a stock chart the dates slip by a day and the link disappears.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

Bars above zero (blue) mean stocks and yields have moved together over the last 40 trading days. Bars below zero (orange) mean they've moved opposite ways.

| Table row | What it tells you | Dec 31, 2026 |
|---|---|---|
| Link | How tight the relationship is, from -1 to +1 | 0.58 |
| 2-year move per 1% in stocks | The size of the move, on average | 2.1bps |
| Big falls where the 2-year fell too | How often bonds cushioned a fall of 1% or more | 10 of 10 |
| Latest day | Growth, Relief, Squeeze or Fear | Squeeze |

- **Link high, cushion working:** the market's worry is growth.
- **Link falling towards zero, with several Squeeze days:** the worry is turning back to inflation and the Fed.

## When it misleads

- **It's slow.** It looks back 40 days, so it turns well after the market does. The latest day's type is the early clue.
- **A few huge days can dominate it.** Check whether the link survives without the biggest move.
- **It can't tell you who is leading.** It only says the two moved together.
- **A link near zero isn't "nothing happening".** It may be two opposite patterns cancelling out.

## Change something

Change the stock index to `NSE:NIFTY`. Does Nifty move with US yields the way the S&P 500 does? Remember that India closes hours before the US, so Nifty often reacts the next day.
