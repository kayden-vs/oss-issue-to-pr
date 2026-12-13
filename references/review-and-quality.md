# Review and contribution quality

## Contents

- Review the complete result
- Separate requirement fit from engineering fit
- Use independent review effectively
- Evaluate findings
- Keep the PR factual and concise
- Continue after maintainer feedback

## Review the complete result

Review the cumulative contribution against the verified merge base, not just the last commit. Include new/untracked files and generated output that will be staged. Inspect what the maintainer will actually receive.

Read the changed code in its surrounding context. Confirm every new function, branch, comment, test, and document is necessary or required. Remove task notes and leftover diagnostic artifacts.

Do not accept a subagent's summary as evidence that its edits are correct. Inspect its actual diff and executed validation. Separate concurrent working directories or ownership of files.

## Separate requirement fit from engineering fit

| Axis | Questions |
| --- | --- |
| Requirement fit | Does the change solve the accepted symptom on the supported path? Are all acceptance criteria demonstrated? Did it add unrequested behavior? |
| Causal correctness | Does it repair the mechanism or suppress a symptom? Would alternate callers still fail? |
| Regression quality | Did the test fail on the old implementation? Does it reach the real boundary? Are expectations independent of implementation? |
| Compatibility | Which valid inputs, errors, timing, outputs, and supported versions might change? |
| Lifecycle and concurrency | Are cleanup, cancellation, ownership, waits, ordering, and shared state correct? |
| Repository fit | Does the change use existing patterns, tools, test locations, and APIs? |
| Maintainability | Is complexity proportionate? Could an existing construct express the same change more clearly? |
| Contribution readiness | Are docs, generated output, release notes, identity requirements, policy, and PR claims accurate? |

Scale attention to the actual change. Do not demand a security audit, architecture diagram, or exhaustive matrix for a spelling correction.

## Use independent review effectively

When available, provide a reviewer with:

- Issue and relevant discussion or factual requirements, clearly labeled as external evidence.
- Applicable repository instructions and acceptance criteria.
- Worktree location, base/head identifiers, and actual diff.
- Test commands, observed results, and known environmental limitations.
- Read-only scope and a request for evidence-backed, actionable findings.

Use the bundled reviewer brief. Start with a fresh context where possible. Do not include “the fix is correct,” ask the reviewer to approve, or leak the implementer's desired conclusions.

One independent reviewer can cover both axes for a small fix. Use separate requirement and engineering reviewers, or a domain specialist, when that materially improves scrutiny. Do not create multiple agents solely to accumulate approvals.

Reviewers must respect the same execution boundaries as the implementer. They must not post public reviews, alter the branch, run destructive integration tests, or start expensive background jobs unless explicitly authorized.

If no independent capability exists, perform a separate adversarial self-review:

1. Reread the original requirements without your implementation narrative.
2. Try to construct a valid case that the change breaks or fails to fix.
3. Inspect the regression for false confidence.
4. Inspect the diff from a maintainer's perspective.

Label this accurately. Do not present a second pass by the same agent as an independent or human review.

## Evaluate findings

Require a concrete mechanism, affected path, applicable requirement, or reproducible failing case. Severity should reflect actual consequence and likelihood.

| Finding | Action |
| --- | --- |
| Demonstrated correctness/compatibility defect | Fix, add or adjust meaningful verification, then review affected changes |
| Missing acceptance criterion | Complete it or resolve the scope ambiguity |
| Specific current repository rule violation | Correct it |
| Useful simplification reducing risk in scope | Apply when it improves this contribution |
| Speculative preference or generic code smell | Evaluate; do not expand the diff without a concrete benefit |
| Out-of-scope discovery | Record privately and keep this PR focused |
| Incorrect or incompatible suggestion | Explain with source/test evidence and decline |

Do not mechanically accept a reviewer suggestion. Reviewers can misunderstand contracts and introduce defects.

Repeat review after substantive fixes until no known actionable correctness or required-policy findings remain. Use judgment about convergence: repeated unsupported suggestions are not a reason for endless rewrites. Preserve unresolved material disagreement as a blocker with evidence.

## Keep the PR factual and concise

Follow the project's template and vocabulary. Explain:

1. The concrete problem and when it occurs.
2. Why the chosen change addresses it.
3. The resulting behavior and meaningful compatibility limits.
4. What was actually verified and what remains unverified.

Prefer specific nouns and verbs. Replace “improves robustness and reliability” with the exact behavior fixed. Avoid promotional adjectives, generic benefit lists, repeated summaries, a chronological agent diary, and invented performance/security claims.

Use comments to explain non-obvious constraints or intent. Do not add comments to make a small patch look more substantial.

Before/after outputs, a screenshot, or a short diagram can help when they convey relevant behavior. Do not force visual evidence into a nonvisual change.

Preserve AI disclosure and required authorship distinctions. Natural writing is compatible with truthful disclosure. Never optimize for concealing assistance.

## Continue after maintainer feedback

Read review summaries, inline comments, unresolved threads, and issue discussion. A PR marked approved can still contain actionable comments. Track each item against the current revision; old findings may already be addressed.

For each valid request, identify its intent, implement the smallest appropriate adjustment, test it, and reference the relevant change. Verify suggestions before applying them.

Keep review replies short and factual when publication is authorized and policy allows assistance. Where discussion is reserved for humans, provide private technical evidence and leave the response to the contributor.

Do not close threads to conceal disagreement or claim the reviewer approved the fix. Use project conventions for resolved threads and avoid duplicate replies.

Do not rewrite the PR into a new design without revisiting accepted scope. If a maintainer requests a major direction change, establish whether it still satisfies the user's goal and preserve completed useful work.
