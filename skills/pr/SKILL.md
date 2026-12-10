---
name: pr
description: Use when writing a PR body or change summary for review. Smallest visual that shows the change, before/after evidence, and a merge-danger call.
---

Reviewer reads this, not the diff first. Use `GLOSSARY.md` terms. No preamble.

```markdown
## Summary
<smallest visual that makes the change clear>

## Evidence
- **Before:** <failing test, old output, screenshot>
  **After:** <passing test, new output, screenshot>
- **Demo:** <path to demo notebook (`demo-notebook`), how to run>

## Merge Danger
**Door:** one-way | two-way
**Blast radius:** <one word: none / module / consumers / data / users>
<optional: what breaks, rollback>
```

## Summary visual

Pick one, keep only what answers the reviewer's question:

- logic: pseudocode, `diff` of the changed branch
- runtime flow: call tree, with `diff` markers for added/removed calls
- structure: shallow file or component tree
- interaction: Mermaid `sequenceDiagram`
- mostly new code: show the whole block

## Evidence

- Execution evidence (command and quoted output) over prose. Regression fix: show red without the fix, green with it.
- Visual change: screenshot.
- Nothing runnable: say `no runtime evidence` and why.

## Merge danger

- **One-way door:** destructive, migration, public contract, deleted data, sent messages. Say how it is undone, or that it cannot be.
- **Two-way door:** revert restores prior state.
- Blast radius: who or what else breaks. Small-looking change in shared code: name what you ran to check neighbors (callers, tests), not what you assume.

Fill from real runs. Never write "should be fine".
