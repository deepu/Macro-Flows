# Model 7: the price of protection

**Script:** [07-price-of-protection.pine](07-price-of-protection.pine). **Goes with:** [Lesson 7](../lessons/07-price-of-protection.md).

**What it answers:** is protection cheap or expensive compared with how much the market is really moving?

## Put it on a chart

1. In TradingView, open a **daily chart of `TVC:VIX`**.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.

## How to read it

| On the chart | What it is | Dec 31, 2026 |
|---|---|---|
| Orange | Expected swings (the VIX) | 17.7 |
| Blue | Actual swings over the last 20 days | 20.1 |
| Yellow background | Protection is cheap: orange is under 0.75 times blue | Off, at 0.88 |

- **Orange above blue:** normal. Insurance costs a bit more than the risk.
- **Orange well below blue:** protection is cheap. Stocks have still usually risen, but big falls were twice as common.
- **Orange spiking far above blue:** panic. Protection is expensive, often near the worst of a fall.

The table also shows the size of a normal day, 1.1% at the moment, and three-month protection minus one-month. When that turns **negative**, people are more worried about right now than about later, which is a sign of stress.

## When it misleads

- **Blue looks back, orange looks forward.** One wild day stays in the blue line for 20 days, then drops out overnight. The gap can close without anything changing in the market.
- **It says nothing about direction.** Cheap protection isn't a reason to expect a fall.
- **The 0.75 line is our choice.** The history is from about 18 separate stretches, so don't read too much into it.
- **It shows the average price of protection.** Puts far below the market can cost much more than the VIX suggests.

## Change something

Find March 2020 and November 20, 2026. What were orange and blue doing on the worst days? Would protection have been worth buying *then*?
