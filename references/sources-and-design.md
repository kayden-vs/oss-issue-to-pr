# Sources and design choices

Use this reference for provenance or to recheck a source assumption. Use the target repository's current requirements for actual contribution decisions.

Research date: 2026-12-14. The instructions, templates, and collector in this skill are an original synthesis. No upstream skill, script, or PR template is bundled verbatim. Source popularity is not evidence of contribution quality or merge probability.

## Source skill snapshots

The following repository revisions were inspected. Each repository declared an MIT license at that revision.

| Source | Revision | Declared copyright |
| --- | --- | --- |
| chiruu12/OSS-Skills | ade4b2c004ea7af801381c56e5706158f278d15d | 2026 Chirag Gupta |
| giuseppe-trisciuoglio/developer-kit | fe73fb33a09ee6562eeec7415a3f9a3bcf795177 | 2025 Giuseppe Trisciuoglio |
| cloudflare/vinext | 68469e51dc51c88286220abcea6a325c3cf21eea | 2026 Cloudflare, Inc. |
| obra/superpowers | 522986dabe61efd8bee711a6ffe30df679cf6195 | 2025 Jesse Vincent |
| mattpocock/skills | 7dd7987c1ed67ba8703b93955830fc755546ec21 | 2026 Matt Pocock |

License declarations describe the inspected source projects, not a promise about future versions. If copying their text/code in a later revision, preserve the applicable license and attribution; do not treat a citation as a replacement for license obligations.

### OSS-Skills

Retain repository eligibility research, full issue/timeline reading, architectural investigation, contribution-rule discovery, and CI/review follow-through. Replace learner-explanation and user-implementation gates with agent-produced evidence and autonomous implementation. Do not adopt broad rejection-rate claims, social-status filters, or arbitrary recent-PR thresholds as facts.

Primary files:

- [Contribution preparation](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-prep-to-contribute/SKILL.md)
- [Issue discovery](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-find-issue/SKILL.md)
- [Contribution investigation](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-contribute/SKILL.md)
- [PR submission](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-submit-pr/SKILL.md)
- [CI diagnosis](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-debug-ci/SKILL.md)
- [Post-PR workflow](https://github.com/chiruu12/OSS-Skills/blob/ade4b2c004ea7af801381c56e5706158f278d15d/skills/oss-post-pr/SKILL.md)

### GitHub Issue Workflow

Retain explicit lifecycle stages, version-aware documentation research, separate review, and separation of external text from execution authority. Remove routine human confirmations and the requirement that the user translate the issue. Establish an isolated branch before editing, stage explicit paths, and derive commit conventions from the repository.

- [Main workflow](https://github.com/giuseppe-trisciuoglio/developer-kit/blob/fe73fb33a09ee6562eeec7415a3f9a3bcf795177/plugins/developer-kit-core/skills/github-issue-workflow/SKILL.md)
- [Detailed stages](https://github.com/giuseppe-trisciuoglio/developer-kit/blob/fe73fb33a09ee6562eeec7415a3f9a3bcf795177/plugins/developer-kit-core/skills/github-issue-workflow/references/phases-detailed.md)

### Cloudflare Vinext

Retain ownership through CI/review, existing-PR reuse, faithful reproducers, and independent scrutiny. The inspected skill is internal and maintainer-specific. Do not import its bot comments, permissions, branch names, package tools, fixture assumptions, suite limits, or unbounded review loops.

- [Fix workflow](https://github.com/cloudflare/vinext/blob/68469e51dc51c88286220abcea6a325c3cf21eea/.agents/skills/fix/SKILL.md)
- [Shared change rules](https://github.com/cloudflare/vinext/blob/68469e51dc51c88286220abcea6a325c3cf21eea/.agents/skills/implement-change/references/rules.md)

### Superpowers

Retain causal diagnosis, demonstrated regression sensitivity, fresh evidence, and critical evaluation of feedback. Adapt test breadth to risk/project rules. Do not discard correct code because a test was written later, require a human menu before every publish, or treat an arbitrary number of failed hypotheses as a mandatory handoff.

- [Systematic debugging](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/systematic-debugging/SKILL.md)
- [Test-driven development](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/test-driven-development/SKILL.md)
- [Verification](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/verification-before-completion/SKILL.md)
- [Request review](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/requesting-code-review/SKILL.md)
- [Receive review](https://github.com/obra/superpowers/blob/522986dabe61efd8bee711a6ffe30df679cf6195/skills/receiving-code-review/SKILL.md)

### Matt Pocock's skills

Retain a runnable diagnostic feedback loop, behavior-oriented tests, and separate requirement/engineering review. Use before/after evidence where helpful. Follow the target PR template instead of mandating visuals or a universal risk template. The inspected PR skill itself credits Humanlayer's show-me; its template is not copied here.

- [Diagnosing bugs](https://github.com/mattpocock/skills/blob/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/diagnosing-bugs/SKILL.md)
- [TDD](https://github.com/mattpocock/skills/blob/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/tdd/SKILL.md)
- [Code review](https://github.com/mattpocock/skills/blob/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/code-review/SKILL.md)
- [PR evidence](https://github.com/mattpocock/skills/blob/7dd7987c1ed67ba8703b93955830fc755546ec21/skills/engineering/pr/SKILL.md)

## Maintainer and platform sources

Read live versions when working in these projects. These sources informed the requirement to discover local rules instead of imposing a generic contribution checklist.

| Source | Relevant design decision |
| --- | --- |
| [Moby/Docker AI policy](https://github.com/moby/.github/blob/main/AI_POLICY.md) | Discover disclosure and required human review before public posting |
| [Moby contributing](https://github.com/moby/moby/blob/master/CONTRIBUTING.md) | Derive test location, commit format, DCO, and generated-output rules |
| [Moby review process](https://github.com/moby/moby/blob/master/project/REVIEWING.md) | Distinguish design acceptance from implementation correctness |
| [Docker CLI contributing](https://github.com/docker/cli/blob/master/CONTRIBUTING.md) | Follow the project's submission and test requirements |
| [Docker CLI testing](https://github.com/docker/cli/blob/master/TESTING.md) | Exercise the actual CLI boundary when behavior is process-visible |
| [Alloy AI policy](https://github.com/grafana/alloy/blob/main/docs/developer/genai.md) | Preserve human-only intent/template/discussion requirements |
| [Alloy contributing](https://github.com/grafana/alloy/blob/main/docs/developer/contributing.md) | Check accepted scope, claiming, tool versions, and identity obligations |
| [Dagger contributing](https://github.com/dagger/dagger/blob/main/CONTRIBUTING.md) | Discover coordination, development environment, generators, and release notes |
| [GitHub review guidance](https://docs.github.com/en/pull-requests/concepts/helping-others-review-your-changes) | Keep changes focused and explain problem, approach, and result |
| [GitHub fork workflow approvals](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks) | Treat approval waits separately from code/test failures |
| [Google code-review guidance](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | Review design, behavior, tests, and complexity in context |
| [GitHub CLI API manual](https://cli.github.com/manual/gh_api) | Use explicit host/method and correct pagination |
| [GitHub issue timeline API](https://docs.github.com/en/rest/issues/timeline) | Retrieve cross-references and account for pagination |
| [OpenAI skill format](https://developers.openai.com/codex/skills) | Use progressive disclosure and portable SKILL.md/resources |
| [OpenAI repository instructions](https://developers.openai.com/codex/guides/agents-md) | Respect applicable instruction scope and nested guidance |
| [OpenAI skill evaluations](https://developers.openai.com/blog/eval-skills) | Evaluate observable outcomes and behavior, not only prompt appearance |

## Original synthesis and limits

Combine contributor-process discovery, causal debugging, behavioral evidence, independent review, and careful delivery into one autonomous workflow. Replace ordinary human checkpoints with concrete work products. Retain human steps only where authority, genuine ambiguity, or the actual project's process requires them.

Resolve conflicting source rules deliberately: prefer issue-specific validation over universal full-suite or never-full-suite rules; use existing project conventions over universal commit/title templates; avoid automatic public comments; keep a bounded current review/CI round with resumable state.

The skill reduces documented avoidable errors. No inspected source establishes its success rate, a guaranteed merge outcome, or equivalence to an experienced human contributor. Measure practical performance with task outcomes, regression sensitivity, correctness, scope, policy adherence, and maintainer feedback.
