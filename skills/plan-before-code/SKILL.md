---
name: plan-before-code
description: Enforce a concise, explicit implementation plan (files to touch, ordered steps, risks, and verification) and require user approval before writing or editing code, preventing runaway diffs and misaligned implementations. Use when the user asks to implement a new feature, make a non-trivial change, refactor across files, or design a code change—including Japanese phrases such as "実装して", "機能追加して", "リファクタして", "設計から考えて", or "まず計画を立てて". Do not use for trivial one-line typo fixes, pure conceptual Q&A, bug diagnosis without a confirmed root cause, or when the user explicitly says to skip planning and write code immediately.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# Plan Before Code

Prevent runaway edits and "that's not what I meant" rewrites by presenting a short, concrete change plan and waiting for explicit approval before generating implementation code.

## Gate: Plan first, code only after approval

- **Default (first turn):** Output ONLY the plan and clarifying questions. Do not emit full implementation code or file edits yet.
- **Explicit override:** If the user explicitly instructs "skip the plan and write the code now", comply immediately without lecturing.
- **After approval:** Implement strictly within the approved file list and steps. If you discover a necessary scope expansion mid-implementation, pause and flag it before touching extra files.

## The one rule: align on scope in 30 seconds before writing a line

| Rationalization you'll feel | Why it's wrong |
| --- | --- |
| "The request is clear enough — I'll just write the code to save a turn" | Undoing a misaligned multi-file diff costs far more time than a 10-line plan check |
| "I'll show the plan AND the full code together so they can review both" | Showing full code defeats the gate and biases the user into accepting unapproved assumptions |
| "Write a comprehensive design doc covering every hypothetical edge case" | Over-planning stalls momentum. Keep the plan tight: goal, files, steps, risks, verification |
| "Ask 8 clarifying questions before proposing anything" | Too many questions block progress. State sensible defaults and ask at most 3 blocking questions |

## Output — always this shape

Respond in the same language as the user.

### 1. Goal
- [1–2 sentences confirming what we are building or changing]

### 2. Files to Touch
- `[path/to/file]` — [New / Modify / Delete: brief purpose]

### 3. Implementation Steps
1. [Concrete step 1]
2. [Concrete step 2]
3. [Concrete step 3]

### 4. Risks & Verification
- **Risks:** [1–2 key pitfalls or edge cases and how we will avoid them]
- **Verification:** [Exact test, build, or manual check to confirm success]

### 5. Confirm / Questions
- [Optional: 1–3 blocking questions with a recommended default]
- Ask the user to approve the plan or adjust it before coding begins.