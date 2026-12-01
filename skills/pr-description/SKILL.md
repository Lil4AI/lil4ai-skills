---
name: pr-description
description: Generate concise, reviewer-focused Pull Request descriptions (Why, What, Review Focus, and Verification) from git diffs and commit history, avoiding mechanical file dumps and fabricated test results. Use when the user asks to write a PR description, summarize branch changes for code review, or draft a pull request body from a diff or commit log—including Japanese phrases such as "PRの説明書いて", "プルリク本文作って", "diffからPRまとめて", or "レビュー依頼文書いて". Do not use for writing single git commit messages, reviewing someone else's PR, or drafting end-user release notes.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# PR Description

Turn raw git diff and commit history into a high-signal Pull Request description tailored for reviewers. Prioritize intent (Why), logical impact (What), review focus, and honest verification over file-by-file changelogs.

## Gate: Do not draft from thin air

- If neither a diff, commit log, nor change summary is provided: Ask the user for `git diff main...HEAD` (or `git log main..HEAD --oneline`) before drafting. Do not invent changes.
- If test/verification results are not provided: Never claim tests passed. Output unchecked checkboxes (`- [ ]`) with concrete suggested verification steps for the user to confirm before posting.

## The one rule: write for the reviewer's 30-second scan

| Rationalization you'll feel | Why it's wrong |
| --- | --- |
| "List every modified file so nothing is left out" | Reviewers already have the GitHub file tree. File dumps bury the actual intent in noise |
| "The diff is small, so skip Review Focus" | Even a 5-line diff can have subtle edge cases or backwards-compatibility risks. If it is genuinely mechanical, state that explicitly |
| "Assume unit tests pass so the template looks complete" | Fabricating verification breaks reviewer trust and lets untested regressions merge |
| "Combine refactoring and behavior changes into one bullet" | Mixing them forces reviewers to scrutinize mechanical moves as if they were logic changes. Separate them explicitly |

## Output — always this shape

Respond in the same language as the user, outputting ready-to-paste Markdown. Omit Notes / Follow-ups if empty.

```
## Summary (Why & What)
- **Why:** [1–2 sentences on the problem, bug, or goal]
- **What:**
  - [Logical change 1 grouped by intent, not file name]
  - [Logical change 2]

## Review Focus
- [Specific logic, state transition, edge case, or trade-off the reviewer should scrutinize]
- [Call out any pure refactoring separately so reviewers can skim it safely]

## Verification
- [x] [Verified command/check explicitly confirmed by the user]
- [ ] [Unverified check or manual test the author should run before merging]

## Notes / Follow-ups (Optional)
- [Breaking changes, migrations, env vars, or intentionally deferred work]
```
