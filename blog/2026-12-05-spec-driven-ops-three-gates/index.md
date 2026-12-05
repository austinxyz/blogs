---
title: "Spec-Driven Ops: Three Gates Between a Runbook and Automation"
date: 2026-12-05
authors: [austin]
tags: [ai, devops, sre, spec-driven-development, ops, ai-agents, platform-engineering]
description: "Ops breaks the spec-driven dev loop at the tests. Three gates decide, one runbook at a time, how much authority an AI gets in production."
slug: spec-driven-ops-three-gates
image: ./images/cover.jpg
---

![Engineer facing three gates labeled Executable, Trusted, Declarative](./images/cover.jpg)

I've been writing about spec-driven development for software for the better part of a year. The loop is simple. Write the spec. Write the tests. Let the agent run until the tests pass. Then let an evaluator in a fresh context decide whether it's actually done.

Ops breaks that loop at the tests.

This post is the DevOps and SRE side of that work. It asks how the practices you already have (runbooks, change management, error budgets, progressive rollout) can become the ground that lets an AI act in production without making things worse.

It's a framework, not a result. I'm applying it now, but I haven't taken a runbook all the way through the gates, and I'll say so where it matters. What I can offer is which parts of the loop survive contact with production, which parts don't, and a way to decide, one runbook at a time, how much authority to hand over.

<!--truncate-->

---

## Why You Can't Just Copy the Dev Loop

Five things make Ops different. Each one breaks something the dev loop depends on.

1. **Many changes touch production, and there's no environment to rehearse them in.** The tests I rely on in dev run against something that isn't production.
2. **The work mixes UI steps, scripts, several systems, and many steps.** It can't be fully expressed as code.
3. **Production isn't clean.** You can't assume the infrastructure underneath is healthy. A step that works on paper fails because of something that was already wrong.
4. **Verification isn't a test suite.** When something goes wrong, triage runs on experience. Experience doesn't fit in an assertion.
5. **Changes live inside a change-management process.** There are windows, approvals, and freezes.

Underneath all five sits a sixth: the tolerance for failure is much smaller. In dev, a failing test is cheap. It tells you what to fix, and you rerun it a minute later. In production, the failure can land on the business directly. You can't go red first and fix it afterward. Red to green is a luxury of environments where failing costs nothing.

In my dev workflow, the loop closes because the spec can be turned into tests and an independent evaluator can run them. Take the tests away and the loop doesn't close. That's the starting point.

But the loop has two halves, and only one of them needs the tests.

---

## What Transfers and What Doesn't

My OpenSpec workflow has four phases: Explore, Plan, Apply, Achieve. Going back through my own posts to see what each phase depends on, the split was clearer than I expected.

**Needs runnable tests:** the Apply loop. Red to green, then the evaluator. In my harness, a fresh-context evaluator subagent scores each group on spec fidelity (40%), runtime checks (40%), and code review (20%). It returns pass, retry, or block.

**Doesn't need them:** almost everything around it. Exploring the problem until the requirement is reviewed. Writing a plan a human can review before any work starts. Spec review. The retro that turns mistakes into pitfalls. And in the team version, the governance: branch rules, declared dependencies and conflicts between changes, a status workflow, a definition of done, and a PR review that checks fidelity to the spec.

None of that cares whether the artifact is code. A change plan reviewed before execution, a definition of done enforced at close, lessons written back into the playbook: Ops can have all of it today. It's also the cheapest part to get, and the part where mistakes are cheapest to fix, because they're still on paper.

So the question isn't whether Ops can use spec-driven development. It's which loop you can close, and for which change.

---

## An SOP Is Not a Spec

My first instinct was to say the SOP plays the role of the spec. I now think that's wrong, and it contradicts something I've already argued.

In my [Ops Inflection](/blog/ai-ops-inflection) series I argued for principles over SOPs. In [the Verified follow-up](/blog/ops-inflection-verified) I called an SOP frozen learning: scaffolding for today's models, not the architecture. If the SOP were the spec, I'd be arguing against myself.

The distinction is the one I use in dev. A spec says what must be true when the work is done. It's a set of statements an evaluator can check. The steps live elsewhere, in the plan and the task list. An SOP is steps. It's a how, not a what.

Mapped across:

| Dev (OpenSpec) | Ops |
|---|---|
| Spec: statements that must hold | **Change intent, target state, guardrails, acceptance checks** |
| Design and tasks: the steps | **The runbook**: a candidate SOP where every step carries its own verification and rollback |
| Apply: build, run tests, evaluate | **Execute a step, run its acceptance check, have it checked independently** |
| Achieve: retro, pitfalls, spec update | **Feed deviations back into the runbook and guardrails**, then archive |

The acceptance checks matter most, because they're the closest thing Ops has to tests. They aren't one thing. I find four kinds useful:

- **Preflight:** read-only checks that the system is in the state the runbook assumes. This is where "production isn't clean" stops being a surprise and becomes a recorded precondition.
- **Preview:** a dry run, a plan, a diff. What the change would do, before it does it.
- **Postflight:** health checks and metrics after the step, compared against what should be true.
- **Rollback trigger:** the condition under which you stop and undo, written down before you start.

With those in place, "verification is hard" becomes narrower. Verifying that a change landed is something you can define. Triaging a novel failure is not. I'm leaving that to the principles and validation-agent work in the Ops Inflection posts. This post is about changes, not incidents. Some practitioners argue that even diagnosis should run through structured runbooks rather than open-ended reasoning. The evidence I've seen points both ways, and I covered it in the [Verified follow-up](/blog/ops-inflection-verified). I'm keeping it out of scope here.

Change windows turn out to be a feature. Spec review is the change review. Apply only runs inside the window. The definition of done is change closure. Ops already has the gates that dev teams spend months building.

---

## The Three Gates

Automation in Ops usually gets planned as a timeline: manual this quarter, scripts next quarter, platform the quarter after. I think that's the wrong unit. The unit is the runbook. Each runbook earns its way through three gates, and each gate hands over a specific kind of authority.

**Gate 1: Executable.** The runbook becomes something an AI can act on.
- Every step has a verification and a rollback.
- It has run clean several times in a row, with no deviations.
- Each step maps to a command that supports a dry run, returns structured output, and is idempotent.
- Success is machine-checkable, not "someone looked at it."
- *What changes hands:* the AI drafts the commands, then executes them with a human approving each step. Read-only first, then reversible writes.

**Gate 2: Trusted.** The AI's authority grows inside the runbook.
- In shadow mode, what the AI proposes matches what the human actually did, at an agreed rate.
- It runs under a least-privilege identity, with a full audit trail, and it can't approve its own actions.
- The blast radius is capped, and the rollback conditions are enforced by the platform, not by the prompt. An approval that lives only in the agent's instructions isn't a control.
- The error budget decides when to loosen the leash.
- *What changes hands:* a human approves the whole plan once, not every step.

**Gate 3: Declarative.** The change stops being a procedure and becomes a platform capability.
- It happens often enough to justify the investment.
- The platform exposes desired state and reconciles toward it.
- Failure rolls back on its own.
- Someone owns it.
- *What changes hands:* humans stop executing it.

Gate 1 is mostly about the runbook. Gate 2 is about trust. I'd tie it to the error budget from the SRE playbook, which I leaned on in [DevOps at Scale](/blog/2026/04/26/devops-at-scale) and again in the Ops Inflection posts: an AI that stays inside the budget earns more room. Gate 3 is about the platform, and an Ops team can't get there by writing more scripts. That's the difference I described in [Ops thinking versus platform thinking](/blog/2026/03/16/platform-engineer-vs-ops-engineer). Automation solves a problem. Abstraction solves the class.

One refinement. Authority is granted per runbook, but a runbook is only as autonomous as its riskiest irreversible step. If step six can't be undone, step six sets the ceiling for the whole procedure.

---

## Where This Sits Among the Autonomy Ladders

I'm not the first to propose graduated authority for AI in operations. Google's SRE team describes [five levels](https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/), from fully manual to fully automated, and starts an agent at the level where a human approves every action. Vendors and practitioners have published their own ladders. [Rootly's](https://rootly.com/ai-sre-guide/maturity-model) stops at a narrow, reversible level on purpose. [IAN's](https://iancloud.ai/blog/ai-sre-graduated-autonomy-recommend-to-auto-remediate-2026) promotes runbooks one at a time through recommend-only, approved, and automatic modes.

The common ground is real. Start read-only. Keep a human approving in the middle. Treat reversibility and blast radius as the deciding factors. Promote on evidence.

Four things differ here.

- **The gates look at the runbook first.** A runbook without verification and rollback doesn't reach Gate 1, however well the AI performs on it. Most ladders grade the agent. These grade the thing the agent is given.
- **The runbook has a spec behind it.** Intent, target state, guardrails, and acceptance checks sit outside the steps, so there's something to check the steps against.
- **There are two release valves, not one.** One is how often the AI's proposals match what a human actually did. The other is whether the service's error budget can absorb a mistake. The first asks if the AI is reliable. The second asks if now is a safe time to trust it.
- **The destination is a classification, not the top rung.** More on that next.

One habit I'd drop. Several of these ladders attach calendars to the rungs, with months or years per stage, even where the promotion criteria are measured. A runbook that has earned Gate 2 doesn't need to wait for a quarter. One that hasn't won't be ready because a quarter passed.

---

## Most Runbooks Should Stop Early

This is the part I'd push hardest. Stopping early isn't failure.

Sort every runbook by three questions. How often does it run? What's the worst case if it goes wrong? Can the result be verified without a person's judgment?

| Frequency | Risk | Machine-verifiable | Where it should end up |
|---|---|---|---|
| Low | High | No | Stay human-executed, with a reviewed plan and checked steps. Gate 1 at most |
| Medium | Moderate, reversible | Yes | Gate 2: AI-executed, human-approved |
| High | Bounded and well understood | Yes | Gate 3: a platform capability |

A rare, high-stakes change that only an experienced engineer can judge is well served by a good plan and a disciplined review. Forcing it through all three gates would add risk, not remove it.

Some ladders point the other way and treat the top rung as where routine work should end up. For routine, reversible, well-instrumented changes, I agree. The table above says so. My quarrel is with the word "routine," which does too much work. Plenty of changes feel routine because they're familiar, not because they're verifiable.

---

## How This Goes Wrong

Four failure modes are worth naming. Each has a source in work I've already written about.

- **Automating an unstable runbook.** If the steps still drift from run to run, you're encoding the drift. That's why Gate 1 asks for clean repeats.
- **Approval that's a rubber stamp.** In the Verified post I argued that today a human reviewer is effectively the validator. If the human just clicks approve, there's no validator at all.
- **Metrics that get gamed.** In the Contested post, the lesson was that a single number is a stand-in for the real target, and agents find the gap. Postflight needs several signals, and ideally an independent check.
- **Scripts that nobody owns.** An automated runbook with no owner and no review date becomes the next black box nobody dares to touch.

---

## What the End State Looks Like

I want to be careful about what I claim here.

At a previous company I helped build a platform for upgrading Kubernetes across 200+ clusters and 5,000+ applications. I wrote about it in the [Ops-to-Platform post](/blog/2026/03/16/platform-engineer-vs-ops-engineer). AI played a part in it, but only a part. It's the clearest picture I have of what Gate 3 looks like once a class of change is standardized, and it shows where AI got in first.

- Every customer patch was written down in a structured form: description, core requirements, design rationale, test cases.
- Validation was a platform. Candidate-version clusters were opened to each internal platform team, and the teams owned their own test cases and metrics.
- Deployment was a platform. Staged rollouts, configurable strategies, automatic rollback gates.
- When a new Kubernetes version dropped, AI generated upgrade PRs for some of the patches, working from each patch's structured spec and the new version's changelog. Not all of them, and a human reviewed every PR it generated.

Two engineers ran two major upgrades a year across those clusters, with no incidents.

Look at where AI worked. The production-facing steps, validation and rollout, ran on the platform's own automation. AI took the one step whose artifact was code, with a structured spec and test cases to check the result against. That's the dev loop. It closed for the same reason it closes in my OpenSpec workflow: there was something to verify against. And a person reviewed every PR, which is the arrangement I described in the Verified post. Today, the human is the validator.

What I haven't done is the bigger thing: handing the production-facing steps of an Ops project to AI the way an agent owns a feature in my dev workflow, end to end. That's the goal, and it's the gap the three gates are meant to close. I'm not claiming I've closed it.

---

## What I Haven't Done

The three gates are a way to organize a decision. I'm confident about their shape because the pieces are real. The dev loop is something I run daily, and the end state is something I've seen. What's untested is the path between them for AI-assisted Ops work. I'm working through that path now, but I haven't taken a runbook all the way along it.

When I have numbers (steps per change, deviations per change, how often a human had to make a judgment call), I'll write them up. Until then, treat this as work in progress with a decent paper trail.

If you run Ops, here's a question to take back to your own runbooks. For the three changes your team makes most often, can you write down, in advance, the check that proves each one worked? If you can't, you've found the first thing to build. It isn't a script.

---

## References

**My earlier posts**

- [The Ops Inflection: How AI Is Converting Open Problems Into Closed Ones](/blog/ai-ops-inflection): principles over SOPs, and where the TOIL wall sits.
- [The Ops Inflection, Verified](/blog/ops-inflection-verified): the validation agent, and why a human reviewer is the validator today.
- [The Ops Inflection, Contested: Who Verifies the Verifier](/blog/ops-inflection-contested): why a single metric gets gamed.
- [How Ops Engineers Can Stay Relevant in the Age of AI: Becoming a Platform Engineer](/blog/2026/03/16/platform-engineer-vs-ops-engineer): the Kubernetes upgrade platform, and automation versus abstraction.
- [DevOps Is a Culture, Not a Team: What I've Learned Building at Scale](/blog/2026/04/26/devops-at-scale): error budgets and DevOps practice at scale.
- [Stacking OpenSpec and Superpowers: A Combined SDD Workflow](/blog/openspec-superpowers-combined): the dev loop this post starts from.
- [OpenSpec + Superpowers, Then I Added a Harness](/blog/openspec-superpowers-harness): the fresh-context evaluator and its scoring.
- [OpenSpec + Harness, Then We Added Engineers](/blog/openspec-harness-team-workflow): the team version, with branch rules, a status workflow, and a definition of done.

**Elsewhere**

- [OpenSpec](https://github.com/Fission-AI/OpenSpec): the spec-driven development tool behind the workflow described here.
- [Google SRE on AI for reliable operations](https://sre.google/resources/practices-and-processes/ai-engineering-reliable-operations/): five levels of autonomy, from fully manual to fully automated.
- [Rootly's AI SRE maturity model](https://rootly.com/ai-sre-guide/maturity-model): a ladder that stops at a narrow, reversible level on purpose.
- [IAN on graduated autonomy for AI SRE](https://iancloud.ai/blog/ai-sre-graduated-autonomy-recommend-to-auto-remediate-2026): per-runbook promotion from recommend-only to automatic.
