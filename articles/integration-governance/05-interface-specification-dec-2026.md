---
title: "Integration governance, end to end (5/8): the interface specification"
description: "An interface is one data object sent from one sender to one receiver. That identity makes reuse checkable, and the specification built on it is the reference the implementation is checked against."
seo-title: "Integration Interface Specification: Identity and Contents"
seo-description: "Why one order sent to two systems is two interfaces, what an interface specification holds, and why it lives outside the code. Part 5 of a series."
published-at: https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Integration governance, end to end (5/8): the interface specification

[Part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/) made a claim that sounded like bookkeeping: sending one order to two systems is two interfaces, not one. In the running example, the web shop sends each confirmed order once, and both the ERP system and billing receive it. Most teams would document that as one integration, because one order leaves the web shop and one team built the flow.

We count it as two, and the reason carries the rest of this part. [Part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/) and [part 4](https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/) decided how an integration may be built. This part fixes what exactly is being built, in a form that people agree on before the code exists and that the code is later checked against.

As in every part, the running example comes from part 1: a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## An interface is one data object between one sender and one receiver

The definition we use is narrow on purpose. An interface is the exchange of exactly one data object from exactly one sender system to exactly one receiver system, and for a request with an answer the sender is the system that starts it. That triple of sender, receiver and data object is the identity of the interface. Protocol, application and event channel are not part of it, because they describe how the exchange is realised, not what it is.

Applied to the running example, the triples are easy to read. `INT.001` is the web shop `SYS.01` asking the ERP system `SYS.02` for stock availability `DO.02`. `INT.002` is the web shop sending the order `DO.01` to the ERP system. `INT.003` is the web shop sending the same order to billing `SYS.03`. The second and third triples share a sender and a data object, but the receiver differs, so they are two interfaces.

![the three interfaces as sender, data object and receiver, with INT.002 and INT.003 sharing the order and differing only in the receiver](../../img/article/integration-governance/05-interface-specification/diagram-1-identity-triple.png)

The split is not a formality. The ERP system and billing have different owners, different data models and different release calendars. The mapping from the order to the ERP format has nothing in common with the mapping to the billing format, and the two receivers fail in different ways. When billing is replaced in a few years, `INT.003` is retired and `INT.002` keeps running untouched. A single "order integration" page would have to hold two owners, two mappings and two retirement dates.

## The triple turns reuse into a lookup

Part 1 opened with a team asking whether an integration to billing already exists. With the triple as the identity, that question has a mechanical answer. Look for an interface with the same sender, the same receiver and the same data object. If one exists, the work is a change to it. If none exists, the work is a new interface, and the search for something similar can start from any one of the three.

A partial match is useful too. An interface with the same sender and data object and a different receiver means the channel application exists already, and the receiver adapter is the new work. One with the same data object and receiver and a new sender means the receiver adapter exists, and the channel application is new.

An interface between the same pair of systems means connectivity, credentials and network paths are solved. The triple does not answer every reuse question, but it turns a conversation into a query.

Two interfaces with the same triple should be rare. When an interface evolves, we change the existing one. A second interface with the same triple is justified only when both must run side by side for a while, for example an old synchronous variant and its asynchronous replacement during a migration. Then the name carries a short qualifier, and the older one carries a retirement date.

## A specification holds what two teams must agree on

Each interface gets one specification page, named by its ID. The page is written for the owners who have to agree on it and for the engineer who will build it. Its sections follow the questions those people ask, roughly in this order:

- Business context, status and the owner of the interface
- Sender and receiver, with the endpoint or event channel each side uses
- Integration characteristics: mode, expected volume and timing
- Mapping and the data model on each side
- Error and exception handling, per status code
- The design across the layers: blueprint and pattern IDs, one owner for each piece of work

Three smaller sections close the page: references to external contracts, open questions with an owner each, and a version history. Open questions belong on the page because a specification is approved with known gaps more often than without them. Writing the gaps down stops the build from filling them silently.

![the sections of a specification page from business context to version history, with error handling per status code highlighted](../../img/article/integration-governance/05-interface-specification/diagram-2-specification-anatomy.png)

Some details are missing on purpose. Hostnames belong on the system page, credentials in the secret store, and the description of the blueprint on the blueprint page. The specification links to the system and blueprint pages and never holds credentials. Copying them would break the first rule from part 1, one place for each detail, and the copy would be the first thing to go stale.

## Error handling is written per status code

Many specifications describe the happy path in detail and say "standard error handling" for everything else. That phrase is fine when "standard" points to a written guideline in the architecture. Such a guideline classifies errors as recoverable or not, maps each failure to the most specific status code and fixes one error format for every response, for example [Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457). Part 7 shows how those rules reach the build.

The specification then links to the guideline instead of copying it, and adds only what is specific to the interface: what each code means here, which layer retries and what the caller does next. Without a written guideline, "standard" means whatever each team assumes, and that is where incidents start.

For the stock check `INT.001`, where the customer waits, the codes fall into three groups. A `400`, `401` or `404` means the request cannot succeed as sent: the request is malformed, valid credentials are missing, or the product is unknown to the ERP system. The web shop does not repeat it until the cause is fixed.

A `503` or `504` points to a problem that may be temporary. On a synchronous call only one layer retries, and the specification says which. For `INT.001` it is the system adapter, with a bounded number of attempts. If the ERP system stays unavailable or slow, the web shop receives the `503` or `504` and does not repeat the call.

A `500` means the server hit an unexpected condition and could not fulfil the request. The web shop reports it with a correlation ID and does not retry.

For the stock check, the adapter's retry is safe because the call only reads, although each attempt adds load. For an interface that creates something, a `504` leaves the outcome unknown, and the specification must say how the receiver recognises a duplicate. A `409` there tells the caller that the record already exists.

For the asynchronous `INT.002`, the specification names the retry and dead-letter channels, the number of attempts and who reads the dead-letter channel. It also says how the ERP system recognises and rejects a duplicate order when a delivery is retried.

## The specification is agreed before the code and lives outside it

A specification is approved by people: the owner of the interface and the owners of the sender and the receiver. That approval happens before development starts, at the point where a wrong assumption is still cheap to fix. After that, the specification is the reference the implementation is checked against, in review and in acceptance.

The reference has to sit outside the code. Tests compare the code with expectations written by the same team, often in the same sprint and from the same understanding. If that understanding is wrong, the tests encode the error and pass. A green build then confirms only that the code and its tests share the same mistake. Only a reference agreed independently of the code can show that gap.

So the specification does not live in the application repository, and it is not generated from the code. When the implementation and the specification disagree, the owners decide which one is wrong, changes it, and records the change in the version history. Either outcome is acceptable. Silent drift between the two is not.

## Labels on the page follow a fixed form

Each specification page links to the catalog entries it depends on: the two systems, the data object, the blueprint, the pattern, the applications that implement it and, where they apply, the event channel and the decision record that binds it, such as `DR.004`. Nobody types those references as free text. They are labels in a fixed form, ideally set by the page template from fields the author fills in, so a system carries the same label on every page that mentions it.

The detail looks small, and [part 6](https://www.linkedin.com/pulse/integration-governance-end-68-catalog-graph-folder-stanislav-deviatov-pkrze/) depends on it. A free-text label drifts with the first typo, and a catalog built from free-text labels cannot answer a question reliably. Labels in a fixed form stay consistent, and they are what turns a set of pages into a graph.

## The specification is the reference an agent works from

The specification is written for people, and it has a second reader. An AI agent uses the same page for several tasks. The most obvious one is writing the component code and its tests. The others are analysis tasks in governance: checking an implementation against the page and reviewing a draft page before the owners approve it.

For coding, the source of the tests matters. When an agent writes the code and the tests from one reading of the request, the tests cannot show where that reading is wrong. Tests written from the approved specification can, because the owners agreed on it independently of the code.

The same independence makes the checks work. An agent can compare the `INT.002` implementation with the page and report that the code never moves a failed event to `orders.order-created.v1.erp.dlq`, although the error section names that channel. A test suite written from the code cannot find that gap.

An agent can also help write the page. It can search the catalog for the triple and its partial matches, draft the mapping from both contracts, and list what is missing, such as a status code with no caller action or an open question with no owner. The owners read and approve the page before any code exists, because only an approved specification is the reference.

## Where to start with specifications

Pick the next new interface and write its triple before anything else. Search the catalog, or the spreadsheet from part 1, for the same triple and for partial matches. Then write the specification page with the sections above, get the owners to approve it, and keep it open during code review. For the error section, link the error guideline, then start with the status codes the receiver already returns and write one line per code on what the caller does.

This part describes the shape of a specification, not how well specifications hold up across an estate. We have not measured how often an approved specification later matched its implementation, and numbers in this series appear only where a mechanism produces them. Part 6 takes the triples and labels from these pages and shows why the catalog they form is a graph, not a folder.
