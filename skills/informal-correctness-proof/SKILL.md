---
name: informal-correctness-proof
description: Surface hidden logic flaws, edge cases, and broken assumptions in any artifact (codebases, algorithms, system designs, plans, policies, or math) by writing a formal-verification-inspired informal correctness proof and turning every undischarged claim into a concrete counterexample or minimal PoC. Use when the user asks to verify, audit, stress-test, find subtle logic bugs, check soundness, or apply informal correctness proofs, and when a shortlist of candidates from agentic-code-review needs proving. Do NOT trigger for routine feature implementation, refactoring, or style linting. For breadth-first review without a proof obligation, use agentic-code-review instead.
license: MIT
---

# Informal Correctness Proof

A self-contained verification workflow inspired by formal verification and by the informal correctness
proofs technique described in Anthropic's *Finding logic bugs without general-purpose bug oracles*
(<https://www.anthropic.com/research/finding-logic-bugs>). Instead of casually reviewing an artifact or
running existing tests for reassurance, attempt to prove in natural language that the artifact satisfies
its core invariants, expose every assumption that cannot be discharged, and falsify it with a concrete
counterexample.

The source states the point this workflow is built around: *"It is not important, however, that the proof
is strictly correct or error-free. It is merely a tool for the agent to surface bugs."* The proof is
scaffolding for finding gaps, never evidence that the artifact is correct.

This skill is an independent rewrite, not affiliated with or endorsed by Anthropic. It extends the
technique from source code to any artifact; that extension is not benchmarked anywhere.

## Baseline Verification Hygiene

Apply these rules throughout the entire audit:

- **No green-test fallacy**: Never cite "existing tests pass" or newly added happy-path unit tests as
  evidence that code is logically sound or free of edge-case flaws. Existing tests encode the original
  author's blind spots. They are allowed as *ingredients* (fixtures, entry-point constructors,
  reproduction harnesses) and a failing test is a perfectly good captured counterexample — what is banned
  is treating a green run as a conclusion.
- **Strict claim classification**: Separate every finding into `[CONFIRMED]` — reproduced through a valid
  entry point, with the exact command and its verbatim output attached — and `[SUSPECTED]` — statically
  inferred, reachability unverified. A `[CONFIRMED]` without a verbatim command and output pair is a
  `[SUSPECTED]`, regardless of how strong the reasoning feels.
- **No hand-waving**: Never rely on "obviously", "presumably", or "the caller guarantees X" without citing
  the exact enforcing code or rule. Mark unverified premises explicitly as `UNDISCHARGED`.
- **Zero findings is a deliverable**: "These invariants hold; nothing was falsified" is a valid report and
  must not be padded with speculative entries to look productive.

## When to Use

- Auditing codebases, algorithms, or protocols for subtle logic bugs, invariant violations, causal
  leakage, numerical instability, or concurrency races.
- Stress-testing system architectures, product specs, experimental designs, or operational plans.
- Checking arguments, policies, or contracts for hidden loopholes and unstated premises.
- Verifying mathematical derivations or step-by-step procedures.
- Proving the 0 to 3 candidates handed over by `agentic-code-review`.

Inputs: an artifact, optionally 1 to 2 top-level invariants from the user, and optionally
`.audit/hypotheses.md` from a prior breadth pass. If a breadth ledger exists, start from it; do not redo
the scan.

## Core Workflow

### Step 1: Establish Scope and Invariants (Theorems)

State the exact target being verified and define 2 to 5 critical invariants that must hold for it to be
correct.

- If the user provides target invariants (informed mode), restate them precisely.
- If none are provided (blind mode), infer high-leverage invariants from the artifact's intent (e.g.,
  safety, causality, conservation, monotonicity, authorization, non-contradiction, or boundary behavior).
  Forming the right invariant is the highest-leverage step — and the most common point of total failure.
- **Record the selection, not just the result**: write which invariants were chosen, why each is worth the
  proof cost, and which plausible invariants were rejected and why. If the audit later finds nothing, the
  reason is usually visible in this list, and a reader cannot tell "sound" from "wrong theorem" without it.

### Step 2: Separate Enforced Rules from Implicit Assumptions

List the key entities, states, inputs, and environmental premises the artifact depends on.

- Explicitly distinguish what the artifact actually checks or enforces from what it merely assumes about
  callers, users, external libraries, or the environment.
- Flag every undocumented or unchecked premise.

### Step 3: Decompose into Lemmas and Attempt the Proof

Break each invariant into concrete sub-claims (lemmas) and attempt to prove each step directly from the
actual text, rules, or source code.

- Cite the exact line, section, or rule (`file:line` for code) that discharges each step.
- Whenever a step depends on an unchecked premise, implicit cross-module contract, or logical leap, stop
  rationalizing and tag it `UNDISCHARGED` with the exact missing condition.
- If a lemma cannot even be attempted — the code path cannot be exercised in this environment, a service
  or hardware dependency is unavailable, or the relevant behaviour is defined outside the artifact — tag it
  `UNDECIDED` and record three things: the `file:line` where the attempt stalled, the specific precondition
  or dependency that is missing, and what would unblock it.
- **`UNDECIDED` is not an exit door.** "Out of budget", "too complex", "would take too long", or "ran out of
  turns" are not valid reasons to close a lemma, and closing with them is a failed audit, not a partial one.
- Treat friction in a proof step as a signal of a real bug. Do not smooth over gaps to make the proof look
  clean.

### Step 4: Attack Every Undischarged Claim (Counterexample / PoC)

Switch from prover to adversary for every `UNDISCHARGED` claim.

- Construct a concrete counterexample, input, or realistic scenario that violates the undischarged claim
  while remaining valid under the real-world rules or public entry points.
- Trace or execute the counterexample step-by-step to confirm it actually breaks an invariant.
- Discard hypotheses that turn out to be unreachable or blocked by real guards; do not pad the output with
  theoretical nitpicks.

## Codebase and Shell Execution Protocol

Apply these additional constraints ONLY when auditing a codebase with file-search and terminal execution
tools:

- **Read-only until Step 4**: Do not run ad-hoc code or scripts during Steps 1 to 3. Use read and search
  tools to trace cross-file call chains, shared state, side effects, and external library behaviour first.
- **Tests as ingredients, not as verdicts**: Do not run the existing suite as a soundness check. Do borrow
  its fixtures, helpers, and entry points when building a PoC, and do reuse a failing existing test as the
  counterexample it already is.
- **Unlock shell strictly for falsification**: In Step 4, write a minimal, self-contained PoC script or
  input targeting each `UNDISCHARGED` claim through a valid entry point. Execute it to confirm real
  runtime failure, then remove temporary PoC files after capturing the minimal reproduction command and
  observed output.
- **Instrumentation is allowed; state injection is not**: Sanitizers, debug builds, assertions, logging,
  and repeated runs are legitimate harnesses for making a real failure observable — say so when you use
  them. Injecting an unreachable internal state, calling private internals to bypass the public entry
  point, or stubbing out the guard that blocks the path is not a counterexample: downgrade such a finding
  from `[CONFIRMED]` to a contract fragility note and state the bypass explicitly.
- **No fabricated internal states**: If a PoC only triggers a failure by injecting an unreachable internal
  state rather than going through a valid entry point, downgrade it from `[CONFIRMED]` to a contract
  fragility note.

## Budget and Stopping Rule

State the budget before starting, then enforce it: at most N lemmas per invariant (default: all sub-claims
reachable from the invariant, capped at 8), at most 3 PoC attempts per `UNDISCHARGED` claim. Hitting a cap
and stopping is allowed. Stopping without a resume point is not: the `[UNDECIDED]` entry must carry the
lemma being attempted, the `file:line` where it stalled, the missing precondition or dependency, and what
would let a later session continue it. "Budget exhausted" on its own is a refusal to work, not a result,
and it never justifies dropping an invariant or implying the artifact is clean. Report the budget and how
much of it was used, so a reader can tell an exhausted audit from a complete one.

## Large or High-Risk Modules (Context Isolation)

When auditing a complex module spanning many files where single-session context drift is likely, split the
audit across two isolated sessions using the supplementary references in `references/invariants-template.md`
and `references/two-session-workflow.md`:

1. **Session A (Read-only modeling)**: Execute Steps 1 and 2 only, outputting `.audit/invariants.md` without
   hunting for bugs or running commands.
2. **Human calibration**: Review `.audit/invariants.md` briefly to prune noise and add high-priority
   invariants.
3. **Session B (Clean-context falsification)**: Start a fresh session with `.audit/invariants.md` and the
   referenced source files, executing Steps 3 and 4 to prove lemmas and run targeted PoCs.

Escalating from a breadth pass is the same move: the ledger is the handoff artifact, and the deep audit
starts in a session that has not already read the whole module. Write `.audit/` files outside version
control (add it to `.gitignore`) or outside the working tree.

## Output Format

Present findings concisely in this order:

1. **Invariants Audited**: the exact properties tested, their scope, and why these were chosen over the
   rejected alternatives.
2. **Confirmed Flaws (`[CONFIRMED]`)**: each broken invariant paired with the `UNDISCHARGED` premise (with
   exact citations), the concrete counterexample or minimal PoC, the exact reproduction command, and its
   verbatim observed output.
3. **Unverified Risks (`[SUSPECTED]`)**: `UNDISCHARGED` claims that could not be executed or confirmed
   locally (missing external services, hardware, or environment) and the exact condition required to trigger
   them.
4. **Undecided (`[UNDECIDED]`)**: lemmas that were never attempted, each with the stalled `file:line`, the
   missing precondition or dependency, and what would unblock it.
5. **Discharged Proof Sketch**: a brief summary of the lemmas and paths verified to hold, so the reader knows
   what was covered.

## Gotchas

- **Do not optimize for a pretty proof**: A polished proof that papers over a subtle assumption defeats the
  entire purpose. The characteristic failure of this workflow is proof theater: complete-looking
  Definitions/Assumptions/Lemmas/Theorems sections, plausible but invented lemmas, and counterexamples that
  do not reproduce. The `[CONFIRMED]` / `[SUSPECTED]` split exists so that claim cannot be made quietly.
- **Avoid abstract nitpicks**: Never stop at "this might fail if X happens". Produce the concrete input or
  scenario demonstrating the failure.
- **Keep scope grounded**: Distinguish flaws inside the artifact from out-of-scope environmental failures,
  unless the artifact explicitly claims to tolerate them.
- **The wrong invariant is the expensive mistake**: A flawless proof of an invariant nobody cares about
  costs the same as a real audit and returns nothing. When the selection record in Step 1 looks thin, stop
  and fix it before proving anything.
