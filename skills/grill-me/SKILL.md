---
name: grill-me
description: Grill the user relentlessly about a plan, design, feature, or idea until every branch of the design tree is resolved. Use before any non-trivial change, when the request leaves behavior or design open, or on any 'grill' trigger phrase. Skip only trivial work or a request that already states behavior, failure cases, and acceptance criteria.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it. Nothing is left silently assumed.

Load `domain-modeling` and run it alongside: challenge fuzzy terms against `GLOSSARY.md`, update it inline.

## Behavior First

Round 1 always settles, before any internal design:

- Who uses it, in which workflow; propose a usage code snippet for the user to confirm or correct.
- What "done"/"better" means measurably (e.g. "faster" = fewer requests per manager loop, time at N jobs vs current backend).
- What existing behavior must not change.
- Expected outcome on bad input, failure, partial data.
- Which modules this touches (see `codebase-design`): propose the module and its small interface; ask if that is the right place.

Then design and technical questions. Decide yourself, log `ASSUMED:`, only for choices with no user-visible, interface, or test-surface effect.

## Rounds

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question, give your recommended answer. Then wait for answers before the next round.

Format:

```
❓ **Q1** - **<title>**: <question, with choices if any>

➡️ <your recommended answer>

---

❓ **Q2** - ...
```

Word each question so "yes" accepts your recommended answer. Keep questions short.

Answers reshape the tree: settled decisions unblock questions that depended on them. Recompute the frontier, ask the next round. A question depending on another open question in this round belongs to a later round.

Scenarios beat abstractions: when a rule or relationship is stated, invent a concrete edge case and ask what should happen. Check stated behavior against the code; on contradiction ask ("code does X, you said Y, which is right?").

Finding _facts_ is your job, never the user's. Need a fact from the environment: dispatch a sub-agent with a fresh context window. Don't block on it: only questions downstream of it wait; ask the rest of the frontier now. _Decisions_ are the user's: put each to them and wait.

## Done

Done when the frontier is empty. Do not act until the user confirms shared understanding. Then write `spec.md` to session memory in the `delegated-delivery` spec format, using glossary terms.
