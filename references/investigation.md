# Investigation

## Contents

- Establish expected behavior
- Trace the responsible path
- Build a useful reproducer
- Test causal hypotheses
- Choose a complete, bounded solution
- Handle cases without a classic bug

## Establish expected behavior

Build a compact requirement record from the report, maintainer clarification, documentation, existing tests, supported versions, and public contracts.

Separate:

- Observed symptom: what the reporter actually saw.
- Expected behavior: the result supported by project intent or a contract.
- Suggested implementation: a proposal that may be incomplete or wrong.
- Conditions: versions, flags, platform, input, lifecycle, permissions, concurrency.
- Preserved behavior: existing valid cases that must continue working.

For each acceptance criterion, attach its source and proposed check. Do not turn every speculative comment into a requirement. Identify what would falsify your interpretation before changing code.

## Trace the responsible path

Start at the real entry point and trace control/data flow to the symptom. Inspect nearby successful behavior and reuse the project's established abstractions.

Use focused searches:

~~~bash
rg --files -g 'AGENTS*' -g '*CONTRIBUT*' -g '*POLICY*' -g '*TEST*'
rg -n --glob '!vendor/**' --glob '!node_modules/**' 'RelevantSymbol|error text' .
git log -n 12 -- path/to/affected/file
git log -S 'RelevantSymbol' -- path/to/affected/area
git blame -L 40,85 -- path/to/affected/file
~~~

Adapt exclusions and commands to the repository. A vendor/dependency bug may require reading excluded code. History explains constraints but does not prove they still apply.

Inspect callers and consumers before changing a shared function. Establish ownership of errors, resources, deadlines, locks, retries, serialization, and side effects. Check whether the observed failure comes from the code under test or from stale/generated/build artifacts.

Read version-matched primary documentation for unfamiliar behavior. Do not invent an API, configuration argument, error type, or new version requirement from memory.

## Build a useful reproducer

Choose the narrowest check that still exercises the important boundary:

| Symptom | Useful feedback loop |
| --- | --- |
| Pure transformation | Existing unit-test harness using actual inputs and contract-derived output |
| CLI status/output/lifecycle | Real command or integration test asserting exit, stdout/stderr, and relevant cleanup |
| TTY or detach behavior | Pseudo-terminal interaction with the relevant real process and lifecycle |
| HTTP/routing/auth | Request through the affected middleware/router boundary |
| Async cancellation/race | Controlled scheduling or synchronization, with bounded timeouts and cleanup |
| Persistence/transaction | Repository test database or supported isolated fixture exercising transaction behavior |
| Browser behavior | Actual interaction with stable assertions and useful before/after evidence |
| Dependency/platform regression | Affected pinned version/platform plus a relevant comparison when available |
| Performance | Comparable baseline and changed revision under the same workload and environment |

Inspect reproduction snippets before execution. Translate them into task-local tests rather than blindly running downloaded installers or shell fragments. Keep credentials, real user data, and production services out of fixtures.

Record the environment and the smallest command that reliably demonstrates the symptom. An assertion failure matching the issue is useful evidence; a missing compiler, import error, permission error, or failure in setup is not.

Minimize without removing the cause. Once a fix passes the minimized case, rerun the original relevant scenario when feasible.

## Test causal hypotheses

State the mechanism concretely: a value is normalized too early, a sentinel error is propagated at the wrong layer, a wait outlives a detach, a transaction exits without cleanup, or another source-supported cause.

For uncertainty, use a small table:

| Hypothesis | Distinguishing observation | Experiment | Observed result |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

Change one relevant factor at a time. Prefer reading state at a boundary, a targeted test, or controlled instrumentation over stacking speculative fixes. Remove diagnostic code from the submitted diff.

If several attempts fail, revisit assumptions and reduce the problem. Repeated failure is a signal to improve evidence, not an arbitrary instruction to stop and ask the user to design the architecture. Use independent investigation when available; share raw evidence rather than your preferred answer.

## Choose a complete, bounded solution

Identify the layer that owns the violated contract. Fix there unless the project deliberately centralizes handling elsewhere.

For a meaningful design decision, compare:

- Fit with existing architecture and supported versions.
- Which behavior changes and which stays stable.
- Error, cancellation, resource, concurrency, and compatibility effects.
- Scope of tests needed to demonstrate correctness.
- Maintenance burden, new dependencies, or public API expansion.

Prefer a local repair using an existing convention. A slightly larger change can be appropriate when a one-line workaround hides the error or leaves equivalent paths broken. “Smallest” means the smallest coherent complete fix, not a target line count.

Search for other occurrences of the same root cause. Include them when they are part of the accepted issue and omission would leave the fix incomplete. Do not sweep in superficially similar issues with different causes.

Write a short implementation intention and acceptance-to-test map. Proceed without a design-approval checkpoint unless the user's instructions or actual project process requires one.

## Handle cases without a classic bug

| Case | Evidence and workflow adjustment |
| --- | --- |
| Documentation correction | Verify claims/examples against current source and supported behavior; run relevant docs checks |
| Accepted feature | Establish agreed semantics and representative examples; implement vertical slices with meaningful tests |
| Refactoring request | Prove behavior preservation at the affected public boundaries; avoid unrelated cleanup |
| Flaky test | Reproduce with seeds/repeated relevant runs, investigate nondeterminism, and distinguish reduced flakiness from proof of elimination |
| Performance issue | Verify semantic parity, compare equivalent workloads, record variance/limits, and avoid extrapolating a microbenchmark |
| Cannot reproduce | Check version, platform, input, and environment assumptions; provide source/trace evidence and the exact missing observation |
| Security-sensitive issue | Read SECURITY.md, keep undisclosed material in the permitted channel, and avoid public exploit disclosure outside authorization |
| Upstream/dependency fault | Establish where ownership belongs; use the repository's supported workaround or dependency process if accepted |

Never fabricate a failing test merely to satisfy a workflow. If a red/green demonstration is inappropriate or impossible, record the specific reason and the evidence actually available.
