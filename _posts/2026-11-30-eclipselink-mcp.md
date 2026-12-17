---
title: "EclipseLink MCP: giving AI agents an object model instead of a SQL connection"
description: "An early proof of concept that turns an existing relational database into an MCP server through EclipseLink mappings, with no code to write. I'd like feedback on the approach."
tags: [mcp, eclipselink, ai, java-persistence]
---

*Update, December 2026: EclipseLink MCP has been renamed **Persidom MCP**, built on EclipseLink. The project now lives at [djclarke/Persidom-MCP](https://github.com/djclarke/Persidom-MCP), with documentation at [djclarke.github.io/Persidom-MCP](https://djclarke.github.io/Persidom-MCP/). The post below uses the original name.*

Most of the MCP servers I've seen for relational databases do roughly the same thing: they hand the model a JDBC connection and a `run_sql` tool. That's quick to build and it demos well. It's also where my discomfort starts.

- **Safety.** The agent can run any query the credentials allow. The guard rails live in the prompt, and prompts are not access control.
- **Grounding.** A list of tables and columns says very little about what the data means. Names like `CUST_ACCT_XREF` don't explain themselves, and the model has to guess the joins.
- **Scope.** It's hard to say "this caller can see these entities, these rows and these fields" when the interface is raw SQL.

These are the same problems object-relational mapping has worked on for a long time. So I've been building a proof of concept to see how far that idea carries: [EclipseLink MCP](https://github.com/djclarke/Persidom-MCP).

## The idea

EclipseLink MCP is a factory for MCP servers rather than one server. You point it at an existing database, select the tables you care about, and it generates a server definition: a mapped model of dynamic entities (no entity classes to write or compile), named reports and queries, and tool settings. A single generic runtime reads that definition and serves MCP.

![Diagram: your database, EclipseLink, the MCP Java SDK and Claude Desktop, with one runtime JAR and one definition folder]({{ "/assets/img/posts/eclipselink-mcp/eclipselink-mcp-factory.webp" | relative_url }})

*Stills in this post are from the [intro video](https://github.com/djclarke/Persidom-MCP#readme) in the README.*

The agent then works with entities and relationships, not tables:

- `list_entities` and `describe_entity` show the model, with descriptions, keys and relationships.
- `find_entity` and `query_entities` read data with structured filters, select paths, sorting and paging. There is no free-form SQL.
- Named reports (built on EclipseLink `ReportQuery`) and named queries cover the questions a deployment expects, with parameters and paging only.
- Writes are off by default. When a definition turns them on, they are named operations such as "create an order with its lines", and they require optimistic locking.

![An agent asks for open orders in the East region, calls query_open_orders, and gets typed JSON with the order, its customer and its lines]({{ "/assets/img/posts/eclipselink-mcp/eclipselink-mcp-typed-json.webp" | relative_url }})

When two users touch the same order, the version check catches it, and the error tells the agent what happened and not to retry blindly:

![A write conflict: order 1002 was shipped before user A's new line went in, so the server returns a CONFLICT error, nothing changes, and the agent explains why]({{ "/assets/img/posts/eclipselink-mcp/eclipselink-mcp-conflict.webp" | relative_url }})

The persistence layer does the work it already knows how to do: related data is loaded with batch reads, one statement per relationship level per page, rather than N+1 lazy loads, and each call writes an audit line.

## Why EclipseLink

I spent many years on EclipseLink, so I'll admit some bias. But the fit is real:

- **One model, two bindings.** JPA maps the database, and MOXy can map the same entities to JSON, XML and JSON Schema for tool inputs and outputs.
- **Access enforced below the prompt.** Features like additional criteria, multitenancy and fetch groups apply at the descriptor level, so a row filter also covers relationship traversal. That is where I want the role-based security model to live.
- **Better context for the model.** Keys, constraints and relationships give an agent much more to reason with than a table list.

## How you build a server

The part I've found most interesting is the design-time loop. The `init` command reads JDBC metadata for the tables you select (it never scans the whole database unless you ask) and writes a starter definition. The `edit` command makes validated changes: rename an entity, drop a column, remove a relationship, add a description. The `call` command shows exactly what a tool returns.

There's also a Claude skill that walks through that loop with you: picking tables, running `init`, simplifying the model, then adding named queries and reports. In practice, shaping a usable server over a sample schema takes a conversation rather than a coding project.

![Simplifying the model with the Claude skill: rename Orders to Order, remove Customer.orders, lock OrderLine through its order, each edit validated against the database]({{ "/assets/img/posts/eclipselink-mcp/eclipselink-mcp-shape-skill.webp" | relative_url }})

Credentials stay out of the definition. It refers to an environment variable or a mounted secret file, and a literal password fails validation.

## What codeless gives up

"No code to write" is the point, but it has real costs, and I'd rather be clear about them up front.

- **Only what the mappings and definitions can express.** Tools are list, describe, find, query, named reports, named queries and named writes. If an answer needs logic that lives in application code, such as a pricing rule or a calculated status, the server doesn't have it unless you can express it as a mapping, a query or a database view.
- **Writes bypass your application.** A named write goes through EclipseLink straight to the tables. Any validation, workflow or side effects your application performs on the same data won't run, unless they live in the database as constraints or triggers. That's a big part of why writes are off by default and limited to named operations.
- **The schema has to carry the meaning.** Generation relies on keys, foreign keys and naming. Legacy schemas with missing foreign keys, cryptic names, overloaded columns or business data in stored procedures need hand work in the definition, and some of that is easier to do in code.
- **No reuse of existing entities.** If you already have a JPA application with a carefully built domain model, this doesn't use it. You map the database again from the outside. Embedding in existing applications is out of scope for now.
- **Configuration is still work.** Shaping a model, naming things well and writing good descriptions takes judgement. The skill helps, but codeless doesn't mean effortless, and a poorly shaped model grounds an agent poorly.

My bet is that for a large class of "let an agent answer questions about this database" needs, these limits are acceptable. Where they aren't, I'd like to know.

## Where it stands

This is a POC. It runs over stdio with Claude Desktop and Claude Code, against an H2 sample database and Microsoft's AdventureWorks schema on PostgreSQL. Not done yet:

- The role-based security model (per-caller row filters, field visibility and tools). For now, one database account per server, so one server per trust boundary.
- Streamable HTTP with OAuth, so a server can be hosted and shared.
- JSON through MOXy bindings. Today it comes straight from the mappings in a default shape.
- Packaging as a single JAR, a desktop bundle or a container image.

The [README](https://github.com/djclarke/Persidom-MCP#readme) has a short video and a quick start, and the [open questions](https://github.com/djclarke/Persidom-MCP/blob/main/design/open-questions.md) document lists the decisions I've made and the ones I haven't.

## What I'd like to hear from you

I'd value feedback from people who have connected agents to real databases, and from anyone who has had to answer for what those agents were allowed to see.

1. **Is a mapped model worth it over SQL?** If you've used a SQL-based MCP server, where did it break down for you: safety, accuracy, or something else?
2. **Codeless, or embedded?** I've focused on a generated standalone server. Would you rather add MCP to an application that already has JPA entities?
3. **Where should access rules live?** In the persistence layer, as I'm planning, or in a policy file the DBA owns, or both? And one shared account, or a database identity per caller?
4. **Named reports versus ad hoc queries.** Today agents get named reports and a structured query tool, with no JPQL. Is that too tight for your use cases?
5. **Writes.** Named write operations with optimistic locking, relying on the client to confirm destructive tools. What else would you need before letting an agent write to a production database?
6. **Home.** Should this stay a standalone project, or would it make sense to propose it as an incubator under EclipseLink?

You can open an issue on [GitHub](https://github.com/djclarke/Persidom-MCP/issues), or reach me on [LinkedIn]({{ site.linkedin }}). If you'd like to try it against your own schema and talk through what you find, {% if site.booking_enabled %}[book a 30-minute call]({{ site.booking_url }}){% else %}[send me an email](mailto:{{ site.contact_email }}){% endif %}.
