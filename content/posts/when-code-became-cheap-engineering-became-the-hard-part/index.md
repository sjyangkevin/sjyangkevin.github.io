---
date: '2026-08-16T22:28:48-04:00'
lastmod: '2026-09-16T12:14:20-04:00'
draft: false
title: 'When Code Became Cheap, Engineering Became the Hard Part'
summary: 'What building a 59,000-line project with Claude Code taught me about making better decisions, preserving context, and checking generated code.'
tags: ['AI-assisted Development', 'Harness Engineering', 'Software Engineering', 'Claude Code']
---

I built a data quality platform with Claude Code without writing any application code myself. After about twenty-five days of active development, the project had grown to more than 59,000 lines of code, and my conversations with Claude had used roughly 9.8 million tokens.

Claude made it easy to add features. As the project grew, it became harder to judge the design, keep track of decisions, and check the code it produced. The platform worked, but writing code was no longer the hard part.

## Why I started

I used to work on a data engineering team where we defined data quality together with the business stakeholders who knew the data best. Those expectations became rules that ran alongside the data pipelines, with alerts sent when something failed.

As the number of datasets grew, the alerts became harder to make sense of together. Which issues were most urgent? Which failures kept recurring? Which datasets had no checks at all? The answers were spread across pipelines, emails, and people's knowledge.

I wanted one place to see the datasets, their quality checks, and any failures or gaps in monitoring. It was a project I wanted to build, but I could also see how many evenings it would take to turn the idea into something usable. Coding agents made it feel possible.

I set myself a simple constraint: I would build the entire platform with Claude Code and leave all the application code to the agent.

## Vibe coding made the first steps easy

At first, the speed was almost disorienting. I would describe a page or a feature. Claude would implement it. I would run it, notice something off, and describe the issue. Within seconds, there would be a new version.

Describe. Run. Observe. Adjust.

This was what vibe coding looked like for me: describing what I wanted and steering the agent by trying what it built. Work that would previously have taken days could happen in a single session.

While the codebase was small, the design was easy to change, and a decision in one part rarely affected much else. I assumed this way of working would keep being effective as the system grew. That was my first mistake.

## I needed to question the design before asking for code

Early in the project, my prompts often included the solution. I asked Claude to assess data quality using a framework's categories, then combine the results into a score for each category. I thought I was being efficient by giving clear instructions.

But those instructions already contained design decisions: how to group the checks and how to summarize their results. I was asking Claude to implement an approach before asking whether it fit the problem.

Claude could implement my bad decisions just as efficiently as my good ones. **Fast implementation made it easier for a weak assumption to spread through the code and tests before I had reconsidered it.**

So I changed the conversation. I started describing the problem and its constraints, then asking Claude to propose several approaches before writing code. I wanted to understand what each approach assumed, what its trade-offs were, and how it would handle many quality checks across many datasets.

That shifted more of my attention toward evaluating solutions. Understanding how software systems fit together became more valuable. If the agent could suggest three plausible designs in a minute, I still needed to understand which ones to reject and why.

The lesson was to leave room for discussion before implementation. A detailed prompt can still be a poor starting point if it treats an untested decision as a requirement.

## The conversation could no longer hold the whole project

As the codebase grew, Claude spent more time reading existing code before making a change. It had to reconstruct how the system was organized, which conventions we used, and why earlier decisions had been made. Each task used more tokens just to establish the starting point.

Starting a fresh session did not solve this. I would spend time explaining the project again before useful work could begin. I had been relying on the conversation to carry information that the next session also needed.

I started keeping that information in the repository. I wrote specifications to describe expected behavior, architecture decision records (ADRs) to explain design choices, and diagrams to show how the parts fit together. The decision records answered a few basic questions: What did we choose? What alternatives did we reject? Why? What consequences should we expect?

I also asked Claude to write commit messages that explained what changed and why. The aim was to make those decisions understandable weeks later, without having to find the original conversation.

How I ended a session mattered too. I tried to stop with a change that made sense on its own, with tests passing or any failures documented. The next step needed to be clear from the repository. Stopping halfway through a refactor left the next session with two problems: understanding what the code did and working out what I had intended to change.

**The context needed to continue the work had to live with the project.** Writing it down became part of doing the work.

## I could not keep up with manual review

Claude could produce more code in an hour than I could meaningfully review in several. At first, I tried to compensate by reading faster. You cannot out-read a code generator.

I had automated code generation while leaving verification mostly manual. If every type error, outdated test, or broken connection between components depended on me noticing it, I would always be the bottleneck.

The most useful change was making basic checks run automatically before each commit. I added static analysis, type checking, linting, and unit tests to **pre-commit hooks**: scripts that run when a commit is attempted and, in the normal workflow, block it if a check fails. Together, these checks looked for common code problems, inconsistent types, style issues, and failures in the behavior covered by tests.

Previously, I had told Claude to make sure the tests passed before committing. That instruction depended on the agent remembering and following it. With the hooks in place, a failed check interrupted the commit and returned an error Claude could act on.

When a type check failed, for example, Claude could read the error, fix the code, and run the check again. Most of the time, I did not need to take part in that loop. That freed more of my attention for questions the checks could not answer.

Passing checks did not prove that the code was correct. They established **a basic set of conditions every change had to meet before I reviewed it**. Automating those repeatable checks made the review work more manageable.

## Smaller tasks were easier to verify

Earlier, I would ask for an entire feature. That felt efficient until the result was hundreds or thousands of lines of code and my main way of judging it was whether the page seemed to work.

I started breaking features into pieces that could each be implemented and checked in one round of work. Each piece needed a clear definition of done. If I could not explain how I would know that a task was complete, it was not ready to give to the agent.

For someone starting out, a useful way to frame a task is to state the behavior you want, what is outside its scope, and how you will check the result. That gives both you and the agent a stopping point before the work grows into a much larger change.

Smaller changes helped me catch mistakes earlier and adjust direction with less code to undo. They also made review easier: I had fewer decisions to understand at once.

**The faster Claude became at implementation, the more important it became for me to slow down before implementation.** Time spent defining a task could save much more time reviewing and rebuilding it.

## I still needed to try the product myself

I continued to use the product as a user would. I tried workflows, looked at pages, and asked whether the information was useful.

There was a reason to keep doing this even when the automated checks passed: **the implementation can match the specification perfectly, and the specification can still be wrong.**

A workflow might be awkward. A feature might behave exactly as requested, but using it could reveal that I had asked for the wrong thing. Tests based on that request would not necessarily expose the problem. An agent that helped write the specification could share the same assumptions.

For this platform, the questions that motivated the project were also useful questions to return to while testing. Could I tell which failures needed attention? Could I see gaps in monitoring? A working page was only useful if it helped answer those questions.

## What I would do differently on day one

If I started again, I would set up a few basic working practices alongside the first feature. Claude Code provided the tools for the agent to read files, edit code, and run commands. I also needed to organize the project so those tools could be used effectively. The project notes, checks, and working rules became my part of the agent's working environment, often called its **harness**.

I would start with these steps:

1. **Discuss the design before requesting code.** Describe the problem and constraints. Ask for alternatives and their trade-offs before choosing an approach.
2. **Save important decisions in the repository.** Keep a short explanation of the design, the reasons behind it, and how to run the project and its checks. Update it as the project changes.
3. **Automate basic checks early.** Set up checks appropriate to the project and make them part of the normal commit workflow, so the agent gets feedback it can act on.
4. **Ask for one small, testable change at a time.** Define what done means, then check the result before expanding the work.
5. **Try the product yourself.** Use a real workflow and ask whether the result solves the original problem.
6. **Leave a clear starting point for the next session.** Finish a coherent change where possible. Record unfinished work, known failures, and the next step.

These practices would have helped me manage the speed Claude already had. I could start small and add documentation or checks as recurring problems made the need clear.

## What I now mean by progress

The line count and token count describe how much activity there was. They say little about how much of it was useful.

The expensive work was rebuilding the wrong code, recovering lost context, finding components that no longer fit together, and trying to review changes faster than I could understand them. I now care more about how much of the generated code remains useful after I have checked it and tried the product.

The biggest benefit was still that I could attempt a project I would previously have considered too large for one person. Coding agents expanded what felt possible to build. Making good use of that opportunity required more care around the implementation: deciding what to build, keeping enough context to continue, and checking the result.

I started this project wondering how much software I could build with AI. I came away paying more attention to the conditions that made the software worth keeping.
