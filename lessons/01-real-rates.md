# Lesson 1: Is the 2-year actually restrictive?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given.*

**The short answer:** it depends on which inflation number you subtract. Measured against inflation that has already happened, the 2-year isn't very tight. Measured against the inflation that markets expect, it's the tightest in years. Capital Flows trusts the first answer, and his whole view on rates follows from that choice.

## 1. A yield means little until you subtract inflation

Say a fixed deposit pays 7% and prices rise 5%. Your money grew by 7%, but what it can buy grew by only about 2%. That 2% is the **real rate**. The 7% is the **nominal rate**.

Real rates are what change behaviour. Borrowing at 7% is cheap if prices are rising 8%, and painful if they're rising 1%. So "are rates high?" is really a question about real rates.

![The 2-year yield and core PCE inflation since 1988](img/01-real-rate-gap.png)

In the orange stretches, lenders to the US government were losing to inflation. Money was close to free, however "low" or "normal" the headline rate looked.

## 2. Why everyone watches the 2-year

The Fed sets one rate, for overnight loans. It's about 4.14% today.

The **2-year Treasury yield** is what the US government pays to borrow for two years. Anyone lending for two years asks: what will the Fed's rate average over that time? So the 2-year is roughly today's Fed rate plus what the market expects the Fed to do next.

It closed 2026 at 4.98%, about 0.84 points above the Fed's rate. The market expects more hikes.

## 3. Which inflation do you subtract?

This is the heart of the lesson. There are two honest choices:

- **Inflation that already happened.** You know the number, but it's old news. The usual measures are *core CPI* and *core PCE*. "Core" leaves out food and energy, which jump around. The Fed's 2% target is for overall PCE, but it watches core PCE closely to see where inflation is heading.
- **Inflation the market expects.** It looks ahead, as a two-year loan does, but it can be wrong. He takes it from *inflation swaps*, contracts that let traders bet on future inflation.

Here is the same 2-year yield, measured each way:

| 2-year yield minus... | On Dec 28 (yield 4.85%) | On Dec 31 (yield 4.98%) |
|---|---|---|
| Core CPI, 2.93% | 1.92% | 2.05% |
| Core PCE, 3.41% | 1.44% | 1.57% |
| Expected inflation from swaps, about 2.0% | 2.86% (his figure) | we don't have swap data |

Same bond, same day, and the answer roughly doubles.

The gap has a simple cause. Traders expect inflation to fall to about 2%. Core inflation is still around 3% or more. **One of them has to move.** Either inflation comes down and rates turn out to be tight, or it doesn't and they turn out to be loose.

We can't get swap prices cheaply, but there's a free stand-in. Some US government bonds are protected against inflation, so their yield is already a real rate set by the market. The 5-year version paid 2.72% on December 30, the latest figure published. It covers a longer period, but it tells the same story as his 2.86%.

## 4. So is it restrictive?

**Restrictive** means rates are high enough to slow the economy. You can't look this up, because nobody knows the exact level where it starts. You can only compare.

![Peak real Fed rate in the last six hiking cycles](img/01-real-policy-peaks.png)

Take the Fed's own rate and subtract core PCE: 4.14% minus 3.41% is 0.73%. In the last six hiking cycles, the middle peak was about 3.6%. Only the cycle that ended in 2019 stopped anywhere near today's level. He gets 3.65%, so this part of his argument checks out with public data.

**His reasoning, step by step:**

1. Against inflation that has already happened, rates are neutral at best.
2. If rates aren't slowing the economy, strong data means the Fed has more to do.
3. So the 2-year is more likely to drift up than down, until something breaks.

**The best case against him:**

- The market's own real rate is the highest since 2009, by his numbers. If traders are right about inflation falling, money is already tight.
- Rate hikes take many months to bite. The economy may not have felt the recent ones yet.
- Six past cycles is a small sample. The 2019 one ended with a real rate about where it is now.

You don't have to pick a side yet. What matters is knowing that the argument is about *inflation*, not about the yield.

## 5. What happened on December 31

A few days after he published, the 2-year jumped from 4.85% to 4.98%, its biggest one-day move since mid-November. It closed above 4.93%, the September high he was watching. The reported trigger was oil, which rose more than 5% on news that the US was considering strikes on Iran.

Now use the lesson. Did the *real* rate jump, or just the nominal one? Against core inflation, the real rate rose by the full 0.13 points, because that number only updates once a month. But dearer oil also lifts the inflation people expect. Against *expected* inflation, the real rate probably rose by less. **The same move looks different depending on what you subtract.**

## 6. Try it

Put [Model 1](../models/01-real-2-year.md) on a chart, then answer these before opening the answers.

**1. The 2-year stays at 5% and core PCE falls from 3.4% to 2.4%. The Fed does nothing. Did policy get tighter or looser?**

<details><summary>Answer</summary>

Tighter. The real rate went from 1.6% to 2.6% with nobody touching anything. This is why the Fed sometimes cuts just to stop policy from tightening by itself.
</details>

**2. Core inflation on January 13 comes in hotter than expected. What would you expect the 2-year to do, and why?**

<details><summary>Answer</summary>

Rise. It suggests the traders expecting 2% inflation are wrong, so the Fed has more to do. That is step 2 of his reasoning. If yields fall instead, something else is in charge, and that's worth finding out.
</details>

**3. Someone says "rates are at 5%, that's obviously tight." What's your first question?**

<details><summary>Answer</summary>

"Compared with which inflation?" In 2022, with core PCE above 5%, a 5% yield would have been loose. In 2015, with core PCE near 1%, it would have been very tight.
</details>

**Now explain it back.** In three or four sentences of your own: why can two smart people look at a 4.98% yield and disagree about whether it's high? Send that to Claude and get it corrected before moving to Lesson 2.

## Words from this lesson

| Word | Meaning |
|---|---|
| Nominal rate | The rate you're quoted |
| Real rate | The rate after subtracting inflation |
| Core CPI, core PCE | Two measures of inflation that leave out food and energy |
| Inflation swap | A contract that shows what inflation traders expect |
| Restrictive | High enough to slow the economy |
| Neutral | Neither slowing it nor speeding it up |
| Basis point (bp) | One hundredth of a percentage point. 0.13 points is 13bps |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 1](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part) (paid). The explanation and charts here are ours.
- Data: FRED (core CPI, core PCE, Fed funds, 5-year inflation-protected yield) and TradingView (2-year yield).
- December 31: [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-31/the-us-benchmark-yield-is-set-to-end-the-year-at-25-year-peak), [TechFlow](https://www.techflowpost.com/en-US/article/36514/us-stocks-jan-1-iran-oil-spike-stocks-fall-fourth-day-sp500-up-6-percent-2026-freeport-jumps).
