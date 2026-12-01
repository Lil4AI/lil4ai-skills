---
name: commit-message
description: Write a clear git commit message from the actual changes. Use when the user asks to draft, generate, or improve a commit message, or says things like "commit message", "write a commit message", or "コミットメッセージ". Follows Conventional Commits unless the repository has its own convention.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# Commit Message

Write a commit message that describes the real diff — never a generic one.

## Steps

1. **Read the changes first.** Run `git diff --staged`. If nothing is staged, run `git diff` and `git status` to see what would be committed. Never describe changes that are not in the diff.
2. **Check for mixed changes.** If the diff contains several unrelated changes, say so and propose one message per logical change instead of a single mixed message.
3. **Follow the repo's own convention if it has one.** Skim `git log --oneline -20`: if the history uses a consistent style or language, match it. Otherwise use Conventional Commits (below).
4. **Pick the type:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, or `revert`. Add a scope in parentheses when one area clearly dominates, e.g. `feat(auth):`.
5. **Subject line:** imperative mood ("add", not "added"), no trailing period, at most 72 characters — aim for about 50. Say what the change does, not what you did.
6. **Body (only when it adds information):** wrap at 72 characters. Explain *why* the change exists and anything the diff cannot show. Skip the body for trivial changes.
7. **Breaking changes:** put `!` after the type/scope and add a `BREAKING CHANGE:` footer describing the breakage.

## Output

Return the finished message in a single code block, ready to paste. Match the language of the repository's history (English or Japanese) unless the user asks otherwise.
