---
title: "Integration governance, end to end (4/8): where the integration layer ends"
description: "The integration layer bridges protocols, maps structures, validates against the contract and orchestrates calls. It does not calculate, apply business rules, correct data or keep business state. Where the line runs, what to do with a format mismatch, and the one narrow exception."
seo-title: "Integration Logic vs Business Logic: Where the Layer Ends"
seo-description: "What belongs in the integration layer, why the source must deliver final values, and how to record the split. Part 4 of a series for integration architects."
published-at: https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Integration governance, end to end (4/8): where the integration layer ends

The ERP system now wants the net amount and the tax for every order line, and the web shop sends only gross line totals. The request reaches the integration team as a small change to `INT.002`: compute the tax in `orch-orders` before the order goes on to the ERP system. It looks like one small expression in the flow, and billing in `INT.003` would then receive the same computed values.

That line is where the integration layer stops being an integration layer. [Part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/) ended with blueprints that describe stateless work between two systems. Here we draw the boundary around that work, and the tax request is on the wrong side of it.

As in every part, the running example comes from [part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/): a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## Integration logic moves and reshapes data without deciding anything about the business

The work that belongs in an integration component is technical. It bridges protocols, for example by receiving an HTTPS call on one side and writing a file to an SFTP server on the other. It maps the source structure to the target structure, and it formats values, such as a date written one way in the web shop and another way in the ERP system. Formatting changes how a value is written, never the value itself.

It validates every message against the contract, an [OpenAPI](https://spec.openapis.org/oas/latest.html) or [AsyncAPI](https://www.asyncapi.com/docs/reference/specification/latest) document, and rejects what does not fit. That check is structural: required fields, types, allowed formats. It also orchestrates, calling the systems that own a piece of logic in the right sequence and passing their answers on.

None of these steps decides anything about the business. A mapping can be wrong and break a tax field, but it does not create a second tax rule. The component also keeps no business state. Technical state, such as an access token or an idempotency key kept for a few hours, is part of reliable delivery and does not count.

![allowed work inside the integration layer, business logic outside](../../img/article/integration-governance/04-integration-layer-boundary/diagram-1-boundary.png)

## Business logic stays with the system that answers for it

Four kinds of work do not belong in the integration layer. Calculations come first: tax derived from a gross amount, a price per unit derived from a line total, any rounding. Conditional business rules follow, such as granting a discount above a certain order value. Correcting data that the source sent wrong is the third, and keeping business state, such as the status of an order, is the fourth.

The tax request shows why. If the integration layer computes tax, the same number comes from two places: a formula in a flow and the tax rules of the system that owns them. When the rules change, the two can differ by a cent. The owning system is right by definition, so the copy in the flow has to be found and fixed by a team that has neither the tax rules nor the test cases.

Rules also change when the business changes. A rule inside an integration component turns every change to that rule into a redeployment of an interface, owned by a team that did not make the decision. The integration team pays for a policy it does not control, and the business pays in waiting time.

## A format mismatch is integration work, however large it looks

Suppose the ERP system cannot take an API call for new orders and accepts them only as one file per order, in a fixed column layout, on an SFTP server. The web shop sends JSON over HTTPS. The two ends do not share a protocol or a format, and the first reaction is often to propose a new service to sit between them.

That reaction treats a technical gap as a business one. Bridging HTTPS to SFTP and turning JSON into a column layout is integration work and nothing more, and a stateless adapter does it. Its natural place is the system adapter layer: `adp-erp` receives the order and writes the file. Nothing else in the design moves.

A file at the ERP end changes one answer from part 3, the receiver's endpoint capability, but neither identifier. The flow still carries one order at a time, so `INT.002` keeps its blueprint `C2O.XP.EBI.S01` and its pattern `PLAT.ASYNC.S01`, and only the adapter changes. File-based integration is a separate use case pattern, meant for batches of whole files, and one file per order is not a batch.

## The source must deliver final values

The adapter works only when the source sends complete, final values. If the web shop sends gross, net and tax for every line, `adp-erp` maps and writes them. If it sends only gross amounts, no mapping can produce the rest without becoming a calculation.

So before anyone writes code, the source team confirms what it will send, which is cheaper than finding out at the first failed test. If something is missing, the source system closes the gap. For the tax request, that means the web shop or a tax service computes the values, and the integration layer carries them to both receivers.

## A dedicated service is for real business logic only

Sometimes no existing system can own the logic. The web shop may not be able to compute tax for every market, and the ERP system may compute it too late in the process. Then the business needs a dedicated service that sits outside the integration layer, with its own owner, its own tests and its own release cycle.

From then on, `orch-orders` has one job here: it calls the tax service, receives the values and passes them on with the order. It does not check the values against business rules, round them or fall back to its own formula when the service is slow. If that call is needed, the flow orchestrates a second system. The architect then checks whether the implementation pattern still fits, and the call goes through an adapter like any other system.

![the file case: adp-erp writes the file, a tax service owns the calculation](../../img/article/integration-governance/04-integration-layer-boundary/diagram-2-adapter-and-service.png)

There are two ways to get this wrong, and they point in opposite directions. One puts business logic into the integration layer because it is already there. The other builds a new service for what is only a format change, and the organisation then owns one more system with nothing in it but mapping.

## The split is recorded where change requests will find it

A boundary that nobody wrote down lasts until the next change request. We write it into each interface specification, with one owner for each piece of work. In the simple case it reads: the web shop computes tax, `orch-orders` routes the order, and in the file case `adp-erp` writes the file. When somebody asks a year later to "just add the tax in the flow", the answer is already on the page.

The rule is a principle on the architecture pages, and the decision behind it sits in a decision record. `DR.004` "No business logic in the integration layer" binds the orchestration layer of `INT.002` and `INT.003`. Both interfaces link to it, and it links back to both, so a reviewer who opens either side finds the other. [Part 8](https://www.linkedin.com/pulse/integration-governance-end-88-decisions-feedback-loop-deviatov-svkwe/) covers what such a record holds and how it binds the objects it governs.

## One narrow exception is allowed for a limited time

We allow one exception, and only when nothing else is possible. A trivial check may run in the integration layer while no owning system can make it. Suppose the web shop does not yet reject a requested delivery date in the past, and the ERP system accepts it without an error. A plain date comparison in `orch-orders` can stop those orders until the web shop release that adds the check goes live. Those orders reach neither receiver. Each one is logged as a business rejection, which has its own alert, so the web shop team can correct it. A router that sends those orders to a separate channel would still be an exception, because its condition is the same business rule.

Three conditions apply. The check is recorded in a decision record, the system that will take it over is named, and the check is removed when that system is ready. The exception never extends to calculations, however small they look, because rounding one line is still a calculation.

## The boundary is what an agent reviewer cites

Give the tax request from the start of this part to an AI agent, and it tends to compute the tax in `orch-orders` if nothing stops it. Arithmetic in a flow is the shortest way to a passing test. For this second reader the rule is one link away. The `INT.002` page links to `DR.004`, so the agent can see that the shortcut is not allowed before it writes anything.

Review works from the other side. Suppose somebody else's change to `orch-orders` for `INT.003` derives a price per unit from the line total. An agent reviewer can flag the expression, cite `DR.004` and ask which source should send the value. Whether the web shop or a dedicated service computes it stays a question for the owners.

An agent can also list every documented exception with the system named to take it over, so the owners can check whether that release has shipped.

## Where to start with the boundary

Open the flows and mappings of your three busiest interfaces and look for arithmetic on amounts and for conditions on business values. Each finding is a question for the owner of the source system, not a defect for the integration team to fix. For one of those interfaces, write down who owns each piece of work and link the page to the rule it follows, or write the rule down first if it is not written yet.

This part draws the line for business logic only, not for security, error handling or retries, which the implementation patterns and the specification carry. [Part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/) opens the document where the split is recorded: the interface specification, agreed by people before the code exists.
