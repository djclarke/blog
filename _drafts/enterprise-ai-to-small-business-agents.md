---
title: "From enterprise AI to agents for small business"
description: "At Oracle, AI arrived with security, legal and compliance teams around it. A 20-person company has none of those, and needs the same care. What changes, when to build or buy, and who looks after custom code."
tags: [ai, agents, small-business, build-vs-buy]
---

Until last September I worked at Oracle. Now I run my own consulting business, and one of the things I work on is AI agents for small business. The models are much the same. Almost everything around them is different.

## What a big company does for you

In my last years at Oracle I led a service that tells development teams which open-source components are in their software and which of those are vulnerable. We used AI to help build it, and we put independent checks between what a model produced and anything that depended on it. I also worked on detecting copied open-source code, including in code that an AI assistant had written.

That work sat inside a large organization. There were people whose job was to review vendors, negotiate contracts, read licences, control access and watch for trouble. I spent a lot of time with the architecture and legal teams on exactly those questions.

Those reviews can feel slow when you're trying to ship something. They also mean that when an employee opens an approved AI tool, somebody has already asked where the data goes.

## What a small business has instead

In a company of 20 or 50 people, there's often nobody whose job that is. The owner, the office manager or an outside IT provider makes the call, between other things.

Meanwhile, staff may already be using AI, often through a personal account, because it's free and it helps. That's where the kind of account matters more than the choice of model:

| | Consumer | Business and enterprise |
|---|---|---|
| **Claude** | Free, Pro, Max | Team, Enterprise, API |
| **ChatGPT** | Free, Plus, Pro | Business, Enterprise, API |
| **Trains on your content?** | It can, depending on a setting each person controls | Not by default |
| **Who is in charge of the account?** | The individual | The company |

*Plans and terms as of January 2027, from [Anthropic's consumer](https://www.anthropic.com/news/updates-to-our-consumer-terms) and [commercial](https://www.anthropic.com/legal/commercial-terms) terms and [OpenAI's data use page](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance). They change, so check before you decide.*

Paying for a plan doesn't make it a business plan. Claude Pro and ChatGPT Plus are both paid, and both are consumer accounts. If client files are going into one of those, moving to a business plan is probably the first thing to fix, before anyone builds an agent.

## What an agent looks like at this size

A large company might start with a platform. A small business usually starts with one job that keeps getting dropped: answering the same questions, following up on an inquiry, finding the right document, booking the first call.

The assistant on this site is an example. It answers questions from what's published here, asks about your project, and can book a call. I built it for my own small business, and it was a good way to find out which enterprise habits still matter at this scale. Most of them do:

- **Give it only the access it needs.** The assistant works from public pages. The name and email address you enter to book aren't sent to the model.
- **Let code enforce the rules.** A prompt can ask a model to behave. Booking a meeting or sending an email goes through ordinary code that checks first.
- **Test the conversations.** I run 60 test conversations against the real model when its instructions change. Many of them try to push it off its rules.
- **Cap the spending.** A public chat can be abused, and a small business shouldn't learn that from an invoice.
- **Say that it's automated.** People should know when they're talking to software, and how to reach a person.

What I leave behind is the weight. A small business doesn't need a review board or a 40-page policy. It needs a short list of approved tools, a page of clear rules about what information can go where, and one person who owns the decision.

## Build or buy?

I built mine, partly because I wanted an example where I could show every part. That doesn't make it the right answer for you.

If an assistant only has to answer questions from your web pages and documents, start with a ready-made product. There are plenty, they charge a monthly fee, and the supplier keeps them running. I'd have a hard time justifying custom code for that.

The choice gets harder when the agent has to work with your own systems:

| What the agent must do | Where I'd start |
|---|---|
| Answer questions from web pages and documents | A ready-made product |
| Pass a lead to your CRM | A ready-made product, connected to the CRM |
| Use customer records, prices or your own business rules | Compare a product with a small custom service behind it against a full custom build |
| Follow steps or controls no product supports | A custom build |

The middle rows are where many small businesses will land. A product runs the conversation, and a small separate service handles the connection to your systems. Keep that service separate and you can change products later without losing most of the work.

## What customization really costs

With AI coding tools, writing the code is no longer the expensive part. The first version of my assistant was built and live in about two days.

That's a little misleading, because the first version is where the cost starts. When I estimate a custom agent over three years, looking after it comes to more than building it, and the charge for the AI itself is a small part of the total.

Customizing a product has the same catch. Every connection has to be designed, tested and looked after, and it has to fit the way the product works. What happens when the CRM is down? Does each answer arrive in the right field? The more custom work a product needs, the less you save by buying it.

So I'd compare the options over several years, and add up three things for each: the monthly fees, the custom work and the upkeep.

## Who looks after it?

This is the question I'd ask before any custom project, including one of mine. Working software doesn't stay working by itself:

- **The pieces underneath change.** Models are retired and replaced, and a new one can answer differently. The systems you've connected change too.
- **New vulnerabilities turn up in old code.** My assistant is scanned every day for that reason. A second scanner, on its first run, found 13 known vulnerabilities in a build tool that the first one had missed. The tool never ran in the live assistant, but somebody had to notice and update it.
- **Agents can fail quietly.** A broken page is obvious. A wrong answer, or a lead that never arrived, isn't. You need monitoring, and someone who reads the alerts.
- **People move on.** A large company has a team to take over. A small business may have one developer, or one consultant like me, and needs to know what happens if that person isn't available.

None of that rules out custom code. It means support belongs in the decision from the start. Before you agree to a custom build, ask for the code and accounts in your name, a list of everything it depends on, written notes that another developer could follow, and a plain answer about who fixes it and what that costs.

It also helps to build less. Each piece you can buy is a piece somebody else maintains. And the everyday things, like updating the content, seeing what it costs and switching it off, shouldn't need a developer at all.

## Why I like this work

Early in my career I was a consultant, going into companies I didn't know, learning how their systems worked and leaving them with something their own people could carry on with. Building for small business feels closer to that than to running a service across a very large company. You talk to the person who has the problem, and you can see whether you fixed it.

The care that large companies put into AI shouldn't be reserved for companies with a legal department. Most of it comes down to a few good decisions made early, and a small business can make those in an afternoon.

If you're working out where an agent might help in your business, or whether to build or buy one, [get in touch]({{ site.main_site }}contact). You can also ask the assistant in the corner of this page, and see for yourself how it does.

— Doug
