---
title: "Code Mode isn't the end of MCP. It's a better way to use it."
description: "Code Mode lets an agent write one small program instead of making dozens of tool calls. What Persidom MCP 0.2.0 needed to support it, and what it saves."
tags: [mcp, persidom, code-mode, ai]
image: /assets/img/posts/persidom-mcp/persidom-mcp-og.png
---

While working on Persidom MCP 0.2.0, I came across Code Mode. It was presented as the end of MCP, which gets your attention when you're building an MCP server.

It isn't the end of MCP. Code Mode is an enhancement that sits on top of it, and for a server full of business data it's a very good one. In one of our measurements, a task that took 40,873 tokens with ordinary tool calls took 171 with Code Mode.

## What Code Mode is

Normally, an agent calls MCP tools one at a time. It asks for something, reads the whole result, decides what to do next, and asks again. Every row it fetches goes through the model, whether or not it matters to the answer.

In Code Mode, the model writes a small program that calls the tools. The client, or a gateway, runs the program, and only what the program returns goes back to the model.

Cloudflare gave the idea its name in a [September 2025 post](https://blog.cloudflare.com/code-mode/) that opens with "It turns out we've all been using MCP wrong." That's a line about how we use MCP, not whether we need it. The same post says MCP's value is that it gives agents a uniform way to connect to an API and learn about it. Anthropic described [the same pattern](https://www.anthropic.com/engineering/code-execution-with-mcp) that November, also with MCP servers underneath.

The program still has to call something. Something still has to describe the tools, check who is asking, and decide what they may see and change. That's the MCP server, and each call the program makes is an ordinary MCP tool call.

## What Persidom needed to change

Less than I expected. There is no Code Mode switch in Persidom and nothing to add to your server definition. The work was in making the tools good to program against.

- **Every tool now declares what it returns.** A model can't write a program against a result it has never seen. In 0.2.0 every tool has an output schema, which Code Mode clients can turn into typed functions. Persidom works from a mapped domain model, so it already knew the columns of a report and the shape of a named query. The general query tool returns whatever the agent selects, so there the agent looks up the attributes with `describe_entity`.
- **Errors survive the trip.** We used to put error details in the structured part of a result. The MCP TypeScript client checks that part against the output schema, even for errors, so a useful `CONFLICT` message turned into a schema failure. Errors are now text that starts with a code, with the details repeated as JSON that a program can read.
- **Related data comes in one call.** The obvious program loops over customers and fetches each one's invoices. When we ran 59 of those calls at once, 39 came back `BUSY`, because they had filled the connection pool. One query for customers *with* their invoices returned all 59 customers and 412 invoices. The server now tells agents to work that way. Anyone who has chased an N+1 query will recognize the problem.

We also decided what not to build. Persidom doesn't run the model's code. That would mean a sandbox inside the server, and it would hide the named tools that carry the business meaning, access rules and audit trail. The program belongs in the client. The data and its rules belong in the server.

So sign-in, access rules, limits, optimistic locking and auditing apply to every call a program makes, exactly as they do to a direct call.

## What it saves

We measured four tasks on the Chinook sample database, a small music store with 59 customers, 412 invoices and 2,240 invoice lines.

| Task | Direct calls | Code Mode | Saved |
|---|--:|--:|--:|
| Does every invoice's total match its lines? | 40,873 tokens | 171 tokens | 99.6% |
| Make a playlist of the 20 longest jazz tracks | 2,470 | 178 | 93% |
| Which customers bought nothing in 2025? | 3,074 | 290 | 91% |
| Top five countries by sales in 2025 | 181 | 151 | 17% |

The customer question shows why. This is the whole program:

```javascript
async () => {
  const { items } = await codemode.query_entities({
    entity: "Customer",
    select: ["id", "firstName", "lastName", "email", "invoices.invoiceDate"],
    pageSize: 100
  });
  return items
    .filter(c => !c.invoices.some(i => i.invoiceDate.startsWith("2025")))
    .map(c => `${c.id} ${c.firstName} ${c.lastName} <${c.email}>`);
}
```

It reads every customer and every invoice date, and the model sees 13 lines.

### In dollars

Take the invoice check at the current [list price for Claude Opus 5.6](https://platform.claude.com/docs/en/about-claude/pricing), $4 per million input tokens and $20 per million output tokens. This is a rough estimate, not a bill:

- **Direct calls:** about $163 for every 1,000 runs, even if the model reads each token only once and all of them are charged at the lower input price.
- **Code Mode:** under $4 for every 1,000 runs, even with every token charged at the higher output price.

The real gap can be wider. Direct calls take several turns, and the model goes back over the conversation on each one. Prompt caching makes that cheaper, but not free. The playlist takes 22 direct calls, one after another, or one program.

Cost isn't the only benefit. With direct calls, the model has to add up 2,240 invoice lines itself. With a program, code does the arithmetic.

### When it doesn't pay

Typed functions take more room than plain tool definitions. If a client loads them all at the start, our read-only Chinook server costs 2,374 extra tokens, and the version with write tools costs 4,398. That's about $10 or $18 more per 1,000 conversations at the same input price. The invoice check pays that back many times over. The top-five-countries question on its own doesn't.

Clients that look up only the functions they need avoid most of that cost. And when a report already answers the question in one call, just call the report. If your agents keep writing the same program, that's a good sign it should become a named query or report.

*About the numbers: we measured a 0.2.0 development build on December 23, 2026, with programs we wrote ourselves. A model may write a longer one, or need a second try. The counts cover the calls and results, or the program and what it returns, not the model's reasoning or final answer. They use OpenAI's `o200k_base` tokenizer, and Claude counts differently, so read the dollar figures as a sense of scale.*

## Trying it

Code Mode support is new, and in several clients it's still experimental. We've run a program of our own against Persidom in OpenCode, and checked that Cloudflare's library generates typed functions for all 30 Chinook tools. Claude Code and goose have a Code Mode too, but we haven't tried Persidom with those yet.

The [Code Mode guide](https://github.com/djclarke/Persidom-MCP/blob/main/docs/code-mode.md) has the setup for each client, the other programs and the full measurements. If you try it on your own database, I'd like to hear what you save, and where it doesn't help. [Open an issue](https://github.com/djclarke/Persidom-MCP/issues) or get in touch.

MCP isn't going away. It's becoming the layer that programs call, and that makes a well-described, well-governed server matter more, not less.

— Doug
