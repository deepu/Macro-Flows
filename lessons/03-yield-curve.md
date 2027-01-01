# Lesson 3: Why do short and long rates move differently?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. Builds on [Lesson 1](01-real-rates.md) and [Lesson 2](02-priced-for-the-fed.md).*

**The short answer:** the 2-year listens to the Fed. The 30-year listens to the Fed a little, and to the distant future a lot. The gap between them tells you what the market thinks the Fed's hikes will do to the economy. Today that gap is small, which says policy is getting tight. It isn't negative, which would say it has gone too far.

## 1. Two fixed deposits

A bank offers you two deposits, one for 2 years and one for 30. What rate would you want on each?

For two years, you'd look at today's rates and what might change soon. For thirty, this year's rates hardly matter. You'd ask what inflation and growth will look like over decades, and you'd want something extra for locking your money away that long.

Bonds work the same way:

- **2-year yield** = where the market expects the Fed's rate to average over two years (Lesson 2).
- **30-year yield** = where it expects that rate to average over thirty years, **plus a bit extra for the long wait**. That extra is called the **term premium**.

If the Fed hikes to 5%, nobody expects 5% for thirty years. So a hike lifts the 2-year a lot and the 30-year only partly. That's just what happened in 2026:

![Change in Treasury yields in 2026](img/03-2026-moves.png)

## 2. The yield curve

Plot the yield for every length of loan, from short to long, and you get the **yield curve**. People usually boil it down to one number, the long yield minus the short one. We'll use the 30-year minus the 2-year:

> 5.58% - 4.98% = 0.60 points, or **60bps**

- **Steep** (a big gap): money is cheap now, and the market expects growth, inflation or higher rates later.
- **Flat** (a small gap): the Fed is pushing short rates up, and the market doubts they can stay there.
- **Inverted** (below zero): short rates are *above* long ones. The market expects the Fed to cut later, usually because something has gone wrong.

![The US yield curve since 1988](img/03-curve-history.png)

## 3. Flatter isn't the whole story: which end moved?

The gap can shrink because short yields rose or because long yields fell. Those are very different worlds. There are four patterns, and the trader names sound odd until you know that **"bear" means bond prices are falling, so yields are rising**:

| Pattern | Trader name | What's usually going on | Example |
|---|---|---|---|
| Flatter, yields rising | Bear flattener | The Fed is hiking | Jan to Oct 2022: 2-year +356bps, 30-year +203bps |
| Flatter, yields falling | Bull flattener | Worry about growth, and short rates can't fall much | Jul to Dec 2011: -22 and -146 |
| Steeper, yields falling | Bull steepener | The Fed is cutting, often in trouble | Jul 2007 to Mar 2008: -336 and -106 |
| Steeper, yields rising | Bear steepener | Lenders want more for the long term, often over debt or inflation | Jul to Oct 2023: +23 and +118 |

2026 was mostly the first kind. That fits a Fed that was hiking while the market kept raising the expected peak.

## 4. His reasoning, step by step

1. The curve flattened through 2026 as the market priced in more hikes. The 30-year took about half of each rise in the 2-year. *(We get about half too.)*
2. The flattening stopped in mid-November, when the expected peak stopped rising.
3. The curve hasn't inverted. So policy is tighter than it was, but not too tight yet.
4. Whether the Fed hikes more than priced or simply refuses to cut, the 2-year should hold up better than the 30-year. So he expects **more flattening in early 2027**.
5. The line he watches is **25bps**. In the past, when the 2-year made a new high with the curve above that line, it tended to keep rising. Below it, a new high was often near the end.

**We tested step 5** with our own rougher method: weekly data since 1988, counting each time the 2-year made a new six-month high while the Fed was hiking.

| When the 2-year made a new high | Cases | Higher 3 months later | Higher 1 year later |
|---|---|---|---|
| Curve above 25bps | 10 | 7 | 8 |
| Curve at 25bps or below | 6 | 4 | 2 |

Over a year, the line does seem to matter. Over three months, we can't see a difference, though his own count shows one. Sixteen cases is very few, so treat this as a hint and not a rule.

## 5. The best case against him

- **The alarm has rung falsely.** The curve stayed inverted for most of 2022 to 2024, the longest stretch in our data, and no recession followed. Something that fails its biggest test deserves less trust.
- **It can hint too late or not at all.** Before the 2020 recession, the 30-year minus 2-year gap never went below 35bps. Only the 10-year version dipped under zero, for about a week.
- **The term premium muddies the message.** If investors demand more to hold long bonds because governments borrow so much, the curve steepens. That says nothing about the Fed being done.

## 6. December 31, with the curve

On the day, the 2-year rose 13bps and the 30-year rose 9bps. The gap shrank from 63 to 60. That's a small bear flattener, just what you'd expect when the market raises the Fed's peak.

Step back a month, though, and the curve is slightly *steeper* than at the start of December, with long yields up more than short ones. **So the new round of flattening he expects hasn't clearly begun.** One day points his way. The month doesn't.

## 7. Try it

Put [Model 3](../models/03-yield-curve.md) on a chart, then answer these before opening the answers.

**1. The Fed hikes by 0.25, as fully expected. The 2-year doesn't move and the 30-year *falls*. What is the market telling you?**

<details><summary>Answer</summary>

The hike was priced, so the 2-year stayed put (Lesson 2). The long end fell because the market now expects slower growth or lower inflation further out. It's saying the Fed is doing enough, perhaps too much.
</details>

**2. You read "the curve steepened today". What's the first thing you should ask?**

<details><summary>Answer</summary>

"Which end moved?" If the 2-year fell, the market expects cuts. If the 30-year rose, lenders want more to lend for the long term. Same headline, almost opposite meanings.
</details>

**3. Link all three lessons. Inflation stays high, and the market raises the Fed's peak from 4.94% to 5.25%. What happens to the 2-year, the 30-year and the curve?**

<details><summary>Answer</summary>

The 2-year rises most, because it follows the peak. The 30-year rises by about half as much. The curve flattens with yields rising: a bear flattener. If the gap gets down to 25bps, you've reached his warning line.
</details>

**Now explain it back.** In three or four sentences: why can the Fed raise rates and long-term rates *fall*? Send it to Claude with the others, whenever you're ready.

## Words from this lesson

| Word | Meaning |
|---|---|
| Yield curve | Yields plotted from short loans to long ones, or the gap between two of them |
| Term premium | The extra yield lenders want for locking money away for a long time |
| Steep, flat | A big gap, a small gap |
| Inverted | Short yields above long ones |
| Bear, bull | For bonds: yields rising, yields falling |

## Sources

- His argument: [2027 Macro Alpha & Trades, Part 1](https://www.capitalflowsresearch.com/p/2027-macro-alpha-and-trades-part) (paid). The explanation, charts and tests here are ours.
- Data: TradingView (2, 10 and 30-year yields), FRED (Fed funds rate), NBER (recession dates).
