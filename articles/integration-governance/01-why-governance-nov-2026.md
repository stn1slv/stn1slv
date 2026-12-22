---
title: "Integration governance, end to end (1/8): why we govern integration at all"
description: "Integration is where governance gets forced on us: many teams, many vendors, and failures that sit between systems nobody owns. Six symptoms of ungoverned integration, what governance actually is, and the lifecycle this series follows."
seo-title: "Integration Governance: Why It Matters and What It Covers"
seo-description: "Six symptoms of ungoverned integration, two rules that fix most of them, and a lifecycle from principles to operations. Part 1 of a series for integration architects."
published-at: https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/
author: Stanislav Deviatov
date: Nov-2026
language: en
---

# Integration governance, end to end (1/8): why we govern integration at all

A new web channel needs to send orders to billing, and somebody asks whether an integration for that already exists. In most estates the honest answer is that nobody knows. One person remembers a project from two years ago, another is sure the billing team built something of its own, and a third points to a wiki page last edited before the current billing system went live.

Usually there turn out to be two integrations, built by different teams to different rules, and neither fits the new case without rework. So the new channel gets a third one.

Nobody governs integration for its own sake. We do it because the estate stops working otherwise. This series walks through integration governance the way experienced integration architects practise it, from the first rules to operations and back, stage by stage. It is technology agnostic on purpose: the ideas hold whichever platform, broker or wiki you run, and where an example needs a standard, it uses an open one.

The series also treats AI agents as a second reader of governance. Where a team uses them, they can read the same rules and records as people and go through the same checks.

## Integration is where governance gets forced on us

Inside one application, disorder is one team's problem. That team owns the code, the backlog and the release, and it pays for its own shortcuts. Integration has none of that, because every interface sits between at least two systems, usually owned by two teams and often by two vendors, and their release calendars rarely line up.

So the failures sit between systems as well. A timeout in one layer, a mapping that drops a field, a retry that sends the same order twice: each is visible only to somebody who can see both ends, and in most organisations nobody owns the chain end to end. The integration team gets the incident because it is in the middle, not because it caused it.

That is why governance appears in integration earlier than anywhere else. The pressure comes from the number of parties who have to agree before anything can change, not from a taste for process.

## Six symptoms appear before anyone names the problem

Every project invents its own design. Without a shared set of designs, two teams solving the same problem produce two different answers, and both are defensible. Reviews turn into arguments from first principles, and nothing can be compared across teams or vendors.

We rebuild what we already own. If there is no reliable record of existing interfaces, the cheapest way to answer "do we have this?" is to build it again. The project that rebuilds does not pay for it. The bill arrives years later, when two integrations carrying the same data have to change together.

Documentation drifts silently. The same timeout is written on four pages, and a year later three of them are wrong. Nothing tells you which three, and nobody lied: the detail simply lived in too many places. An agent that reads such a wiki repeats whichever copy it finds first, with the same confidence as the correct one.

Nobody can say what a change touches. Without links between systems, data and interfaces, impact analysis means asking around. Changes slow down, and old integrations are never retired, because nobody can prove they are unused.

Technical debt is discovered, not declared. An exception approved in a meeting leaves no trace and turns up two years later during a migration, as a surprise with a deadline attached.

The question "who decided this?" has no answer. It arrives after an incident or from an audit, often when the people who made the decision have moved on. Reconstructing a rationale afterwards is guesswork.

None of these breaks a build or fires an alert. Each one is cheap to ignore on the day it happens, and the cost lands later on somebody else's project, which is exactly why it keeps happening.

## Governance is not a committee

The word puts people off, and with reason. Many engineers have met governance as a review board that approves designs it has not read. That is not what this series is about. Governance is also not a tool you can buy, and it is not a documentation project that ends with a large upload to the wiki.

What we mean is smaller and more concrete: the rules every integration follows, the reusable designs a project starts from, a record of what exists and who owns it, and the decisions that explain the exceptions. The four only work when they are connected to each other.

Two rules carry most of the weight. The first is one place for each detail. We forbid copy and paste in code, and the same rule applies to documentation: a timeout, an owner or an error mapping lives on exactly one page, and everything else links to it. The second is that everything links. An interface points to its sender, its receiver, the data object it carries and the design it follows. A decision points to whatever it changes. Every link can be followed in both directions, by a person, a script or an agent.

The direction of those links matters. Architecture constrains what may enter the catalog, and the catalog is the evidence that the constraint held. Most governance models draw the first arrow and leave out the second. Without it, governance stays a set of intentions.

![decisions constrain the architecture, the catalog shows whether they held](../../img/article/integration-governance/01-why-governance/diagram-2-three-pillars.png)

Both rules matter more once an agent reads the pages. A person who meets two different timeouts asks a colleague which one is current. An agent often cannot see that a second copy exists, so it does not ask.

Instructions written for agents follow the same rule. If they restate the rules, they are one more copy and drift like any other. If they point to the pages, they do not.

Agents can also make the two rules cheaper to keep. A script can check that every link resolves. Finding the same detail written in different words on two pages needs reading, which is tedious for people and a task an agent can repeat on every change. What we describe is governance that agents read and help maintain, not the governance of AI itself.

## The lifecycle this series follows

Integration governance follows the life of an integration. Each stage answers one question and leaves one artefact behind, and the parts follow the stages:

- Rules that every integration follows: principles, integration styles, topologies, standards and security ([part 2](https://www.linkedin.com/pulse/integration-governance-end-28-what-architecture-made-deviatov-vnnaf))
- Design selection: a technology-neutral blueprint, a platform-level implementation pattern, and a clear line between integration logic and business logic ([part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/) and [part 4](https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/))
- Specification: what exactly we are building, agreed by people before the code exists ([part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/))
- Catalog: what exists and who owns it, kept as a graph of systems, data objects, interfaces and applications ([part 6](https://www.linkedin.com/pulse/integration-governance-end-68-catalog-graph-folder-stanislav-deviatov-pkrze/))
- Build and run: the rules as gates in the pipeline, plus environments and incident levels ([part 7](https://www.linkedin.com/pulse/integration-governance-end-78-build-run-gates-stanislav-deviatov-ioy5e/))
- Decisions and feedback: decision records, root cause analyses and known issues that flow back into the rules when a rule does not fit or fails in production ([part 8](https://www.linkedin.com/pulse/integration-governance-end-88-decisions-feedback-loop-deviatov-svkwe/))

![the six stages as a loop, closed by decisions and feedback](../../img/article/integration-governance/01-why-governance/diagram-1-lifecycle-loop.png)

The last stage closes the loop. A rule that keeps failing in operations becomes a decision record, and the decision changes the rule. When that loop never closes, standards go stale while everyone still quotes them.

Two further parts are optional: one on keeping documentation true over time, and one on what usually stays unwritten, such as the operating model and the API lifecycle. Every part also looks at its stage from the second reader's side: what an agent can read there, and what it can help maintain.

## One example runs through the whole series

Governance in the abstract is easy to agree with and hard to apply, so every part uses the same small case. A web shop running in the cloud takes an order. Before it confirms the order, it checks stock availability in the ERP system, and the customer waits for that answer. Once the order is confirmed, an order-created event goes to the ERP system, which runs on premises, and to a billing system in the cloud.

That case already contains two topologies, both interaction modes, and one data object shared by two receivers. It is enough to show where each rule applies, and why sending one order to two systems is two interfaces, not one.

## Where to start when none of this exists

You do not need a platform or a programme to start. List the integrations you know and the owner of each, even in a spreadsheet. Write down five rules your teams already follow without saying so. Take one recent decision that people still argue about and record its context, the options and the reason for the choice. Then, before the next integration starts, ask whether it already exists. If nobody can answer within ten minutes, that is the first gap, and the rest of this series is about closing it.

This part describes symptoms and a shape, not a measured result. The numbers belong to later parts, where they can be tied to a specific mechanism. Part 2 opens the first stage: what integration architecture is made of, and which of its blocks most organisations leave unwritten.
