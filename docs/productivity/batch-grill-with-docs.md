## What it does

`batch-grill-with-docs` is [grilling](https://aihero.dev/skills-grilling) carried past the plan. It runs the same interview in working-directory batches, keeps it running while the code is written, and leaves what it settles in the repo as it goes: confirmed terms in `GLOSSARY.md` and qualifying decisions as ADRs, through the [domain-modeling](https://aihero.dev/skills-domain-modeling) discipline.

Its defining move is that implementation does not end the interview. Writing code is the cheapest way to discover facts, so the **design tree** grows back as the work proceeds, and a question the work raises and only you can settle gets a round of its own rather than an assumption. The observable surface is planned work for the same reason: a log line, a file format or an error string the change alters is a decision to make up front, not one to discover mid-build.

## When to reach for it

Type `/batch-grill-with-docs`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it when a plan is big enough that decisions will still surface after the agreement. It writes files, so it wants a working directory.

| You have | Reach for |
| --- | --- |
| A plan to stress-test, with no repo to write into | [grill-me](https://aihero.dev/skills-grill-me): the same interview, saving nothing |
| A planning grilling inside a repo, settled in one session | [grill-with-docs](https://aihero.dev/skills-grill-with-docs): the same interview, leaving `GLOSSARY.md` and ADRs behind |
| A build whose decisions will keep surfacing after the plan is agreed | this skill: the same interview, still open once implementation starts |
| An effort too big to hold in one session | [wayfinder](https://aihero.dev/skills-wayfinder): a map of decision tickets, each resolved by a grilling |

## Prerequisites

A working directory it can write into. Confirmed terms go to the correct-scope `GLOSSARY.md` and qualifying decisions to ADRs, so there has to be a project to keep them.

## What keeps the loop from running forever

Three gates do the work, and each exists because mid-build rounds are the normal case rather than a failure.

- **The plan still ends at a confirmation.** A round can settle its own questions without settling the plan, so silence never authorises the build.
- **Only the blocking questions come back to you.** Everything else stands at its recommendation, which is what keeps a mid-build round short enough to answer.
- **The observable surface is planned once.** It belongs in the planning frontier, so a later round only reopens what the code actually changed, not what nobody thought about up front.

## Common questions

**What if I don't answer a question?**
It stands at its recommendation. Anything blocking was labelled as blocking, and that label is the only thing that holds the round open. Silence never approves the plan.

**How is this different from `grill-with-docs`?**
`grill-with-docs` is the one-shot front door: a planning interview that leaves `GLOSSARY.md` and ADRs behind. `batch-grill-with-docs` is the same interview in batch rounds, and it stays in the loop afterwards, so decisions the code surfaces mid-build still get a round rather than an assumption.

**It kept asking questions long after we agreed the plan.**
That is the skill working, up to a point. Writing code is how the tree grows, so a question the work raised and only you can settle belongs in a round of its own. If it never stops, the scope was too big: break the work up and batch-grill the pieces.

## It's working if

- A round arrives as a numbered batch, each question with its recommended answer, and you answer only what matters to you; the rest stand as recommended.
- Anything blocking is flagged as blocking, and nothing changes an interface or is hard to reverse without one.
- A round waits for its lookups instead of arriving in pieces as each report lands.
- Confirmed terms appear in `GLOSSARY.md` and hard-to-reverse calls as ADRs without you asking.
- It stops at the agreed plan and asks for confirmation before writing code.

## Where it fits

`batch-grill-with-docs` is a **reach-for-it-anytime loop**, not a single chain step: it spans the planning interview and the implementation that follows, because implementation is where the tree grows back. It sits on the same [grilling](https://aihero.dev/skills-grilling) primitive as [grill-me](https://aihero.dev/skills-grill-me) and [grill-with-docs](https://aihero.dev/skills-grill-with-docs), runs [domain-modeling](https://aihero.dev/skills-domain-modeling) as it goes, and reaches for [pre-mortem](https://aihero.dev/skills-pre-mortem) on decisions that are hard to reverse. When you are unsure which entry point fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
