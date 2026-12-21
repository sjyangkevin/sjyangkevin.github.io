---
date: '2026-12-20T00:51:39-05:00'
draft: false
title: 'Rethinking Data Quality Management'
summary: 'The thinking behind Quollara, how treating data quality records as a data product can help manage data quality over time, and why the same engineering principles matter as AI agents become increasingly involved in that work.'
tags: ['Data Quality', 'Data Engineering', 'Agentic AI']
cover:
  image: 'cover.jpg'
  relative: true
  alt: 'Three overlapping sheets of graph paper in pink, yellow and green, with a hand-drawn line looping across them through a dark dot on each.'
---

Data teams have become quite capable of automating data quality checks. Business requirements can be expressed as checks, integrated into data pipelines and evaluated every time a dataset is updated. When something goes wrong, the team can be notified almost immediately. Yet that notification is often where most of the work begins.

When an incident occurs, engineers need to establish what went wrong and how to make the data usable again. While the investigation is still underway, data owners need to assess the impact and advise the people who depend on the data.

Once the immediate problem is resolved, the team needs to understand why it happened, develop a strategy to prevent it from recurring and evaluate whether that strategy has been effective.

These activities are closely related. Much of the information needed to carry them out, however, is scattered across different systems, maintained by different people and difficult to reuse.

Consequently, a team can become very efficient at resolving individual incidents while still struggling to demonstrate that the quality of its data is improving.

A team may know exactly when a data quality check first failed. Establishing when the data began to deteriorate, however, may require examining weeks of measurements from checks that passed.

**What would it take for those observations to remain useful months later, even as the data, the checks and the business requirements change?**

This is the question that led me to build [Quollara](https://github.com/quollara/quollara).

## Applying the principles of data engineering to data quality itself

The design of a data product usually begins with an understanding of the decisions people need to make and the questions they need to answer. Those questions inform which facts to capture, how to model them, what context gives them meaning and how much history to retain.

**The records of data quality checks can serve as a data product in their own right.**

Data owners often need to estimate how long an incident might take to resolve while engineers are still investigating it. When a vendor’s deliveries repeatedly disrupt reporting, senior management may want to know how often this has happened, what the team proposes to do about it and, eventually, whether the plan is working.

Questions like these informed the design of [Quollara’s data model](https://github.com/quollara/quollara/blob/main/docs/record-tables.md).

Consider what it would take to establish how often a vendor was responsible for a delay in reporting. A vendor can miss its delivery deadline and the team can still meet its commitment to consumers. A vendor can also fulfil every obligation under its contract and the team can still leave consumers waiting.

As data travels from its source to its consumers, each stage introduces opportunities for something to go wrong. Checking the data against the producer’s contract upon delivery, and evaluating the same business requirements before and after processing, helps establish where a problem was introduced.

The granularity at which these observations are recorded matters. An engineer investigating an incident may need to examine every attempt to process a delivery. A data owner assessing the vendor’s performance needs to distinguish several unsuccessful attempts to process one delivery from a problem that recurs across several deliveries.

Quollara preserves these relationships in its records. The results of individual checks can be examined in the context of a particular run, and the runs associated with a delivery can be brought together to establish its history.

Much of the information that gives these observations meaning is already maintained by the organization. In a financial institution, for instance, a trading calendar establishes the days on which a delivery is expected. Joining that calendar with the delivery history makes it possible to account for days on which no check ran at all.

A query that establishes when the data for each trading day first met the requirements for reporting can then form the basis of several other analyses. How often was the data ready when consumers needed it? Which problems accounted for most of the delays? Has the situation improved since the team introduced a change to its pipeline?

Even the results of checks that consistently pass can reveal something important. The proportion of failing rows may have been increasing steadily for months while remaining within the agreed tolerance. Retaining the measurements alongside the requirements in effect at the time allows the team to recognize that deterioration before it results in a failed check.

Over time, the same records that help an engineer investigate an individual failure can help a data owner assess the health of a data product and management evaluate the effectiveness of the team’s efforts to improve it.

## Reducing uncertainty by design

The same delay in making data available can have considerably different consequences depending on how early it is anticipated.

Given sufficient notice, it may be possible to obtain the information from another source, adjust the sequence of activities that depend on it or make other arrangements. By the time the data is due, some of these options may no longer be available.

An estimate of how long an incident is likely to take to resolve is consequently most valuable at a time when relatively little is known about it.

The history of comparable incidents can help inform that estimate. What makes two incidents comparable, however, depends on the circumstances surrounding each failure.

Consider two occasions on which a data product was unavailable for reporting. On one occasion, the expected delivery had yet to arrive. On the other, the delivery arrived on time, but several data quality checks failed.

The vendor’s history of late deliveries may be particularly useful in assessing the first situation. Its relevance to the second is considerably less clear.

Even when the same checks fail on different occasions, the problem may have been present in the original delivery or introduced during processing. The time and effort involved in resolving each situation can vary considerably.

**Many of the questions that arise during an investigation can be anticipated when designing the checks and the records they produce.**

Working backwards from these questions helps identify which distinctions are important to preserve. Following the data forwards from its source to its consumers helps identify where the observations needed to make those distinctions can be collected.

A delivery check, for instance, involves establishing whether the data is available, whether it can be read and whether it conforms to the agreed schema. Quollara records the outcome of each of these steps, along with a [reason code](https://github.com/quollara/quollara/blob/main/docs/reasons.md) and the available details when a step fails.

A change in schema can consequently be identified down to the individual columns and the nature of each difference. Establishing why the schema changed, whether the change was intentional and what would be required to accommodate it may take considerably longer.

There is a similar consideration in deciding where to evaluate a business requirement. If a requirement is evaluated only after processing, establishing whether the original delivery met that requirement becomes part of the investigation. Evaluating it at both stages makes that information available as soon as the failure is detected.

Many of the questions that arise in the course of managing a data incident are familiar ones. Where was the problem first observed? What was affected? Under what circumstances has it occurred before? How was it resolved on those occasions? How was the recovery verified?

These questions recur throughout the process of detecting, triaging, diagnosing, resolving, preventing and reporting on data incidents, collectively referred to as the [data incident loop](https://github.com/quollara/quollara/blob/main/README.md#the-data-incident-loop).

While the circumstances of individual incidents can vary considerably, much of the procedure for investigating them and establishing the facts needed to decide how to proceed can be standardized.

## What would it take to delegate parts of the data incident loop to an AI agent?

While much of the procedure for managing a data incident can be standardized, the direction an investigation takes often depends on what is discovered along the way.

This combination of a familiar procedure and the judgement required to determine how to proceed at each stage makes the data incident loop an interesting application for AI agents.

An AI agent investigating a failed data quality check might reasonably begin by examining what has changed since the last successful run.

Consider, however, the example of a data product whose quality has been deteriorating for several months. The last successful run may have considerably more in common with the failed run than with many of the successful runs that preceded it.

An investigation confined to changes introduced since the last successful run could leave much of that deterioration unexplained.

With access to the historical measurements, an agent could examine when the deterioration began, whether the same requirements were in effect throughout that period and whether a similar trend was apparent in the data as it was received from the vendor.

Each of these findings could influence the direction of the investigation.

Suppose the deterioration was already apparent in the original deliveries. Did it begin around the same time in other datasets supplied by the same vendor? Are there other data products exhibiting a similar pattern whose measurements remain within their agreed tolerances?

What began as an investigation into a failure affecting one data product could provide an early indication of a developing problem across several others.

**Some of the most valuable context for an AI agent investigating a failure may have been produced months earlier, on occasions when every check passed.**

An agent with access to historical data, pipeline logs, source code and incident records may be capable of assembling much of this context independently. Doing so can involve establishing relationships between information maintained across several systems, each with its own conventions and policies for retaining history.

In some circumstances, the original data may have been replaced, the implementation of a check may have changed or the information required to establish what happened may reside in the vendor’s systems.

Much of what would subsequently have to be reconstructed during an investigation is known with considerable precision at the time a check is performed.

Quollara preserves the measurements, the requirements against which they were evaluated and their relationship to the runs and deliveries that produced them. Together with the business context and incident history maintained by the organization, these records provide a foundation for an agent to investigate a failure, assess its findings in light of previous incidents and revise its conclusions as further evidence becomes available.

There is an interesting implication here for the design of data products.

The design of a data product begins with an understanding of the questions its consumers need to answer. As AI agents become increasingly capable of conducting investigations, identifying relationships and determining which questions to pursue next, some of the most valuable uses of that data product may be difficult to anticipate at the time it is designed.

The decisions about what to observe, at what level of detail, how to preserve the relationships between observations and how much history to retain will influence how far those investigations can proceed.

**As the reasoning capabilities of AI agents improve, the quality of the context available to them remains an engineering concern.**

## Building trust over time

The people who depend on a data product may have very little visibility into how its quality is managed. Their confidence in the data develops through their experience of using it and how consistently it meets their needs.

When something goes wrong, their confidence in the team managing the data becomes particularly important. How early were they informed? How reliable was the assessment of the impact? Have the measures taken to prevent a recurrence made a difference?

An incident can temporarily undermine confidence in the data while the way it is handled strengthens confidence in the people responsible for it.

As AI agents participate in more of this work, the extent to which engineers and data owners can rely on their findings and recommendations becomes part of the same chain of trust.

Consider the data products exhibiting signs of deterioration in the previous example. Suppose an investigation confirms the findings and corrective measures are introduced before the deterioration results in a failed check.

Several months later, an examination of the check results alone may reveal very little about what was accomplished. Every check passed before the intervention and every check has passed since.

The underlying measurements, however, may tell a considerably different story.

Together with the history of the investigation and the actions taken, they can help establish when the deterioration began, how early it was identified and whether the improvement that followed has been sustained.

This brings the discussion back to the original motivation for treating the records of data quality checks as a data product in their own right.

The same observations that help establish what happened during an individual incident can, over time, provide a basis for assessing the reliability of the data, the effectiveness of the efforts to improve it and the contributions of the AI agents involved in that work.

**Trust in the data, trust in the team managing it, and trust in the agents assisting that team.**
