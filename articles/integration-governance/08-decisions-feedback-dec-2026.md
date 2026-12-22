---
title: "Integration governance, end to end (8/8): decisions and the feedback loop"
description: "A decision record answers who decided this and on what basis, but only if it links to what it binds. When a record is needed, what it holds, drafts versus approved records, exceptions as declared debt, and how root cause analyses and known issues flow back into the rules."
seo-title: "Architecture Decision Records and Integration Feedback"
seo-description: "When integration needs a decision record, what it holds, and how incidents and known issues change the rules, with figures from one decision log. Part 8."
published-at: https://www.linkedin.com/pulse/integration-governance-end-88-decisions-feedback-loop-deviatov-svkwe/
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Integration governance, end to end (8/8): decisions and the feedback loop

A year after go-live, a developer proposes to calculate a delivery fee in `orch-orders`. The web shop does not send the fee, and the billing team needs it by Friday. The reviewer answers that the integration layer holds no business logic, and the developer asks who decided that, and why.

If the answer is a name and a meeting nobody wrote down, the rule loses that argument the first time it costs somebody a sprint. [Part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/) listed this as the last symptom: the question "who decided this?" has no answer. This part is about the record that answers it, and about the loop that brings lessons from operations back into the rules.

As in every part, the running example comes from part 1: a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## A decision record is for what the rules do not settle

Most design choices need no record. An interface that follows blueprint `C2O.XP.EBI.S01` and pattern `PLAT.ASYNC.S01` already has its reasons on those two pages, and writing them again would break the rule of one place for each detail.

We write a decision record, an architecture decision record in the usual term, for three cases. The rules do not cover the case. The trade-off is one that people will question later. Or a project needs an exception to a standard.

The test is cheap. Imagine the architect who joins in two years and reads the design. If the design follows the rules, that person needs nothing more. If it departs from them, or goes where they are silent, that person needs the record, or they will undo the choice because it looks like a mistake.

## A record keeps the options it rejected

A record states the context that forced the decision, the options with the rejected ones included, and the decision itself in one sentence. Then come the rationale, the consequences, the status, and who approved it and when. The rejected options do the most work over time. They stop the same debate from starting again with each new team.

`DR.004` "No business logic in the integration layer" is the record behind the reviewer's answer. Its context is a series of requests to calculate values in the orchestration layer because a source system could not deliver them. The options were to calculate in the integration layer, to change the source, or to build a dedicated service. The decision is a stateless integration layer with no business logic, where the source delivers final values. The consequences name who pays: a source team has to change, real business logic gets its own service, and any exception is temporary, documented and never a calculation, as [part 4](https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/) described.

## The link to what a record binds is optional and decisive

A record links to the objects it binds: systems, interfaces, implementation patterns. `DR.004` binds the orchestration layer of `INT.002` and `INT.003`, so both interface pages point to it, and the record points back to them. The record also links to the rule it explains, the integration layer boundary from part 4.

![DR.004 and its links to INT.002, INT.003 and the boundary rule](../../img/article/integration-governance/08-decisions-feedback/diagram-1-record-anatomy.png)

That link is optional by design. Some decisions bind the whole estate, and a list of every interface would be noise. It is still the only link that answers the two questions people bring. From an interface, it answers who decided this and on what basis. From the record, it answers what must change if the decision is revised. Without it, revising a decision means asking around again, which is the problem the catalog was meant to remove.

One estate we worked with shows how easily that link is skipped. Its decision log held a little over a dozen records. About seven in ten had moved past draft, and half of all records were approved.

All but one of the approved records named who approved them. Of the records past draft, only half linked to anything they bind. The approver field was almost always filled in, and the link that makes a revision traceable was there half the time.

## Drafts are proposals, not decisions

Status separates a proposal from a decision. A draft is somebody's proposal. A record in review waits for the people who must agree to it. An approved record binds. We keep a superseded record in the log with a link to the record that replaced it, because its reasoning still explains the designs built while it held.

Two habits erode that line. A team builds to a draft because the meeting went well, and the draft is never approved because the code already exists. Or a record stays in draft for a year and becomes a decision nobody owns. In the same estate, one decision lived outside the log altogether: a page under a naming rule, titled as a decision, with diagrams but no status, no approver and no written rationale. A search of the log would never find it.

## An exception is debt with an owner and a date

The classification from [part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/) meets the decision log here. A design classified `E` is approved debt, so it needs a record with a remediation: what will replace it, who owns the change and by when. The interface carries the `E` in its blueprint or pattern ID and links to the record. A search for an `E` in blueprint or pattern IDs then lists the debt the estate has declared, each item with an owner.

That is the difference between declared and discovered debt. Two years later, the migration project finds a list with names and dates, not a surprise with a deadline attached. We treat an `E` without a remediation as a shortcut with a label on it, and send it back at review.

## Operations feeds the decision log

Root cause analyses and known issues are inputs to the log. Most incidents end with a fix in one application, and the known issue records it for the next person on call. Some end with a lesson about the rule itself. When the same rule fails twice, a fix in one application is not enough: the failure becomes a decision record, and the decision changes the rule.

Suppose the retry consumer for `orders.order-created.v1.erp.retry` runs twice in parallel after a slow night, for the second time in a month. The ERP system rejects the second copy of each order as a duplicate, as the specification from [part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/) requires, but the rejections fill the dead-letter channel and the first copies are booked late. The root cause analysis finds a gap in the rule, not a bug in `adp-erp`: [part 7](https://www.linkedin.com/pulse/integration-governance-end-78-build-run-gates-stanislav-deviatov-ioy5e/) named one consumer at a time as the condition for ordering, but nothing required it. A decision record settles that retry runs must never overlap, and the error handling rule from part 7 changes to require it. The catalog then lists every adapter with a retry channel, which is the list to check against the new rule.

![from incident to decision record, rule change and compliance check](../../img/article/integration-governance/08-decisions-feedback/diagram-2-feedback-loop.png)

In the estate above, this arrow was the one missing. There were a handful of known issue and root cause pages, and most of them contained lessons or recommendations. None linked to a decision record, and no decision record linked back. About one guideline page in four pointed to a decision record, so rules and decisions were linked in places. The link from operations to decisions did not exist.

## Agents draft the records, people decide

The decision log has a second reader. Asked to add the delivery fee in `orch-orders`, an AI agent can follow the link from the `INT.003` page to `DR.004`. The record gives it the rejected option and the two allowed ones: a change in the source or a dedicated service. This works only where records link to what they bind.

An agent can also draft the root cause analysis for the overlapping retry runs from the logs and search the known issues for the same cause, so the draft exists the next day.

The rules for agents go into the same log. `DR.011` "Agents draft, people approve" rejected two options: agents that edit any page, and agents that only read. It states which pages an agent may change, which it may only propose edits to, how its edits are marked and who approves them.

When agents draft, the risk moves to approval, which can become the review board from part 1 that signs what it has not read. Three habits reduce it. Each approval covers one record or page, so it can be read in full. People check in full a sample of the edits `DR.011` lets an agent make alone. Every proposal cites the rule or record it relies on, and a person decides what each record changes.

## The loop closes back at the rules

Decisions constrain the architecture. The architecture permits what enters the catalog, and the catalog shows whether the constraint held. Operations shows where it did not, and that evidence goes back into the decision log and from there into the rules of [part 2](https://www.linkedin.com/pulse/integration-governance-end-28-what-architecture-made-deviatov-vnnaf). Each stage of this series leaves an artefact, and the last stage hands one back to the first.

When the last arrow is missing, the rules keep their wording while the estate drifts away from them. Nobody can then tell whether the rule or the estate is wrong. The decision log, with its links in both directions, is where that question gets an answer with a date and a name on it.

## Where to start with a decision log

Open the log with a template that has the fields above and a status. Record the decision people argue about most, and link it to two interfaces it binds. Add one field to the known issue template for the rule affected, with a link. Once a quarter, read the drafts older than three months and the `E` designs without a remediation, and either approve, reject or reassign each one.

The figures here come from one estate at one point in time, and the numbers are small, so they show a pattern in that estate, not a rate for others. A link count also says nothing about whether the decisions were right. This is the last of the core parts. Two optional parts may follow: one on keeping documentation true as the estate changes, and one on what usually stays unwritten, such as the operating model and the API lifecycle.
