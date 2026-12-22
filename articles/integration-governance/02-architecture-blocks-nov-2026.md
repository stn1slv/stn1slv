---
title: "Integration governance, end to end (2/8): what integration architecture is made of"
description: "Integration architecture is nine blocks, each defined by the question it answers. Most estates write the technical ones and leave out strategy, intake, versioning and the operating model. What each missing piece costs, and who pays for it."
seo-title: "Integration Architecture: The Nine Building Blocks"
seo-description: "Nine blocks of enterprise integration architecture, the question each one answers, and the four pieces most organisations leave unwritten. Part 2 of a series for integration architects."
published-at: https://www.linkedin.com/pulse/integration-governance-end-28-what-architecture-made-deviatov-vnnaf
author: Stanislav Deviatov
date: Nov-2026
language: en
---

# Integration governance, end to end (2/8): what integration architecture is made of

A team starts on the order-created event from the web shop to the ERP system. The wiki gives them a page of principles, a list of approved protocols and a security page with a policy matrix. They have enough to build the integration well.

Then the practical questions start. Nobody has written down who approves the design, or whether anybody must be told that a new integration is coming. Nothing says what happens to existing consumers when the event changes shape next year. So the team asks around, and each person gives a slightly different answer.

That gap is the subject of this part. We describe integration architecture as nine blocks. Most organisations write the parts that describe technology and leave out the parts that describe who acts and when.

As in every part, the running example comes from [part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/): a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## Architecture says how to build, the catalog says what was built

Part 1 drew governance as three connected pillars: decision records, integration architecture and the catalog. This part opens the middle one. Integration architecture is prescriptive and constrains what a project may build and how, while the catalog is descriptive and records which interfaces exist, between which systems, and who owns them.

The two get mixed more often than people expect. A design page that lists the interfaces built on it goes stale with the first new interface. A catalog page that restates a timeout rule is a second copy of that rule, and it breaks the first rule from part 1: one place for each detail. So an architecture page names no specific interface, and an interface page links to the rule instead of repeating it.

## A block is defined by the question it answers

A block is not a chapter heading. We define each one by the question it answers, a question that somebody on a project will ask, and the question is what makes the block useful. Written at the top of the page, it tells a reader at once whether this is the right page.

The test also works in the other direction. When the owners of a section cannot say which question it answers, nobody opens that section, and nobody updates it when the platform changes. Readers stop trusting such a section long before anybody deletes it.

![the nine blocks, each with its question and governance accented](../../img/article/integration-governance/02-architecture-blocks/diagram-1-nine-blocks.png)

## Four blocks set the rules every integration follows

The first block is strategy and principles. Principles are the short list of rules that hold for every integration, such as asynchronous by default or no business logic in the integration layer. Strategy is the direction behind them: which platform the estate is moving to, what will be retired, and in what order.

The second block is a classification vocabulary. It names the integration style, the topology and the interaction mode, so that two architects describe the same case in the same words. For `INT.001`, the stock availability check, that means application integration from the cloud to on premises (`C2O`), synchronous because the customer waits.

The third block is standards: protocols, payload formats, specification languages such as [OpenAPI](https://spec.openapis.org/oas/latest.html) and [AsyncAPI](https://www.asyncapi.com/docs/reference/specification/latest), naming, versioning and deprecation. The fourth is security: how one service proves its identity to another, which policies the API gateway enforces, and which interfaces may be reached from outside at all.

## Three blocks carry the rules into designs, technology and data

Reusable designs come in two levels. A blueprint is technology neutral and describes the shape of a solution for a given style and topology, and an implementation pattern says how that blueprint is built on one specific integration platform. A pattern catalog in the sense of Enterprise Integration Patterns sits next to both, as a shared language for the small parts. [Part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/) shows how a project gets from a requirement to one blueprint and one pattern.

The technology mapping block says which product or platform carries each style today. It looks like a small detail until the estate changes a vendor. With the mapping in one place, that change edits one table. Without it, the platform name is spread across every design page, and the change edits all of them.

The data block covers business objects, their data models and the system of record for each. Some estates also keep a canonical model here, though that is a choice and not a requirement. The order, `DO.01`, travels to two receivers in the running example, and this block says what an order contains and which system has the final word on it.

## The last two blocks cover failure and authority

Non-functional requirements describe what happens when things go wrong or slow down: error handling, retries, idempotency, timeouts, logging, monitoring, tracing and performance targets. We keep them in architecture because every interface needs them and no project should choose them alone. A retry rule invented per project is how the same order reaches billing twice.

The ninth block is governance and the operating model. It sets the rules for the catalog and for decision records, meaning what must be recorded, by whom and when, without holding the records themselves. It also covers the intake of new integrations, design review, roles, a competence centre if there is one, a RACI and the checks that show whether any of it is followed. It answers who decides, who approves, and how new work enters the system.

## The unwritten pieces are about people, not technology

When we compare integration documentation across estates, the same pieces are missing. Principles and protocol lists are almost always there, but strategy and the roadmap are not. The operating model is often reduced to one principle that says a governance body and a RACI are needed, with no page that says who they are. There is rarely a written intake process for new integrations, and rarely an API lifecycle or versioning policy.

The pattern has a simple cause. Architects write what they know and what they control: protocols, patterns and security policies. The missing pieces require somebody to state who has authority, who must be asked and who may say no. That needs agreement from managers and budget owners, and writing it down turns an informal habit into a commitment that somebody can be held to.

## Each missing piece has a cost, and somebody else pays it

Without a written strategy, every principle looks equally important and platform choices are made one project at a time. The integration team cannot refuse a request that goes against the direction, because the direction exists only in a slide from two years ago. The platform then drifts toward whatever the largest project needed, and the teams that come later inherit that drift.

A missing intake process makes integrations arrive as surprises. A project finds out late that it needs an interface and brings it to the integration team with a fixed date, and nobody checks the catalog first. The integration team pays in rushed work, and the estate pays later in duplicates and in exceptions approved under time pressure.

The missing versioning policy shows at the first breaking change, which is then negotiated in a call. Take `orders.order-created.v1`, which feeds `INT.002` to the ERP system and `INT.003` to billing. Billing needs a field in a different structure, so a `v2` appears, and nothing says how long `v1` must run or who tells the ERP team. Both versions then run with no end date, and the platform team pays to operate two channels that carry the same data.

Without an operating model, design review happens when somebody remembers to ask for it. Exceptions are approved in meetings and leave no record, which is one of the symptoms from part 1. When an incident crosses two teams, the first hour goes to finding out who is responsible. The people on call pay for that hour, and so do the users who are waiting.

## An agent can follow only the blocks that are written

The architecture pages have a second reader as well. An AI agent that assists the integration team can read them as its instructions and apply each written rule the same way on every request.

Where a block is missing, a person asks around, as the team at the start of this part did. An agent tends to fill the gap with a plausible guess and states it with the same confidence as a written rule. Asked to plan a `v2` of `orders.order-created.v1`, it finds no versioning policy, so the end date it proposes for `v1`, and whether it tells the ERP team, are its own invention.

The tempting fix is to write the missing rule into the agent's own instructions. Then the rule exists for one reader only: no owner approved it, and the people who plan the same `v2` never see it. The rule belongs on the page that people read, and the agent's instructions point to that page.

An agent can also find the gaps. It can walk the nine questions, look for the page that answers each one, and report intake and versioning as "not written" after every change to the wiki. It can even draft a missing page, but each of these pages says who has authority, and only the people who hold that authority can approve it.

## Where to start when the blocks are scattered

Write the nine questions on one page and, next to each, link the page that answers it or write "not written". Most teams find the technical parts covered but spread over several places, and the parts about people empty. We would start with intake, because it is the smallest of the missing parts: half a page that says how a request for a new integration arrives, who checks the catalog first, and who decides the design. Then add three sentences on versioning: when a new version is required, how long the old one keeps running and who tells its consumers.

This part names the blocks and what their absence costs. It does not tell you how to write a strategy or design an operating model, because those depend on the size and the politics of the organisation more than on integration. An optional later part may look at them in more depth. Part 3 takes one requirement from the running example through the classification and design blocks to two identifiers, a blueprint and an implementation pattern.
