---
name: agentic-code-review
description: Breadth-first logic-bug hunt across a codebase. Map the seams where assumptions cross, build an explicit hypothesis ledger with a cheapest-disproof per entry, probe with real inputs through valid entry points, and hand off the 0 to 3 highest-value candidates for proof-based auditing. Use when asked to review or audit code, to scan a diff, or to triage a module before a deep audit. Do NOT use for proving specific invariants (use informal-correctness-proof), and do NOT trigger for style, linting, formatting, or refactoring.
license: MIT
---

# Agentic Code Review

Recall first, verdict never. The deliverable here is a **falsifiable hypothesis ledger**, not a conclusion
about correctness. Cheap breadth now; proof costs later, and only where it pays.

## Relationship to the deep audit

This skill produces candidates. `informal-correctness-proof` spends the expensive part — invariants,
lemma-by-lemma proof, counterexample PoCs — on the few candidates worth it.

Do not write proofs here. Do not upgrade yourself mid-session either: a long context that already read
fifteen files is the worst possible starting point for a proof (confirmation bias and attention decay
are already baked in). Hand off to a fresh session or a sub-agent using `.audit/hypotheses.md`.

## What is banned here

- No proofs, no probability language, and no "verified" for anything you only read.
- Never treat a passing test suite as evidence that a path is sound. Running tests is allowed as a
  *probe* (see Step 3); citing them as a *conclusion* is not.
- Never rank by how confident you feel. Rank by consequence × reachability.

## Step 1: Map the attack surface

Walk these nine seams and write one line each saying where this seam lives in *this* repo
(`file:line`), or "not applicable". Do not write a generic essay per seam.

1. **Trust boundary** — untrusted input entering, and where validation actually happens.
2. **Parser / serializer** — round-trip, truncation, encoding, empty and one-element cases.
3. **State machine** — legal transitions, illegal ones, and who can drive them.
4. **Concurrency** — shared mutable state, lock order, reentrancy, partial failure.
5. **Arithmetic and units** — widths, signedness, overflow, rounding, unit mixing.
6. **Authorization ordering** — checks relative to side effects, and after partial completion.
7. **Error path** — cleanup, rollback, sentinel returns, and what the caller assumes on failure.
8. **Lifetime and resources** — ownership transfer, aliasing, close/double-close, cancellation.
9. **Configuration and defaults** — missing value, ignored field, and defaults that differ per
   build mode (`NDEBUG`, overflow checks, feature flags).

## Step 2: Build the hypothesis ledger

One line per hypothesis, fixed fields:

```
H<n> | <file:line> | <falsifiable claim> | <why it looks wrong, with quoted code> | <cheapest disproof> | <impact if true> | <reachability>
```

Rules that make the ledger usable:

- The claim must be falsifiable: some concrete input or scenario can refute it. If you cannot state
  what would falsify it, it is not a hypothesis — delete it.
- `cheapest disproof` is mandatory: the single probe (one input, one caller search, one diff read)
  that would settle it. No probe → delete the entry.
- Cite code for every entry. An entry with no quoted source line cannot be triaged and will be dropped
  at the human checkpoint.
- If you disprove your own hypothesis, record the disproof. Do not quietly delete it: the record of
  what you ruled out is what keeps the surviving entries credible.

## Step 3: Probe, cheaply

Probes are **shallow by design**: they confirm or refute whether a path, entry point, or guard exists and behaves the way the hypothesis claims. That is one round, not an investigation. The moment a hypothesis needs multi-step reasoning, repeated PoC debugging, or a bespoke harness to settle, stop probing — record it in the ledger and recommend it for escalation to the deep audit. Depth here is a failure of this skill, not extra credit.

Allowed and expected:

- Run existing test cases as **entry-point constructors and fixtures**, and treat a failing existing
  test as a captured counterexample.
- Run minimal inputs through public entry points and observe actual behaviour.
- Search callers, shared state, and configuration to test whether a hypothesis is reachable.
- Read version history for the shape of previously fixed bugs in the same module.

Not allowed:

- Running the suite and concluding "this path is fine".
- Presenting a probe result as confirmation of a *proof*. A probe refutes; it does not verify.

## Step 4: Triage and handoff

1. Sort by **impact × reachability**, not confidence.
2. Recommend **0 to 3** escalation candidates, each with: why it earns proof cost, and 1 to 3 candidate
   invariants in falsifiable form. Zero is a legitimate answer.
3. Write `.audit/hypotheses.md`. Warn that `.audit/` should be gitignored, or write outside the working
   tree if the user prefers a clean tree.
4. Report: surface map (compressed), ledger, escalation shortlist, and what you explicitly ruled out.

## Gotchas

- **A ledger is not a verdict.** Ordering by confidence, or calling the shortlist "the bugs", turns a
  triage artifact into a fake report.
- **Do not stop at categories.** "This module has concurrency, concurrency is dangerous" is a seam
  description, not a hypothesis. Every entry needs a line and a probe.
- **Do not pad.** An empty ledger is a valid outcome and a useful one: it tells the next session where
  to spend proof cost. Invented entries cost more than no entries, because someone has to refute them.
- **Breadth is not shallowness.** Cheap means "no proof obligation", not "no citation".
- **Single-entry modules deserve more suspicion, not less.** One public function with no shared state
  is exactly where a deep proof finds the interesting bugs — do not skip pure parsers, numerical
  kernels, or single-equation solvers just because they fail heuristics about complexity.
