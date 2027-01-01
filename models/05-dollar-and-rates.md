# Model 5: the dollar and rates

**Script:** [05-dollar-and-rates.pine](05-dollar-and-rates.pine). **Goes with:** [Lesson 5](../lessons/05-dollar-and-rates.md).

**What it answers:** does the dollar still give back its gains when US yields fall?

## Put it on a chart

1. In TradingView, open a **daily chart of `TVC:US02Y`**.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

The model takes the last 40 trading days and adds up the dollar's moves in two piles:

| Line | What it adds up | Dec 31, 2026 |
|---|---|---|
| Blue | The dollar's moves on days the 2-year **rose** | +4.6% |
| Orange | The dollar's moves on days the 2-year **fell** | +0.8% |

- **Blue above zero, orange below:** normal. The dollar is following US yields.
- **Both above zero, as now:** the dollar is being held for some other reason.
- **Orange turning down through zero:** the change he's waiting for. In his view, a bigger fall could follow.

The table also shows the dollar index and the gap between US and German 2-year yields, 192bps on December 31.

## When it misleads

- **It's slow.** It covers 40 days, so one sharp reversal won't turn it at once. For his test, look at the single days when the 2-year drops 5bps or more.
- **It rebuilds the dollar index from six currency pairs.** TradingView's own index arrives a day late on a yield chart. Ours matched the official close to within 0.01 on December 31.
- **Holidays distort the gap.** If one country's market is shut, its yield is stale. That was probably the case for Germany on December 31.
- **The gap shown is only against Germany.** It tells you little about the yen or the rupee.
- **It shows that something else is going on, not what.**

## Change something

Set the window to 150 days. Does the orange line go below zero? You're now mixing in the months when the dollar still behaved normally.
