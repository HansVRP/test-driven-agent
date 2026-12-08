---
name: codebase-design
description: Vocabulary and rules for deep modules. Use when designing or restructuring code, adding a new module, choosing where a seam or test goes, making code testable or easier for agents to navigate, or when another skill needs the deep-module terms.
---

Design **deep modules**: a lot of behavior behind a small interface, at a clean seam, testable through that interface. Use these terms exactly; do not drift to "component", "service", "API", "boundary".

## Terms

- **Module**: anything with an interface and an implementation. Function, class, package, slice.
- **Interface**: everything a caller must know: signature, invariants, ordering, error modes, config, performance. Wider than the type signature.
- **Implementation**: the body behind the interface.
- **Depth**: behavior a caller or test gets per unit of interface learned. Deep = much behavior, small interface. Shallow = interface nearly as complex as the implementation.
- **Seam**: where an interface lives; where behavior can change without editing in place.
- **Adapter**: a concrete thing satisfying an interface at a seam (role, not substance).
- **Leverage**: what callers get from depth. **Locality**: what maintainers get: change, bugs, knowledge concentrate in one place.

## Principles

- Depth is a property of the interface, not the implementation. A deep module may be built from small private parts.
- **Deletion test**: delete it in your head. Complexity vanishes: it was a pass-through. Complexity reappears across N callers: it earns its keep.
- **The interface is the test surface.** Tests cross the same seam as callers. Need to test past the interface: wrong shape.
- **One adapter = hypothetical seam, two = real.** No port unless production plus a test adapter (or two real variants) justify it.
- Internal seams stay private; do not widen the interface because tests use them.
- Pure helpers extracted only for testability, with bugs hiding in how they are called: no locality. Merge.

When designing an interface ask: fewer methods? simpler params? more complexity hidden inside?

## Testability

1. Accept dependencies, do not create them (`process(order, gateway)`).
2. Return results, do not mutate.
3. Small surface: fewer methods = fewer tests; fewer params = simpler setup.

## Dependency categories (deciding how to test a deepened module)

1. **In-process** (pure, in-memory): merge modules, test through the new interface. No adapter.
2. **Local-substitutable** (stand-in exists: in-memory FS, SQLite/PGLite): test with the stand-in; seam stays internal.
3. **Remote but owned**: port at the seam; production adapter + in-memory adapter.
4. **True external** (third party): inject as a port; test with a fake adapter.

Testing deepened code: **replace, don't layer.** Delete old tests on the shallow modules once tests at the new interface exist. Tests assert observable outcomes; they survive internal refactors.

## Design it twice

New or contested interface: spawn parallel sub-agents (fresh context), each told to design it a radically different way (minimal interface, flexible, common-case-optimized). Compare on depth, locality, seam placement, then recommend one.

Recommend; do not implement from this skill. Use `ponytail` for the change itself; ponytail never justifies a shallow module.
