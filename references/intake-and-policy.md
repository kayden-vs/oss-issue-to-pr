# Intake and contribution policy

## Contents

- Identify the real request
- Establish contribution eligibility
- Draft early comments and handle assignment
- Read policy with provenance
- Resolve uncertainty without a permission ladder
- Handle repository-specific constraints
- Record an actionable decision

## Identify the real request

Use the issue URL as repository identity, not the current terminal directory. Require a valid issue path and verify returned metadata. A renamed/transferred issue can redirect; verify the canonical destination before editing or publishing. Treat a PR URL as an existing-PR continuation only when that matches the user's request.

Preserve the distinction between:

| Request | Endpoint |
| --- | --- |
| Explicit $oss-issue-to-pr with an issue URL | Complete the defined issue-to-PR workflow, including publication when project rules and host permissions permit |
| Explain or assess this issue | Read-only analysis |
| Fix it / prepare a contribution | Complete local changes, evidence, and PR text; use established publication scope |
| Resolve it end to end and open a PR | Publish when authorized and project requirements are met |
| Prepare only / no push | Complete local work and a reviewable draft; no remote mutation |
| Address feedback on this PR | Update the verified existing task; publish changes/replies only within authorization |

Do not silently widen the scope from one issue to repository-wide auditing. Treat newly discovered unrelated defects as local observations unless separately requested.

## Establish contribution eligibility

Read the entire relevant conversation, including newer comments that supersede the issue description. Search open and closed PRs by issue number, key symbols, subsystem, symptom, and alternative terminology. Inspect timeline cross-references and any closing/transfer events.

Distinguish these situations:

| Finding | Appropriate next action |
| --- | --- |
| Open, understood issue with an accepted direction | Proceed under project contribution rules |
| Closed as fixed and behavior is present in the target branch | Verify the behavior, report evidence, and avoid a duplicate PR |
| Closed as unsupported, duplicate, or not planned | Inspect rationale and linked work; do not treat reopening as authorized |
| Active equivalent PR by another contributor | Assess overlap and maintainer direction; prepare useful local evidence rather than race it |
| Related PR covers only part of the problem | Identify the remaining scope and dependency before deciding whether to proceed |
| Assigned issue with explicit maintainer invitation to help | Follow that direction; assignment alone need not block collaboration |
| Stale assignment or abandoned PR | Check discussion and current state; age alone does not grant permission to take over |
| Reporter-proposed redesign without maintainer agreement | Investigate; do not implement a large public-contract change on speculation |
| Required assignment/triage/design approval absent | Do bounded preliminary research, draft the appropriate request with a tentative approach if supported, and wait before substantial implementation |
| Archived, restricted, or inaccessible repository | State the exact limit and preserve useful local work |

Draft an early issue comment when required or when it would usefully communicate intent, coordinate work, or check a proposed approach. Do not post it automatically. Never ask the user to relay a question already answered in the thread.

Do not filter contribution suitability by the author's social status, star counts, or an arbitrary number of externally merged PRs. Such observations cannot establish that a particular contribution is welcome.

## Draft early comments and handle assignment

Read the actual process and current issue state before deciding whether a comment or assignment is needed. Distinguish a recommendation to introduce work from a prerequisite to starting it. Do not invent an assignment requirement because a repository has an assignee field or because other contributors sometimes ask for assignment.

Apply the prerequisite to the activity the rule actually covers. If the project prohibits work beyond reading the issue/process before a claim or assignment, limit preparation to that reading and the request; do not assume exploratory execution or code investigation is permitted.

| Situation | What to give the user | Work allowed before the next event |
| --- | --- | --- |
| No comment required and no concrete coordination benefit | No unnecessary comment | Continue normally |
| An early comment is recommended or useful; no prerequisite blocks work | A short paste-ready notice with the intended scope/approach | Continue the authorized task in the same turn while the user can paste it; do not wait for a reply |
| The project requires a posted notice before implementation, but no assignment/approval | A short paste-ready notice and the exact source of the rule | Continue permitted reading/preparation while the user posts; start implementation once posting is established |
| The project requires assignment or maintainer approval before work | A paste-ready assignment/approval request with a supported tentative approach when possible | Limit work to preliminary issue/policy/source reading; wait for assignment or the explicit permission the project requires |
| The user is already assigned or the required permission is already granted | Acknowledge the existing evidence; avoid a duplicate request | Proceed without asking for permission again |

For an optional comment, surface the draft in an early progress update instead of saving it for the final PR handoff. Explain in one sentence why it would help, then continue working. Do not ask “Would you like me to write a comment?” The user has already requested this behavior.

For a strict notification-first rule, show the draft promptly and do permissible preliminary work while the user posts it. A user confirmation that it was posted, a supplied comment link, or observed issue state can establish completion; do not demand redundant confirmation. Do not treat an unposted draft as a completed notification.

For required assignment/approval, read enough to make the request credible: the issue and discussion, relevant contribution rule, competing work, and a narrow code path or existing test if readily available. Avoid heavy environment setup, exhaustive diagnosis, code/test changes, a full solution, or a PR draft before permission. End with the request and the condition for resuming; do not poll indefinitely for a maintainer response. A posted request, silence, an emoji reaction, or the user's statement “I asked” does not itself establish assignment/approval.

When the user returns, check current assignment or explicit maintainer permission against the project's rule. An unambiguous user report that the required permission was granted can supply that evidence; refresh live state when accessible. If formal assignment is mandatory, do not silently replace it with an unrelated supportive comment. If another contributor owns overlapping work, use the coordination guidance above instead of racing them.

Write comments naturally and specifically:

- Use two to four short sentences when sufficient: intent/request, a tentative approach if supported, and relevant verification.
- Ground technical details in what you actually read. Say “I'd start by checking...” when the cause is still uncertain.
- Do not claim that the user already reproduced, fixed, tested, or understood something they have not done. Avoid promised timelines or claims of ownership.
- Replace placeholders with verified details or omit the unsupported detail. Do not invent an approach to make the request look impressive.
- Follow any required claim wording or bot command, but provide it for the user to paste rather than executing it yourself.
- Keep explanations and policy citations outside the copyable comment unless the comment itself needs a source.
- Respect actual human-only writing requirements. If AI-drafted issue text is prohibited, give concise technical facts for the user to compose from and explain the exact restriction.

Adapt these shapes; do not mechanically reuse them:

~~~text
I'd like to work on this. I'll start by checking [specific path or behavior] and add a regression test for [reported case], keeping the change focused on [scope].
~~~

~~~text
Could you assign this to me? From an initial look, I'd start by checking [specific area] and test [reported behavior] before making a focused fix.
~~~

Do not append an assignment request to an advisory notice when assignment is unnecessary. A useful comment is coordination, not a new approval checkpoint.

## Read policy with provenance

Inspect root and applicable nested guidance. Use the host's instruction precedence for AGENTS.md / AGENTS.override.md. Discover additional subtree rules when editing below the initial working directory. Also examine:

- CONTRIBUTING and developer documentation, linked organization-wide contribution files, code of conduct, and security-reporting instructions.
- AI_POLICY, generative-AI documentation, and AI-specific clauses in templates or contributor guides.
- PR templates, issue forms, release-note tooling, supported-version and compatibility policies.
- CI workflows, relevant local scripts, generators, formatting/linting rules, commit/title checks.
- DCO, CLA, author-email, cryptographic-signature, and branch protection requirements where accessible.
- A few recent relevant merged PRs for conventions and maintainer preferences when written rules leave a gap.

Search results are leads. Read the actual text that imposes the rule. Record source path/URL, revision or observation time, applicable scope, and the concrete obligation. A failed lookup means unknown, not “no policy.”

Use a small policy table in the work record:

| Topic | Requirement | Evidence | State / consequence |
| --- | --- | --- | --- |
| Accepted scope | ... | Issue/comment/design source | ... |
| Comment / assignment | Advisory notice, required posted notice, or required assignment/approval | Exact policy and current issue state | Draft / posted / awaiting assignment / granted |
| AI implementation | ... | Current policy | ... |
| Human review/writing | ... | Current policy/template | ... |
| Base and branch | ... | Contribution guide | ... |
| Tests and outputs | ... | Relevant CI/doc | ... |
| DCO / CLA / signature | Separate requirements | Exact source | ... |
| Publication/disclosure | ... | Policy and user request | ... |

When sources conflict, inspect specificity, applicability, and currency. A random comment or old merged PR does not silently override an explicit current policy. Keep unresolved material conflicts visible and ask a narrow question only when they block the next consequential step.

## Resolve uncertainty without a permission ladder

Resolve ordinary engineering choices from code, tests, history, and project conventions. Explain assumptions in the record; continue when their consequences are low risk and reversible.

Escalate only a real missing dependency:

- Conflicting requirements would produce incompatible externally visible behavior.
- Access, authentication, a credential, or an essential runtime cannot be obtained through permitted existing facilities.
- A legal attestation or required human act has not occurred.
- The next action would change shared history, destroy user data, incur unapproved cost, or exceed the task.
- The project's current rules require human-authored intent, discussion, approval, or review.

Before asking, finish independent work permitted at the current stage. For a required assignment/approval prerequisite, this means bounded preliminary research and a useful request, not a complete implementation. State the exact blocked action, source of the constraint, what is complete, and the minimal input needed. Do not ask for a vague “approval to continue.”

If missing authorization concerns only sending a question, prepare its exact wording and explain why an answer changes implementation. If policy requires claiming an issue before implementation, do the allowable research first and do not pretend the claim occurred.

## Handle repository-specific constraints

Re-fetch current policies on each task; the following are examples observed on 2026-12-14, not immutable rules:

- Moby/Docker's shared AI policy requires disclosure and human review/editing before AI-assisted material is posted. An agent's independent review does not satisfy that human requirement.
- Alloy distinguishes factual implementation/PR material from human-only intent, designated template sections, and discussion. Leave prohibited sections for the human; do not ghostwrite them and label them human-authored.
- Contribution guides can require an issue claim, accepted design, release-note fragment, particular test location, or generated output.
- DCO sign-off, CLA acceptance, and a cryptographic commit signature are different obligations. Passing one says nothing about the others.

Find current sources through the target repository. Use the source record only to locate and understand examples.

If a repository prohibits the requested AI implementation entirely, stop that implementation and provide the permitted factual assessment. If it permits implementation but requires final human review, complete the contribution and an evidence packet before handing off. If it reserves design decisions for humans, do not manufacture intent; proceed only from already supplied/accepted human intent.

Do not route around restrictions using a draft PR, another account, an omitted disclosure, a different tool name, or an invented claim that the user read the work.

## Record an actionable decision

Choose an evidence-backed disposition:

- Proceed autonomously within the established task and allowed contribution process.
- Investigate a bounded uncertainty before choosing an implementation.
- Prepare technical work pending an identified final human requirement.
- Await actual coordination/design/access required before more work.
- Already resolved, superseded, out of scope, or disallowed.

Keep the decision revisable. Refresh before remote publication; an issue can acquire a competing fix or new maintainer direction during implementation.
