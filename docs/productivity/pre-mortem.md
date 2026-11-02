## What it does

`pre-mortem` stress-tests a plan by assuming it already failed. It starts twelve months out: the plan did not work, and the job is to say why. The answer is a Challenge Report rather than a verdict: the assumptions the plan needs to be true, each rated on confidence and on impact if it is wrong, the handful that are low-confidence and high-impact, the dependency chain that has to hold for several of them at once, and what would have to be true in 30, 60 and 90 days to continue rather than kill it.

What comes back is a map of the bets the plan rests on, surfaced so they can be validated, hedged, or accepted knowingly. Unknown risks are the dangerous kind; a named risk is one somebody can act on.

## When to reach for it

Type `/pre-mortem`, or let the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) offer it. It is model-invoked, and its offer is deliberately narrow: one line at the end of the answer you actually asked for, and the full report only once you agree.

| Your situation | Why this skill |
| --- | --- |
| You are about to commit significant time, money, or reputation | Rating the assumptions is cheaper than discovering them at month three |
| The decision is hard to reverse: a public API, a schema migration, a framework or architecture choice, a hire | There is no cheap correction later, so the bet is worth testing first |
| The plan needs several external dependencies to line up | The chain is where plans break, not any single link |
| You are only hearing positive feedback | Nobody has stress-tested it yet, and agreement is not evidence |
| You feel excited about the plan | Excitement is the signal to scrutinise harder, not a reason to skip |

## Prerequisites

None to install, and nothing to write into. It reads the plan from the conversation, and explores the codebase or tools only where a fact underneath the plan needs checking.

## The five steps

1. **Extract the assumptions.** Surface everything the plan needs to be true, grouped by the kind of claim it makes: technical, execution, user, dependency, market, financial.
2. **Rate each one** on two axes: confidence that it is true, and impact if it is wrong.
3. **Map the vulnerabilities**, meaning the low-confidence bets whose failure is critical or high impact. These are the bets the plan is actually making.
4. **Trace the dependency chain.** Which links have to hold at the same time, and which have no slack.
5. **Test reversibility**, then close with kill switches and hardening actions: what would have to be true at a date to continue, and what validation or contingency goes in before proceeding.

Each step and its output format live in the `references/pre-mortem-framework.md` file inside the skill. The template there is the definition of done: a report with an empty kill-switches or hardening section stopped at the vulnerability map.

## Common questions

**Isn't this just a risk register?**

A risk register collects concerns. This rates every assumption on confidence and impact, so the short list that survives is where the plan is genuinely exposed, and it ends in decisions: continue or kill at a date, plus the validations that go in first.

**Does it decide for me?**

No. It surfaces the bets and the evidence behind them. The facts are the agent's job to find; the risk tolerance is yours.

**What if the plan is fine?**

Then say so with reasons. A pre-mortem on a solid plan is short, and a plan that survives the questions is one you can commit to with the risk named.

## It's working if

- You can name the two or three bets the plan rests on, and what breaks if each is wrong.
- Every assumption carries a confidence and an impact, rather than a paragraph of general concern.
- The report ends in kill switches and hardening actions, with a date attached to the continue or kill call.
- Nothing in it rests on a fact the agent could have looked up instead of asserting.

## Where it fits

`pre-mortem` is a **standalone stress test**, not a step in a chain: it can be run against anything from a grilling plan to a hiring decision. [grilling](https://aihero.dev/skills-grilling) and [batch-grill-with-docs](https://aihero.dev/skills-batch-grill-with-docs) both reach for it on decisions that are hard to reverse, and a decision it hardens can still be written up as an ADR under [domain-modeling](https://aihero.dev/skills-domain-modeling). When you are unsure which entry point fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
