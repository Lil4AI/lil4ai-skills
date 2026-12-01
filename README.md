# lil4ai-skills

A collection of skills for AI agents, built and maintained by [Lil4AI Labs](https://github.com/Lil4AI).

Each skill is a self-contained folder with a `SKILL.md` file — an instruction playbook an agent loads when a task matches. The format works across agents that support the SKILL.md convention (Claude Code, Gemini CLI, Antigravity, Cursor, and many others).

## Skills

| Skill | What it does | Use it when |
| --- | --- | --- |
| [commit-message](skills/commit-message/) | Writes a clear Conventional Commits message from your actual diff | You ask for a commit message — "write a commit message", "コミットメッセージ書いて" |
| [skill-authoring](skills/skill-authoring/) | Create, improve, and verify agent skills (SKILL.md playbooks) — drafting, failure-matched guidance, baseline testing, and trigger tuning | You ask to create a skill, turn a workflow into a skill, fix an existing skill, or check one before publishing — "スキルを作りたい", "スキルを改善したい" |
| [git-rescue](skills/git-rescue/) | Diagnose Git mistakes from symptoms and guide safe recovery — preserve the current state first, then recover with reflog and backup anchors | You committed to the wrong branch, lost commits after a reset, or are stuck in a conflict — "ブランチ間違えた", "resetで消えた", "gitやらかした" |
| [debug-root-cause](skills/debug-root-cause/) | Diagnose bugs and failing tests with a strict reproduce → hypothesize → isolate → fix → verify loop — no band-aid patches, no unrelated edits | A bug, stack trace, or failing test to fix — "エラーが出る", "テストが落ちる", "バグ調査" |
| [plan-before-code](skills/plan-before-code/) | Require a concise implementation plan (files, steps, risks, verification) and user approval before writing code — no runaway diffs | You want a feature implemented or a refactor done — "実装して", "機能追加して", "リファクタして" |
| [env-doctor](skills/env-doctor/) | Diagnose environment and toolchain failures layer by layer (runtime → dependencies → env vars → PATH) with read-only checks before any reinstall | "環境が動かない", "コマンドが見つからない", "ビルドが通らない", "モジュールが見つからない" |
| [pr-description](skills/pr-description/) | Turn a git diff and commit history into a reviewer-focused PR description (Why, What, Review Focus, honest Verification) — no file dumps, no fabricated test results | "PRの説明書いて", "プルリク本文作って", "diffからPRまとめて" |

## Install

### With the skills CLI (recommended)

```bash
# Install all skills into the current project
npx skills add Lil4AI/lil4ai-skills

# Install one skill, for your user (available in every project)
npx skills add Lil4AI/lil4ai-skills --skill commit-message -g
```

### Manually

Copy the skill folder (`skills/<name>/`) into your agent's skills directory, for example:

- Claude Code: `~/.claude/skills/` (user) or `.claude/skills/` (project)
- Antigravity / Gemini CLI: `~/.gemini/antigravity-cli/skills/`

No build step — the folder works as-is.

## Adding a skill

1. Copy `template/` to `skills/<your-skill-name>/` and rename `SKILL.template.md` to `SKILL.md`. (The template file is deliberately not named `SKILL.md`, so installers don't pick it up as a skill.)
2. The folder name and the frontmatter `name` must match.
3. Write the `description` with care: it is both the catalog entry and the trigger that decides when an agent loads the skill. Say what the skill does, the phrases that should trigger it, and when *not* to use it.
4. Keep each skill self-contained — everything it needs lives inside its own folder.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

Copyright 2026 Lil4AI Labs
