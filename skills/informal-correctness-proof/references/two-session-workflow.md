# Two-Session Context Isolation Workflow

Use this workflow when auditing a large or critical module (typically more than 5 to 10 files, or dense stateful/numerical/concurrent logic). Separating modeling from falsification prevents long-context attention decay and self-confirmation bias.

A single-entry module with no shared state is not automatically a good fit for a one-shot audit: pure parsers, numerical kernels, and single-equation solvers are exactly where deep proofs pay off, so split them across sessions too when the proof surface is wide.

## Session A: Read-Only Exploration and Modeling

Goal: Map cross-file behavior, valid entry points, implicit contracts, and candidate invariants without jumping to conclusions or running shell commands.

Prompt template:

```text
Use the informal-correctness-proof skill in read-only modeling mode (Steps 1 and 2 only).
Target: <paths or module description>
Optional priority invariants: <list any invariants you already care about, or omit>

Constraints:
- Do NOT run shell commands, scripts, or the test suite in this session.
- Do NOT try to find or fix bugs yet.
- Record which invariants you chose and which plausible ones you rejected, with the reason.
- Trace cross-file call chains, shared state, side effects, and external library assumptions.
- Write the structured result to `.audit/invariants.md` following `references/invariants-template.md`.
```

## Human Calibration Checkpoint (1 to 2 Minutes)

Open `.audit/invariants.md` before starting Session B:

1. Delete weak or trivial invariants (e.g., generic null checks that do not threaten core correctness).
2. Tighten vague wording into falsifiable statements.
3. Add 1 to 2 domain-specific invariants you care about most (shifting the audit from blind mode to informed mode).

## Session B: Clean-Context Proof and Adversarial Falsification

Goal: Start a completely fresh session with zero exploration clutter. Attempt to prove each invariant from source code, expose `UNDISCHARGED` premises, and verify them with minimal PoCs.

Prompt template:

```text
Use the informal-correctness-proof skill starting from Step 3 and Step 4.
Read `.audit/invariants.md` and the source files listed under Scope.

Constraints:
- Never cite a passing test run as evidence that a path is sound (`pytest`, `cargo test`, etc.). You MAY borrow suites as fixtures, entry-point constructors, or reproduction harnesses, and a failing test is a valid captured counterexample.
- Remain read-only during Step 3; cite exact `file:line` references and tag every gap `UNDISCHARGED`.
- Unlock shell execution ONLY in Step 4 to run minimal, self-contained PoC scripts through valid entry points for each `UNDISCHARGED` claim.
- Clean up temporary PoC files after recording the minimal reproduction command and observed output.
- Classify all findings strictly as `[CONFIRMED]` (must carry the exact command and verbatim output), `[SUSPECTED]`, or `[UNDECIDED]` (must name the stalled `file:line`, the missing dependency, and what would unblock it).
- "Out of budget" or "too complex" is not a valid way to close a lemma.
```
