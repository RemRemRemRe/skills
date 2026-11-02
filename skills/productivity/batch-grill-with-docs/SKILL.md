---
name: batch-grill-with-docs
description: "Batch-grill a plan or design by its current decision frontier: numbered rounds of recommended answers, glossary and ADRs written as decisions settle, and a fresh round whenever implementation raises a decision. Use when a plan's decisions will keep surfacing after it is agreed; for a one-shot interview, use grilling."
---

# Batch Grill with Docs

Call the Skill tool with "grilling". It owns the interview: the rounds, the design tree, the frontier, the question format, the split between facts and decisions, and holding a round until its lookups report.

Read the repository, source and tools before the first round, so that round is asked against real facts. Everything below is this skill's own addition.

**Docs as you go.** After each round, call the Skill tool with "domain-modeling". A confirmed term goes into the correct-scope `GLOSSARY.md` at once, and `domain-modeling` decides whether the decision has also earned an ADR.

**Score only the close calls.** On a genuinely close or high-stakes call, put a 0.0 to 10.0 score on each option and name what would raise the best one. Clear-cut questions get no scores.

**Implementation does not end the interview.** Writing code is the cheapest way to discover facts, so the tree grows back as you execute. When the work raises a question that is the user's to decide, open a new round in the same format instead of assuming an answer or dropping in an unstructured one-off.

**The observable surface is planned work.** Every log line, file format, public signature, error string or console output the change alters belongs in the frontier while planning. Mid-build, only code that actually changes one reopens a question that was already settled.

**Re-enter only for questions `grilling` would mark blocking.** A local, cheaply reversible choice is yours to make, and you state it in one line in your next report. Growing the tree is not revising it: a settled node that turns out wrong means re-confirming its downstream, and superseding the ADR if one recorded it.

**An open decision blocks only its own downstream work.** Advance the independent branches, park the work at a compiling, testable point, and wait.

**Confirmation stays scoped.** An extension round needs its own decisions settled, and a bare "continue" settles the open ones by their recommendations, never the plan.

Stop the planning phase when no unresolved decision or evidence blocker remains: summarize the consensus, ask for explicit confirmation, and implement nothing before it. Before handing that plan back, call the Skill tool with "pre-mortem"; its own gate decides whether the full report gets produced. Once implementation is authorized, stop only when the work is finished and every decision is settled, by answer or by its stated recommendation. A round opened mid-implementation is a normal waypoint, not the end of the session.
