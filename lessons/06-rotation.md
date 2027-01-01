# Lesson 6: What's really moving the index?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md) and [Lesson 4](04-stocks-and-yields.md).*

**The short answer:** mostly its biggest companies. An index can fall 12% while the average stock barely moves, and that's what happened last autumn. So "the market is down" needs a second question: is money *leaving* stocks, or just *moving* between them?

## 1. The index is not the market

Think of a cricket team where one batsman scores a third of all the runs. When he has a bad month, the team's total collapses, even if the other ten are batting as usual. Look only at the total and you'd think the whole team was in trouble.

The S&P 500 works like that. Each company counts by its size, which is called being **weighted by size**. Technology alone is about 34% of the index. Nifty is similar: a handful of giants like HDFC Bank and Reliance move it far more than the rest.

To see what a typical stock is doing, use an **equal-weight** index, which gives all 500 companies the same say. We'll call that the **average stock**.

## 2. Last autumn, sector by sector

![Sector moves from October 6 to December 15](img/06-sectors.png)

The sum is simple. Technology fell 24.8% and is about a third of the index:

> 34% × 24.8% = about 8 of the 12 points the index lost

One sector did roughly two thirds of the damage. Five sectors went *up*.

![The S&P 500 and the average stock since October 6](img/06-index-and-average.png)

## 3. Four patterns

Put the index next to the number of sectors rising, and you get four patterns:

| | Most sectors up | Most sectors down |
|---|---|---|
| **Index up** | **Broad rise:** healthy, everyone joins in | **Narrow rise:** a few giants do all the work |
| **Index down** | **Rotation:** money moves from the giants to the rest | **Broad fall:** money leaves stocks. Traders call this **risk-off** |

Rotation and a broad fall can look the same in the headlines. They call for opposite reactions. In a rotation, there's still somewhere to be. In a broad fall, there mostly isn't.

## 4. Why would money rotate?

This is Lesson 1 at work. A fast-growing tech company earns most of its profits far in the future. A company selling soap earns them now. When real rates rise, money today is worth more compared with money in ten years, so **the far-off profits lose more value**. The soap company hardly notices.

That's why rising real rates often hit expensive, risky stocks first. Traders measure this with **beta**: a stock with a beta of 2 tends to move twice as much as the market, in both directions. High-beta stocks are the risky end.

## 5. His reasoning, step by step

1. **Ask first: rotation or risk-off?** He says rotation. Over the last quarter, nearly all the sectors rose while the index fell. *(Up to December 29, we count ten of eleven.)*
2. **Higher real rates are the cause.** They hit high-beta stocks months before the index turned.
3. **The late-December rally doesn't convince him.** High-beta stocks barely joined in, so he reads it as short covering and rotation, not real confidence.
4. **So don't bet on the index.** Every stock's move has three parts: the market, its sector, and the company itself. With the market part going nowhere, you need the other two.

**What we could check**

| His claim | What we found |
|---|---|
| Oct 6 to Dec 15: index about -12%, average stock about -2% | **Matches.** -11.8% and -2.3% |
| High-beta stocks peaked in June, four months before the index | **Partly.** In plain prices they peaked in October, with the index. Take out the market's own push and they peaked in late June |
| They've fallen more than 40% against low-beta stocks since June | **We can't match this.** We get 11% from the June peak on the same market-adjusted basis, or 19% from October in plain prices. He may be using a different basket of stocks |

The idea survives. The size of it depends heavily on how you measure.

## 6. The best case against him, and what changed in December

- **Rotation can turn into risk-off.** Selling can start with the giants and spread. Calling it "just rotation" is comforting right up to the point when it isn't.
- **It may already be happening.** Over the 20 trading days to December 31, **only one sector of eleven rose**. The average stock fell 2.9%, *more* than the index's 1.8%. By our table, that's a broad fall and not a rotation.

That second point matters. His evidence covers the whole quarter, and for the quarter he's right. But the pattern was strongest in October and November. In December, the places that had been sheltering people stopped working.

On December 31 itself, the S&P 500 fell 0.9%, and ten of the eleven sectors fell with it. Energy was the exception, helped by oil.

## 7. Try it

Put [Model 6](../models/06-under-the-index.md) on a chart, then answer these before opening the answers.

**1. The index hits a record high, but only three of eleven sectors are up. Is that good news?**

<details><summary>Answer</summary>

It's a narrow rise. A few giants are carrying it. It can go on for a long time, but the index now depends on very few companies. If they stumble, little else is holding it up.
</details>

**2. Technology is 34% of the index and falls 10%. Every other sector is flat. What does the index do? What does the average stock do?**

<details><summary>Answer</summary>

The index falls about 3.4% (34% × 10%). The average stock falls less, because tech companies are a much smaller share of the 500 by number than by size.
</details>

**3. Link the lessons. Inflation on January 13 comes in hot, and real rates jump. Which pattern would you expect, and what would worry you?**

<details><summary>Answer</summary>

Higher real rates hurt high-beta tech first, so you might see rotation: index down, but cheaper, steadier sectors holding up. The worry is a broad fall, with every sector down. Together with rising yields, that would be a Squeeze (Lesson 4), and there'd be nowhere to hide in stocks or bonds.
</details>

**Now explain it back.** In three or four sentences: a friend says "the market crashed 12% this autumn". What would you tell them?

## Words from this lesson

| Word | Meaning |
|---|---|
| Weighted by size | Bigger companies count for more in the index |
| Equal-weight, average stock | Every company counts the same |
| Sector | A group of companies in the same business. The S&P 500 has eleven |
| Rotation | Money moving between parts of the market |
| Risk-off | Money leaving risky things altogether |
| Beta | How much a stock tends to move when the market moves 1% |
| Short covering | People who bet on a fall buying back, which pushes prices up |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 3](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part-e76) (paid). The explanation, charts and tests here are ours.
- Data: TradingView (S&P 500, equal-weight, sector, high-beta and low-volatility funds). Price moves only, without dividends. The low-volatility fund stands in for low-beta stocks.
