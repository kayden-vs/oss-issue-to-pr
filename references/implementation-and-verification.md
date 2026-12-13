# Implementation and verification

## Contents

- Keep the change coherent
- Make tests demonstrate behavior
- Select checks by risk and project rules
- Preserve evidence
- Diagnose failures
- Handle generated files and compatibility

## Keep the change coherent

Make each changed file necessary to the accepted issue: implementation, meaningful tests, directly affected documentation, required generated artifacts, or a required release fragment.

Use existing naming, error handling, dependency boundaries, and test utilities. Read neighboring code before introducing a pattern. Do not add an abstraction for a single speculative future use, widen a public interface for convenience, or add a dependency where the repository already provides the needed facility.

Prefer visible, local changes to broad rewrites. Preserve supported inputs, outputs, errors, exit codes, cancellation, ordering, cleanup, and compatibility unless the issue explicitly changes them.

Review error paths as carefully as the happy path. A fix that swallows all errors to suppress one expected condition may make the regression pass while hiding real failures.

Exclude:

- Unrelated renaming, lint cleanup, reformatting, or dependency upgrades.
- Defensive branches for impossible states without evidence.
- Redundant wrappers, one-use configuration, generic frameworks, or new extension points without a requirement.
- Comments narrating obvious syntax or claiming a guarantee the code does not provide.
- Debug prints, temporary probes, personal work records, AI plans, and machine-local configuration.

Do not impose arbitrary coverage percentages, maximum function lengths, or diff-size quotas. Keep complete fixes reviewable.

## Make tests demonstrate behavior

Use the repository's existing test framework and conventions. Verify independently derived expectations, not a transcription of the new implementation.

For a bug fix:

1. Add the smallest realistic regression that reaches the reported failure boundary.
2. Run it against the baseline implementation with the test present.
3. Confirm the failure is the intended assertion or symptom, not a broken test harness.
4. Apply the implementation and run the same test successfully.
5. Verify important neighboring behavior: normal path, relevant error path, and the specific compatibility/resource condition the change can affect.

If implementation preceded the test, use a disposable baseline worktree or a carefully isolated application of the test-only change. Do not destructively reset the active worktree, delete valid implementation, or include unrelated user edits in the experiment.

Useful questions about a regression:

- Would the test fail if the original buggy behavior returned?
- Does it execute the changed code under the conditions that matter?
- Is the expected result justified by an accepted contract or worked example?
- Does a mock assume the behavior being proved?
- Could a stale build, skipped test, unconditional success, or broad exception catch make it pass falsely?
- Does the assertion measure observable behavior rather than exact private implementation?
- Does the test clean up resources and use bounded waits?

Prefer deterministic synchronization over arbitrary sleeps. Test races with controlled interleavings where practical. Reserve repeated/stress execution for an actual nondeterminism risk.

For CLI/process bugs, consider exit status, stdout/stderr, lifecycle, signal/cancellation behavior, and cleanup as applicable. A detached process still running can be essential success behavior. For parser/config bugs, distinguish omitted values from valid false/zero/empty values when the contract requires it.

Test the minimal set of meaningful equivalence classes. Avoid padding the suite with many variants that assert the same fact or mirror every new line.

## Select checks by risk and project rules

First run the narrow regression. Then run affected suites and mandatory feasible gates. Broaden only to cover a concrete remaining risk or a required gate.

| Change | Relevant validation |
| --- | --- |
| Local pure function | Regression and neighboring cases; component test/lint/build rules |
| Shared library/API | Affected consumers, compatibility, serialization/error contracts |
| CLI/process/TTY | Integration at the command boundary; exit/output and lifecycle conditions |
| Concurrency/cancellation | Bounded resource lifecycle checks; race/sanitizer tools if supported |
| Database/storage | Migration/transaction/round-trip checks; avoid real production data |
| Configuration/serialization | Round trips, defaults, valid false/zero values, invalid inputs, version compatibility |
| Dependency/build change | Pinned toolchain, affected platforms, lockfile/vendor generation, supported builds |
| Documentation | Correct examples, links, applicable docs build/lint |
| Generated bindings/schema | Authoritative generator and targeted consumer/build checks |
| Performance | Same environment/workload, multiple relevant samples, semantic parity, stated limits |

A full suite is appropriate when required or needed to resolve broad risk and feasible in the environment. It is not a universal substitute for choosing the right regression. An expensive unavailable gate remains a disclosed gap.

Do not repeatedly run completed checks for reassurance alone. After a change, rerun checks whose evidence is invalidated. A meaningful change after independent review requires corresponding review/verification.

## Preserve evidence

Record:

- Exact command, working directory, relevant environment/tool versions, and run time.
- Base/head commit or clear identifier for the uncommitted tree.
- Whether the test was discovered and executed; result counts when useful.
- Exit status, relevant output, and the log path when needed.
- The claim the run supports and its scope.

Commit metadata changes alone do not change tested source, but verify the committed tree matches the tested content, including new files. Code changes from formatting, conflict resolution, code generation, hooks, or dependency updates can invalidate evidence.

Use precise language:

| Evidence | Permissible claim |
| --- | --- |
| Targeted test ran successfully | The named test passed on the recorded revision |
| Linter ran successfully | The specified lint check passed |
| Build command succeeded | That build configuration succeeded |
| Check queued or awaiting fork approval | It is pending or blocked; no pass has occurred |
| Regression fails before and passes after | The test detects this defect and the candidate fixes that demonstrated case |
| Reviewer found no actionable issues | That review found none; it is not a proof of absence |
| No execution possible | The change was inspected; runtime behavior remains unverified |

Do not mark a PR checkbox checked because a command was written, recommended, mocked, or run on an earlier incompatible revision.

## Diagnose failures

Read the complete relevant error and identify the failing phase before modifying code:

- **Change-induced:** Reproduce and repair within issue scope.
- **Pre-existing:** Demonstrate on the baseline or cite the same independently verified failure on the appropriate base. Similar names are not proof.
- **Environment/setup:** Use the documented toolchain or a permitted local alternative; report what remains missing.
- **Flaky:** Gather evidence of nondeterminism; do not label an unexplained failure flaky.
- **Infrastructure/permission:** Distinguish unavailable services, fork secrets, and workflow approval. Code changes do not solve missing permission.
- **Review disagreement:** Validate whether the suggested behavior matches the accepted contract before changing tests.

Never delete or weaken assertions, skip a valid test, increase timeouts blindly, suppress warnings, or disable CI merely to turn the status green. Changing an incorrect test can be legitimate; explain the independently established contract and verify the replacement.

## Handle generated files and compatibility

Inspect the source of truth and documented generation command. Run only the relevant generator where possible. Review derived diffs for unrelated churn caused by mismatched tool versions.

Keep lockfiles, vendor output, language/runtime support, API stability, release notes, and documentation consistent with project policy. Do not update a dependency to the newest version merely because it is available.

If a necessary behavioral change breaks a public contract, confirm that the accepted issue permits it and follow migration/deprecation policy. Surface that real design decision; do not hide it behind a small diff.
