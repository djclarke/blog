---
title: "The most useful MCP App might be a table"
description: "MCP Apps let a tool show an interactive view inside the conversation. The hype was about app stores. For business data, a good table and an honest chart go a long way."
date: 2026-12-23 07:30:00 -0500
tags: [mcp, persidom, mcp-apps, ai]
image: /assets/img/posts/persidom-mcp/interactive-results-og.png
---

Ask an agent for your 412 invoices and you have a problem. It can summarize them, or it can print a long list of them. If you want to sort by total, look at page three, or open the lines on one invoice, you have to ask again, and wait again.

That's the gap MCP Apps fill. A tool can return an interactive view along with its data, and the client shows it right in the conversation. In Persidom MCP 0.2.0, the results of queries and reports open as a table you can sort and page, or as a chart. Every generated server has it, with nothing to build.

![Two charts from the Chinook sample. Sales by year is a line chart from 2021 to 2025, and sales by country is a bar chart with the USA first at 523.06.]({{ "/assets/img/posts/persidom-mcp/interactive-results-chart.webp" | relative_url }})

Before writing about it, I went looking for what people make of MCP Apps so far. The answer is mixed, and I think for good reasons.

## What people are saying

**The standard is in good shape.** MCP Apps became the [first official MCP extension](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) in January 2026, with Anthropic and OpenAI both behind it. The [client matrix](https://modelcontextprotocol.io/extensions/client-matrix) now lists Claude, ChatGPT, VS Code with GitHub Copilot, Microsoft 365 Copilot, Cursor and goose, among others. The community keeps that list, so check your own client.

**The app store story started slowly.** In March, Bloomberg reported that ChatGPT's app store was [lagging six months after launch](https://www.bloomberg.com/news/articles/2026-03-30/openai-s-chatgpt-app-store-took-aim-at-apple-but-results-lag-so-far). [Summaries of the report](https://www.hospitality.today/article/chatgbt-app-store-struggles-to-gain-traction) list apps that are hard to find, bookings that finish somewhere else, and partners who don't want to hand over their customers. In September, someone who builds tools for these apps [described traffic](https://news.ycombinator.com/item?id=49564115) as "quietly growing" but not "massive yet".

**Developers like the idea more than the experience.** One [field log from August](https://www.devmoment.dev/journal/mcp-apps-field-log-2026) praises the specification, then counts the costs: views that silently don't appear, a paid plan for the most obvious way to test in Claude, and three products that said in January they were exploring support and still weren't on the list. In the spring, developers also reported [bugs in ChatGPT's support](https://community.openai.com/t/mcp-apps-in-chatgpt-are-fundamentally-broken-2-critical-bugs/1377697) that broke their views.

**Security people are right to ask questions.** A view is code from someone else's server, running inside your AI client. The client puts it in a sandbox, but a sandbox doesn't check whether the content is trustworthy.

The comment that stuck with me came from [Hacker News](https://news.ycombinator.com/item?id=47779116) in April: "most MCP Apps try to reproduce a website experience."

I think that explains a lot of the disappointment. Rebuilding your website inside a chat window is a hard sell. But look at the example the MCP team used when they launched the extension: a tool queries your database and returns hundreds of rows, and you want to know "What's the detail on row 47?" Nobody needs an app store for that. They need a table.

## What we built

Persidom has one view, and it works for any relational database you point it at. It can do that because it works from a mapped domain model. It knows which columns are numbers, which are dates, and that an invoice has a customer and lines.

- **Queries open as a table.** Page through it, or click a heading to sort. A customer's name shows up as a column. An invoice's lines show up as a count, and a click opens them under the row.
- **Reports open as a chart** when the columns suit one, with a switch to the table. A report by year, month or date gets a line, and the rest get bars. You can change the type and the measure.

![A table of 412 invoices sorted by total, largest first, with the 14 lines of one invoice opened under its row.]({{ "/assets/img/posts/persidom-mcp/interactive-results-table.webp" | relative_url }})

If the chart picks the wrong columns, one line on the report fixes it:

```xml
<hint name="mcp.chart" value="bar x=country y=totalSales,invoiceCount"/>
```

There are three chart types: bar, line and pie. It isn't a BI tool, and it isn't trying to be one.

## The rules don't change

The view was only worth adding if it didn't open a side door to the data.

- **It uses the same tools as the agent.** Each page or sort is an ordinary tool call through the client. The same access rules and limits apply, and each one gets its own line in the audit log.
- **It only reads.** The view never calls a write tool.
- **It loads nothing from outside.** It's one page that ships inside the server, with no outside scripts, fonts or images, and it asks the client for no network access.
- **The agent keeps up.** When you page or sort, the view tells the agent which call it made, in clients that accept that. So "what did the customer in the first row buy?" means the first row on your screen.

That last one has a nice side effect. When you browse to page three, Persidom sends the rows to the view, and gives the agent only a short note about the call. Last time I wrote about [Code Mode]({% post_url 2026-12-23-code-mode-persidom-mcp %}), where a program reads the rows so the model doesn't have to. This is the same idea with a person in the program's place.

## It has to work without the view

Plenty of clients don't show MCP Apps. The client matrix has no mark for Claude Code or OpenCode, for example. So the view is an extra, never the answer. Every tool returns the same text and JSON whether or not anyone can see a chart, and the agent answers from that.

I'd suggest the same test for anyone building one of these. Turn the view off. If the tool stops being useful, you've built a website in a chat window. In Persidom, `views: false` under `tools` turns it off, and nothing else changes.

## Where it stands

We've tried it in Claude Desktop on a Mac and in the ChatGPT app, and it works in both. We haven't tried VS Code, Cursor or goose yet, and I wouldn't be surprised by a rough edge or two. If you try one, please [tell me what you see](https://github.com/djclarke/Persidom-MCP/issues).

There's also more to do. A view of a single record, a timeline of its history, and a form for making changes are on the [roadmap](https://github.com/djclarke/Persidom-MCP/blob/main/design/roadmap.md#interactive-results-mcp-apps). The form is the one I'm most careful about. When two people change the same order, it should show both versions and let a person decide.

Version 0.2.0 isn't released yet, so for now you need to build from `main`. The [interactive results guide](https://github.com/djclarke/Persidom-MCP/blob/main/docs/interactive-results.md) covers the rest, and the [Chinook scenarios](https://github.com/djclarke/Persidom-MCP/blob/main/samples/chinook/SCENARIOS.md#8-store-owner-how-are-sales-doing) have five prompts to try.

MCP Apps may or may not become the next app store. I don't think that matters much for your business data. People will still want to see the rows.

— Doug
