# Audit Spec: <Module / Feature Name>

## Scope and Valid Entry Points

- Primary targets: `path/to/module_a.py`, `path/to/module_b.py`
- Public entry points: `ClassName.method(args)`, `entrypoint_fn(args)`
- Out-of-scope assumptions: <External environment guarantees explicitly trusted>

## Target Invariants (Theorems to Prove)

- **INV-1**: <Precise statement of invariant 1, e.g., output at step t must never depend on observations from steps > t>
- **INV-2**: <Precise statement of invariant 2, e.g., total balance across accounts is conserved across all transitions>
- **INV-3**: <Precise statement of invariant 3>

## Candidate Invariants Rejected (and why)

- **REJ-1**: <candidate invariant> — rejected because <not reachable from a valid entry point / duplicative of INV-2 / enforced by the type system at `path:line` / out of scope>.
- **REJ-2**: <candidate invariant> — rejected because <…>.

## Budget

- Max lemmas per invariant: <N, default 8 reachable sub-claims>
- Max PoC attempts per `UNDISCHARGED` claim: <N, default 3>

## Observed Implicit Assumptions (Cross-File / External)

- **ASM-1** (`module_a.py:42` -> `module_b.py:118`): `module_a` assumes `module_b` returns strictly normalized and finite values, but neither type checking nor runtime assertions enforce this.
- **ASM-2** (`module_a.py:85`): Assumes external library `<lib.func>` does not mutate its input buffer in place.

## Shared State and Side Effects

- `<state_variable>` (`module_a.py:15`): Mutated by `<fn_1>` and read by `<fn_2>` without locking or reset between calls.
