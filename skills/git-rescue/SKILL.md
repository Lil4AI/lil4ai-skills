---
name: git-rescue
description: Diagnose Git mistakes from symptoms and guide safe, step-by-step recovery using read-only inspection, backup anchors, and git reflog, always preserving the current state before running any mutating command. Use whenever the user reports a Git mishap, accidental data loss, or asks how to undo or fix a broken Git state—including committing to the wrong branch, losing commits after reset/rebase/branch deletion, stuck merge or rebase conflicts, detached HEAD, dropped stash, accidental force push, or committed secrets. Trigger on Japanese phrases such as "ブランチ間違えた", "resetで消えた", "コンフリクトが解けない", "gitやらかした", "元に戻したい", or "復旧したい". Do not use for routine Git commands, explaining Git concepts, writing commit messages, or setting up Git workflows when no mishap occurred.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# git-rescue

Diagnose Git mishaps from symptoms and provide safe, verifiable recovery steps using read-only inspection, backup anchors, and `git reflog`. The iron rule is to preserve the current state first and never let the user run an irreversible command before securing their work.

## Core Safety Rules

Rushing into a fix command is the main cause of permanent data loss in Git. Never suggest destructive or irreversible commands (`git reset --hard`, `git clean -fd`, `git checkout -- .`, `git restore .`, `git branch -D`, `git push --force`, `git rebase --abort`) before inspecting and preserving the current state.

1. **Preserve before mutating:** Always secure the current state before running any command that moves `HEAD`, rewrites history, or modifies the working tree.
2. **Protect uncommitted work first:** `git reflog` only tracks committed snapshots. Uncommitted edits and untracked files cannot be recovered by `reflog`, so check `git status` before suggesting `reset`, `checkout`, `restore`, `clean`, or `abort`.
3. **Distinguish local vs. pushed history:** If commits are already pushed to a shared branch (`main`, `develop`, team branch), default to `git revert` rather than rewriting history. Use `git push --force-with-lease` only on personal branches with an explicit warning; never suggest bare `git push --force`.

| Common rationalization | Why it fails |
| --- | --- |
| "It's a simple `reset --hard` mistake; just give the restore command." | If uncommitted changes exist in the working tree, another `reset --hard` permanently destroys them. |
| "The user is panicking; skip the backup step to save time." | `git branch rescue-backup` takes one second. Skipping it can turn a recoverable mistake into hours of lost work. |
| "`rebase --abort` just restores the prior state, so it's safe." | Aborting discards manual conflict resolutions made during the rebase. Inspect and back up edited files first. |
| "No need to ask if it was pushed; local steps are enough." | Rewriting history on a shared remote branch breaks teammates' repositories. Shared pushes require `git revert`. |

## Steps

### 1. Freeze and Inspect (Read-Only)

If the user has not shared their exact Git state, start with read-only commands to confirm the situation without changing anything:

```bash
git status
git log --oneline --graph --decorate -n 10
git reflog -n 15
```

Briefly explain what to check in the output: current branch or detached `HEAD`, active merge/rebase state, uncommitted or untracked files, and whether the branch is ahead of `origin`.

### 2. Create a Safety Net (Preserve Current State)

Anchor the current state before attempting recovery so the user can always return to it if something goes wrong:

- **Valid `HEAD` (not mid-conflict):** Create a backup branch at the current commit:
  ```bash
  git branch rescue-backup
  ```
- **Uncommitted or untracked files present:** Save them before moving branches or resetting:
  ```bash
  git stash push -u -m "rescue-backup"
  ```
- **Mid-merge or mid-rebase with manual edits to keep:** Instruct the user to copy the edited/conflicted files to a temporary directory outside the repository before aborting, since `git stash` behaves unpredictably during unresolved conflicts.

### 3. Diagnose and Guide Symptom-Specific Recovery

Provide the safest, least invasive procedure matching the symptom, with a short verification check after each critical step.

#### Symptom A: Committed to the wrong branch

1. Confirm whether the commits are local-only or already pushed (`git status` shows "Your branch is ahead of...").
2. Move or copy the commits to the intended branch:
   - New branch: `git branch <target-branch>`
   - Existing branch: switch to `<target-branch>` and run `git cherry-pick <commit-hash>`.
3. Verify the commits exist on `<target-branch>` with `git log --oneline -n 5 <target-branch>`.
4. Restore the original branch:
   - **Local-only:** Switch back and run `git reset --keep <previous-commit>` (or `--soft` to keep changes staged).
   - **Pushed to a shared branch:** Keep history intact with `git revert <commit-hash>` and push.

#### Symptom B: Lost commits after `reset`, `rebase`, or deleted branch

1. Inspect `git reflog -n 20` to find the commit hash immediately before the mistake (the entry just below `reset:`, `rebase:`, or `checkout:`).
2. Preview the candidate commit with `git show --stat <hash>` to confirm it contains the expected work.
3. Recover into a new branch first instead of overwriting the current branch directly:
   ```bash
   git switch -c rescued-work <hash>
   ```
4. Verify files and history on `rescued-work`. Only after confirming, fast-forward or merge the original branch (`git merge --ff-only rescued-work`).

#### Symptom C: Stuck in a merge, rebase, or cherry-pick conflict

1. Check `git status` to confirm which operation is in progress and list conflicted files.
2. Offer two clear paths with a default recommendation:
   - **Path 1 (Default when overwhelmed or unsure): Abort safely and restart cleanly.** Warn that manual edits from this attempt will be discarded, then run `git merge --abort`, `git rebase --abort`, or `git cherry-pick --abort`.
   - **Path 2 (Resolve and continue):** Edit conflicted files to resolve `<<<<<<<` / `=======` / `>>>>>>>` markers, verify no markers remain (`git diff --check`), stage with `git add <file>`, and run `git merge --continue` or `git rebase --continue`.

#### Symptom D: Detached `HEAD` with commits

1. Immediately save the commits by creating a branch at the current `HEAD`:
   ```bash
   git switch -c rescued-detached
   ```
2. Verify with `git status` that `HEAD` is attached to `rescued-detached`, then merge or cherry-pick into the intended branch.

#### Symptom E: Dropped stash (`git stash drop` / `clear`)

1. Find dangling stash commits:
   ```bash
   git fsck --no-reflog | awk '/dangling commit/ {print $3}'
   ```
2. Inspect candidates with `git log -n 1 --stat <hash>` to identify the lost stash.
3. Re-apply it with `git stash apply <hash>`.

#### Symptom F: Accidental force push or bad push to remote

1. Ask whether anyone else pulls from the branch.
2. If shared, prefer `git revert` or coordinate with teammates before touching remote history.
3. If restoring an accidentally force-pushed branch, find the previous hash in the local branch's `git reflog` (remote-tracking refs like `origin/<branch>@{1}` usually have no reflog — it is off by default — so do not count on them), verify it with `git log`, and update safely with `git push --force-with-lease`.

#### Symptom G: Accidentally committed secrets or sensitive files

1. If already pushed to a remote, **immediately instruct the user to revoke and rotate the exposed credentials first**—rewriting Git history does not undo exposure.
2. Only after rotation is underway, address removing the file from local or remote history.

### 4. Verify and Clean Up

1. Verify the repository state with `git status` and `git log --oneline --graph -n 10`.
2. Remind the user to keep `rescue-backup` (and any backup stash) until builds/tests pass, then clean up with `git branch -d rescue-backup` or `git stash drop`.

## Response Format

Respond in the same language as the user. Keep the tone calm and reassuring—users invoking this skill are often panicking, so state early if their commits are likely still safe in `reflog`. Structure every response in this exact order:

1. **Inspect & Preserve (Run these first):** Read-only check and backup branch/stash commands.
2. **Diagnosis:** Brief, calm explanation of what happened and whether the data is safe.
3. **Safe Recovery Steps:** Numbered steps with concrete commands and a one-line verification check per critical step.
4. **Verify & Clean Up:** Commands to confirm success and remove temporary backup branches/stashes.

## Example

**User:** "I ran `git reset --hard HEAD~3` and lost my last 3 commits! How do I get them back?"

**Good response:**

Your committed work is almost certainly still safe in Git's `reflog`. Do not run any more reset commands yet—let's inspect and secure the current state first.

### 1. Inspect & Preserve (Run these first)

```bash
git status
git reflog -n 10
git branch rescue-backup
```

- `git status`: Check for any uncommitted changes.
- `git reflog -n 10`: Find the commit hash immediately below the `reset: moving to HEAD~3` entry (e.g., `a1b2c3d`).
- `git branch rescue-backup`: Records your current position as a safety net.

### 2. Diagnosis

`git reset --hard` moved your branch pointer back 3 commits, but Git retains the old commits in `reflog` (typically for 30–90 days).

### 3. Safe Recovery Steps

Replace `<target-hash>` with the hash you found in `reflog`:

1. Recover the lost commits into a new branch first:
   ```bash
   git switch -c rescued-work <target-hash>
   ```
   *Verify:* Run `git log --oneline -n 5` and confirm your 3 commits are present.

2. Switch back to your original branch and fast-forward it to the recovered commits (assuming `git status` is clean):
   ```bash
   git switch <original-branch>
   git merge --ff-only rescued-work
   ```
   *Verify:* Run `git log --oneline -n 5` to confirm the original branch now includes the recovered commits.

### 4. Verify & Clean Up

Once you confirm everything looks right with `git status`, remove the temporary branches:

```bash
git branch -d rescued-work rescue-backup
```

If `git status` showed uncommitted changes or you cannot find the commit in `reflog`, paste the output here and I will adjust the steps.

## Gotchas

- **Never assume a clean working tree:** Always check `git status` before any command that modifies working directory files.
- **Avoid `git reset --hard` by default:** Prefer creating a new branch (`git switch -c ... <hash>`), `git reset --keep`, or `git reset --soft`.
- **Warn before `--abort` on long rebases:** Aborting discards conflict resolutions already completed in earlier commits.