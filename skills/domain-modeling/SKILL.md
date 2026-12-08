---
name: domain-modeling
description: Build and sharpen a project's shared language. Use when terms are fuzzy or overloaded, when grilling a plan, when naming modules or tests, or when writing or editing a GLOSSARY.md or an ADR. Reading GLOSSARY.md for vocabulary needs no skill; this is for changing the model.
---

Shared language = short, exact words. Agent and user use the same term for the same thing in talk, code, tests, names. Fewer words, fewer tokens, easier navigation.

## Files

In the target repo (not this plugin):

```
GLOSSARY.md          domain terms only
docs/adr/0001-*.md   hard decisions
```

Multiple contexts: `GLOSSARY-MAP.md` at root points to per-context `GLOSSARY.md` and `docs/adr/`. Create files lazily, on the first term or decision.

Every skill and agent: read `GLOSSARY.md` and relevant ADRs first. Use its terms in replies, names, test names. Don't invent synonyms.

## During a session

- **Challenge against glossary**: user term conflicts with glossary: say so now. "Glossary: 'cancellation' = X. You mean Y?"
- **Sharpen fuzzy terms**: propose one canonical term. "'account': Customer or User?"
- **Concrete scenarios**: invent edge cases that force precise boundaries between concepts.
- **Cross-reference code**: user states how it works: check the code. Contradiction: surface it.
- **Update `GLOSSARY.md` inline** the moment a term resolves. Do not batch.

`GLOSSARY.md` format: `**Term**: one-sentence definition. _Avoid_: synonyms.` Group by area. No implementation details, no spec, no scratch notes.

## ADRs, sparingly

Offer an ADR only when all three hold:

1. Hard to reverse.
2. Surprising without context.
3. Result of a real trade-off between genuine alternatives.

Format: title, status, context, decision, consequences; a few lines each. Also offer one when the user rejects a candidate for a load-bearing reason, so future reviews don't resurface it. Skip ephemeral reasons ("not now").
