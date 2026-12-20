---
date: '2026-12-20T00:51:39-05:00'
draft: false
title: 'Rethinking Data Quality Management with AI Agents'
summary: 'Introducing Quollara, an open-source Python library for managing data quality over time, and why the records of data quality checks deserve to be treated as a data product.'
tags: ['Data Quality', 'Data Engineering', 'AI Agents', 'Quollara']
---

*Introducing Quollara, an open-source Python library for managing data quality over time.*

Data teams have become quite capable of automating data quality checks. Business requirements can be expressed as checks, integrated into data pipelines and evaluated every time a dataset is updated. When something goes wrong, the team can be notified almost immediately.

Yet much of the work involved in managing data quality remains manual.

When an incident occurs, people still have to establish what happened, determine its impact, investigate the cause, coordinate the resolution and advise the people who depend on the data. Once the immediate problem is resolved, the team needs to understand why it happened, develop a strategy to prevent it from recurring and evaluate whether that strategy has been effective.

These activities are closely related. Much of the information needed to carry them out, however, is scattered across different systems, maintained by different people and difficult to reuse.

Consequently, a team can become very efficient at resolving individual incidents while still struggling to demonstrate that the quality of its data is improving.

A team produces much of the information it needs to make that assessment every time it checks its data. What would it take for those observations to remain useful months later, even as the data, the checks and the business requirements change?

This is the question that led me to build [Quollara](https://github.com/quollara/quollara).

I’m particularly interested in what becomes possible when the information a team needs to manage data quality over time is also available to an AI agent that can participate in that work.

## Applying the principles of data engineering to data quality itself

When designing a data product, I usually start by understanding the decisions people need to make and the questions they need to answer. Those questions inform which facts to capture, how to model them, what context gives them meaning and how much history to retain.

I found it useful to apply the same thinking to data quality.

Data owners often need to estimate how long an incident might take to resolve while engineers are still investigating it. When a vendor’s deliveries repeatedly disrupt reporting, senior management may want to know how often this has happened, what the team proposes to do about it and, eventually, whether the plan is working.

An estimate for the next half hour and an assessment of the past quarter have more in common than might be apparent. Both depend on the team’s ability to identify comparable incidents, understand their causes and establish how long it took to make the affected data usable again.

**I came to think of the records of data quality checks as a data product in their own right.**

One of the most important decisions in designing Quollara was to distinguish what a run can establish about the data from the conclusions a team can draw in its own business context.

For instance, a producer makes a commitment to deliver data to a team. The team, in turn, makes a commitment to the people who use its data products. A producer can miss its deadline and the team can still meet its own. A producer can also fulfil every obligation under its contract and the team can still leave consumers waiting.

If the objective is to improve reliability, it matters a great deal which commitment was missed and why. It determines where the team should invest its effort and how it should measure the outcome.

Those distinctions shaped [Quollara’s data model](https://github.com/quollara/quollara/blob/v0.1.0/docs/record-tables.md). Quollara links every attempt to the delivery it checked, so a team can distinguish repeated attempts to recover one delivery from a problem that recurs across many deliveries. Each check records what it measured alongside the version of the requirement that applied at the time. This makes it possible to examine whether a higher pass rate reflects an improvement in the data or a change in what the team was willing to accept.

The records can be loaded into a warehouse as tables and joined with the delivery calendars, producers, owners and incident history the team already maintains. Over time, engineers, data owners and management can answer their different questions from a common set of facts.

## The relationship between historical data and automation

One of the more interesting implications of keeping this history is how much it can help while an incident is still unfolding.

An analyst preparing a regulatory report may have to decide within the next 30 minutes whether to wait for the data or make alternative arrangements. The operations team may need longer than that to establish the root cause and understand what a resolution will involve.

Knowing how long comparable incidents took to resolve can help a data owner provide an initial estimate much earlier. Knowing which of those incidents depended on a vendor, what delayed the recovery and which of those conditions apply today helps explain how much confidence to place in that estimate.

**The history you build today can change how effectively you respond in the first few minutes of the next incident.**

This is also where I see an opportunity for AI agents.

Much of the procedure for handling a data incident can be standardized. I refer to the process of detecting, triaging, diagnosing, resolving, preventing and reporting on data incidents as the [data incident loop](https://github.com/quollara/quollara/blob/v0.1.0/README.md#the-data-incident-loop).

What makes it difficult to automate is the uncertainty involved in deciding how to proceed at each stage.

A failed pipeline can be the result of an unexpected change in the producer’s schema, a problem introduced during the load or an error that prevented the data from being checked. Each calls for a different response. Even an instruction as familiar as looking for similar incidents requires someone to decide which similarities are relevant to the decision at hand.

Some of that uncertainty can be reduced by design. Quollara records the step at which a delivery failed and a [reason code](https://github.com/quollara/quollara/blob/v0.1.0/docs/reasons.md) identifying the type of failure. Applying the same business requirement when the data arrives and again after it is loaded can help establish where the problem was introduced.

Other questions require further investigation. The team may be able to establish exactly how a file differs from the agreed schema long before the producer can explain why it changed or confirm when a replacement will arrive. The first finding is already useful to the data owner while the other two questions remain open.

I think this distinction is important when considering how much responsibility to delegate to an AI agent. It’s possible to give an agent responsibility for parts of an investigation even when the resolution depends on decisions and commitments that only people can make.

## What would it take to delegate more of the data incident loop?

An AI agent can already perform many of the reasoning tasks involved in investigating a data incident. How reliably it performs them depends in part on the information available to it and whether its conclusions can be verified.

Consider what an agent could do with access to Quollara’s records, the team’s incident tracker, the underlying data and the code repository where the team maintains its data quality checks.

It could investigate the current failure, identify previous incidents with comparable characteristics and explain why those incidents are relevant. While the investigation continues, it could keep the ticket current, distinguishing what has been established from its own assessment and the questions that remain open. A data owner could use that information to advise consumers while engineers work on the resolution.

I’m particularly interested in what the agent could contribute to prevention. If an agent discovers a recurring problem today, I’d like tomorrow’s pipeline to catch it even if the agent never runs again.

By examining several incidents together, the agent could identify a business requirement that the existing checks fail to capture and propose a new check. Where historical data is available, it could evaluate the proposal against past deliveries and show the team both the incidents it would have detected and the legitimate deliveries it would have interrupted.

That analysis could accompany a pull request for the team to review. It would give the engineer and the data owner a basis for deciding whether the proposed change was appropriate.

Merging a pull request establishes that the code changed. Seeing the new check version in a run record establishes that the check actually ran. Assessing whether the change helped requires a longer view.

There’s an interesting consequence of asking an agent to help improve data quality. In proposing a new check, the agent is also proposing a change to the way quality is measured. An effective check may increase the number of failures the team detects while reducing the number of incidents that affect consumers.

This brings me back to the importance of keeping the measurements, the requirements in effect at the time and the history of each delivery. Together with the team’s incident records, they allow the team to assess how often the problem recurred, how early it was detected and what difference that made to the people relying on the data.

**The same data product that helps an agent perform its work also helps you verify the outcome of that work.**

## Building trust over time

A recurring incident can gradually erode confidence in a data product even when the team resolves every occurrence. From a consumer’s perspective, the important question is whether they can continue to rely on the data to conduct their business.

Consumers develop trust in the data as it consistently meets their needs. They develop trust in the team managing it through the accuracy of its communication, the effectiveness of its response and the improvements they experience over time. Being advised of a problem early enough to make other arrangements can matter as much to someone preparing a report as the time it takes to resolve it.

The same consideration applies to AI agents. My willingness to delegate responsibility grows as I can verify their findings, understand their limitations and consistently observe the quality of their work.

What I find compelling about treating data quality records as a data product is that the same investment can contribute to all three forms of trust.

**Trust in the data, trust in the team managing it, and trust in the agents assisting that team.**
