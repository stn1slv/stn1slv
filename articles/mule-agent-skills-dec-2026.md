---
title: "Agent skills for Mule 4: I built for the interface, not the platform"
description: Why I started mule-agent-skills, a community set of Agent Skills for implementing Mule 4 integration interfaces from a specification, how it differs from MuleSoft's official skills, and what 36 runs on harder tasks show and do not show.
seo-title: Agent skills for implementing Mule 4 interfaces from a specification
seo-description: A comparison of the community mule-agent-skills project with MuleSoft's official skills for spec-driven Mule 4 integration work across several applications, with measured results and limits.
published-at: https://www.linkedin.com/pulse/agent-skills-mule-4-i-built-interface-platform-stanislav-deviatov-vjmsf
author: Stanislav Deviatov
date: Dec-2026
language: en
---

# Agent skills for Mule 4: I built for the interface, not the platform

On December 2, 2026, I made [mule-agent-skills](https://github.com/stn1slv/mule-agent-skills) public, a set of Agent Skills for Mule 4 development. The obvious question is why it exists at all, because MuleSoft already publishes its own skills. This article is my answer, and the answer is not that the official skills are weak. They solve a different problem from the one I care about. I also ran both on four harder tasks with several Mule applications each: the plugin passed 10 of 12 runs, runs with the official package installed 8, and runs without skills 5, and the plugin used the fewest tokens. Most of the gap to the runs without skills comes from one workspace rule. The details and other caveats are further down.

## The work I wanted an agent to do

The integration work I built this for does not start from nothing. It starts from an interface specification: a document that says which systems talk to each other, which fields map to which, what happens on each error, and what each environment needs. One interface can touch several Mule applications, often split by layer into experience, process and system applications. Some of them already exist and must be extended without breaking what they do today. Others are new.

The specification is only half of the input. The other half is the team: its naming rules, its error model, its property layout, its secrets setup, its Maven repositories and its build machines. An agent that writes correct Mule XML in a style the team does not use leaves review work behind.

So the goal I set was narrow. I did not want an agent that knows the whole MuleSoft platform. I wanted one that takes a client's specification, follows that client's standards, works inside that client's infrastructure, and proves with real checks that what it built does what the specification asks.

## The case for the official skills, stated properly

MuleSoft publishes its skills as the `@salesforce/mulesoft-vibes-skills` package, built for MuleSoft Vibes in Anypoint Code Builder and installable into Claude Code, Cursor, Cline and Codex. When I checked its source on December 4, 2026 (commit `1294d53`), the package was at version 1.9.10 with 23 skills in its Mule development folder, a changelog and unit tests for its scripts. It is a substantial collection, and parts of it are better than anything I have.

The strongest part is connector work. The main build skill searches Anypoint Exchange for a connector, including the organization's private ones, and then reads the connector's real metadata to write the XML: element names, attributes, the order of child elements and the error types. The agent depends far less on its memory for connector XML. When no connector exists, another skill researches the API, writes an OpenAPI file and checks each operation against the live service.

The rest covers areas I deliberately left out. There are skills for runtime and Java upgrades, which also repair and run MUnit tests. Others cover Mule domains, run and debug configurations across several projects, BAT (Blackbox Automated Testing) tests against a deployed API, governance rulesets and gateway policies. Through Exchange templates, an organization can carry its own project standards into new applications. If your work is mostly connecting systems and running them on the Anypoint Platform, that is a strong set, and it comes from the vendor.

## Where the official skills stop for this work

My problem is different. I read the skill files and scripts of the package to see how they would handle one specification spread over several applications, and I did not find an entry workflow for it.

The main build skill starts from a request that names the systems to connect, such as syncing customer accounts from Salesforce to SAP. For a new project, it decides on connectors and a trigger, presents a design, and builds one project until `mvn clean package` reports `BUILD SUCCESS`. I found no mention of API-led connectivity, MuleSoft's own recommended way to split integrations into experience, process and system APIs, in any file of the package. Its final message is short by design: the artifact path, one sentence and the configuration keys still to fill in. Other skills do read API contracts in OpenAPI or RAML. But I found none that reads a whole interface specification, plans changes across new and existing applications, and ends with a list of each requirement and the flow and test that cover it.

Testing during development is the second gap. I found no workflow for writing new MUnit suites while building a feature. The BAT skill points MUnit work to the build skill, and the build skill has no MUnit steps. The BAT skill itself makes a deliberate choice: when the code and the contract disagree, it makes the assertion match the code and reports the difference. That is a reasonable choice for documenting an API that already runs. It is the wrong default when the specification is the thing you must meet.

DataWeave is the third. Mappings are written as part of the flow, and I found no step that runs a mapping on sample inputs and compares the result with what the specification asks before the code is handed back.

None of this means an agent with the official skills cannot do the work. The collection guides many of the individual steps, but I did not find an explicit workflow that ties the whole specification-driven sequence together.

## What mule-agent-skills does instead

The project has five skills. Four of them hold the Mule rules and the checks for one kind of file: `mule-flows` for flows and XML configuration, `mule-dataweave` for mappings, `mule-munit` for tests and `mule-project` for `pom.xml`, properties and secrets. The fifth, `mule-interface`, holds only the order of work for a whole interface.

The order the skill asks for is simple. The agent reads the whole specification and every application it touches. It writes a plan that names the applications, which exist and which are new, maps each requirement to a flow and a test, and lists its assumptions and the questions that would change the design. It builds one application at a time, the callee before the caller, so the caller's tests can mock what the callee really returns. Then it runs the checks on every application and ends with a report: a table of requirement, flow and test, the status of each check, the open questions, and the properties and secrets each environment must still supply.

The checks are the part I trust most. A static lint rejects broken XML and warns about references to configurations and properties that no file seems to define. The Mule Maven plugin validates the XML against the schemas of the connector versions in `pom.xml`. MUnit runs the tests and reports coverage when the project configures it. `dw_run.py` runs each DataWeave script on sample inputs.

`project_check.py` checks the properties of every environment it finds, not only the one the tests use, and can start the application in an environment the user allows when its inputs are available. The agent is told to fix what the checks report, and to say which check could not run and why.

The checks proved their value quickly. In both builds of an early specification run, the agent left placeholder values such as `![REPLACE_WITH_ENCRYPTED_PROD_KEY]` in the secure properties files. Both builds passed their own MUnit tests, but Mule could never decrypt those values, and `project_check.py` now flags them. Mule's own behavior holds similar traps. With APIkit 1.11.5, a custom method such as `/orders/{orderId}:cancel` needs `%3A` in the default flow name. With a plain HTTP listener (HTTP connector 1.11.1), an encoded slash in a path parameter gets a 404 before any flow runs. XML validation misses both. Only a test against Mule catches them.

Adoption was the other design goal. A team describes its standards in a `mule-conventions.yaml` file, and the skills follow it: layer names, error model, property layout and its own rules, each one able to replace or switch off a default. The scripts the skills run use only the Python 3.9 standard library and the project's own Maven setup. No Anypoint Platform login, CLI or IDE is needed. MUnit and DataWeave runs do need access to the MuleSoft Enterprise Maven repository, and with the dependencies cached the Maven checks can then run offline.

Installing it in Claude Code takes two commands:

```
claude plugin marketplace add stn1slv/mule-agent-skills
claude plugin install mule-agent-skills@mule-agent-skills
```

The same plugin installs in GitHub Copilot CLI, although I have evaluated the skills with Claude Code only. For other agents that read `SKILL.md`, such as Cursor, Codex or Gemini CLI, the GitHub CLI installs the skills one by one. Install all five, because `mule-interface` only plans the work and hands it to the other four:

```
for s in mule-flows mule-dataweave mule-munit mule-project mule-interface; do
  gh skill install stn1slv/mule-agent-skills plugins/mule-agent-skills/skills/$s --agent <agent>
done
```

Keep the full path: it points to the copy of each skill that includes the check scripts. The [README](https://github.com/stn1slv/mule-agent-skills#readme) has the details. It is a community project, not affiliated with or endorsed by MuleSoft or Salesforce.

## What the numbers show

I compared each of the four specialist skills, and later the whole plugin, with runs that did not load this repository's skills, on tasks kept apart for evaluation. For implementing whole interfaces, I have a small blind pilot, a comparison of two plugin versions, and a round on harder tasks that also includes MuleSoft's official package. The clearest result comes from the hardest tasks.

I had four of them made, shaped after real integrations. Each builds one to three Mule 4.9 applications and combines at least three of batch processing or large payloads, idempotency, retries, partial failures with error reports, SOAP, parallel processing, a scheduler with a watermark and non-trivial DataWeave. A fresh model session wrote and tested them, and another reviewed them before they were frozen, so they could no longer change.

I ran each task three times in three conditions with Claude Sonnet 5.5: without skills, with the plugin, and with MuleSoft's official package installed. I did not grade any run myself, and I did not read the tasks or the solutions.

Claude Fable 5.2 graded the results against the frozen requirements. It graded the runs without skills and with the plugin in blind pairs: the same task and repetition in both conditions, without knowing which run was which. The official runs came later and were graded one at a time. A second reviewer, a Claude Opus 5.5 session, checked every grade, and the disagreements were settled before the results were put together.

A run passed when it met every mandatory requirement, changed nothing outside the allowed files and passed the required checks. I set that rule before the runs. By it, the plugin passed 10 of 12 runs, the runs with the official package installed 8, and the runs without skills 5. Before the second review, the counts were 11, 9 and 10. Against the runs without skills, the plugin won 5 pairs, lost none and tied 7. Against the official package, the plugin had more passes on 3 of the 4 tasks, and the official package on 1.

![Runs that passed on the four harder tasks, 12 runs per condition: no skills 5 of 12, mule-agent-skills 10 of 12, official package installed 8 of 12.](../img/article/mule-agent-skills-dec-2026/chart-passes.png)

The largest gap is about where builds ran and what they left behind. Every failure without skills came from one requirement: what a run may leave in the workspace. A later check, by one session that knew the conditions and had no second review, found that all 12 runs without skills started Maven from the workspace root and left a build folder or files there. In 9 runs it was an empty folder, and in 6 runs the sandbox blocked the attempt to delete it.

The plugin's check scripts build inside the project folder and left their output there, which that check did not count. The requirement was also graded unevenly. It says nothing about how the integration behaves: without it, the runs without skills would have passed all 12. The plugin's two failures were an input boundary defect and a run that ended with an error before its final report.

Outside the workspace rule, the plugin missed 3 of 264 mandatory requirements and the official package 9, 5 of them from one request parsing bug. In all three conditions, the tests caught every planned mutant that could be assessed, that is, a bug the graders put into the code on purpose. The official runs wrote about 1.75 times as many MUnit tests as the plugin runs. My test counts come from a script over the run folders, not from the graders.

The plugin was also the cheapest. Across the 12 runs it used 27.3 million tokens and 2.3 hours, against 40.3 million and 3.1 hours without skills, and 123.0 million and 5.9 hours for the official package. Against the runs without skills, it used fewer tokens in 9 of 12 pairs and less time in 9 of 12. Most of the token saving came from one task. The official runs used more tokens and more time than the plugin on every task and repetition. The token counts come from the run logs and miss most output tokens, so they are good for comparing conditions, not for exact cost.

![Tokens and run time of the 12 runs per condition on the harder tasks: no skills 40.3M tokens and 3.1 hours, mule-agent-skills 27.3M and 2.3 hours, official package installed 123.0M and 5.9 hours.](../img/article/mule-agent-skills-dec-2026/chart-cost.png)

The official result needs two caveats. In every run the agent called the package's build skill, but it never ran the skill's first step, a check of the tools and the Anypoint login. That check passed in my setup test, so the sandbox did not block it. I measured the package installed rather than its full workflow.

One of its four failures rests on an extra check that the reviewers ran only on the official candidate. Without it, the official package would have 9 passes of 12 against the plugin's 10.

The earlier rounds, on smaller tasks and in a one-run pilot, were mostly at the ceiling: both conditions passed almost everything. Their margins are too small to prove an effect, and some of those tasks were written by someone who had read the skills' references. There the plugin cost more. Over the last three held-out rounds it used 50% more tokens per run on average, and 45% more in the pilot.

An audit attributes about 92k tokens per run to loading the skills and reading their references. I kept the references, because the quality of the result comes first. On the harder tasks, the plugin used the fewest tokens of the three conditions.

These are still small samples: three runs per task, one model, and Claude models as agents, graders and reviewers. The grader guessed the condition of almost every paired run. The official runs had network access and could delete files, which the other two conditions could not, and they were graded alone, not in blind pairs. One of the four tasks may come from the codebase I used as the main source for the skills' references.

An earlier round of 108 runs on a setup that was not isolated showed almost no gap and is left out here. The full numbers for every round, including the harder tasks, are in [evals/RESULTS.md](https://github.com/stn1slv/mule-agent-skills/blob/main/evals/RESULTS.md). I read these results as early signs of cleaner builds and lower cost on harder tasks, not as a stable cost win or a final ranking of the skill sets.

## Why I would not call it better yet

Most of what I said about the official skills comes from reading their files, and my measurements do not test their full workflow. Extending an existing application while creating a new one is covered by the skill text, and I have not published a measurement of it.

There is also a practical question I have not tested. The official build skill tells the agent to load it first and alone for any change to a flow. With both sets installed, the two may compete for the same requests. In principle they fit together well: the official skills for connector discovery, templates, upgrades and the platform, mine for implementing a specification across applications and proving it with tests. I have not run them side by side, so that stays a hypothesis until I do.

## Where I want this to go

I believe a visual designer is no longer needed to write Mule applications, in the same way that many Java, Python and Go developers now work with an agent in a terminal instead of an IDE. A Mule 4 application is plain text: XML, DataWeave, YAML and a `pom.xml`. An agent can write it, and Maven, MUnit and small scripts can check it, without Anypoint Studio or Anypoint Code Builder.

The numbers above also fit what I think the skills are for. The model writes good Mule code without them. What it does not bring on its own is a team's conventions, checks that run Mule itself, and a trace from each requirement to a flow and a test. That is where I want the project to grow. Secrets are next: today the skills put them only in encrypted property files, but the key must still reach the runtime and is often shared between people and environments. I plan to let a team name its secret manager instead, such as HashiCorp Vault, AWS Secrets Manager, Azure Key Vault or Google Secret Manager.

The contributions that would help most:

- a `mule-conventions.yaml` from a real team, with private names removed;
- Mule behavior that a skill describes wrongly, with a small test that shows what Mule really does;
- evaluation tasks from kinds of integration work the current tasks do not cover;
- results with GitHub Copilot CLI or other agents, which I have not evaluated.

Issues and pull requests are welcome at [github.com/stn1slv/mule-agent-skills](https://github.com/stn1slv/mule-agent-skills). `CONTRIBUTING.md` explains the rules, including the one I care about most: every statement in a reference needs a measurement or a named source, or must say that it is not verified.
