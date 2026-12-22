---
title: "Integration governance, end to end (7/8): build and run gates"
description: "Integration rules matter only where they meet the pipeline and operations. The three-layer API model, naming, error classification, one log format, a hard gate for tests and a soft target for coverage, environments that can be compared, incident levels and known issues."
seo-title: "Integration Build and Run Gates: Pipeline and Operations"
seo-description: "How integration rules become build and run gates: boundaries, naming, error handling, correlated logs, tests, environments and incidents. Part 7 of a series."
published-at: https://www.linkedin.com/pulse/integration-governance-end-78-build-run-gates-stanislav-deviatov-ioy5e/
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Integration governance, end to end (7/8): build and run gates

An order for `INT.002` leaves the web shop, passes two applications and fails inside the third, the ERP adapter, at two in the morning. The person on call has the rules from the wiki, the specification from [part 5](https://www.linkedin.com/pulse/integration-governance-end-58-interface-specification-deviatov-eoldf/) and the catalog from [part 6](https://www.linkedin.com/pulse/integration-governance-end-68-catalog-graph-folder-stanislav-deviatov-pkrze/). None of it helps unless the code, the pipeline and the logs were built to the same rules.

A rule on a wiki page costs nothing to break. It starts to count where it meets delivery and operations: at the boundary of a layer, in a name, in an error path, in a log line, in a pipeline step, in an incident.

As in every part, the running example comes from [part 1](https://www.linkedin.com/pulse/integration-governance-end-18-why-we-govern-all-stanislav-deviatov-eehuf/): a web shop in the cloud checks stock in an ERP system on premises, then sends each confirmed order to the ERP system and to billing in the cloud.

## Each layer of the three-layer model has one job

The three-layer API model splits an interface into a channel layer, an orchestration layer and a system adapter layer. The split decides which application may do what, and so which team gets the call when something breaks. In the running example, `ch-webshop` receives the web shop's calls, `orch-orders` publishes each order to the event channel, and `adp-erp` and `adp-billing` each talk to one system.

The channel layer is the only one reachable from outside the platform network. It authenticates the caller, validates the request against the contract and maps failures to status codes.

The orchestration layer sequences calls and publishes the order-created event to `orders.order-created.v1`. Both adapters read it, so `INT.002` and `INT.003` share it. As [part 4](https://www.linkedin.com/pulse/integration-governance-end-48-where-layer-ends-stanislav-deviatov-emncc/) explained, it holds no business rules. An adapter owns the connection to its system: the credentials, the protocol and the retry policy. No other layer calls the ERP directly.

Timeouts follow the layers too. If each layer waits the same time for the layer below, all layers give up together under load, and the error at the top never says which hop was slow. So each layer waits longer than the layer below it can take in the worst case, including that layer's own retries and a margin, and a reviewer can check that from the configuration in a few minutes.

![nested timeouts for INT.001, a pass-through with no orchestration layer](../../img/article/integration-governance/07-build-and-run/diagram-3-timeouts.png)

## Names are the cheapest rule to check

We give application names the layer as a prefix and the system or domain after it: `ch-`, `orch-`, `adp-`. Anyone who reads a log line or a deployment list knows the layer without opening the code. Event channel names follow one pattern as well: domain, then the event on the data object, then a major version, as in `orders.order-created.v1`.

The suffixes `.retry` and `.dlq` are reserved for error handling, and they follow the name of the receiving system, because each receiver retries on its own channels. The name carries no environment, because environments are separated by infrastructure, not by name. A naming rule is the easiest rule to automate: a script in the pipeline rejects an application or a channel whose name does not fit.

## Errors are classified before they are handled

We start every error handling rule with one question: will trying again help. Timeouts, refused connections and an unavailable receiver are usually recoverable, so a bounded retry makes sense. A message that fails validation, cannot be parsed or breaks the contract will fail the same way every time. Retrying it only delays the moment somebody looks at it.

Even a recoverable error rarely clears at once: a receiver that has just timed out is usually still slow or down a second later. An asynchronous retry makes sense after a few minutes, or after hours when the process can wait that long.

For `INT.001` the customer waits, so there is no event channel to fall back on and no time for long pauses. The adapter retries a recoverable error a small, configured number of times. The first retry goes at once, for a brief fault such as a dropped connection, and the next after a short pause. It is the only layer that retries, so the attempts do not multiply on the way up. The channel layer answers every failure with the most specific status code, in the one error format the guideline fixes: a gateway timeout for a receiver that timed out, service unavailable when the receiver stays unavailable, a bad request for invalid input. A plain server error is the fallback for failures nobody classified, not the default answer. The response never names the system behind the boundary.

For `INT.002` the path is longer. Each receiver has its own retry and dead-letter channels, so a billing failure is never retried against the ERP system. A recoverable failure in `adp-erp` moves the event to `orders.order-created.v1.erp.retry` with its original key and a retry counter in the headers. The key keeps the retries for one order in sequence only while one consumer at a time processes each key. Events on the main channel do not wait for a retry, so a later event can overtake it. A scheduled consumer tries again later. When the counter reaches its limit, or when the error was never recoverable, the event goes to `orders.order-created.v1.erp.dlq` with the reason attached, and a person decides what happens next.

![INT.002 on the ERP side: bounded retries, then the dead-letter channel](../../img/article/integration-governance/07-build-and-run/diagram-1-async-error-path.png)

One more split matters for operations. A business rejection, such as an order for a product the ERP does not know, means the system worked as designed. Logged as a technical failure, it pages somebody at night, and after a month of such pages nobody reads them. So technical failures and business rejections get different log categories and different alerts. On the asynchronous path the rejected event still goes to the dead-letter channel with the reason, but the alert goes to the owner the specification names, not to the person on call.

## One log format makes three layers read as one

A single order passes three applications and at least one event channel. If each application logs in its own format, the person on call reads three stories and joins them by timestamp. One structured format, JSON with the same field names in every layer, lets a query do that join.

The join needs a key. The channel layer creates a correlation ID when the caller did not send one, and every layer passes it on: in an HTTP header for calls and in an event header for messages, for example as a [CloudEvents](https://github.com/cloudevents/spec) extension attribute. Next to it, each entry carries the business identifier, the order number, because that is what the person who reports the incident knows. Payloads stay out of production logs, and credentials are masked before anything is written.

## Tests are a hard gate, coverage is a soft target

The pipeline is where a rule stops being advice. We draw the hard line in one place on purpose: tests run on every change, and nobody can skip them. A failing test stops the build, whoever asks and however close the release is. Coverage thresholds are different. They are a target that the pipeline reports, and the build does not fail on them.

The split looks inconsistent, and it is a choice. A failing test says something specific: behaviour that somebody wrote down has changed. A coverage figure below the threshold says only that some lines did not run during the tests. Blocking a release on the first protects the interface. Blocking it on the second protects a number.

Each alternative has somebody who pays for it. If coverage is a hard gate, the team close to a deadline pays first, and it often pays in the cheapest way available: tests that execute lines and assert nothing. The reviewer pays next, because those tests look like coverage and hide the gap.

If tests were soft as well, the receiver would pay, in production, for a contract that changed without anybody noticing. With coverage soft, the cost moves to the architect, who has to read the trend instead of trusting a red build.

![one pipeline: tests block the release, coverage is only reported](../../img/article/integration-governance/07-build-and-run/diagram-2-gates.png)

That trade holds only while somebody reads the trend. If coverage falls release after release and nobody acts, the soft target has failed for that codebase, and its threshold becomes a gate. We write that condition into the rule itself, so the change does not need a new debate after every incident.

## Environments are compared, not only promoted

Most estates run at least three environments: development, test or acceptance, and production. The pipeline builds an artefact once and moves the same artefact through all three, so production runs the artefact that test approved. We let a person approve only the step into production. Everything before it is automated, or teams learn to click through the approvals.

Promotion alone does not show whether the environments match. Each environment needs the same deployment description: the same keys in the same structure, with different values. Two environments can then be compared line by line, and a missing endpoint in acceptance shows up as a difference in a report instead of as an integration that nobody tested before release. A gap like that breaks no build and fires no alert, so the comparison has to run as a job.

## Operations needs a scale and a memory

An incident process starts with a shared scale. Four levels are common, for example: a full outage, a broken core function without a workaround, a problem with a workaround, and a minor issue. Each level carries a response time, in minutes at the top and longer further down, and a resolution target that grows the same way down the scale.

The level follows business impact, not how loudly somebody reports the problem. The targets usually apply to production only. We still write down what happens when a test environment breaks, because a broken test environment blocks releases too.

Known issue pages keep what operations learned. Each one records the symptom as the person on call sees it, the cause, the workaround, the permanent fix and the applications affected. A known issue linked to `adp-erp` in the catalog is found by the next person who looks at that application, even after the person who remembers the night has moved on. Some of these pages end with a lesson that reads like a new rule.

## The same gates apply to an agent's change

The gates have a second reader. An AI agent can propose a change to the retry handling in `adp-erp`, and that change runs through the same pipeline as a person's. The hard test gate covers it on one condition: the change does not rewrite the tests that judge it, so a change that edits or removes existing tests goes to a person.

An agent can write the new tests, as long as it writes them from the `INT.002` specification and not from its own code, for the reason part 5 gave. The `INT.001` tests run as well, because the catalog shows that the adapter serves both interfaces.

Before agents, high coverage was expensive, and full coverage rarely paid for itself. An agent can write a test for nearly every branch of `adp-erp` and take the expected results from the specifications, so the target can move close to 100 percent. It stays soft, because tests that assert nothing are just as cheap.

Operations gains from the same structure. The query joins the three layers, and the log category already separates technical failures from business rejections. An agent can read that joined trail, compare it with the symptoms on the known issue pages linked to `adp-erp`, and suggest the matching one to the person on call, who still sets the incident level.

## Where to start when the pipeline knows none of the rules

Take one interface and its applications. Make the tests run on every change and remove any switch that skips them. Publish coverage next to each build as a number, without a threshold that fails it. Add a name check for applications and event channels, give every application the same log format with a correlation ID, and put the incident levels on one page. The next time somebody solves a problem at night, ask them to write the first known issue before the details fade.

This part describes gates and conventions, not tools or measured results. The thresholds and times are generic on purpose, because the right values depend on the estate and its contracts. Performance testing and security scanning belong in the same pipeline and are not covered here. [Part 8](https://www.linkedin.com/pulse/integration-governance-end-88-decisions-feedback-loop-deviatov-svkwe/) closes the core series: how decision records, root cause analyses and known issues flow back into the rules, with figures from one decision log.
