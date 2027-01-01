# Lesson 7: What does the price of protection tell you?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 4](04-stocks-and-yields.md) and [Lesson 6](06-rotation.md).*

**The short answer:** it tells you how big a move people are bracing for, not which way it will go. When protection is cheap while the market is still swinging around, few people are prepared for a shock. That hasn't made a fall *likely* in the past. It has made a *big* one more common.

## 1. Insurance for a portfolio

You can insure a car. You can also insure shares. A **put option** is a contract that pays you if a price falls below a chosen level before a set date. You pay for it up front, and that cost is the **premium**.

If the price stays above your level, the option expires worthless and the premium is gone, like car insurance in a year without an accident.

Like any insurance, its price depends on fear. Umbrellas cost more once it's raining. Puts cost more after stocks have already fallen.

## 2. The VIX: a price, not a forecast

The **VIX** is worked out from the prices of S&P 500 options. It shows how much movement people are paying to insure against over the next month. It's often called the "fear index".

It's quoted as a yearly percentage, which isn't very intuitive. **Divide it by 16** to get the size of a normal day:

> VIX of 17.7 ÷ 16 = the market expects days of about **1.1%**, up or down

That's called **implied volatility**: the movement built into prices. Compare it with **realised volatility**, which is how much the market has actually been moving.

Usually implied is the higher of the two. Since 1990, the VIX was above what the market did over the next month about 86% of the time. That makes sense: insurers need to earn a living.

## 3. What happened in December

![Expected and actual swings in the S&P 500](img/07-expected-and-actual.png)

Until November, things were normal: protection cost more than the market's real swings. Then stocks started lurching around. Between December 15 and December 24, stocks rallied and the VIX dropped from 25 to under 15, while the market's actual swings were still large.

So insurance became cheap just after the storm, with the ground still wet.

## 4. His reasoning, step by step

1. The VIX collapsed in about three weeks, and protection cost only about 0.6 times the market's actual swings, a low for the year.
2. Protection for the next month costs less than for three months. So people expect calm now and worry later.
3. His other drivers say there's little upside: rates are a lid, and risky stocks are weak (Lessons 4 and 6).
4. Put those together: **limited upside, and nobody is braced for a drop.** The move that isn't priced is a big one down.
5. So if he wants to lean bearish, he prefers owning puts to betting directly on a fall. A put can only lose its premium, while a direct bet can lose far more if stocks rise.

His example was puts at 7,100 on the S&P 500, lasting a few months. **That's his view for his own portfolio, not advice for yours.** Many options expire worthless, and being right about the direction but wrong about the timing still loses the whole premium. What's worth learning is the *reasoning*: first ask what's priced, then look for what isn't.

**What we could check**

| His claim | What we found |
|---|---|
| The VIX went from 23 to under 16 in 15 trading days | **Matches.** 23.3 on December 7, 15.6 on December 29 |
| Protection cost about 0.6 times actual swings | **Roughly.** We get 0.59 on December 18, but 0.78 by December 29. He may use a different measure |
| One-month protection is cheaper than three-month | **Matches.** 17.7 against 19.8 |

## 5. Does cheap protection warn of anything?

We went back to 1990 and looked at every day when the VIX was under 0.75 times actual swings:

![What followed when protection was cheap](img/07-what-followed.png)

Read both halves together. Stocks were *higher* a month later 70% of the time, a bit better than usual. But a fall of more than 5% was **twice as common**. Most of the time nothing bad happened, and when it did, it was worse.

That's what people mean by **fragile**. A fragile glass isn't about to break. It just breaks badly if something hits it.

## 6. The best case against him

- **Usually, nothing happens.** By our count, stocks rose 70% of the time from here. Buying protection every time it looks cheap costs money in most cases.
- **Small sample.** Those 116 days fall into only about 18 separate stretches since 1990. One or two bad ones carry a lot of weight.
- **Cheap can be right.** The VIX looks forward, and actual swings look back. After a storm, the next month often *is* calmer, and then protection wasn't cheap at all.
- **It's already changing.** The VIX rose from 14.8 on December 24 to 17.7 on December 31. Against actual swings it's now at 0.88, so the gap he wrote about has mostly closed.

## 7. Try it

Put [Model 7](../models/07-price-of-protection.md) on a chart, then answer these before opening the answers.

**1. The VIX is 32. Roughly how big a daily move does the market expect? Does that mean stocks will fall?**

<details><summary>Answer</summary>

About 2% (32 ÷ 16), up or down. It doesn't tell you the direction. A high VIX often appears near the *end* of a fall, when fear is at its worst.
</details>

**2. Stocks are calm and the VIX is 12. A friend says "fear is low, so a crash is coming." What do you say?**

<details><summary>Answer</summary>

Low fear in a calm market is normal, and it can last for years. What matters is the VIX *compared with* actual swings. If both are low, protection is fairly priced. Even when it really is cheap, stocks have usually risen over the next month.
</details>

**3. Link the lessons. Why might January 13 matter more than usual if protection is cheap?**

<details><summary>Answer</summary>

Hot inflation could raise the Fed's expected peak (Lesson 2) and make it a Squeeze day (Lesson 4), with stocks and bonds both falling. If few people own protection, more of them have to sell or rush to buy it at once, and that makes the move bigger.
</details>

**Now explain it back.** In three or four sentences: how can protection be cheap, stocks be likely to rise, and the market still be fragile, all at the same time?

## Words from this lesson

| Word | Meaning |
|---|---|
| Put option | A contract that pays if a price falls below a set level by a set date |
| Premium | What you pay for an option, and the most a buyer can lose |
| VIX | The size of S&P 500 swings that option prices imply for the next month |
| Implied volatility | The movement built into option prices |
| Realised volatility | How much the market actually moved |
| Complacent | Not prepared for bad news |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 3](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part-e76) (paid). The explanation, charts and tests here are ours.
- Data: TradingView (S&P 500, VIX, three-month VIX), from 1990.
