# OSS Issue to PR

`oss-issue-to-pr` is a Codex skill for turning a GitHub issue into a focused pull request. Give it an issue link and it’ll help you figure out what the maintainers want, make the change, and show how the fix was tested.

It’s especially handy when you’re new to a project. Nobody wants to spend a Saturday fixing a bug only to find out someone else already has a PR open for it.

## Install

Clone this repo into your personal skills directory, then start a new Codex session.

```sh
git clone https://github.com/kayden-vs/oss-issue-to-pr.git ~/.agents/skills/oss-issue-to-pr
```

Codex can use a connected GitHub account or the GitHub CLI. If you’re using the CLI, run `gh auth status` to check that you’re signed in.

## Try it out

Replace the example link with an issue you’d like to work on. If you want to review the patch yourself first, try this in Codex.

```text
$oss-issue-to-pr https://github.com/OWNER/REPO/issues/123
Keep everything local. Show me the diff, test results, and a draft PR description.
```

**Using the skill name with just an issue link gives Codex permission to push and open a PR** once the change is ready and the project’s rules allow it.

```text
$oss-issue-to-pr https://github.com/OWNER/REPO/issues/123
```

Already have a PR? You can pick up where you left off.

```text
$oss-issue-to-pr Address the review feedback on https://github.com/OWNER/REPO/pull/456
Rerun the relevant tests and push the fixes to the same branch.
```

## What happens along the way?

- **Before coding**, Codex reads the discussion, looks for overlapping PRs, and checks the project’s contribution and AI policies. If you need to be assigned first, it drafts a comment you can post and waits for assignment.
- **While fixing the issue**, it works on an isolated branch, traces the cause, and aims to show a regression test failing before the fix and passing afterward.
- **Before opening a PR**, it reviews the diff, follows the project’s PR template, and spells out what passed and what it couldn’t verify.
- **After opening it**, it checks CI and follows up on failures caused by the change. Posting issue comments or replying to reviewers requires separate permission.

If the bug is already fixed or another PR covers it, Codex will show you what it found so you can skip the duplicate work.

Curious how it works? Take a look at [the skill instructions](SKILL.md) or browse the [step-by-step guides](references/).
