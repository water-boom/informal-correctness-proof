## Verification Hygiene

- **No Green-Test Fallacy**: Never cite "existing tests pass" or newly added happy-path unit tests as evidence that code is logically sound or free of edge-case flaws.
- **Strict Claim Classification**: In any audit or verification output, separate findings into `[CONFIRMED]` (reproduced via a concrete counterexample or minimal PoC) and `[SUSPECTED]` (statically inferred, reachability unverified).
- **No Hand-Waving**: Never rely on "obviously", "presumably", or "the caller guarantees X" without citing the exact enforcing code or rule. Mark unverified premises explicitly as `UNDISCHARGED`.
