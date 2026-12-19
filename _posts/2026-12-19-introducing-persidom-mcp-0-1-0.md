---
title: "Introducing Persidom MCP 0.1.0"
description: "Persidom MCP 0.1.0 is out: an open-source MCP server that lets AI agents work with your relational data through a real domain model, not raw SQL."
tags: [mcp, persidom, eclipselink, ai, java-persistence]
image: /assets/img/posts/persidom-mcp/persidom-mcp-og.png
---

Persidom MCP 0.1.0 is out: an open-source MCP server that lets AI agents work with your relational data through a real domain model, not raw SQL.

Point it at a database and its persistence mapping, and an agent can list your entities, explore how they relate, run queries and reports, and make the changes you allow. Customers, orders and products show up as things the agent can reason about, with the relationships and rules that already live in your mapping.

![An AI agent talks MCP to Persidom MCP, which presents a persistent domain of Customer, Order, OrderLine and Product. It is read-only by default, writes are opt-in, and tenancy comes from the server. Persidom MCP alone sends SQL to your database.]({{ "/assets/img/posts/persidom-mcp/persidom-mcp-overview.webp" | relative_url }})

The name comes from *persistent domain*, after the Jakarta Persistence definition of an entity as “a lightweight persistent domain object.” That’s pretty much the whole idea.

## Where it came from

If the idea sounds familiar, it should. In November I wrote about [EclipseLink MCP]({% post_url 2026-11-30-eclipselink-mcp %}), an early proof of concept that turned an existing database into an MCP server through EclipseLink mappings, and asked for feedback. Persidom is that project, renamed and grown up. It’s still built on EclipseLink, and the new name respects the EclipseLink trademark. It may become part of EclipseLink one day, but for now it stands on its own and needs a proper name of its own. Its roots, though, go back more than a decade.

I worked with TopLink and EclipseLink for many years as a developer, consultant, trainer and eventually product manager. One of the ideas we kept coming back to was that a persistence layer knows a lot more than how to save rows. It knows the shape of your domain: entities, relationships, inheritance, which fields are keys, what can be queried.

Two pieces of EclipseLink took that idea further:

- **Dynamic persistence** let you define and use entities from mapping metadata alone, with no compiled Java classes required.
- **JPA-RS** put a persistence unit behind JAX-RS, so the same domain model was instantly available as a REST API, with JSON handled by MOXy.

Together they meant a client could discover your model and work with it over HTTP without anyone hand-writing an endpoint per entity. At the time, the clients we had in mind were web and mobile apps.

## Why MCP is the natural next step

The Model Context Protocol is, in a sense, JAX-RS for agents: a standard way for a client to discover what a server offers and call it. The client just happens to be a language model now.

That makes the old idea fit better than ever. An agent asked “which customers had late orders last month?” doesn’t need a pile of hand-built tools. It needs to see the domain, understand the relationships and ask for exactly the data it needs. The mapping metadata EclipseLink has always carried is precisely that context.

A few things carry straight over from the JPA-RS days, and matter even more with agents:

- **The model never touches the database directly.** It asks; the server decides what runs.
- **Writes are opt-in.** You choose which changes an agent can make.
- **Tenancy and identity come from the server, not the caller.** An agent can’t talk its way into someone else’s data.
- **It runs anywhere.** Including fully offline beside a local model, for organizations that won’t send data to a public LLM.

## Built with agents, not just for them

The other half of this story is how Persidom got built. Most of it was written with coding agents (Claude, mostly), with me in the roles I know best: product owner, architect and reviewer.

That changed the rhythm of the work. I’d describe a feature, the agent would draft it, and I’d spend my time on design calls, reviewing changes and steering the roadmap. Things like multi-tenancy, OAuth and the release pipeline moved far faster than a one-person project normally could.

I’ve also tried to do it in the open and by the book:

- Every source file keeps a standard copyright and licence header, with a note that portions were AI-generated, in line with the Eclipse Foundation’s guidance on generative AI.
- Every commit carries an AI attribution trailer, so the history is honest about who (and what) wrote it.
- Agent skills ship alongside the server, so the next agent that picks up the project, or uses it, starts with the same playbook I do.

It’s been a lot of fun. It has also been the most convincing argument I’ve seen that agentic development is ready for real infrastructure work, given a human who knows the domain.

## What’s in 0.1.0

Version 0.1.0 is deliberately minimal. It’s the smallest set of capabilities that delivers on what the November post promised: point it at a database, and an agent can safely explore and work with your data through the object model, with access enforced by the server. No more, no less, and ready to try.

- **The server**, a single runnable JAR you point at your database and mapping.
- **Agent skills**, packaged for Claude Code and other agents, that teach an assistant how to set up and use it.
- **Samples** built on PostgreSQL, starting with a simple customers, orders and products model.
- **Checksums** with every release, so you can verify a download before you run it.

The getting-started guide walks through running it locally and connecting an agent. The roadmap covers what’s next, and feedback on it is very welcome.

Grab it from the [0.1.0 release notes](https://github.com/djclarke/Persidom-MCP/releases/tag/v0.1.0), then follow the [getting-started guide](https://github.com/djclarke/Persidom-MCP/blob/v0.1.0/docs/getting-started.md#from-a-release) to run it. Questions and feedback are welcome in the [release discussion](https://github.com/djclarke/Persidom-MCP/discussions/148), and the source is all on [GitHub](https://github.com/djclarke/Persidom-MCP).

## What’s next

Persidom is a personal project, but it’s also a good picture of what we do at DCD Consulting: take deep experience with enterprise Java and data, and put it to work with today’s AI tools, in a way security and compliance teams can live with.

If you’re wondering how agents could safely work with your own data, or how to bring an older EclipseLink or JPA application forward, I’d love to compare notes. Try Persidom, open an issue, or just get in touch.

— Doug
