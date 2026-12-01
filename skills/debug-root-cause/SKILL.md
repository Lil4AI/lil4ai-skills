---
name: debug-root-cause
description: Diagnose software bugs, failing tests, and runtime errors using a strict Reproduce -> Hypothesize -> Isolate -> Root-Cause Fix -> Verify loop to stop band-aid patches and unrelated edits. Use when the user reports a bug, stack trace, failing test, unexpected runtime behavior, or asks to "fix this error", "直して", "バグ調査", "エラーが出る", "テストが落ちる", or "とりあえずエラーを消して". Do not use for environment, runtime version, or dependency installation failures, Git history recovery, pure conceptual questions about what an error message means, or greenfield feature implementation.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# Debug Root Cause

Stop symptom-masking patches and unfocused edits by enforcing a strict diagnostic loop: **Reproduce -> Hypothesize -> Isolate -> Root-Cause Fix -> Verify**.

## Gate: Do not patch without evidence

- **If reproduction steps, error output, or relevant code are missing:** Stop after **3. Isolation** and give the smallest command or inspection step to gather the missing fact. Do not emit a speculative code patch.
- **If the user declares an active production outage and demands an immediate guard:** You may provide a minimal guardrail, but label it explicitly as **Temporary Mitigation (not a root-cause fix)** and still require the isolation step to find the underlying cause.
- **If reproduction evidence and relevant code are present:** Run all five sections and produce the smallest fix scoped strictly to the root cause.

## The one rule: fix the cause, not the symptom

| Rationalization you'll feel | Why it's wrong |
| --- | --- |
| "The user is in a hurry — adding `?.` or `try/catch` will stop the crash right now" | Masking an unexpected `undefined` or exception hides the real failure and turns a loud crash into silent data corruption |
| "I can probably guess the bug from the error message alone" | Guessing without inspecting the code or logs wastes turns and often introduces a second bug |
| "The user said I can refactor nearby code while I'm here" | Mixing refactoring with a bug fix muddies the diff and makes regressions hard to bisect. Fix and verify first; refactor in a separate step |
| "Changing these 3 other files might also help" | Unrelated edits expand blast radius. Touch only what the confirmed root cause requires |

## Output — always this shape

Respond in the same language as the user.

### 1. Observed Facts & Reproduction
- **Symptom:** Exact error message, failing assertion, or unexpected behavior
- **Repro status:** Confirmed (exact command/steps) or Missing (what is needed)

### 2. Hypotheses (ranked)
1. [Most likely cause — tied to a specific line, state, or data flow]
2. [Second plausible cause]

### 3. Isolation Step
- [The single smallest check, log, or minimal test that distinguishes Hypothesis 1 from 2]
*(Stop here and wait for output if evidence is insufficient to confirm the root cause.)*

### 4. Root Cause & Minimal Fix
- **Root cause:** One-sentence causal explanation of why the failure happens
- **Scope:** Exact file(s) and function(s) to change (and what is intentionally left untouched)
- **Fix:** Minimal diff addressing the root cause

### 5. Verification
- Exact command or test to confirm the failure is resolved
- One regression check (edge case or test case) to ensure it does not recur
