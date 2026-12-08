---
name: improve-codebase-architecture
description: Scan a codebase for deepening opportunities (shallow modules to merge behind a small interface), present candidates, then grill the chosen one. Use when the user asks to improve architecture, find refactors, reduce complexity, or make the code easier to test and navigate.
disable-model-invocation: true
---

Surface architectural friction; propose **deepening candidates**. Survey, not rescue. Load `codebase-design` (vocabulary, use exactly) and read `GLOSSARY.md` + ADRs of the area first. Do not re-litigate ADRs.

## 1. Scope, then explore

- User named an area: take it.
- Else `git log --oneline` back a good stretch; hot spots (files that keep changing) first. Scattered changes: widen.

Spawn a sub-agent (fresh context) to walk the code organically. Note friction:

- Understanding one concept needs bouncing between many small modules.
- Shallow modules: interface nearly as complex as implementation.
- Pure functions extracted for testability, bugs live in the callers (no locality).
- Tightly coupled modules leaking across seams.
- Untested or hard-to-test through the current interface.

Apply the **deletion test** to each suspect: concentrates complexity = candidate; just moves it = skip.

## 2. Present candidates

Write a markdown report to the OS temp dir (not the repo) and give the path. Per candidate:

- **Files**
- **Problem** (friction, in locality/leverage terms)
- **Solution** (plain words; no interface yet)
- **Benefits** (locality, leverage, which tests become simpler, which old tests get deleted)
- **Dependency category** (see `codebase-design`)
- **Strength**: Strong / Worth exploring / Speculative

Mermaid before/after diagram where structure is graph-shaped. End with **Top recommendation**. Domain terms from `GLOSSARY.md`, architecture terms from `codebase-design`. Candidate contradicting an ADR: surface only if the friction justifies reopening; mark it.

Do NOT propose interfaces. Ask: "Which of these to explore?"

## 3. Grill the pick

Load `grill-me` and `domain-modeling`. Walk the tree: constraints, dependencies, shape of the deepened module, what sits behind the seam, which tests survive. Inline: new concept gets a glossary entry; fuzzy term gets sharpened; load-bearing rejection gets an ADR offer. Alternative interfaces wanted: `codebase-design` "design it twice".

Output of the grill: a `spec.md` for `delegated-delivery`. Run this skill every few days on active code.
