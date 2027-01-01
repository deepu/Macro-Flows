# Lesson 9: Why do bonds lose money when yields rise?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md) and [Lesson 3](03-yield-curve.md).*

**The short answer:** a bond's payments are fixed. When new bonds start paying more, your old one is worth less to a buyer, so its price drops. The longer the bond, the more it drops. That's why a "safe" government bond can lose a third of its value in a year.

## 1. Your old fixed deposit, for sale

You put ₹100 into a deposit paying 5% a year. Next week the bank offers 6% on new ones. You need cash and want to sell yours. Who would pay the full ₹100 for 5%, when they can get 6% on a new one?

Nobody. You'd have to drop the price until the buyer is no worse off than with the new deposit.

That's all there is to it: **yields up, prices of existing bonds down. Yields down, prices up.** They're two ways of describing the same thing, like the two ends of a seesaw. When the news says "bonds fell today", it means prices fell and yields *rose*.

## 2. Length is what hurts

If your deposit has one year left, the buyer misses out on 1% for one year. If it has thirty years left, they miss out on 1% *every year for thirty years*. So the price has to fall much further.

![Price change for a 1-point move in yield](img/09-price-and-length.png)

This sensitivity is called **duration**. A duration of 14.5 means the price falls by roughly 14.5% for each 1-point rise in yield.

Look closely at the 30-year bond: it gains 16.2% but loses only 13.0% for the same-sized move. That lopsidedness, called **convexity**, works in the owner's favour. It's small for short bonds and matters a lot for long ones.

## 3. The cushion

A bond also pays you interest while you hold it. That income is a **cushion**: yields can rise a little before you lose money over the year.

| Bond | Yield now | Yields can rise this much in a year before you lose money |
|---|---|---|
| 2-year | 4.98% | About 5 points |
| 10-year | 5.20% | About 0.7 points |
| 30-year | 5.58% | About 0.4 points |

The 30-year pays the *most* interest and has the *thinnest* cushion. Its yield rose by 0.74 points in 2026, which is more than the cushion it had.

## 4. Two bad years

![Results for 2022 and 2026](img/09-two-bad-years.png)

In both years yields jumped. But 2022 was far worse, for two reasons. Yields rose by more, about 2.1 points on the 30-year. And they started at only 1.9%, so there was almost no cushion. Rising from a low yield hurts most.

**If you own bond funds in India,** this applies to you too. A fund that holds long government bonds, often called a gilt or long-duration fund, can fall when Indian yields rise, even though the government will always pay. Look for the fund's "modified duration" in its factsheet. That's the number from section 2.

## 5. How he uses it, step by step

This comes from his free primer on the bond market.

1. **Never stop at "bonds fell".** A yield has two parts: the real rate, and the inflation people expect (Lesson 1). Ask which part moved.
2. **Expected inflation follows inflation. Real rates follow the Fed.** So each part points to a different cause.
3. **Ask the same question at every length:** 2-year, 10-year, 30-year. Different lengths can move for different reasons (Lesson 3).
4. **Learn the short end first.** His complaint is that people who buy the riskiest things, like shares and crypto, often know the least about short-term rates, even though everything else is priced off them.

Point 4 is a good reason for the order of these lessons.

## 6. The best case for not worrying

- **Hold to the end and you get your money back.** If you keep a government bond until it matures, the price swings in between don't matter. The loss is on paper.
- **But the cost is still real.** You're stuck earning the old, lower rate while everyone else earns the new one. And you can't always choose when you'll need the money.
- **Higher yields make bonds safer from here.** A bond bought at 5.6% has nearly three times the cushion of one bought at 1.9%.

## 7. December 31, in prices

The 30-year yield rose 9bps, which sounds tiny. The bond's price fell about **1.4%**, more than the S&P 500's 0.9% that day. The 2-year's yield rose *more*, by 13bps, but its price fell only 0.2%.

A bigger move in yield, a much smaller loss. That's duration at work.

## 8. Try it

Put [Model 9](../models/09-bond-prices.md) on a chart, then answer these before opening the answers.

**1. You think the Fed will cut rates sharply next year. Which would gain more in price, a 2-year or a 30-year bond?**

<details><summary>Answer</summary>

It isn't obvious. The 30-year moves far more for each point of yield. But the 2-year's *yield* would fall more, because it follows the Fed (Lesson 2). If the 30-year's yield doesn't fall, or even rises, the long bond could lose money while the Fed cuts.
</details>

**2. A bond fund has a duration of 7, and yields rise by half a point. Roughly what happens to its price?**

<details><summary>Answer</summary>

It falls by about 3.5% (7 × 0.5). Any interest it earns softens that.
</details>

**3. Link the lessons. On a Squeeze day (Lesson 4), why do people who hold long bonds as a cushion get hurt most?**

<details><summary>Answer</summary>

On a Squeeze day, yields rise while stocks fall. Long bonds have the highest duration, so they lose the most. The thing that was meant to protect them falls along with their shares, sometimes by more.
</details>

**Now explain it back.** In three or four sentences: how can someone lose a third of their money on a bond that the US government pays in full and on time?

## Words from this lesson

| Word | Meaning |
|---|---|
| Duration | Roughly how many percent a bond's price falls for a 1-point rise in yield |
| Convexity | Why a long bond gains more from a fall in yields than it loses from an equal rise |
| Maturity | The date a bond pays back its full amount |
| Gilt fund | In India, a mutual fund that holds government bonds |

## Sources

- His approach: [The Bond Market](https://www.capitalflowsresearch.com/p/the-research-hub-the-bond-market), a free primer from 2023. The explanation, charts and numbers here are ours.
- Data: TradingView (US 2, 10 and 30-year yields). Yearly results are our estimates.
