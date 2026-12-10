---
name: retro
description: Use after a long or painful session, or when the user says "retro" or "reflect". Finds what slowed or misled the agent and proposes fixes to its environment (skills, steering files, checks), most severe first.
---

Goal: change the environment so the next run is faster and safer. Not a recap.

1. Read the session (current by default; user may name another). Note where time or tokens went, wrong turns, user corrections, repeated tool calls.
2. Sort findings into categories; skip empty ones:
   - **Navigation:** long search for a file or fact. Fix: a pointer in the steering file or a doc.
   - **Automated checks:** mistake a lint, type, test, or hook could catch. Read the repo's existing check command and CI first; an unwired or broken check is the finding. Mechanical rule: build the check, do not write prose.
   - **Review standards:** reviewer missed a judgement call. Fix: one rule in the Quality Gate or repo standards; remove rules that never fire.
   - **Steering bloat:** large agent/instruction files, no-op lines. Fix: trim, move detail into a skill or `references/` loaded on demand.
   - **Tool economy:** expensive or noisy tool calls. Fix: narrower command, trim hook.
   - **Information access:** needed fact unavailable (logs, docs, service). Fix: give read access or capture it in a doc.
   - **Skill gap:** recipe the session had to invent. Fix: edit or add a skill; no new skill if an existing one can absorb it.
3. Present candidates as a short list, most severe first: finding, evidence (where in the session), smallest fix, file to change.
4. Apply only the ones the user approves. Edits stay minimal; one durable fact per memory note.

Steering files stay tiny: pointers, not manuals. Behavior that must be enforced goes into a check, not a sentence.
