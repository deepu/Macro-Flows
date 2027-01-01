# Model 2: priced for the Fed

**Script:** [02-priced-for-the-fed.pine](02-priced-for-the-fed.pine). **Goes with:** [Lesson 2](../lessons/02-priced-for-the-fed.md).

**What it answers:** how many hikes are already in the price, and is the market changing its mind about where the Fed stops?

## Put it on a chart

1. In TradingView, open a daily chart of `TVC:US02Y`.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.
3. In the settings, switch **What to show** between the expected peak and the hikes priced by the next meeting.

## How to read it

**Expected peak view**

| Line | What it is | Dec 31, 2026 |
|---|---|---|
| Orange | Expected peak | 4.94% |
| Blue | 2-year yield | 4.98% |
| Grey | The Fed's rate now | 4.14% |
| Faint grey | Level to watch: the peak's September high | 4.91% |

- **Blue and orange rise together:** the market thinks the Fed will go further.
- **Blue moves and orange doesn't:** the 2-year is moving for some other reason. Worth finding out why.

**Hikes priced view:** 0.88 means 88% of one hike. Above 1 means more than one hike is priced by then.

The table also shows how far that contract would move if the Fed hikes, and if it skips.

## Keep it up to date

The model needs the right contract for the next meeting. Use the first full month after the meeting that has no meeting of its own.

| Decision | Contract | Code |
|---|---|---|
| Jan 27 | February | `CBOT:ZQG2027` |
| Mar 17 and Apr 28 together | May | `CBOT:ZQK2027` |
| Jun 9 and Jul 28 together | August | `CBOT:ZQQ2027` |
| Sep 15 and Nov 17 together | December | `CBOT:ZQZ2027` |

Only January's decision has a month to itself. The others share one, so the reading covers two meetings at once. The Fed also meets on October 26-27, but only to discuss strategy.

## When it misleads

- **Older "hikes priced" values cover more than one meeting.** Before December 10, the February contract included the December hike too.
- **The Fed's rate shows up a day late.** For a day or so after a hike, the model overstates what's still priced.
- **SOFR isn't exactly the Fed's rate.** It can sit a few hundredths above or below, so treat the peak as accurate to about 0.05 points.
- **The list of contracts ends in 2029.** It will need extending one day.
- **It shows what's priced, not what's right.**

## Change something

Put the March-and-April contract, `CBOT:ZQK2027`, in the settings and switch to the hikes view. How many hikes does the market expect by the end of April?
