# AskCrawl plugin for Claude Code, Cursor and Codex

**Ask your coding agent what AI really tells people about your brand.** The plugin connects it to [AskCrawl](https://www.askcrawl.com/?utm_source=askcrawl-plugin), which asks your questions on the websites, mobile apps and official APIs of ChatGPT, Perplexity, Gemini, Google AI Overviews, Google AI Mode, Copilot, Grok, Doubao (豆包), DeepSeek, Yuanbao (元宝), Qwen (千问), Kimi, ERNIE (文心) and more, and returns the full answers with their sources and the searches behind them.

[中文说明](#中文说明)

## Install

**Claude Code**

```text
/plugin marketplace add askcrawlhq/askcrawl-plugin
/plugin install askcrawl@askcrawl
```

Then run `/mcp`, pick `askcrawl` and sign in.

**Codex**

```bash
codex plugin marketplace add askcrawlhq/askcrawl-plugin
codex plugin add askcrawl@askcrawl
codex mcp login askcrawl
```

**Cursor**: add the server to `~/.cursor/mcp.json`, then copy the folders in `skills/` to `~/.cursor/skills/`.

```json
{ "mcpServers": { "askcrawl": { "url": "https://api.askcrawl.com/mcp" } } }
```

**Any other agent that reads skills**

```bash
npx skills add askcrawlhq/askcrawl-plugin
```

## Try it

```text
Does ChatGPT recommend our product? We are Acme (acme.com) and sell invoicing software. Our rivals are Foo and Bar.
```

```text
What does ChatGPT search for when someone asks for the best running shoes for flat feet? Turn it into a content brief.
```

```text
Add a weekly AI visibility report to this project. Use AskCrawl for the answers.
```

## What is inside

| Skill | What it does |
|---|---|
| `ai-visibility-check` | Whether AI recommends you, who it recommends instead, the sentence behind each verdict, and the pages to work on |
| `ai-answers` | The full answer from one or many AI platforms, with sources marked as used or only found |
| `query-fan-out` | The searches an AI ran before answering, turned into a content plan |
| `build-ai-visibility-product` | How to build a tracker, dashboard or client report on the API: jobs, retries, cost caps, intervals |

The plugin also adds the hosted `askcrawl` MCP server. It runs no scripts or hooks on your computer.

## Cost

Looking up platforms and prices needs no account. New accounts get trial credit. After that you pay per answer with no subscription, and answers that could not be collected are free. The skills tell your agent to quote the maximum cost and wait for your yes before it collects anything. For a hard limit, give the key it uses a spending cap in the [console](https://www.askcrawl.com/console/keys/?utm_source=askcrawl-plugin). [Prices](https://www.askcrawl.com/pricing/?utm_source=askcrawl-plugin)

## 中文说明

让 Claude Code、Codex、Cursor 直接去问 ChatGPT、豆包、DeepSeek、元宝、千问、Kimi、文心、Perplexity、Google AI 概览，拿回真实回答原文、引用来源和 AI 搜过的词。

装好以后直接说：

```text
查一下豆包和 DeepSeek 推不推荐我们。我们是 XX（xx.com），卖 YY，对手是 AA 和 BB。
```

```text
有人问“扁平足跑鞋推荐”时，AI 会先搜哪些词？按这些词帮我列一份内容计划。
```

```text
给这个项目加一个每周的 AI 可见度报告，回答用 AskCrawl 采。
```

安装命令见上面的 [Install](#install)。四个技能分别管：查 AI 推不推荐你、拿 AI 回答和来源、看 AI 搜了什么、用 API 自建 GEO 监测。采集前会先报最高花费，等你同意才开始。没采到不收费，没有月费。

## Links

[MCP server](https://www.askcrawl.com/docs/mcp/?utm_source=askcrawl-plugin) · [MCP package (`askcrawl-mcp`)](https://github.com/askcrawlhq/askcrawl-mcp) · [Python (`askcrawl`)](https://pypi.org/project/askcrawl/) · [Node.js (`askcrawl`)](https://www.npmjs.com/package/askcrawl) · [API docs](https://www.askcrawl.com/docs/?utm_source=askcrawl-plugin) · [One command report](https://github.com/askcrawlhq/ai-visibility-tracker) · [Privacy](https://www.askcrawl.com/privacy/) · [Terms](https://www.askcrawl.com/terms/)

MIT licensed. The AskCrawl service has its own [terms](https://www.askcrawl.com/terms/). Operated by Aurevant LLC, not affiliated with the AI platforms or coding tools named here. Questions: support@askcrawl.com
