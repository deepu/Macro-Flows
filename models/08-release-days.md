# Model 8: release days

**Script:** [08-release-days.pine](08-release-days.pine). **Goes with:** [Lesson 8](../lessons/08-economic-data.md).

**What it answers:** does the 2-year really move more on the days a release comes out?

## Put it on a chart

1. In TradingView, open a **daily chart of `TVC:US02Y`**.
2. Open the Pine Editor, paste in the whole script and choose **Add to chart**.
3. In the settings, choose a release: inflation, jobs, core PCE or Fed decisions.

## How to read it

Each bar is one day's move in the 2-year. Orange bars are release days. Grey bars are all the others.

| Release, 2026 | Days | Average move | Other days |
|---|---|---|---|
| Fed decision | 8 | 6.3bps | 3.8bps |
| Inflation (CPI) | 12 | 5.0bps | 3.8bps |
| Jobs (payrolls) | 11 | 4.9bps | 3.9bps |
| Core PCE | 13 | 2.9bps | 4.0bps |

The lesson uses 2025 and 2026 together, so its averages are a bit different.

## Keep it up to date

The dates are written into the script: all of 2026, plus January 2027, and March for the Fed. For later months, type new dates into **Add dates**, like `2027-02-10`. The Fed, the Bureau of Labor Statistics and the Bureau of Economic Analysis publish their calendars in advance.

## When it misleads

- **It ignores direction and surprise.** It shows how big the moves were, not whether they made sense.
- **Two things can happen on one day.** A jobs report can land on the same day as other news, and the model gives all the credit to the release.
- **One huge day can carry the average.** November 10 alone was 18bps.
- **Market holidays are skipped.** The jobs report on April 3, 2026 came out on Good Friday, when there was no 2-year price.

## Change something

Compare CPI with core PCE. Then look at the last three orange bars for each. Which one would you clear your evening for?
