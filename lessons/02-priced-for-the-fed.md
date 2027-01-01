# Lesson 2: What has the market already priced for the Fed?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md).*

**The short answer:** almost one full hike on January 27, and about three in total by the autumn of 2027. Since those hikes are already in the price, they won't move the 2-year much when they arrive. What moves it is a change in where the market thinks the Fed will *stop*.

## 1. Good news that isn't news

A company reports record profits and its share price falls. You've probably seen this happen with Indian IT stocks. The results were good, but everyone expected even better, and that expectation was already in the price.

Interest rates work the same way. When something is **priced in**, the market has already moved for it. So the useful question is never "will the Fed hike?" It's "**will the Fed do more or less than what's priced?**"

## 2. Where the market writes down its forecast

You don't have to guess what the market expects. People trade it every day.

**Fed funds futures** are contracts on the Fed's average rate in a given month. To read one, subtract the price from 100:

> February 2027 contract: price 95.64. Expected rate in February: 100 - 95.64 = **4.36%**

Line up every month and you get the path the market expects.

![The expected Fed path on Dec 30 and Dec 31](img/02-expected-path.png)

Look at the orange line first. The market expects the Fed's rate to climb from 4.14% now to about 4.89% in October 2027, then drift down a little. That's 0.75 points, or **three hikes** of 0.25 each.

## 3. Turn a price into odds

The Fed decides on January 27 and doesn't meet in February. So February's rate will simply be whatever it decides in January. That makes February a clean bet on one meeting:

1. Expected rate in February: 4.36%
2. Fed's rate now: 4.14%
3. The gap: 0.22 points
4. One hike is 0.25 points, and 0.22 ÷ 0.25 = **88%**

The widely quoted CME FedWatch tool showed nearly 88% that day too. It's the same sum.

Now see what the decision itself can do to that contract:

![How the contract moves if the Fed hikes or skips](img/02-hike-or-skip.png)

A hike moves it 3bps, because 22 of the 25 are already there. A skip moves it 22bps the other way. **The more certain the market is, the less the expected result matters, and the more a surprise hurts.**

**A trap:** this doesn't mean you should bet on a skip. An 88% chance of 3bps and a 12% chance of 22bps balance out almost exactly. The odds are fair. You only have an edge if you know something the price doesn't.

## 4. The number that matters more: the peak

January is one meeting. A 2-year loan lasts through about fifteen of them. So the 2-year cares most about where rates top out and how long they stay there.

We call that the **expected peak**. To see beyond 2027, we read it from a similar contract, *three-month SOFR futures*. SOFR is another overnight rate that stays close to the Fed's.

![The 2-year yield and the expected peak](img/02-peak-and-2-year.png)

The two lines move almost as one. Since late August, daily changes in the expected peak explain over 80% of the daily changes in the 2-year. In practice, **to have a view on the 2-year is to have a view on the peak.**

## 5. His reasoning, step by step

In Part 1, with the 2-year at 4.85%, he argued:

1. About two and a half hikes were priced, with a peak of 4.81%. Our figures for that day match both.
2. The peak had topped out at 4.91% in September and hadn't beaten it since, even after the December hike.
3. So hikes alone wouldn't push the 2-year to a lasting new high. For that, **the peak itself had to go above 4.91%.**

This is the most useful habit in the whole post. He doesn't ask whether the Fed will hike. He asks what would have to change in the price.

**The best case against leaning on this:**

- **Futures are often wrong.** By his account, a year ago they were pricing cuts for 2026. The Fed hiked twice.
- **They aren't pure forecasts.** Some people trade them as insurance, which pushes prices away from what anyone truly expects.
- **It's partly circular.** The peak and the 2-year react to the same news at the same moment. Saying the peak "explains" the 2-year tells you what the move was about, not what caused it.

## 6. December 31, seen properly

In Lesson 1 we saw the 2-year jump 13bps in a day as oil rose. Now we can see what the market actually changed its mind about.

| | Dec 30 | Dec 31 | Change |
|---|---|---|---|
| Hike priced for January 27 | 84% | 88% | barely moved |
| Expected peak | 4.785% | 4.94% | **+15.5bps** |
| 2-year yield | 4.85% | 4.98% | +13bps |

The market didn't decide that the Fed would act sooner. It decided the Fed would have to go **further**.

And 4.94% is above 4.91%. His condition for a lasting break was met, for one day at least. A "weak break" now looks less likely than it did when he wrote. Whether the peak stays above 4.91% is the thing to watch, more than the 2-year itself.

## 7. Try it

Put [Model 2](../models/02-priced-for-the-fed.md) on a chart, then answer these before opening the answers.

**1. The Fed hikes on January 27, as expected, and the 2-year *falls*. How can that happen?**

<details><summary>Answer</summary>

The hike was already priced, so it added almost nothing. Something else the Fed said, perhaps hinting that it's nearly done, lowered the expected peak. The 2-year followed the peak.
</details>

**2. A contract for a month right after a meeting is at 95.50. The Fed's rate is 4.25%. What's the chance of a 0.25-point hike?**

<details><summary>Answer</summary>

100%. The expected rate is 100 - 95.50 = 4.50%, which is 0.25 above today's. The hike is fully priced, so delivering it should move that contract by nothing.
</details>

**3. Link the two lessons. Inflation on January 13 is hotter than expected. Trace it through to the 2-year.**

<details><summary>Answer</summary>

Hotter inflation means today's rate is less restrictive than it looked (Lesson 1). So the Fed may have to go further, which raises the expected peak (Lesson 2). The 2-year rises with it. January's odds hardly matter, since they're already close to 100%.
</details>

**Now explain it back.** In three or four sentences: why can the Fed raise rates and the 2-year not move at all? Send it to Claude along with your Lesson 1 answer.

## Words from this lesson

| Word | Meaning |
|---|---|
| Priced in | The market has already moved for it |
| Fed funds futures | Contracts on the Fed's average rate in a given month. Expected rate = 100 - price |
| SOFR futures | Similar contracts on another overnight rate, reaching further into the future |
| Expected peak | The highest Fed rate the market expects in this cycle |
| Repricing | The market changing its mind about the path |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 1](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part) (paid). The explanation and charts here are ours.
- Data: TradingView (Fed funds and SOFR futures, 2-year yield) and FRED (Fed funds rate).
- FedWatch odds on December 31: [FXStreet](https://www.fxstreet.com/news/british-pound-set-for-2026-loss-as-fed-hike-odds-jump-to-88-202612311530). Meeting dates: [Federal Reserve](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261112a.htm).
