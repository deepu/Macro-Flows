# Lesson 4: When do stocks and yields move together?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md) and [Lesson 2](02-priced-for-the-fed.md).*

**The short answer:** it depends on what people are worried about. When the worry is growth, stocks and yields fall together. When the worry is inflation and the Fed, yields rise and stocks fall. The switch between the two can happen in a day, and in 2026 it happened on November 5.

## 1. The same yield can rise for two reasons

Suppose the 2-year jumps today. Is that good or bad for stocks?

- **The economy is stronger than expected.** Companies will earn more. The Fed can afford higher rates. Stocks can rise *along with* yields.
- **Inflation is hotter than expected.** Companies don't earn more, but borrowing costs more. Stocks usually fall *while* yields rise.

The yield doesn't tell you which one it is. The stock market's reaction does. Put the two together and every day falls into one of four types:

| | Yields up | Yields down |
|---|---|---|
| **Stocks up** | **Growth:** good news about the economy | **Relief:** inflation or Fed worry fades |
| **Stocks down** | **Squeeze:** money gets dearer, with no growth to pay for it | **Fear:** the economy or markets look shaky, and money runs to safety |

Growth and Fear days make stocks and yields move **together**. Relief and Squeeze days make them move **opposite** ways.

## 2. It lasts for years, until it doesn't

![Link between stocks and the 2-year yield since 1988](img/04-link-history.png)

We measure this with **correlation**: +1 means two things always move the same way, -1 means always opposite, and 0 means no pattern.

- **Before 1998:** mostly opposite. People still feared inflation.
- **1998 to 2020:** mostly together. Inflation was quiet, so the big fear was a weak economy.
- **Since 2021:** mostly opposite again, with switches.

**Why you should care.** When a yield falls, the price of bonds you already own goes up. So on a Fear day, bonds make money while stocks lose it, and they cushion a portfolio. On a Squeeze day, both fall. In 2022, people who held bonds for safety lost on both sides.

## 3. The flip in 2026

![Daily moves before and after November 5](img/04-flip.png)

| | Mar 23 to Nov 4 | Nov 5 to Dec 31 |
|---|---|---|
| 2-year move for each 1% rise in stocks | -2.2bps | +2.3bps |
| Correlation | -0.35 | +0.62 |
| Days when stocks fell more than 1% | 14 | 10 |
| ...and the 2-year fell too | 6 | **10 of 10** |

For months, the market's question was "how far will the Fed go?" On November 5, the S&P 500 fell 4.4% in a day and the 2-year dropped 11bps. From then on, the question became "how bad is this sell-off?"

## 4. His reasoning, step by step

1. Since November 5, stocks and the 2-year have moved together. *(Our data gives the same date.)*
2. So when stocks rally, the 2-year goes straight back up. Money gets dearer, and that **puts a lid on the rally**.
3. When stocks fall, the 2-year falls too, by about 2bps for each 1%. So **stocks are the main thing that could pull yields down**.
4. He looks for three things at once: the 2-year near the top of its recent range, well above the Fed's rate, and moving with stocks. He says stocks have tended to do poorly for weeks after that, and that the signal has been on since December 22.

**We tested step 4** using weekly data since 1988 and our own version of the three conditions:

| Six weeks later, the S&P 500 was higher | Our test | His figures |
|---|---|---|
| After the signal | 44% of the time | 44% |
| In any week | 65% | 61% |

It holds up surprisingly well. His test looks at ten days and ours at six weeks, so matching numbers are partly luck. And since signals come in clusters, ours are really about 24 separate episodes, not hundreds.

## 5. The best case against him

- **He's describing the last two months, not a law.** It flipped once without warning and can flip again.
- **It breaks when inflation is the news.** Since November 5, the 2-year has jumped more than 10bps while stocks fell on two days: November 10, when inflation came in hot, and December 31, when oil jumped. Those are exactly the shocks he's watching for in January.
- **"Together" doesn't say who leads.** Stocks may be pulling yields, yields may be pulling stocks, or both may be reacting to the same news.

## 6. December 31: a Squeeze day

Stocks fell 0.9% and the 2-year rose 13bps. That's the bottom-left box, the one that hurts almost everyone.

It also matters for his view. He expected stocks to be the thing that pulls yields *down*. If oil keeps pushing inflation worries up, stocks can fall and yields can *rise* at the same time, and the cushion disappears. **One Squeeze day is noise. Several in a row would mean the relationship has flipped back.**

## 7. Try it

Put [Model 4](../models/04-stocks-and-yields.md) on a chart, then answer these before opening the answers.

**1. Stocks rise 1.5% and the 2-year falls 6bps. What type of day is it, and what might have happened?**

<details><summary>Answer</summary>

Relief. Perhaps inflation came in lower than expected, or someone at the Fed hinted it's nearly done. Money got cheaper with no bad news about growth, which is about as good as it gets for stocks.
</details>

**2. You hold stocks, plus bonds as a cushion. Which kind of bad day should worry you most?**

<details><summary>Answer</summary>

A Squeeze day. On a Fear day your bonds gain while your stocks lose. On a Squeeze day both lose.
</details>

**3. Link the lessons. Inflation on January 13 is hotter than expected. What does his "2bps per 1%" rule say about the 2-year if stocks fall 2% that day? Would you trust it?**

<details><summary>Answer</summary>

The rule says the 2-year falls about 4bps. Don't trust it that day. Hot inflation raises the Fed's expected peak (Lesson 2), which pushes the 2-year *up*. That's a Squeeze day, and the rule only works on Growth and Fear days. November 10 is the example.
</details>

**Now explain it back.** In three or four sentences: the 2-year yield jumps. How would you work out whether that's good or bad news for stocks?

## Words from this lesson

| Word | Meaning |
|---|---|
| Correlation | How closely two things move together, from -1 to +1 |
| Growth, Relief, Squeeze, Fear | Our names for the four types of day |
| Regime | A stretch of time when markets follow the same pattern |
| Hedge, cushion | Something you own that tends to gain when the rest loses |

## Sources

- His argument: 2027 Macro Alpha & Trades, [Part 1](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part) and [Part 3](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part-e76) (paid). The explanation, charts and tests here are ours.
- Data: TradingView (S&P 500, 2-year yield), FRED (Fed funds rate).
