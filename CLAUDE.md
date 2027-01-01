# Working in this repo

Sandeep is learning macro here, using Capital Flows Research (a Substack he pays for) as the main source. The goal is understanding. Models and claims exist to support that.

## Who you're writing for

Someone near the beginning in macro but at ease with code and products. Explain each term the first time it appears. Use everyday examples, Indian ones where they fit. One idea per lesson, about 10 minutes.

## How it grows

- A new post adds at most one lesson. Add a model only when a claim needs testing.
- He sets the pace. Ask him to explain each lesson back, but don't hold up the next one if he wants to move on.
- Commit straight to `main`. This is a personal repo, so no branches or pull requests.
- Lessons follow the shape of Lesson 1: short answer, concept, his reasoning, the best case against it, a model to try, questions, explain it back.
- Keep the map in `README.md` current.
- Lessons 1 to 8 cover his three-part 2027 outlook. Lessons 9 to 16 cover the basics behind it, mostly from his free primers. New lessons join one of the four topics, or start a new one.
- When a claim's date arrives, update its status with a dated note, and the "What to check next" table in `README.md`.

## Rules

- **Don't copy his work in.** His terms bar copying material into a repository without written consent. No post text, charts, PDFs or slides. Explain in our own words, link to the post, and use only the few figures needed to test a claim.
- Write our own model code. Check a TradingView script's licence before reusing any of it.
- Separate what he says from what we measured, and say when they disagree.
- Every claim has a date, a number and a "wrong if". Don't rewrite a claim after the fact. Add a dated note.
- These are study notes, not trade advice.

## Checking numbers

- Run every model on live data before committing it, and take figures from that run.
- **Line up dates before comparing markets.** On a stock chart, TradingView returns the previous day's Treasury yield. This already caused one wrong result: the link between stocks and the 2-year looked like 0.5bps per 1% when it is about 2. Join by calendar date, and test a one-day shift each way. On a yield chart, the S&P 500, sector funds and `FX:` pairs line up, but `TVC:DXY` and FRED series arrive a day late.
- Monthly FRED series on TradingView appear before their real release date. Don't backtest on them without a lag.
- Inflation swaps aren't available to us. Name the stand-in when you use one.
- Fed pricing is available through TradingView: Fed funds futures (`CBOT:ZQ...`) and three-month SOFR futures (`CME:SR3...`). His expected peak is the highest SOFR futures rate, and it matches ours.
- The TradingView connection has a daily limit on calls. Combine requests into one script.
- `input.symbol()` in a script failed when run through the connection. Use `input.string()`.
