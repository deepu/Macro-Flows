# Lesson 15: How do you make a view you can prove wrong?

*Written January 1, 2027. Market numbers are from the December 31, 2026 close unless a date is given. This one uses our own [claims logs](../claims/) as examples.*

**The short answer:** write down what will happen, by when, and what would prove you wrong, **before** it happens. Then check how often it would have come true anyway. A view that can't fail teaches you nothing, and neither does one that almost can't.

## 1. Two kinds of prediction

Your uncle says, "The market looks risky. Be careful."

If it falls, he was right. If it rises, well, he only said *be careful*. He can never be wrong, so you never learn whether to listen to him.

Now your cousin says, "Nifty will close below 24,000 by January 31." That could be embarrassing. It's also far more useful, because in a month you'll know something.

**A view you can learn from has five parts:**

| Part | The question | Example from our logs |
|---|---|---|
| What | What exactly will happen? | The dollar closes above its record against the yen |
| Number | At what level? | 163.86 |
| Date | By when? | March 31 |
| Why | What's pushing it? | US rates are still far above Japan's (our wording) |
| Wrong if | What would prove me wrong? | No close above 163.86 by March 31 |

## 2. Would it have happened anyway?

This is the step most people skip. How often a thing happens without any special insight is called its **base rate**.

If I say "it won't snow in Chennai tomorrow" and I'm right, you shouldn't hire me as a weather forecaster.

We worked out the base rate for eight of his calls: starting from any past day, how often did the same size of move happen in the same amount of time?

![Base rates for eight of his calls](img/15-base-rates.png)

- **The yen call is easier than it sounds.** A "new record" feels bold, but the dollar was less than 1% away. Moves that size happened within three months 86% of the time.
- **The dollar range was brave.** He picked a narrow range with the price already near the top. That held only 12% of the time. It broke within a day.
- **Two of his stock calls lean against history.** Stocks usually rise. So if the S&P 500 is lower six weeks after his signal, that says a bit more than a coin toss would.

Two of the eight are settled: the easy one came true, and the brave one failed. That's what you'd expect from luck alone. **So they tell us almost nothing about his skill yet.** We need the rest.

*Base rates are rough. Those for the yen, the dollar index, the 2-year and the ten-day range use only two years of data.*

## 3. Right about what?

You can be right about one thing and wrong about the next. Check each step on its own.

1. **The event.** Did it happen?
2. **The surprise.** Did the market already expect it?
3. **The price.** Did it move the way you said?
4. **The reason.** Did it move *because of* what you said?

| Example | Event | Price | Reason |
|---|---|---|---|
| Japan raising rates ([Lesson 13](13-yen.md)) | Right | **Wrong.** The yen fell | - |
| 2-year yield above 4.88% ([rates log](../claims/2026-12-28-part-1-rates.md)) | - | Right | **Different.** He expected inflation data. It was oil |
| Gold after July 2025 ([Lesson 12](12-gold.md)) | Right | Right | Fits, though we can't prove it |

Step 4 matters most over time. If you're right for the wrong reason, you'll trust a bad idea more next time.

## 4. His reasoning, step by step

From two free posts, both from 2023:

1. **Old data can still move markets.** What counts is whether it changes what people expect next.
2. Before each release, he sets out the possible results (**above, below or in line** with forecasts) and how the market might react to each: up, down or not at all.
3. **The reaction is a clue in itself.** If good news comes out and the price falls, people were probably already holding too much.
4. Use clues that come from **different places**. Price, economic data and how people are positioned tell you more together than three versions of the same chart.
5. The biggest gains come when conditions change direction, which is also where it's easiest to lose.

Point 2 is a good habit because **you decide what each result means before you see it.** Afterwards, it's easy to convince yourself you knew.

You can try this on January 13, when US inflation comes out:

| Core inflation is... | What we'd expect from the 2-year, from Lesson 8 | If it does the opposite |
|---|---|---|
| Above forecast | Up, about 3.5bps for each 0.1 points | The market had prepared for worse |
| In line | Little change | Something else is driving it |
| Below forecast | Down, by about the same | People are worried about something else, perhaps oil |

## 5. Where views go wrong

Each of these has come up in this project:

- **The same move, a different cause.** Falling stocks pushed yields up and then down (Lesson 4). They helped gold, then hurt it (Lesson 12). They hurt India, then didn't (Lesson 14). Put the cause in your view, not just the move.
- **A mistake in the numbers.** We first found that his link between stocks and the 2-year was far too weak. He was right. We had lined up the dates wrongly. When your result looks surprising, check your own work first.
- **Changing the claim afterwards.** "I meant *eventually*." That's why our logs never rewrite a claim. They only add dated notes.
- **Explaining everything.** If your story fits both a rise and a fall, it isn't a view yet.

## 6. The best case against all this

- **Good thinking isn't always a neat bet.** "India's economy is changing" may be true and important, with no date on it. It sets the scene. Fine, but don't count it as a prediction.
- **One result proves little.** A good view can lose and a bad one can win. You need 20 or 30 before the score means much.
- **Strict dates can be unfair.** Being right on April 2 about a March 31 call still counts as wrong here. That's a cost we accept, because without it every call is "just early".

## 7. Your turn

There's a blank page ready for you: **[claims/my-views.md](../claims/my-views.md)**. Start with something small that you'll know the answer to within a month.

Here's a made-up example, to show the shape:

| Part | |
|---|---|
| What | The rupee is stronger than 93.6 to the dollar |
| Date | February 15 |
| Why | Cheaper oil means India needs fewer dollars (Lesson 14) |
| Only counts if | US crude oil has closed below $75 by then |
| Wrong if | Oil has fallen that far and the rupee isn't stronger |
| Base rate | Since 2025, the rupee gained over 30 trading days 32% of the time. When oil fell 7% or more, it was 64%, though that's only a handful of separate episodes |
| How sure am I? | 60% |

The last two lines are the real test. If you say 60%, you should be wrong four times in ten. If you're never wrong, you're being too careful.

This lesson doesn't need a model. The logs are the tool.

**1. "The Fed will make a mistake in 2027." What's missing?**

<details><summary>Answer</summary>

Nearly everything. What counts as a mistake? By when? How would you know? A better version: "The Fed will raise rates in the first half of 2027 and cut them before the end of the year."
</details>

**2. Someone has been right on nine calls out of ten. What do you ask?**

<details><summary>Answer</summary>

What was the base rate? Nine out of ten on calls that come true 90% of the time is no skill at all. Also ask whether you're seeing all the calls, or just the ones they remember.
</details>

**3. You said stocks would fall because of inflation. They fell because of a bank failure. Do you count it as a win?**

<details><summary>Answer</summary>

Write down both: right on price, wrong on reason. If you made money, be glad. But don't trust your inflation idea any more than you did before.
</details>

**Now explain it back.** Pick one thing you believe about the market today. Turn it into a view with all five parts. Send it to me and I'll work out the base rate.

## Words from this lesson

| Word | Meaning |
|---|---|
| Base rate | How often something happens anyway, with no special insight |
| Forecast, consensus | What most economists expect before a number comes out |
| Positioning | What investors already own, and so what they may be forced to sell |
| Hindsight | Feeling, after the event, that you knew it all along |

## Sources

- His approach: [How does economic data get priced into the market?](https://www.capitalflowsresearch.com/p/the-research-hub-how-does-economic) and [Regime Shifts](https://www.capitalflowsresearch.com/p/the-research-hub-regime-shifts) (both free, 2023). The explanation, base rates and template here are ours.
- Data: TradingView (S&P 500 and yields since 1988, currencies and oil since late 2024).
