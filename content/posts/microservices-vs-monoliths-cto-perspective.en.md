---
title: 'Microservices vs Monoliths: What a CTO Is Actually Deciding'
excerpt: >-
  When a technical lead argues for splitting the system, the argument is about
  teams and on-call. How to follow it without being technical.
seoTitle: Microservices vs monoliths for decision makers
seoDescription: >-
  Why a CTO recommends splitting a system, what the split costs per month, and
  the questions an owner can ask before approving the architecture.
ctaTitle: Bring the system and the team you have
ctaDescription: >-
  A free first call, no deck, straight to the engineers. Describe the system,
  the team size and the part that changes most, and get the shape and its
  running cost in writing.
tags:
  - system architecture
  - microservices
  - maintainability
  - staged delivery
date: '2026-11-30'
updated: '2026-11-30'
category: software-development
author: tika-aurora
pillar: software-architecture-future-proofing-for-business-owners
image: >-
  https://images.unsplash.com/photo-1683322499436-f4383dd59f5a?ixid=M3w4MTQwNzl8MHwxfHNlYXJjaHwxfHxzZXJ2ZXIlMjByYWNrJTIwY2FibGVzfGVufDF8MHx8fDE3OTYwMDIwMTR8MA&ixlib=rb-4.1.0&w=1920&q=80&fm=jpg&fit=max
imageAlt: a bunch of blue wires connected to each other
imageCredit:
  name: Scott Rodgerson
  profileUrl: 'https://unsplash.com/@scottrodgerson?utm_source=arktik&utm_medium=referral'
  photoUrl: >-
    https://unsplash.com/photos/a-bunch-of-blue-wires-connected-to-each-other-PSpf_XgOM5w?utm_source=arktik&utm_medium=referral
quality:
  owner: 8
  ops: 7
  developer: 8
  voice: 8
  rounds: 0
---
When your CTO or developer recommends splitting the system into several services, the reason usually sits in how the team works. How many people have to wait on each other before anything can ship, and who gets called when something falls over at two in the morning.

You can follow that argument without a technical background. Ask what each piece costs to run per month, then ask who maintains it after handover, and which parts of the system genuinely change at different speeds. The other structural choices worth holding yourself are in the [guide to software architecture for business owners](/en/blog/software-development/guides/software-architecture-future-proofing-for-business-owners/).

## The decision is about teams and on-call, not about code

A monolith is one application: one codebase, one place to deploy, one main database. Microservices means that application is broken into smaller programs that run separately and talk to each other over the network. Orders, payments and reporting each become their own program.

The split was invented to solve an organisational problem. In a company with five or six teams, everyone waits on the same release schedule, and one team that is not finished holds up the other four. With separate services, each team ships its own part the same day without asking anyone's permission.

The second reason is blast radius. If the reporting module hangs the application, a monolith takes checkout down with it, and while it is down nobody can finish an order that is already at the counter. In a split system, reporting can fail while orders keep coming in.

Both conditions are real, and both assume several teams with their own release schedules. Most small and mid-sized companies have one team, sometimes three people, sometimes one developer and one vendor. At that size the release queue the split is meant to clear does not exist yet. We cover the buyer-side version of this question, which shape suits a business your size, in the piece on [microservices compared with a monolith](/en/blog/software-development/microservices-vs-monolith-which-fits-your-business/).

## What a CTO is weighing when they recommend splitting

Deploy independence is usually the first argument. The payments team can fix one bug without waiting for the warehouse team's work to clear testing. The cost on the other side: every service needs its own release pipeline, tests and configuration, and one pipeline multiplied by six services means six things that have to be kept working.

Failure isolation is second. Splitting contains the damage in one place only when that service does not also write data belonging to another service. Past that line, what you gain is a new category of failure instead. Two programs talking over a network can fail because of the network rather than the code, and network failures between parts of your own application do not exist in a system that runs in a single process.

Third is uneven load. If product search is used a thousand times more often than the admin screens, separating it lets you add capacity only to the hot part. In one whole application, capacity goes up for everything at once, including the quiet parts.

Last comes hiring, which is rarely said out loud. A small service is easier to hand to a new developer, because they only have to understand one box. The other side is that the same person now has to understand how their service talks to five other boxes. Unless the reason for each split is written down with the code, a new developer has to guess how the six boxes speak to each other.

Each of those considerations is sound, so for each one ask for its pair: what gets more expensive if this proposal is approved.

## The bill nobody mentions in the pitch

A split system needs its own plumbing. Code that used to call a function in the file next door now makes that call over the network, and a network call can be slow, can fail, or can arrive twice. Handling for all three has to be written into each service.

Logs split too. One problem order leaves a trail in four places, so you need a central service to pull the trail back together. Monitoring grows the same way: what you check for up or down is no longer one application but six, plus the paths between them. Log collection and monitoring are billed monthly rather than once at the end of the project.

Test environments multiply as well, meaning the copies of the system where changes are tried before customers see them. Testing a change that touches three services means running all three in that environment, and that environment burns server cost of its own. We explain the release and automated testing plumbing this needs, in buyer terms, in the piece on [CI/CD for business owners](/en/blog/software-development/ci-cd-explained-for-business-owners/).

The most expensive part, and the hardest to predict, is tracking down a problem that crosses service boundaries. A customer reports that their status never changed, and a developer has to trace whether the order reached the payment service, whether the answer came back, and whether something went missing in between. Those tracing hours are billed to you, and in a single application the trace is far shorter. We break down what it costs when the shape does not match the size of the business in the piece on [the real cost of poor system architecture](/en/blog/software-development/real-cost-of-poor-system-architecture/).

## Questions an owner can ask without knowing the stack

Start with rates of change. Which parts of this system change every month, and which have not been touched in a year? A split makes most sense along the line between two speeds, not along the line that looks tidy on a diagram.

Move to failure. If this service goes down on its own, which work stops in the shop and the warehouse, and which work carries on? Ask for the answer in operational language, for instance that the counter can still take orders but receipts will not print.

Third question: to change one field on one screen, how many places does a developer have to open, and how many services have to be released together? If the answer is four places for one small change, the boundaries were drawn in the wrong spot.

Then ask for two numbers side by side. Monthly cost for servers and supporting services under one application, and the same number under the split shape.

Finally, ask who maintains all of this if the person who built it is unavailable next month, and where the reason for each split is written down. Put those questions directly to the engineers building the system rather than to an account manager relaying them.

## The middle shape most businesses end up in

What usually fits is one application with clear internal boundaries. Orders, stock and billing each have their own section inside one codebase, with a rule that no section writes another section's data directly. To your admin staff and your counter staff it is still one system opened from one login link. One release, one running cost, with the dividing lines already drawn.

On top of that, one or two things get pulled out when they genuinely behave differently, because leaving them inside drags the main application down. A scheduled job that runs at midnight and eats memory qualifies. So does a document processor that takes a long time per file, or an integration with a slow third party that times out often.

An internal boundary earns promotion to a separate service when three things are true at once. The part is used at an intensity far different from the rest. It can fail without stopping the main work. And there is a separate person or team looking after it. When only one of the three holds, the cost is larger than the benefit.

## Keeping the decision reversible

The shape of the system does not have to be fixed once and forever. What makes it reviewable is a record of the reasoning: why the document processor was separated, why stock and orders stayed together, and what load assumptions were in play at the time. We keep that reasoning alongside the code and build with proven, conventional technology, so the next person inherits the thinking rather than just the files.

The second condition is ownership. However many pieces the system has, the code, servers, domain and every account are registered to your business from day one. Reshaping the system needs nobody's permission, and no part of it depends on us continuing.

The third is how you commission the work. Scope and price are agreed in writing before each stage, so you decide the shape for the stage you are paying for and revisit it when the load or the size of the team changes. If the direction turns out to be wrong, you stop after any stage without an argument.

## What to do before approving the architecture

Bring the shape question into the first stage, before anyone writes code. What you want in writing is the shape and its monthly running cost. Settle whose name holds the accounts and servers as well, whatever the system gets split into later.

Just describe the system you have now, how many people work on it, and which part gets changed most often. We will work through whether splitting solves a problem you actually have or only adds a monthly bill. If something is worth building, Discovery gives you a written plan and a fixed price for the first stage, and that plan stays yours whether you continue or not. The first call is free, no deck, straight to the engineers. Use the contact form, which opens WhatsApp, or email hello@arktik.id.
