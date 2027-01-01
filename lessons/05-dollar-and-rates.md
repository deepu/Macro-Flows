# Lesson 5: Why does the dollar follow rates, and when does it stop?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md) and [Lesson 2](02-priced-for-the-fed.md).*

**The short answer:** money moves to where it earns more. So the dollar tends to rise when US yields rise *compared with other countries' yields*. That worked well from February to late September 2026. Since then, the dollar has climbed another 6% while US yields barely moved. Finding out what fills that gap is the real question, and nobody has a complete answer.

## 1. A currency pays interest

Imagine you can keep money in a German bank or an American one. Germany pays 3.1% for two years. America pays 5.0%. If nothing else differed, you'd pick America. But first you'd have to **buy dollars**, and so would everyone else thinking the same way. That pushes the dollar up.

Three things follow:

- **It's the gap that matters, not the level.** If US yields rise by 1 point and German yields rise by 1 point too, you have no new reason to move. This is called the **rate gap**, or rate differential.
- **It's really the gap after inflation.** Earning 5% in a currency that loses 4% a year to inflation is no bargain. This is Lesson 1 again, now with two countries.
- **You get paid while you wait.** Holding the currency with the higher rate earns you the difference every day. Traders call this **carry**.

## 2. "The dollar" against what?

A currency only has a price against something else. The **dollar index** is an average against six currencies, and more than half of it is the euro. So always ask: did the dollar get stronger, or did the other one get weaker?

- If the dollar rises against **everyone by a similar amount**, it's a dollar story.
- If it rises against **just one**, it's that country's story.

**Closer to home:** since September 28, the dollar index is up 6%, but the dollar is *down* about 2% against the rupee. Headlines about a strong dollar don't always mean a weak rupee. India's central bank manages the rupee closely, so it can go its own way for months. [Lesson 14](14-india.md) looks at why it did this time.

## 3. What happened in 2026

![The dollar index and the US 2-year yield](img/05-dollar-and-2-year.png)

| | 2-year yield | Dollar index |
|---|---|---|
| Feb 27 to Sep 28 | +155bps | +3.6% |
| Sep 28 to Dec 28 | -8bps | **+5.2%** |

Until late September, the dollar followed the 2-year. Then the 2-year went sideways and the dollar took off. The US yield gap with Germany did widen a little, but not by nearly enough to explain it.

Here's the odd part. Normally the dollar gains on days yields rise and gives some back on days they fall. It stopped giving back:

![Dollar moves on days the 2-year rose and fell](img/05-up-and-down-days.png)

## 4. His reasoning, step by step

1. **It's a dollar story.** It rose by a similar amount against all the major currencies.
2. **Rate gaps explain only a small part** of the rise since September. Yields and expected inflation fell abroad too, so the gaps hardly changed.
3. **The rest came on US data days**, mostly after November 5. He reads it as the dollar being marked up on US news, then held because it pays well.
4. **So the risk is lopsided.** A little more upside while that lasts, and a bigger fall if it reverses.
5. **The signal to watch:** the first days in 2027 when the 2-year drops 5bps or more. If the dollar falls too, normal service has resumed and a larger fall can start. If it holds, people are still happy to be paid to wait.

He also makes a subtle point worth keeping: **the dollar doesn't reward every rise in the real rate.** If the real rate rises because the *yield* goes up, the dollar gains. If it rises only because *expected inflation* falls, the dollar hardly moves, since cheaper energy lowers inflation everywhere at once.

**What we could check:** the two moves in the table match his figures. So does the count of days since November 5: up to December 28, the 2-year rose on 17 and fell on 17, and the dollar gained on both sets. We can't check the inflation point without swap data.

## 5. The best case against him

- **"Unexplained" is not an explanation.** Most of the move since November is a leftover that his rate gaps can't account for. "It's held because it pays" is a reasonable guess, not something he has proved.
- **If you can't explain a rise, you can't time its end.** The leftover could unwind next week or keep growing for a year.
- **His range broke almost at once.** He expected the dollar index to hold between about 105.0 and 106.6 into January. It closed at 106.8 on the day he published and **107.4** on December 31.

To be fair, he named the thing that could push the dollar higher: the Fed's expected peak going above 4.91%. That happened on December 31 (Lesson 2). But the range had already given way two days earlier.

## 6. December 31, with the dollar

The 2-year rose 13bps and the dollar index rose 0.4%. Our data shows no change at all in the German 2-year, probably because that market was closed for the holiday. So the jump in the gap, from 179bps to 192bps, may shrink once Germany trades again. This time it was the textbook link: **US yields up, gap wider, dollar up.**

That says nothing about the mystery. The test needs a day when the 2-year *falls*.

## 7. Try it

Put [Model 5](../models/05-dollar-and-rates.md) on a chart, then answer these before opening the answers.

**1. The Fed hikes by 0.25, and on the same day the European Central Bank does too. Neither was expected. What happens to the euro against the dollar?**

<details><summary>Answer</summary>

Probably not much. Both yields rise, so the gap between them barely changes. The level went up, but the gap is what moves the currency.
</details>

**2. Oil falls sharply. Expected inflation drops in the US and in Europe. The US real rate rises. Should the dollar jump?**

<details><summary>Answer</summary>

By his argument, no. Europe's real rate rose as well, perhaps by more, so there's no new reason to prefer dollars. The real rate rose for the wrong reason.
</details>

**3. Link the lessons. Inflation on January 13 is softer than expected, and the 2-year falls 8bps. What are you watching the dollar for?**

<details><summary>Answer</summary>

This is his test. Softer inflation lowers the Fed's expected peak (Lesson 2), so the 2-year falls. If the dollar falls with it, the normal link is back and the unexplained gains are at risk. If the dollar holds, it's still being held for some other reason.
</details>

**Now explain it back.** In three or four sentences: US yields rise by half a point, but the dollar falls. Give two ways that could happen.

## Words from this lesson

| Word | Meaning |
|---|---|
| Rate gap, rate differential | One country's yield minus another's |
| Carry | What you earn from holding the higher-paying currency |
| Dollar index | The dollar's average value against six currencies |
| Residual | The part of a move your explanation can't account for |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 2](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part-f73) (paid). The explanation, charts and tests here are ours.
- Data: TradingView (dollar index, currency pairs, US and German 2-year yields).
