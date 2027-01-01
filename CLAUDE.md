# Working in this repo

Sandeep is learning macro here, using Capital Flows Research (a Substack he pays for) as the main source. The goal is understanding. Models and claims exist to support that.

## Who you're writing for

Someone near the beginning in macro but at ease with code and products. Explain each term the first time it appears. Use everyday examples, Indian ones where they fit. One idea per lesson, about 10 minutes.

## How it grows

- A new post adds at most one lesson. Add a model only when a claim needs testing.
- He sets the pace. Don't start the next lesson until he has explained the last one back and had it corrected.
- Lessons follow the shape of Lesson 1: short answer, concept, his reasoning, the best case against it, a model to try, questions, explain it back.
- Keep the map in `README.md` current.

## Rules

- **Don't copy his work in.** His terms bar copying material into a repository without written consent. No post text, charts, PDFs or slides. Explain in our own words, link to the post, and use only the few figures needed to test a claim.
- Write our own model code. Check a TradingView script's licence before reusing any of it.
- Separate what he says from what we measured, and say when they disagree.
- Every claim has a date, a number and a "wrong if". Don't rewrite a claim after the fact. Add a dated note.
- These are study notes, not trade advice.

## Checking numbers

- Run every model on live data before committing it, and take figures from that run.
- **Line up dates before comparing markets.** On a stock chart, TradingView returns the previous day's Treasury yield. This already caused one wrong result: the link between stocks and the 2-year looked like 0.5bps per 1% when it is about 2. Join by calendar date, and test a one-day shift each way.
- Monthly FRED series on TradingView appear before their real release date. Don't backtest on them without a lag.
- Inflation swaps and Fed pricing aren't available to us. Name the stand-in when you use one.
