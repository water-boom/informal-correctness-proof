---
description: Deep logic audit entry point — breadth scan, proof-based falsification, or a full two-pass audit. Routes explicitly so the two skills never compete for the same request.
---

Explicit audit entry point. Parse the arguments below and dispatch to exactly one mode.

Arguments:
$ARGUMENTS

## Mode dispatch

- Starts with `scan` → **breadth pass** using the `agentic-code-review` skill. Target is the rest of the
  arguments. Build the seam map and the hypothesis ledger, probe cheaply, recommend 0 to 3 escalation
  candidates, and write `.audit/hypotheses.md`. Do not prove anything, do not call the result a verdict.
- Starts with `prove` → **deep pass** using the `informal-correctness-proof` skill. Target is the rest of the
  arguments; anything after `invariant:` is the informed-mode invariant list. Start from Step 1 and require
  the invariant-selection record (chosen, rejected, and why).
- Starts with `full` → scan first in this session, stop, hand the ledger to a **fresh session or sub-agent**
  for the proof pass. Never do both in one context: reading twelve files before proving an invariant is the
  worst possible starting state for the proof.
- No recognized mode → ask which of `scan`, `prove`, or `full` is wanted, and stop. Do not guess.

Shared rules for every mode:

1. **No green-test fallacy**: never cite "existing tests pass" as evidence of soundness. Tests are valid as
   fixtures, entry-point constructors, or captured counterexamples; a green run is not a conclusion.
2. **Claim classification**: every finding is `[CONFIRMED]` (reproduced through a valid entry point, with the
   exact command and verbatim output attached) or `[SUSPECTED]` (static inference, reachability unverified).
   No third bucket in the findings list; stalled lemmas go under `[UNDECIDED]` with the blocker named.
3. **No hand-waving**: no "obviously", no "the caller guarantees X" without the enforcing `file:line`. Tag
   unchecked premises `UNDISCHARGED`.
4. **Zero findings is legal** and must not be padded with speculative entries.
5. **Clean up**: remove temporary PoC files after recording the reproduction command and observed output.
   Keep `.audit/` out of version control.
