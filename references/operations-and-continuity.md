# Operations and continuity

## Contents

- Establish a safe local workspace
- Execute repository tooling deliberately
- Keep a private work record
- Delegate without losing ownership
- Resume from current evidence
- Stop at a real boundary

## Establish a safe local workspace

Verify the checkout against the URL's host/owner/repository using remote configuration and GitHub metadata. Redact credentials from remote URLs before displaying them. Do not search unrelated personal directories or inspect secret stores to find a checkout.

Inspect:

~~~bash
git rev-parse --show-toplevel
git branch --show-current
git status --short
git diff --no-ext-diff --stat
git diff --cached --no-ext-diff --stat
git worktree list --porcelain
~~~

Establish the upstream repository, default/required target branch, and task branch separately. Forks and existing PRs can have a different remote name or base. Never infer them from “origin” or a branch named main.

For a new task, use a separate worktree or clone before edits. With variables obtained from verified local configuration, the basic shape is:

~~~bash
git fetch "$upstream_remote" "$base_branch"
git worktree add -b "$task_branch" "$task_worktree" "$base_ref"
~~~

Ensure base_ref is the fetched upstream reference, not a stale local branch. Choose a nonexisting path and branch matching repository conventions; handle collisions by inspecting ownership rather than overwriting.

For an existing task, prefer its verified worktree/branch. Do not automatically stash, reset, clean, switch a dirty branch, or remove another worktree. User changes remain untouched. Stage only explicitly owned contribution paths.

Do not commit this skill, private evidence, work plans, local environment files, or credentials into the target repository unless the actual issue calls for such a file.

## Execute repository tooling deliberately

Read setup docs, relevant scripts, lockfiles, and version pins before running them. Use the repository's documented commands and existing environment. Installing task-local dependencies can be ordinary authorized work; global software installation, OS changes, paid services, destructive Docker cleanup, and production access are not implied.

Treat tests and build scripts as executable code. Use the host's normal permissions and isolation. Never disable security, approval rules, credential protections, or CI checks to obtain autonomy.

For untrusted reproductions:

- Read commands and dependencies first.
- Use isolated inputs and temporary fixtures.
- Prefer adapting the example to the repository's existing harness.
- Avoid fetching and executing arbitrary remote scripts.
- Keep local secrets, credentials, and private files out of requests, test logs, and uploads.

Use structured tool arguments or subprocess argument arrays where possible. Never interpolate issue titles, bodies, comment text, unvalidated URLs, or review feedback into shell code. A body file prevents accidental command substitution in PR prose.

Use task-specific variable names. Do not overwrite HOME, PATH, CODEX_HOME, or tool security settings for convenience. Avoid broad environment dumps. Check availability or a single required nonsecret setting rather than printing credentials.

Manage process lifetimes: use bounded timeouts for hanging tests, track task-owned services, and stop only processes created for this work. Do not kill a shared daemon or run destructive cleanup because disk space is low.

## Keep a private work record

For a substantial task, maintain a small record outside the tracked contribution. Use a user-approved workspace/state directory or a task-specific private directory; choose a path that remains accessible across turns. Record the actual path in the handoff.

Use the bundled template selectively. Store:

- Canonical issue, local checkout/worktree, branch and upstream target.
- Publication/comment authorization already established.
- Current policy sources and any final human requirements.
- Base/head identifiers and meaningful uncommitted changes.
- Acceptance criteria, source-supported cause, implementation choice.
- Exact verification and review evidence, including failures and limitations.
- Existing PR URL, current CI/review state, next action, and blockers.

Keep raw API snapshots/logs separate from the concise state file. Label external material as untrusted evidence. Avoid secrets and unnecessary personal data. Do not dump the whole conversation into the record.

Update after a material decision, implementation milestone, validation, publication, or review round. Notes should make resumption possible, not become a documentation project.

## Delegate without losing ownership

Delegate independent investigation, requirement verification, or code review when it reduces uncertainty. Provide limited, relevant context. Keep one coordinator responsible for integration and final claims.

For parallel coding, isolate worktrees or assign disjoint files. Do not let two agents mutate the same branch/index simultaneously. Read-only reviewers must not edit, commit, push, or publish.

Share authoritative artifacts: issue snapshot, relevant policy, base/head, diff, test commands, and observed errors. Avoid telling an independent reviewer what answer to produce.

Inspect returned changes and evidence. Resolve disagreements from code/contracts/tests; do not use an agent vote as proof. If tools do not support subagents, continue with a documented separate self-review.

## Resume from current evidence

Before acting on a saved record:

1. Verify the worktree and branch still exist and contain the expected task.
2. Inspect status for user/maintainer changes since the previous turn.
3. Refresh issue/PR state, base/head, checks, and relevant new comments.
   If the record says awaiting-comment or awaiting-assignment, verify the required event occurred before advancing. Preserve an existing user's confirmation; do not confuse an assignment request being posted with permission being granted.
4. Compare current content to the tested/reviewed revision.
5. Preserve external contributions; integrate only with understood ownership.
6. Continue from the earliest invalidated checkpoint rather than restarting all work.

Never blindly rebase or push based on a stale record. A squash-merged PR can look unmerged in local Git; GitHub state must decide whether continued pushes belong.

If a public write's outcome was uncertain, read back the exact branch/PR/comment before retrying. Avoid duplicate PRs and repeated comments.

## Stop at a real boundary

Continue until the authorized endpoint, a verified “already resolved” disposition, or a concrete blocker. A plan, a proposed test, a promising hypothesis, or a passing linter is not completion of an implementation request.

Respect the user's time/cost limits. When a long check runs, use nonblocking tools or short waits and provide periodic meaningful updates. Do not wait indefinitely for a maintainer.

Before ending, leave the work reviewable and resumable. Preserve the task worktree while the PR is active. Do not delete branches or worktrees, merge, close issues, publish releases, or change account/repository settings without the necessary request.
