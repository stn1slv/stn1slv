---
title: "Integration governance, end to end (3/8): from a requirement to two identifiers"
description: "Six questions, asked in a fixed order, turn an integration requirement into one design that is recorded as a blueprint ID and an implementation pattern ID. Why asynchronous is the default, what the last letter of the ID declares, and what to do when no blueprint fits."
seo-title: "Integration Blueprints and Patterns: Selecting a Design"
seo-description: "Six questions in a fixed order turn a requirement into a blueprint ID and an implementation pattern ID. Part 3 of a series for integration architects."
published-at: https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/
author: Stanislav Deviatov
date: Nov-2026
language: en
---

# Integration governance, end to end (3/8): from a requirement to two identifiers

The web shop must know whether an item is in stock before the customer can confirm the order. Give that requirement to two integration architects separately, and you often get two designs: a direct call in one, a queue in the other, each with its own security setup. Both designs work, and a reviewer has no basis for comparing them.

In design selection we take that freedom away on purpose. The architect answers six questions, always in the same sequence, and each question works only on what the previous ones left open. After the sixth question nothing is left to choose about the design. Mappings and error handling come later, in the specification. The result goes on the interface as two identifiers: a blueprint ID and an implementation pattern ID.

As in every part, the running example comes from [part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/): a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## The selection runs through six questions, always in the same sequence

The early questions are about the business case and the late ones about technology. A platform chosen first tends to shape every answer after it, and the order exists to stop that. The six steps are:

- Integration style and use case pattern: the type of exchange
- Endpoint capability, once for the sender and once for the receiver
- Topology: where both ends are hosted, and which one starts
- Mode: synchronous or asynchronous
- Blueprint: the technology-neutral design for that combination
- Implementation pattern: how the blueprint is built on the platform in use

![six steps that end in the two identifiers of INT.001](../../img/article/integration-governance/03-two-identifiers/diagram-1-selection-steps.png)

For `INT.001`, the stock check, the first answer comes quickly. A single transaction goes from one application to another as it occurs, so the style is application integration (`APP`) and the use case pattern is application to application (`A2A`). If bulk data were copied every night for reporting, the style would be data integration, and every later step would look different.

## An endpoint's capability fixes only its own connection

The second question is asked twice, once for each end. An endpoint can use HTTP APIs as caller or provider, it can publish to or consume from the event broker, or it can do neither and understand only files or an older protocol. In `INT.001` the web shop calls an API and the ERP system exposes one, so both edge connections are API calls.

The answer is easy to over-read. It fixes how the platform connects to each endpoint and says nothing about what happens between the platform's own layers. A flow can travel over an event channel inside the platform even when neither endpoint knows the event broker exists. The conclusion "nobody speaks events, so no events" produces synchronous chains that the business case never asked for.

## Topology records where both ends sit

The third question records where each end is hosted and which side starts the exchange. With three hosting zones, cloud, on premises and edge site, there are nine directed pairs. Direction counts, because a flow from the cloud into the data centre crosses the network boundary the other way from a flow out of it, with different firewall rules. `INT.001` starts in the cloud and ends on premises, so its topology is `C2O`.

![nine zone pairs: INT.001 and INT.002 in C2O, INT.003 in C2C](../../img/article/integration-governance/03-two-identifiers/diagram-3-topologies.png)

Not every pair is open for new designs. An estate usually marks some pairs as not relevant, because nothing should flow that way, and others as under evaluation. A design that lands on one of those goes to the architecture team, which decides each such case separately instead of letting a project settle it.

## Asynchronous is the default, and an acknowledgement does not change that

The fourth question chooses the mode, and the default is asynchronous. Synchronous is justified only when the caller cannot continue until it has the business answer. In `INT.001` the customer is looking at the basket while the web shop asks for stock, so the call is synchronous for a reason that sits in the business case.

The usual mistake is to make a flow synchronous because the sender wants some response. An HTTP 202 Accepted says that the request was accepted for processing, not that processing has finished or will succeed. A sender that needs only that acknowledgement is asynchronous, whatever protocol runs on the wire.

## A blueprint is looked up, not drawn per project

The fifth question combines the topology with the use case pattern and looks the result up in the blueprint library. A blueprint describes the accepted design for one such combination: where the two ends sit, how traffic crosses between the zones, and which stateless work happens on the way. It names no product, so the same design holds whichever platform runs in the middle.

Each network path has its own blueprint. Once the topology and the use case pattern are known, the blueprint follows, and the architect picks it from the library instead of designing one. Two teams or two vendors with the same requirement land on the same page, and a reviewer can hold their designs side by side. This is also where governance speeds delivery up: the project spends its time answering the questions instead of drawing a new design, and the reviewer compares the result with a page they already know.

The page for `C2O.APP.A2A.S01` shows what such an entry holds. The platform shown on it is not part of the blueprint: the page reads it from the technology mapping block of [part 2](https://www.linkedin.com/pulse/integration-governance-end-28-what-architecture-made-deviatov-vnnaf), so the ID and the design stay valid when the product changes.

![blueprint C2O.APP.A2A.S01: criteria, endpoints and the platform path](../../img/article/integration-governance/03-two-identifiers/artefact-1-blueprint-C2O.APP.A2A.S01.png)

A good blueprint also states when not to use it. The application-to-application blueprint for `C2O` lists three such cases. If the two systems share a native connector that needs no transformation, they connect directly. If the sender does not wait for an answer, the event-based blueprint applies, and if large batches move, data integration does. A reader who opened the wrong page is sent to the right one.

## The last letter of the identifier declares the debt

The blueprint ID reads `<topology>.<style>.<use case>.<class><NN>`. For `INT.001` that gives `C2O.APP.A2A.S01`: cloud to on premises, application integration, application to application, Standard, first variant. The two digits separate variants of the same combination, such as a mediated path and a native one.

![the four segments of C2O.APP.A2A.S01 and their questions](../../img/article/integration-governance/03-two-identifiers/diagram-2-blueprint-id.png)

The class letter carries a governance decision. Standard (`S`) means no debt. Limited (`L`) means approved but bound in scope, for example to one business unit or one period. Exception (`E`) means debt, accepted together with a committed plan to remove it. The letter is set when the design is chosen, so the debt is declared on the day it is taken on, not found during the next migration.

Because every interface records its blueprint ID, the debt can be counted. A search for interfaces with an `E` in the blueprint or pattern ID lists every exception in the estate, and nobody has to read a design to find one.

## The platform appears only in the implementation pattern

The sixth question chooses how the blueprint is built on the platform in use. The ID reads `<platform>.<mode>.<class><NN>`, and in this series `PLAT` stands for whichever platform that is. The mode was fixed at step four, so only half the library is still open. The remaining entries differ by trigger, an API call, an event or a timer, and by whether the flow orchestrates several systems.

`INT.001` needs no orchestration. The web shop asks, the ERP system answers, and the platform maps one structure to the other in between. The pattern is `PLAT.SYNC.S02`, a pass-through with structural mapping.

The pattern is the level that binds. It states how the layers authenticate to each other, which layer callers outside the platform may reach, which timeouts and circuit breakers a synchronous call uses, and which retry and dead-letter channels an asynchronous one uses. A blueprint leaves those out on purpose, because they depend on the platform. So when the platform is replaced, every blueprint ID in the catalog stays valid and only the implementation patterns are rewritten. The list of pattern IDs in use is the scope of the migration.

The page below shows `PLAT.SYNC.S02` on a different platform from the blueprint example, on purpose: one blueprint can be built on more than one platform. The platform segment of the ID then takes that platform's name, because this is the level where a platform belongs.

![pattern PLAT.SYNC.S02: a channel layer and an adapter, no orchestration](../../img/article/integration-governance/03-two-identifiers/artefact-2-pattern-CAMEL.SYNC.S02.png)

## The order event shows why the mode is checked twice

`INT.002` sends the confirmed order from the web shop to the ERP system. Both ends speak HTTP, the topology is again `C2O`, and at step one the exchange looks like application to application. Step four disagrees. The web shop does not wait for the ERP system to book the order. It needs only to know that the order was accepted, and that is an HTTP 202.

So the selection checks the blueprint from step five against the mode. Every application-to-application blueprint in the library is synchronous, and each one sends flows that do not wait to the event-based blueprint. In this vocabulary, an asynchronous flow is event-based integration, even when both ends use HTTP. We go back to step one. The style becomes cross-pattern integration (`XP`), the name for a flow that an API call starts and event delivery completes. The use case pattern becomes `EBI`, and the blueprint is `C2O.XP.EBI.S01`.

Step two pays off here as well. Neither the web shop nor the ERP system uses the event broker, yet the order travels between the platform's layers on the event channel `orders.order-created.v1`. The pattern is `PLAT.ASYNC.S01`: the web shop calls an API, and delivery runs over the event channel, with a retry and a dead-letter channel for each receiver.

`INT.003` carries the same order to billing, which runs in the cloud. Its topology is `C2C`, its blueprint `C2C.XP.EBI.S01`, and its pattern the same `PLAT.ASYNC.S01`. One event with two receivers gives two pairs of identifiers, and [part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/) explains why it also gives two interfaces.

## A missing combination means there is no blueprint yet

Sooner or later a requirement lands on a combination the library does not cover, for example a batch exchange of whole files when no file-based blueprint has been written. The vocabulary may already reserve a code for it, but nobody has designed anything behind the code.

Two reactions are tempting, and both do damage. One is to improvise a design inside the project. The other is to take the nearest blueprint, written for a different case, and stretch it to fit. Either way the interface carries an ID that does not describe it, and the catalog starts to say things that are not true. The case goes to the architecture team instead, which writes a new blueprint or records a decision on why this case is different.

## The stop rule matters more when an agent selects the design

The six questions have a second reader. An AI agent can run them as a procedure. Given the stock check requirement, it can answer each question from the requirement and the system pages, and propose `C2O.APP.A2A.S01` and `PLAT.SYNC.S02` for `INT.001`, citing the sentence or the page behind every answer.

The architect checks six short answers instead of working them out, and approves the classification. Here both IDs carry an `S`, so no debt is involved. With an `L` or an `E` in a proposed ID, the same approval would accept debt, which is a decision for a person.

The rule for a missing combination matters more for an agent than for a person. An agent asked for a design tends to produce one, and a stretched blueprint looks as finished as a correct one. A reserved code with no blueprint page behind it is not an entry, so the agent hands the case to the architecture team. The ID grammar gives the reviewer a check: the topology, style and use case in a proposed ID must match the answers, and a stretched blueprint fails that comparison.

## Where to start with design selection

You do not need a full library to begin. Take the last five interfaces your teams built, answer the six questions for each one, and write the answers down. Where two interfaces with the same answers were built differently, you have found the first blueprint to write, and the better of the two designs is its draft. Give it an ID, a class letter and the cases where it does not apply.

This part covers how a design is selected. The two pages above are examples, not a complete template, and the part gives no figures on how many interfaces sit in each class. [Part 4](https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/) takes the word "stateless" from the blueprint and draws the line it implies: where the integration layer ends and business logic begins.
