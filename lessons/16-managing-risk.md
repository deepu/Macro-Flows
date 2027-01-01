# Lesson 16: How do good traders survive being wrong half the time?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 15](15-building-a-view.md). These are study notes, not advice. We aren't suggesting that you trade.*

**The short answer:** they decide how much they can lose before they decide how much they might make. They keep each loss small, so a bad run can't end the game, and they let their wins be bigger than their losses. And they check that five different trades aren't secretly the same bet.

## 1. How much?

Most people ask, "Will it go up?" The more important question is, **"How much do I lose if I'm wrong?"**

Take a game where you win half the time. A win makes ₹1.50 for every ₹1 a loss costs. That's a very good game, better than most traders ever find. You start with ₹1 lakh and play 100 times. The only thing you choose is how much to risk each time.

![The same 100 trades at four bet sizes](img/16-bet-size.png)

It's the same wins and losses in the same order. Only the size of the bet changes.

We ran it 100,000 times to be sure:

| Risk on each trade | Typical ending, from ₹1 lakh | Chance of losing half at some point | Chance of ending with a loss |
|---|---|---|---|
| 1% | ₹1.3 lakh | About 0% | 3% |
| 5% | ₹2.9 lakh | 7% | 4% |
| 20% | ₹7.1 lakh | **Almost 100%** | 18% |
| 40% | **₹13,000** | 100% | 69% |

- **At 40%, a winning game loses nearly everything.**
- At 20% the ending looks wonderful, but along the way you'd almost certainly lose half your money. In the run above, it fell 95% from its best point. Hardly anyone keeps playing through that.
- And in real life you never know how good your game is. If you think it's better than it is, 5% may already be too much.

**Bad runs are normal.** With a fair coin and 100 tosses, the longest losing run is typically six in a row, and one time in six it's eight or more.

## 2. Why big losses are different

| You lose | You need to gain this to get back |
|---|---|
| 10% | 11% |
| 20% | 25% |
| 50% | **100%** |
| 80% | **400%** |

A fall from a peak is called a **drawdown**. Living below your peak is normal, even for a good investment. Since 1988, the S&P 500 has ended a week at a record only **17%** of the time. A third of the time it was more than 10% below its peak, and in 2009 it was 56% below.

So the aim isn't to avoid drawdowns. It's to keep them small enough to climb out of.

## 3. Working out the size

The steps, for a made-up account of ₹10 lakh:

1. **Choose the most you'll lose on one idea.** Say 1%, which is ₹10,000.
2. **Choose the price where you're wrong.** That's the "wrong if" from Lesson 15. Traders call it a **stop**.
3. **Divide.** Money at risk ÷ distance to the stop = size.

| | Distance to the stop | Size for ₹10,000 at risk |
|---|---|---|
| Nifty | 3% | ₹3.3 lakh |
| Gold | 6% | ₹1.7 lakh |

Why give gold more room? In 2026, gold's normal daily move was about twice Nifty's (1.9% against 1.0%). A 3% stop on gold would be hit by ordinary noise. So **the jumpier the thing, the smaller the position.**

A stop isn't a guarantee. If bad news arrives overnight, the price can jump straight past it.

## 4. Five trades or one?

In early November 2026, someone might have felt safe owning three different things: US tech, gold, and bonds from risky companies. Here's one week, November 13 to 20:

| | |
|---|---|
| S&P 500 | -8.6% |
| US tech | -12.5% |
| Gold | **-8.9%** |
| Credit spreads | 53bps wider, so risky bonds fell too |

Three trades, one bet: that people would stay calm and money would stay cheap.

In most of 2025, gold and US stocks had almost nothing to do with each other (a correlation of about 0). In 2026 it was about 0.4. Since November 5, stocks and risky bonds have moved together nearly all the time (0.89).

**Links change, often just when you need them not to.** So before adding a trade, ask, "On what kind of day would all of these lose?" Lessons 4, 11, 12 and 14 each show a link that changed.

## 5. The guide we used

His site's risk primer is a **guest article by Mythic Market Research**, so these are their ideas, not his. In our words:

1. For every trade, the key question is how much.
2. 1–2% per trade is the usual advice, but the right number depends on you.
3. Before you start, set your goal and the largest drawdown you'll accept.
4. Add up what you'd lose if every position went wrong at once.
5. Only take more risk with profits you've already made. Their example starts at 0.4% per trade and goes up to 1.2% once the account has gained 15%.

Our tests support 1, 3 and 4. We haven't tested 5. It protects your starting money, but it also means your biggest bets come after your luckiest run.

## 6. The best case against all this

- **Small bets are slow.** 1% a trade turned ₹1 lakh into ₹1.3 lakh after 100 good trades. Much of the appeal of trading disappears when it's done safely, and that's worth knowing.
- **Our game is too kind.** Real trades have costs, taxes and surprises, and nobody hands you a 1.5-to-1 edge.
- **For most people, the best size is zero.** SEBI, India's market regulator, found that **87.7% of individual traders in equity futures and options lost money** in the year to March 2026, about ₹91,685 crore in all. Before costs it was 82.1%. Buying and holding a broad index fund is a different activity, with much better odds over long periods.

Understanding macro is useful even if you never place a trade. It helps you read the news, think about loans and savings, and know when someone is selling you a story.

## 7. One page from all 16 lessons

Before trusting any market view, yours or his:

| Ask | Lesson |
|---|---|
| Is that rate high after inflation? | [1](01-real-rates.md) |
| Is it already in the price? | [2](02-priced-for-the-fed.md), [8](08-economic-data.md) |
| What does the yield curve say? | [3](03-yield-curve.md) |
| Is this Fear or Squeeze? | [4](04-stocks-and-yields.md) |
| Is it the dollar, or the other currency? | [5](05-dollar-and-rates.md), [13](13-yen.md) |
| Is it the whole market, or a few sectors? | [6](06-rotation.md) |
| What does protection cost? | [7](07-price-of-protection.md) |
| How much would I lose if yields rose? | [9](09-bond-prices.md) |
| Is oil behind it, and will it last? | [10](10-oil-and-inflation.md) |
| Do lenders agree? | [11](11-credit.md) |
| Safe from what? | [12](12-gold.md) |
| Which door does it use to reach India? | [14](14-india.md) |
| What would prove it wrong, and would it happen anyway? | [15](15-building-a-view.md) |
| How much do I lose if it's wrong? | 16 |

## 8. Try it

This lesson doesn't need a model. A calculator will do.

**1. Your account is ₹5 lakh. You'll risk 1%. You're wrong if the price falls 4%. How big is the position?**

<details><summary>Answer</summary>

₹1.25 lakh. 1% of ₹5 lakh is ₹5,000, and ₹5,000 ÷ 4% is ₹1,25,000.
</details>

**2. You have ten trades on, each risking 2%. They all depend on the Fed not raising rates. How much are you really risking?**

<details><summary>Answer</summary>

Up to 20% on one idea. If the Fed surprises everyone, they can all lose on the same day. It may be more than 20% if prices jump past your stops.
</details>

**3. A friend has won eight trades in a row and wants to double his size. What do you tell him?**

<details><summary>Answer</summary>

Eight in a row can happen by luck. In our coin game, about one person in six gets a *losing* run that long somewhere in 100 tries, with no change in skill. Ask for the base rate (Lesson 15), and what one loss at the new size would do to the last eight wins.
</details>

**Now explain it back.** In three or four sentences: how can someone with a winning strategy still lose all their money?

## Words from this lesson

| Word | Meaning |
|---|---|
| Drawdown | How far you've fallen from your highest point |
| Stop | The price at which you accept you're wrong and get out |
| Position size | How much you buy or sell |
| Edge | A reason to expect to win over many tries |
| Correlation | How closely two things move together. 1 is always, 0 is no link |

## Sources

- The guide: [How To Manage Risk: A Primer](https://www.capitalflowsresearch.com/p/the-research-hub-how-to-manage-risk) (free, October 2023), a guest article by Mythic Market Research. The explanation, simulation and tests here are ours.
- SEBI's study for the year to March 2026: reported by [Business Upturn](https://businessupturn.com/finance/stock-market/sebi-data-87-7-percent-of-individual-fo-traders-posted-losses-in-fy26-as-aggregate-losses-hit-rs-91685-crore/) and [Finnovate](https://www.finnovate.in/learn/blog/sebi-fno-trader-losses-fy26-individual-derivatives). We didn't read the study itself.
- Data: TradingView (S&P 500 since 1988, gold, Nifty, sector funds), FRED (credit spread).
