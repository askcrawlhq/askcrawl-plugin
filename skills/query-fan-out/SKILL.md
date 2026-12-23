---
name: query-fan-out
description: See what an AI actually searched for before it answered (query fan-out) and turn those searches into pages to write or improve. Use when the user asks "what does ChatGPT search for when someone asks X", "show me the fan-out queries", "which keywords should this page cover for AI search", or wants a content brief for GEO or AEO based on real searches. 中文：看 AI 回答前搜了哪些词、检索词、query fan-out，按真实检索词规划内容。
---

# See what AI searches before it answers

These are the searches the platform ran, collected with the answer. They are not guesses from a language model. Never invent or pad the list.

## Steps

1. Call `find` with "search queries" and the platform name. Only some engines show their searches, and `describe` says which.
2. Write the question the way a customer would type it.
3. Quote with `ask` and `quote_only: true`, tell the user the maximum cost and wait for a yes. Use at least three samples: the searches change from run to run.
4. Submit, then read the job. Each answer has `search_queries`. Use `answer` for the full record.

## Turn them into work

1. Group searches that mean the same thing. Count in how many answers each group appeared, and put the most frequent first.
2. For each group, list the sources the answers used. If the user's site is not there, that is a gap.
3. Compare with the user's own pages: a page that already covers it, a page to improve, or nothing yet.
4. Give a table: search, seen in how many answers, who is used now, what to do.

If `search_queries` is empty, the AI answered without searching or the platform showed none. Say so. If it is `null`, the platform does not expose searches: pick another engine.

`serp.google.search`, called through `call`, shows who ranks for a search today. It is charged per call, so say the price first.
