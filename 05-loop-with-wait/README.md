# 05 – Loop with Wait

Reads 20 rows from Google Sheets and processes them in batches of 5,
with a 1-second pause between batches. This is the standard pattern
for staying under API rate limits.

## How it works
Manual test → Read customers (20 items) → Batches of 5 → Wait 1 second → back to Batches of 5

- **loop** output: sends one batch of 5 at a time (4 runs)
- **done** output: releases all 20 items once every batch is finished

## Result
| Node | Runs | Items |
|---|---|---|
| Wait 1 second | 4 | 5 per run (Customers 01–05, 06–10, 11–15, 16–20) |
| done output | 1 | 20 |

## What I learned
- n8n already runs nodes once per item, so Loop Over Items is mainly for slowing down: batches plus a pause.
- The real work (send email, call an API) goes between **loop** and **Wait**.
- The Loop node runs one extra time at the end (5 runs for 4 batches) to release **done**.
- n8n adds a "Replace Me" placeholder inside new loops. Replace or delete it.
- Use cases: bulk emails without being blocked, APIs with request limits, big sheets processed in chunks.

## Files
- `Loop with Wait.json`: import it into n8n and connect your own Google Sheets credential.
  The sample sheet has 20 fake customers (`@example.com` emails).
