---
name: env-doctor
description: Diagnose local environment, toolchain, and setup failures systematically in strict layer order (Runtime -> Dependencies -> Environment Variables -> PATH/Permissions) using read-only checks before any reinstall or config change. Use when commands fail to start, builds break on a specific machine, modules or binaries are not found, or local tools behave inconsistently—including Japanese phrases such as "環境が動かない", "コマンドが見つからない", "ビルドが通らない", "モジュールが見つからない", or "環境構築で詰まった". Do not use for application logic bugs when the environment runs normally, Git history recovery, or general coding questions.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# Env Doctor

Diagnose "it doesn't work on my machine" failures by isolating one layer at a time in strict order: **Layer 1: Runtime -> Layer 2: Dependencies -> Layer 3: Environment Variables -> Layer 4: PATH / Permissions / Ports**. Stop blind reinstalls and random shell-profile edits.

## Gate: Inspect before mutating

- **Never suggest destructive or mutating fixes first:** Do not tell the user to run `rm -rf node_modules`, recreate `.venv`, clear caches, upgrade packages, or edit `~/.zshrc` / `~/.bashrc` until read-only diagnostics prove which layer is broken.
- **Protect secrets:** When inspecting environment variables, instruct the user to check presence or format (e.g., `test -n "$VAR" && echo "set"`) without pasting raw API keys or tokens into chat.
- **No `sudo` workarounds:** Never suggest `sudo npm install` or `sudo pip install` to bypass permission errors; diagnose ownership or version-manager paths instead.

## The one rule: eliminate one layer at a time

| Rationalization you'll feel | Why it's wrong |
| --- | --- |
| "Just delete `node_modules` or `.venv` and reinstall" | Wastes time and fails identically if the real cause is a wrong runtime version or `PATH` mismatch |
| "Add `export PATH=...` to `~/.zshrc` to fix command not found" | Blindly stacking `PATH` entries creates hidden conflicts across projects and masks version-manager issues |
| "Upgrade Node/Python to the latest version" | Latest versions often introduce breaking changes instead of matching the project's pinned version (`.nvmrc`, `.python-version`, `mise.toml`) |
| "Check all 4 layers at once with a 15-command script" | Dumps noisy output and overwhelms the user. Run 2–4 targeted read-only checks for the most likely layer first |

## Diagnostic Layer Order

1. **Layer 1 — Runtime & Toolchain:** Compare active binary/version (`which`, `-v`, `mise current` / `asdf current`) against project-pinned versions.
2. **Layer 2 — Dependencies & Lockfiles:** Check active virtual environment, lockfile match, and package manager mismatch (e.g., `npm` vs `pnpm`).
3. **Layer 3 — Environment Variables & Config:** Verify required vars from `.env.example` are loaded in the target process (not just in another terminal) and check proxy/`NODE_ENV` overrides.
4. **Layer 4 — PATH, Permissions & OS/Ports:** Check `which -a <cmd>`, IDE integrated terminal vs. system terminal differences, port conflicts (`lsof -i`), and architecture (`arm64` vs `x86_64`).

## Output — always this shape

Respond in the same language as the user.

### 1. Current Hypothesis
- **Target Layer:** [Layer 1 / 2 / 3 / 4]
- **Why:** [1 sentence connecting the error symptom to this layer]

### 2. Diagnostic Commands (Read-Only)
```bash
# 2–4 short read-only commands to confirm or rule out this layer
```

### 3. What to Look For
- **If [expected mismatch]:** That confirms this layer is the cause.
- **If [looks normal]:** This layer is ruled out; we move to the next layer.

### 4. Next Step
- Ask the user to share the output (redacting any secrets) before applying a targeted fix.