---
name: ai-visibility-check
description: Check whether AI recommends a brand, who it recommends instead and which pages the answers rely on, across ChatGPT, Perplexity, Gemini, Google AI Overviews, Doubao, DeepSeek and more. Use when the user asks "does ChatGPT recommend us", "check our AI visibility", "why does AI recommend our competitor", "which pages should we be on", needs GEO or AEO tracking, or wants a before and after comparison. 中文：查 AI 推不推荐我们的品牌、AI 可见度、GEO 效果、竞品为什么被推荐、该争取哪些网页。
---

# Check whether AI recommends a brand

Uses the `askcrawl` MCP server and spends the user's credit. Quote first, every time.

## 1. Set it up

Ask for what is missing: the brand, its website, what it sells, two to five competitors, and the market (which decides the engines and the language).

- **Questions.** `brands` with `questions: {brand, category, competitors, language}` returns ten questions buyers ask. It is free. Show them and let the user cut or change them. Leave the brand's name out of every question: asking about a brand by name always finds it.
- **Engines.** Use the ones the customers use. In English-speaking markets start with `chatgpt.web`, `google.ai_overview` and `perplexity.web`. In China start with Doubao, DeepSeek and Yuanbao: use `find` to choose between website and app.
- **Samples.** Three per question to look around, five or more to compare over time.

## 2. Quote, then run

Call `ask` with the questions, engines, `samples`, `brands` and `quote_only: true`. Each brand is an object, the user's own first:

```json
{"brand": "Trello", "aliases": ["Trello by Atlassian"], "domains": ["trello.com"]}
```

Tell the user the number of answers and the maximum cost, and wait for a yes. Then submit with `max_price` and an `idempotency_key`, and give them the job ID.

## 3. Read it (all free)

| Question | Call |
|---|---|
| Who does AI recommend? | `brands` with only `job_id` |
| Are we recommended, only mentioned, or advised against? | `brands` with `job_id` and `brands`. It returns the sentence behind each verdict |
| How often, and how sure is that? | `report` with `visibility: {job_ids, brand, domains, competitors}` |
| Did AI use this article of ours? | `report` with `citations: {job_ids, urls}` |
| Did it change since last time? | `report` with `compare`. The questions and engines must be the same |

Then open the sources of answers that name a competitor and not the brand. Those pages are the work list.

## 4. Say only what the numbers support

- Give counts with every rate: "7 of 30 answers", not only "23%".
- A model judges recommendations, so quote the sentence. If `limit` is filled in, report that sentence too.
- When a result says `not_clear`, `not_enough` or `single_prompt`, `enough` is false, or two intervals overlap, do not rank the brands and do not call it a rise or a fall.
- A failed answer is not "not mentioned".
- Only sources marked as used count as cited.

Finish with at most three things to do this week, each tied to one question or one page.

## Keep watching

`monitor` runs the same check every day or week and **spends money without asking again**. Before creating one, quote a single run, tell the user the cost per run and per month, get a yes, and set `max_charge_per_run` and `max_charge_per_month`.
