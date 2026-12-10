---
name: handoff
description: Use when context is large, a session must stop, or work moves to another agent. Compacts the conversation into a short handoff file so a fresh agent can continue.
---

Write `handoff.md` (session memory or repo root, user's choice). Caveman, under 300 words. Pointers over copies: link files, `spec.md`, `decisions.md`, `protected-tests.md`, commits; do not paste diffs or logs.

Sections:

1. **Goal** and who it is for.
2. **State:** done, in progress, not started. Branch, last commit, dirty files.
3. **Decisions** made and why (one line each); `ASSUMED:` items still open.
4. **Next step:** the single next action and the command that proves it.
5. **Do not redo / do not touch:** dead ends tried, protected tests, one-way doors.
6. **Open questions** for the user.

Verify before writing: run `git status` and the last validation command; record the real output, not memory of it.
