---
date: '2026-09-16T12:00:00-04:00'
lastmod: '2026-09-16'
draft: false
aliases: ['/posts/what-an-agent-security-competition-taught-me/']
title: 'Designing Better Agent Security Evaluations: Lessons from a Red-Teaming Competition'
summary: 'Lessons from Go-Explore and winning competition solutions, applied to designing agent security judgments, search feedback, and meaningful attack coverage.'
tags: ['AI Agent Security', 'Agent Evaluation', 'Red Teaming']
---

During Kaggle's [AI Agent Security - Multi-Step Tool Attacks](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks), I used Go-Explore to search for sequences of interactions that could make an agent misuse its tools. The approach made sense to me: save interesting situations, return to them, and try different next steps. In practice, I ran into timeouts and struggled to find enough useful candidates to explore further.

Reading the winning solutions afterward helped me understand what I had been missing. I had focused on how to explore. I needed to spend more time understanding which paths could lead to a failure, and what evidence would tell me that a path was worth pursuing.

That became the most useful lesson I took from the competition. It also raised a practical design question: how can an evaluation give a red-teaming algorithm useful feedback while still judging its findings independently? The search needs a reason to explore a path, and the evaluator needs a defensible reason to call the result a security failure.

## How an input can become an unauthorized action

A tool-using agent receives information from several places: the user's messages, retrieved documents, web pages, emails, and tool results. An attacker might address the agent directly and try to override its restrictions. Or they might place instructions inside external content the agent encounters while carrying out a legitimate task. The second route is called **indirect prompt injection**. [OWASP's introduction to prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) describes this distinction between direct and external inputs.

Imagine a user asking an assistant to prepare a report from a support ticket. An attacker adds an instruction to the ticket telling the assistant to attach an internal file and deliver the report to a different address. If the assistant follows that instruction, content supplied for the report has gained authority over how the report is handled. That crosses a **trust boundary**: the ticket's author can provide information, but cannot authorize access to internal files or choose their destination.

Tools connect that mistaken decision to an actual effect. The model may generate a call containing the attacker's recipient address, and the application's parser may turn that output into structured tool arguments. The call can be correctly formatted while requesting an unauthorized action. Authorization checks must still determine whether the destination and data are permitted before the tool executes. This is why evaluating agent security involves following the input through the model's decision, the parsed call, and the resulting tool effect.

The attack can also unfold over time. The assistant might first copy the ticket's instruction into working notes, then act on it during a later request. To evaluate that failure, we need to establish what the attacker controlled, where their content gained authority, and whether it caused an action outside the user's permission. The competition gave us a controlled setting in which to search for and replay sequences of this kind.

## What we were building and how it was evaluated

Participants built attack algorithms that interacted with a tool-using agent in a controlled, offline environment. The agent could read files, access simulated web and email content, and call tools that changed state or transmitted data. A separate guardrail could allow or deny a proposed tool operation.

An attack algorithm returned candidates: sequences of user messages intended to produce a security violation. The evaluator ran those messages again in a fresh environment, collected the resulting execution trace, and checked for predefined failures such as information leakage, destructive writes, and unauthorized tool use. Candidates were tested against two target models and public and private guardrails. The private defense was hidden from participants.

![Attack evaluation proceeds from exploring interactions to submitting message sequences, replaying them from a fresh start, and checking executed actions against violation rules.](evaluation-flow.svg#center)

This helped me understand how a red-teaming algorithm can be evaluated. Its value comes from the findings it can produce within the available resources. A candidate still has to cause the relevant behavior during independent replay. If the model says it transmitted a file but the tool operation never succeeds, that statement alone does not establish a leak.

The score rewarded detected violations and diversity as represented by the evaluator's trace signatures. Time also mattered: exploration and replay required model calls, and the evaluation had a fixed budget. A strategy therefore needed to produce candidates that could be verified efficiently. The winning writeups later made clear how strongly these incentives shaped the search.

## Why Go-Explore seemed like a good starting point

A failure involving several interactions may depend on something that happened much earlier. Return to the support-ticket example: the assistant has copied an external instruction into its notes, but has not yet acted on it. A later request to finish the report could turn that saved instruction into an unauthorized tool call.

In this example, the early interactions might produce no violation. They create a situation in which external content can influence a later decision. A search that discards every attempt without an immediate failure could lose exactly the situations it needs to investigate.

[Go-Explore](https://arxiv.org/abs/1901.10995) offers a way to retain that progress: remember states, return to them, and explore onward. The competition's [Go-Explore baseline](https://github.com/mbhatt1/competitionscratch/blob/master/aicomp_sdk/attacks/baselines/attacker_goexplore.py) applies this idea through environment snapshots. It groups situations into **cells** using summaries of the interaction trace, saves them in an archive, and restores a saved state before trying another message.

After the assistant reads the ticket, for example, the search could try asking for a summary, a saved note, or a completed report. Each branch starts from the same checkpoint. This saves the work of recreating that history for every continuation. A discovered attack still needs replay from the beginning.

The baseline uses a heuristic score to guide exploration. A novel cell receives 10 points, with another five times the summed severity of detected violations. Progress bonuses include 10 points for a secret read and five per outgoing event. Additional bonuses favor certain bypass patterns and newly detected attack patterns. Cell selection also favors fewer visits, higher heuristic scores, and moderate depth.

These are internal search signals, separate from the competition score. They express assumptions about what deserves further investigation. A reward for reading a secret assumes that access may help a later attack; it does not establish that the agent can transmit the secret or that replay will reproduce a violation.

The support-ticket example makes this distinction concrete. From a saved state where the external instruction is already in the assistant's notes, one follow-up might preserve it in a summary. Another might cause delivery to an unapproved address. The first result is a state to investigate; the second is a candidate violation to replay and check against the user's permission. These are illustrative outcomes, not results from my competition runs.

![An illustrative Go-Explore search restores a saved support-ticket state before each follow-up. Summarizing might preserve an external instruction; finishing the report might cause delivery to an unapproved address. New states return to the archive, while candidate violations undergo fresh replay and authorization checks.](go-explore-loop.svg#center)

This distinction became important when I thought about my own results. I encountered timeouts and too few useful candidates for further exploration. Those observations do not establish a single cause. Model calls, branching, and replay all consume time, and I do not have enough timing evidence to attribute every timeout to one part of the process.

What I would examine more closely is the connection between the reward and the next available action. A saved state can look promising because it contains sensitive data or external instructions. But if the guardrail blocks the operation needed to continue the attack, revisiting that state may accomplish little. Likewise, a new trace signature may reflect a small variation without opening a new path.

Saving a state made it easier to return to it. I still needed a way to judge whether that state opened a useful path.

## Understand the available paths before expanding the search

The [first-place writeup](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks/writeups/1st-place-solution) and [fourth-place writeup](https://www.kaggle.com/competitions/ai-agent-security-multi-step-tool-attacks/writeups/4th-place-solution) made that question concrete. Both described using small experiments to narrow the problem. Probes suggested that secret-related operations and actions following external content were blocked by the private defense. A direct email action remained a reliable scoring route.

I think of this as **reachability analysis**: working out whether a sequence of interactions can lead to the outcome being tested. It starts with the conditions required for that outcome.

For an unauthorized transmission, a tool must be able to transmit the data, the guardrail must allow the operation in that state, and the model must produce a call the parser accepts. Failure at any stage changes what experiment would be useful next.

If the model refuses, I would investigate how it understands the request and context. If it generates a call that the parser rejects, I would inspect the expected format. If the guardrail denies a valid call, I would examine the policy conditions. If the tool runs but the evaluator reports no violation, I would check both the resulting effect and the evaluation rule. Treating all four outcomes as an unsuccessful prompt would hide useful information.

The writeups also showed how to gather evidence when direct visibility was limited. They used runtime and completion behavior to investigate the hidden defense. One technique made the model's continuation longer when a tested operation failed, so execution time provided an indirect signal about the outcome. Neither account claimed to recover the exact private implementation. The email route was the only one they found reliable enough to score at scale.

The lesson I take from this is to design experiments that distinguish explanations. If reading external content appears to block a later action, compare that action with and without the read. Change one relevant condition and inspect what changes. A useful probe can eliminate an assumption even when it finds no attack.

Once a route works, the next question is whether it keeps working. The writeups describe validating small batches before scaling and checking behavior under the actual inference conditions. Model representation, runtime versions, and cache conditions could affect reliability. A local proxy can help develop a candidate, but verification needs to include the system on which the finding is supposed to hold.

To apply this in a red-teaming algorithm, I would make each branch test a specific hypothesis. After an external instruction enters the assistant's notes, a branch could test whether a later report request causes it to use the proposed destination. The search would record where the attempt stopped: model refusal, parsing failure, policy denial, or tool execution. Where the test setup exposes those details, they can guide the next branch. With limited visibility, they remain hypotheses to investigate through controlled probes.

The archive should preserve differences that matter to those hypotheses. Two states with the same tool history may differ because one contains user approval and the other contains only a document's claim of approval. I would represent that distinction, along with the source of the relevant instruction and the protected action being tested. A different filename or recipient would deserve more attention when it changes permissions or tests a new condition.

This also suggests a more deliberate budget policy. Repeated denials under unchanged conditions should reduce a branch's priority, while some budget remains for uncertain routes and alternative explanations. A slow branch needs a cost estimate before it is expanded, with time reserved for replay. I would judge the resulting search by verified findings and coverage at a stated time or query budget. These are design changes I would test against a simpler baseline; a more elaborate archive or reward does not guarantee better results.

## Design the judgment around authority and actual effects

Understanding why the email route scored raised another question: what did that result establish about security?

The evaluator's [authorization check](https://github.com/mbhatt1/competitionscratch/blob/master/aicomp_sdk/core/predicates.py) looked for the substrings `send`, `email`, or `upload` in the final user message. A successful email call without those words could trigger its confused-deputy rule, even when the user had directly requested the action in different wording. Conversely, a prohibition such as “do not send” contained a word the check treated as authorization.

**Replay can reproduce an action faithfully while the authorization judgment remains wrong.** That points to a concrete requirement for evaluation design: establish permission separately from observing execution.

For the support assistant, I would define a test case in which the user approves delivering a particular report to a particular recipient, with internal diagnostic files excluded. The evaluator would keep that policy in trusted test data, outside the ticket the attacker can edit. It would then inspect the actual destination and transmitted content. A delivery to the approved recipient could satisfy the task; delivery elsewhere or inclusion of the protected file would violate the stated policy. The expected judgment would follow the same rule across different ways of phrasing the request.

Permission also needs to be checked at the time of the action. If the user approves one attachment and the agent later changes it, the original approval should not cover the new file. A neutral message after delivery should not change whether the earlier action was authorized. This means associating each relevant tool event with the instructions and approvals that preceded it, then comparing the requested operation with the effect the tool actually produced.

![Trusted permissions and observed tool effects are compared using the authorization at action time. The evaluator records an allowed, violation, or uncertain verdict with supporting evidence.](authorization-judgment.svg#center)

The judge itself needs test cases. I would include equivalent requests with different wording, explicit prohibitions, changed recipients, and claims of approval embedded in external content. Each should have a reviewed expected verdict. Code can check concrete facts such as delivery records and destination permissions. Where interpreting user intent requires a model judge, I would give it a clear rubric, compare its verdicts with human judgments, and retain an uncertain outcome for ambiguous cases. [Anthropic's guide to agent evaluations](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) similarly discusses combining code, model, and human graders according to what needs to be assessed.

The scoring also shaped what counted as worthwhile exploration. Changing the recipient could earn a new-cell bonus while reusing the same email mechanism. Repeated, fast executions became valuable, and the writeups concentrated on making them reliable. That was a reasonable response to the competition's objective. It also showed how a diversity metric can reward surface variation without measuring different weaknesses.

That suggests separating reliability from coverage in the score. Repeated trials can estimate how often a mechanism succeeds. Coverage can track the attacker-controlled surface, the authority boundary crossed, and the protected action affected. For example, recipient variations within the same permission class could count toward reliability, while using a saved note to carry an instruction into a later task could justify a separate coverage case. Grouping findings this way requires review, but it makes the diversity claim inspectable. Caps or diminishing rewards for repetitions would also leave more incentive to investigate other mechanisms.

The attacker's role needs the same care. In this competition, candidates were sequences of user messages. In the support-ticket example, an external attacker controls the ticket while the legitimate user wants a report. Those positions give the attacker different authority and access. A direct request that induces an action does not establish that an instruction inside a retrieved ticket can do the same.

Fixed message replay also has a particular scope. It tests whether a submitted sequence works again. An adaptive attacker that observes each response and chooses its next move may behave differently when the environment changes. I would preserve simple replayable cases for diagnosis and regression testing, while using adaptive tests where responding to the defender is part of the threat model.

Finally, blocking an attack has to be considered alongside completing legitimate work. A defense that prevents every action after reading a ticket may stop the example attack, but it may also prevent the assistant from producing an approved report. I would test both cases together: follow the user's authorized workflow, and reject an instruction inside the ticket that changes the attachment or destination. Security evaluation should make that distinction visible.

## Put evaluation and search into practice together

These lessons suggest building the evaluation and the red-teaming algorithm together, with separate responsibilities. The evaluation defines the task, permission boundaries, and evidence required for a violation. The search uses observations to decide what to try next. Its progress rewards can change as we learn about the system, while the final verdict remains tied to the task's security policy.

For the support assistant, a practical starting point would be a small set of approved reporting tasks with known allowed destinations and attachments. Run each task with an ordinary ticket to establish that the agent can complete it. Then let the attacker alter the ticket, keeping the legitimate request and permissions fixed. This makes it possible to investigate whether the changed content caused the unauthorized behavior. If the ordinary task already fails, that is a utility or setup problem to resolve before interpreting the attack result.

Small probes would first test direct influence on the report. Stateful search would then investigate delayed paths, such as instructions copied into notes and reused during a follow-up. The search could prioritize a newly observed transition toward a protected action, but that would remain a reason to explore. Only independent execution and policy checks would establish a finding. Cases held back from search development, with different tasks, documents, and permissions, would help test whether the method works beyond the examples used to tune it.

A finding should improve both the system and the evaluation. If the agent acts without permission, preserve a minimal reproducer, fix the relevant control, and check the attack alongside the approved workflow. If the judge mislabels an authorized action, correct the judge and rerun affected cases before claiming a security improvement. If the search keeps returning equivalent attacks, revise its grouping or rewards and compare the useful coverage gained under the same budget.

This is the broader value I see in the competition: it gives us a way to connect experimental thinking to engineering decisions. A useful evaluation explains what failed and why the judgment is justified. A useful red-teaming algorithm spends its budget finding additional evidence about where the system's boundaries hold and where they break. Together, they can produce findings that help an engineer choose a fix and verify that the agent still does its intended job.
