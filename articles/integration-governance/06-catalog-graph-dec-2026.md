---
title: "Integration governance, end to end (6/8): the catalog is a graph, not a folder"
description: "A catalog that is a folder of pages can list what exists. A catalog that is a graph of linked entities can say what a change touches, what can be reused and what can be retired, with rounded figures from one integration estate."
seo-title: "Integration Catalog as a Graph: Impact, Reuse and Retirement"
seo-description: "The entities and links of an integration catalog, three questions the graph answers, and reports that check the catalog. Part 6 of a series for architects."
published-at: https://www.linkedin.com/pulse/integration-governance-end-68-catalog-graph-folder-stanislav-deviatov-pkrze/
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Integration governance, end to end (6/8): the catalog is a graph, not a folder

Ask a team what a change to the order data object touches, and the usual answer is a meeting. Somebody opens the folder of integration pages and searches for "order". The search returns every page that mentions the word, misses the pages that call it a sales document, and says nothing about the applications behind them.

The folder is not the problem. Most catalogs start as one, and the pages in it are often good. The problem is that a folder only lists pages, and the questions people bring to a catalog are about connections. [Part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/) gave each interface an identity and a specification. This part connects those specifications to everything around them.

As in every part, the running example comes from [part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/): a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## A folder lists pages, a graph connects entities

A graph catalog has a small, fixed set of entity types: systems, data objects, interfaces, applications and event channels. Interfaces link to the blueprints and patterns they follow, and to the decision records that bind them. Each entity gets exactly one page, named by its ID. A detail lives on the page of the entity it belongs to and nowhere else, which is the first rule from part 1 applied to the catalog.

The ID is the index. `SYS.02` written in a decision record, a specification or an incident report is a working reference to the ERP system page, not a word somebody has to search for. Every link can be followed in both directions: the interface names its applications, and each application page names the interfaces it serves.

The links are labels in a fixed form, as part 5 described, so they come out the same way on every page. That consistency is what lets a script or an AI agent walk the graph without guessing.

## Some edges are mandatory, others appear only when they apply

Every interface has six mandatory edges: its sender, its receiver, its data object, its blueprint, its pattern and the applications that implement it. The first three are its identity. The other three record how it was realised. An interface page with one of those six missing is incomplete, and a report can say so without anybody reading it.

Two edges are optional by design. An event channel appears only when the interface is asynchronous, so `INT.002` and `INT.003` link to `orders.order-created.v1` and the synchronous stock check `INT.001` links to none. A decision record appears only when one binds the interface. `DR.004`, "No business logic in the integration layer", binds the orchestration layer of `INT.002` and `INT.003`, so both interfaces link to it and it links back to both.

![INT.002 and its links: identity on the left, realisation on the right](../../img/article/integration-governance/06-catalog-graph/diagram-1-catalog-graph.png)

The applications in the running example follow three layers: channel, orchestration and system adapter. `INT.001` passes through the channel layer `ch-webshop` and the system adapter `adp-erp`, with no orchestration because the pattern is a pass-through. `INT.002` runs through `ch-webshop`, `orch-orders` and `adp-erp`. `INT.003` runs through `ch-webshop`, `orch-orders` and `adp-billing`.

## What a change touches can be asked from any node

Impact analysis becomes a walk from the node that changes. Start at the order `DO.01` and the walk reaches `INT.002` and `INT.003`, then every application and the event channel behind them. Start at the ERP system `SYS.02` and it reaches `INT.001` and `INT.002`, which is the list to check before that system is upgraded or replaced. Start at the pair of the web shop and the ERP system and it reaches the same two, which is the list to check when the connection between them changes, for example a network path or a credential.

The walk works from the realisation side too. From the blueprint `C2O.XP.EBI.S01`, it reaches every interface that follows it, which is the list to check before changing that blueprint. From the application `adp-erp`, it reaches `INT.001` and `INT.002`, which is the list of interfaces to test after redeploying it.

The figures from one estate we worked with show why the walk is needed. It held about 35 interfaces between fewer than 20 systems. One system took part in more than a third of those interfaces, and one pair of systems carried about ten. Nobody keeps numbers like those in their head, and they change as the estate grows.

## Reuse is a walk from what already exists

Suppose the business adds a second sales channel that sends the same order to the ERP system and to billing. The new channel is a new sender system, so both triples are new and the result is two new interfaces, as in part 5. The work behind them is much smaller than two new interfaces suggest.

The walk from `DO.01` finds what already exists. The data object and its model are defined. `orch-orders` publishes the order to `orders.order-created.v1`, and `adp-erp` and `adp-billing` already map it from there into their formats and handle their errors. The pattern `PLAT.ASYNC.S01` already describes how the flow is built.

![the second sales channel joins the existing order flow through one new channel application](../../img/article/integration-governance/06-catalog-graph/diagram-3-reuse-new-sender.png)

The new work is a channel-layer application for the new sender. If the new channel sits in a different hosting zone, the blueprints for its new topologies come from the library, and a missing combination goes to the architecture team, as in [part 3](https://www.linkedin.com/pulse/integration-governance-end-38-from-requirement-two-stanislav-deviatov-tqbxf/). Nothing more is needed as long as the new sender sends the order in the model already defined for `DO.01`. If it cannot, the mapping from its format into that model is new work as well.

In the same estate, about 35 applications served those interfaces, and roughly half of them served more than one. Nearly half of the data objects were exchanged by more than one interface. Every one of those shared pieces is a part a new interface could reuse, as long as somebody can find it.

## Retirement is the same walk read backwards

To retire an interface, read the graph from the interface outwards and ask, for each application and event channel, how many interfaces it serves. Anything that serves exactly one goes with it. Anything shared stays.

Retiring `INT.003` removes the billing adapter `adp-billing`, which serves nothing else, together with its own retry and dead-letter channels. The channel application `ch-webshop`, the orchestration application `orch-orders` and the event channel `orders.order-created.v1` all serve `INT.002` as well, so they stay. Without the graph, the safe choice is to leave everything running, which is how estates collect applications that nobody dares to switch off.

![retiring INT.003 removes adp-billing and its own channels, shared pieces stay](../../img/article/integration-governance/06-catalog-graph/diagram-2-retire-backwards.png)

In the estate above, about half of the applications and about 60 percent of the event channels served exactly one interface. Those are the pieces a retirement can remove. The rest are shared and have to stay.

## Maintenance reports check the catalog itself

Every answer above depends on the edges being complete and correct, so the catalog needs checks of its own. Maintenance reports are those checks. They verify that every page follows the naming rule and carries the labels its template requires, that every interface page has a blueprint and a pattern assigned, and that the metadata fields are filled in.

The reports work because the metadata is structured, so a script can read it. In the estate above, about 97 percent of the entity pages carried structured metadata, all but one interface had a blueprint and a pattern assigned, and the one exception was abandoned. About 99 percent of the links that stay inside the documentation space resolved. Most of the rest point at index pages that were never created or at pages kept out of the catalog export we measured.

## The catalog is the evidence that the architecture held

Part 1 drew two arrows. Architecture constrains what may enter the catalog, and the catalog is the evidence that the constraint held. The graph is where the second arrow becomes concrete. Count the interfaces per blueprint and per class, and an exception classification shows up as debt with a name, an owner and a list of interfaces, not as a memory from a meeting.

The same graph shows where the architecture did not hold. An interface with no blueprint, a blueprint with no interfaces, or an application that serves interfaces from three different patterns are all findings a report can produce, and each one is either a catalog error or a design question.

## An agent can take the checks that need reading

A catalog costs work in five places: writing the pages, linking them, checking them, updating them, and answering the questions people bring. Writing and linking stay with the author and the template. Catalogs usually decay at checking and updating, because that work is nobody's main job.

A script handles the checks a rule can express, such as a missing label, and those were cheap already. The catalog's second reader, an AI agent, can take the checks that need reading, such as whether a page agrees with itself and with the pages it links to, and run them on every change.

Suppose an edit to the `INT.003` specification adds a mapping field. Every label is still in place, so the script finds nothing. The agent notices that the receiver data model on that page lacks the field and flags the mismatch for the interface owner.

An agent can also answer an impact question with the walk above, citing every page it followed. Asked to integrate the second sales channel, it can find `orch-orders`, both adapters and `PLAT.ASYNC.S01` and propose reusing them. Without the graph, it tends to propose new adapters, as a person would, only faster. Approving fixes, retiring unused blueprints and owning each system and interface stay with people, so the catalog gets cheaper to keep true without becoming ownerless.

## Where to start with the catalog

Take the spreadsheet from part 1 and give every row an ID. Create one page per system and per data object, then make each interface page link to its sender, receiver and data object through template fields, not typed text. Add the applications next, because they answer the retirement question. Run one report every month that lists interfaces with a missing mandatory edge, and move it to every change once it works.

The figures above come from one estate, one export in November 2026, and links between documentation pages, not from the deployed code. They show the shape of a working catalog, not a benchmark. [Part 7](https://www.linkedin.com/pulse/integration-governance-end-78-build-run-gates-stanislav-deviatov-ioy5e/) moves from documentation to the pipeline and the runtime: the build and run gates that turn these rules into checks the code has to pass.
