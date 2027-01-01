# Lesson 11: What do lenders to risky companies know?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 4](04-stocks-and-yields.md) and [Lesson 9](09-bond-prices.md).*

**The short answer:** a shareholder dreams about how good things could get. A lender only cares whether they'll be paid back. So lenders tend to notice trouble early. When stocks are at a high and lenders are already nervous, it pays to ask why.

## 1. Lending to a friend

Two friends each want to borrow ₹1 lakh. One has a steady government job. The other runs a shaky start-up. You might charge the first 8% and the second 12%. That extra 4% is your reward for the chance of never seeing the money again.

Companies work the same way. Risky ones pay more than the US government, which is assumed to always pay. The extra is called the **credit spread**. Bonds from risky companies are called **high yield**, or less politely, **junk bonds**.

- **Spread small or shrinking:** lenders are relaxed.
- **Spread growing ("widening"):** lenders want more, because they see more risk.

Why listen to them? If a company does brilliantly, shareholders get rich, but the lender still just gets their interest. If it fails, the lender can lose nearly everything. **With little to gain and a lot to lose, lenders look for trouble.**

## 2. Two ways to lose on a bond

Lesson 9 covered one: yields rise, so your bond is worth less. That's **duration risk**. The other is that the borrower might not pay. That's **credit risk**.

Telling them apart explains two very different bad years:

| | 2020 | 2022 |
|---|---|---|
| What went wrong | Fear that companies would go bust | The Fed raised rates fast |
| Credit spread | 339 to 1,009bps | 307 to 592bps |
| 10-year government yield | Fell by more than 1 point | Rose by more than 2 points |
| Main problem | **Credit risk** | **Duration risk** |
| Did government bonds cushion stocks? | Yes | No |

That's Fear and Squeeze from Lesson 4, seen from the lender's side.

## 3. Where we are now

![Credit spreads since 1997](img/11-spread-history.png)

The spread was **356bps** on December 30. That's below its middle value of 446 since 1997, and lower than about four fifths of that time. Lenders aren't frightened. But they're more careful than they were: it was only 260 in late August.

## 4. Lenders moved first

![The S&P 500 and credit spreads in 2026](img/11-lenders-first.png)

In late September, the spread jumped from about 270 to over 310 in a week. Stocks carried on to a record on October 6. Then they fell 12%.

Was that luck? We checked every week since 1997 when the S&P 500 was at a one-year high, and split them by whether the spread had already risen at least 30bps from its recent low:

| Over the next three months | Lenders nervous | Lenders calm |
|---|---|---|
| Stocks ended higher | 53% | 70% |
| Stocks fell more than 5% at some point | **44%** | **21%** |
| Number of weeks | 32, in about 12 stretches | 306 |

Nervous lenders roughly **doubled** the chance of a real drop. The list of warnings includes June 1998, March 2000, July 2007 and July 2015, all just before falls of 8% to 14%.

It also includes January 1999, 2013 and August 2021, when nothing much happened. So it's a reason to look harder, not a signal to sell.

## 5. His reasoning, step by step

From his free primer, and from his 2027 outlook:

1. **Every asset carries some duration risk and some credit risk.** Each morning he asks how both are being priced.
2. Rates and credit can each be getting better or worse, which makes **four combinations**. The worst is both getting worse together: yields up *and* spreads wider.
3. In his rates post, he argues that since mid-November the ups and downs in the 2-year have come from **credit**, not from news about the Fed.

**We tested point 3, and it's right.** From November 13 to December 30:

| What explains the 2-year's daily moves? | Share explained |
|---|---|
| Stocks alone | 64% |
| Credit spreads alone | **80%** |
| Both together | 80% |

Once you know what credit did, stocks add nothing. That sharpens Lesson 4: it wasn't really stocks pulling yields around. It was **fear about borrowers**, which moved both.

## 6. The best case against reading too much into it

- **False alarms are common.** About half the warnings led nowhere.
- **It doesn't always come first.** In early 2020, spreads and stocks fell apart in the same week.
- **The mix of companies changes.** Today's risky borrowers are, on the whole, bigger and safer than in 2000. So 356 now may not mean the same as 356 then.
- **Some lending is out of sight.** More loans are now made privately, by funds and not through bonds. Trouble there may not show up in this number.

## 7. December 31

Credit figures arrive a day late, so our data stops on December 30. Check December 31 when it's published. Yields rose 13bps and stocks fell. **If spreads widened too,** that's the worst of the four combinations. If they held steady, lenders saw the oil scare as a passing worry.

## 8. Try it

There's no model for this lesson yet. Until there is, you can see the spread yourself: open `FRED:BAMLH0A0HYM2` on TradingView, on a weekly chart. The number is in percent, so 3.56 means 356bps.

**1. Government yields fall 50bps and credit spreads widen by 100bps. What does a risky company now pay to borrow? What's the market worried about?**

<details><summary>Answer</summary>

It pays 50bps *more* (100 - 50), even though interest rates fell. The market is worried about growth and companies failing. That's Fear: people are running to government bonds and away from risky borrowers.
</details>

**2. Stocks hit a record. Spreads are at their lowest of the year. Does this lesson worry you?**

<details><summary>Answer</summary>

Not on its own. Lenders and shareholders agree. The warning is when they *disagree*. Just remember that very low spreads also leave plenty of room to widen.
</details>

**3. Link the lessons. Why can rising credit spreads make the Fed stop hiking?**

<details><summary>Answer</summary>

Wider spreads mean companies pay more to borrow even if the Fed does nothing. That slows the economy for the Fed. So the market may lower the expected peak (Lesson 2), and the 2-year falls. That's the link we measured in section 5.
</details>

**Now explain it back.** In three or four sentences: stocks are at a record, but the spread on risky bonds has been rising for a month. What could each group be thinking?

## Words from this lesson

| Word | Meaning |
|---|---|
| Credit spread | The extra yield a company pays over the government |
| High yield, junk | Bonds from companies with a higher chance of not paying |
| Widening, tightening | Spreads rising, spreads falling |
| Default | Failing to pay back a loan |
| Credit risk, duration risk | The risk of not being repaid, and the risk from yields rising |

## Sources

- His approach: [Credit Risk and Duration Risk](https://www.capitalflowsresearch.com/p/macro-alpha-primer-credit-risk-and), a free primer from 2024, and [2027 Macro Alpha & Trades, Part 1](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part) (paid). The explanation, charts and tests here are ours.
- Data: FRED (ICE BofA US High Yield spread), TradingView (S&P 500, yields), NBER (recessions).
