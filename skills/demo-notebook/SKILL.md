---
name: demo-notebook
description: Use after implementing any change the user can see or call (CLI, API, function, UI, data output, agent behavior). Produces a runnable Jupyter notebook that exercises the real behavior so the user can try it, instead of only reading a summary.
argument-hint: "Change to demonstrate"
---

Summaries are not proof. The user must be able to run the change.

## When

- Required: any non-trivial change with user-visible or caller-visible behavior.
- Skip: docs-only, internal refactor with no observable change (say so in one line). Not a Python repo or no notebook tooling: use a runnable script `demo/<topic>.py` with the same sections.

## Notebook

Path: `demo/<topic>.ipynb` in the target repo (use the repo's convention if one exists). Create with the notebook tools, run every cell, keep outputs.

Cells, in order:

1. **Goal** (markdown): one paragraph, who uses it, what changed. Use `GLOSSARY.md` terms.
2. **Setup**: imports, config, fixtures. Real code paths. Fakes only at external boundaries (network, clock, paid APIs); name them.
3. **Happy path**: the usage example from `spec.md`, written as the user would call it. Print the result.
4. **Before / after**: same input against the old behavior (git stash, base ref, or recorded output) and the new. Skip only when nothing existed before.
5. **Failure cases**: one cell per acceptance-criteria error path. Show the actual error or rejected result.
6. **Try it yourself**: one cell with editable parameters at the top and a short comment on what to vary.
7. **Checks**: asserts for each acceptance criterion. Last cell is green or the demo is not done.

## Rules

- Call the public interface. No private helpers, no reimplemented logic in cells.
- Output visible: print full relevant state, not "ok".
- No secrets in cells or saved output. Credentials from env; if missing, a cell that says exactly what to set. Never run external/paid/destructive calls without asking first.
- Deterministic and re-runnable top to bottom; clean up what it creates.
- Short markdown between cells: what to look at. No narration of obvious code.
- Run it fresh (restart kernel, run all) before claiming it works. Failing cell: fix the cause or report it; never delete the cell.

## Prototype mode

Before implementing, when a design question (state model, API shape, output format) is cheaper to try than argue. Same notebook habit, different contract:

- State the question in one line and what answer would change the design.
- Throwaway: name `prototype_<topic>.ipynb` or put it in `proto/`; never on main.
- Variants side by side on the same inputs; print full state after each step; no asserts, no polish, no abstractions; no persistence unless that is the question.
- Python first: notebook cells or a plain script. Interactive question: `ipywidgets` or a throwaway Streamlit/Gradio script. Never HTML unless the user asks.
- Finish with the verdict and the variants; ask the user to pick (recommend one). Fold only the decision into real code, log it in `decisions.md`, then delete or branch the prototype. The later demo notebook is built fresh against the real implementation.

## Report

Final answer: notebook path, how to run, which cells show before/after, anything that could not run (`BLOCKED:` with the reason).
