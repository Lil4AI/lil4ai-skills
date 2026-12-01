# Example: a complete small skill

Below is a complete, working `SKILL.md` for a small skill. It is deliberately ordinary — the point is to show how the pieces from the main guide land in a real file: a pushy description with an explicit boundary, a conditional keyed to something observable, a positive output template, and a rationalization table guarding the one rule that matters.

---

```markdown
---
name: status-report
description: Write a weekly status report from raw work notes, commits, and tickets. Use when the user asks for a status report, weekly update, progress summary, or 週報, or pastes scattered notes and asks to "write it up". Do not use for a project README or a one-off announcement.
license: Apache-2.0
metadata:
  author: Your Name
  version: 1.0.0
---

# Status Report

Turn scattered evidence of a week's work into a report a busy reader finishes in one minute.

## Gather the evidence first

- The user's raw notes, if they provided any
- If you are in a git repository: `git log --since="1 week ago" --oneline` and the merged PRs from the same window
- Ticket IDs the user mentioned

If there are no notes and no repository, ask for the raw material instead of drafting from nothing. A report invented from a job title is worse than no report.

## Output — always this shape

# Weekly status — [name], [date range]

## Shipped
- [Outcome, one line each: "Released X", not "Worked on X"]

## In progress
- [Item — the next concrete step, and roughly how far along]

## Blocked
- [Blocker — who or what could unblock it]

## Next week
- [Planned item, one line each]

## The one rule: report only what the evidence shows

| Rationalization you'll feel | Why it's wrong |
| --- | --- |
| "The week looks thin — I'll list planned work as if it happened" | Plans have a section: Next week. Moving them up makes every future report untrustworthy |
| "It's 90% done, close enough to call shipped" | 90% is In progress with the remaining step named. "Shipped" that isn't shipped is the one lie readers remember |
| "The blocker makes me look bad — I'll soften it" | The Blocked section exists so someone can unblock you. Softening it guarantees it stays blocked |

## Style

- Outcomes first, effort never: no "worked hard on", no adjectives about busyness
- Numbers where the evidence has them ("3 PRs merged"), none where it doesn't
- One line per bullet. If an item needs a paragraph, it gets its own note under the report, not a longer bullet
```

---

## What to notice

- **The description** does three jobs: what it does, the phrases that should trigger it (including the Japanese one its real users would type), and the neighbouring tasks it must *not* absorb.
- **The conditional** ("if you are in a git repository…", "if there are no notes…") is keyed to facts the agent can check, not to its own judgment about what feels right.
- **The output is a positive template** — parts, in order — not a list of things to avoid.
- **The rationalization table** guards exactly one discipline rule, and each row names the excuse in the agent's own voice before countering it. That is the Step 4 form for "breaks a known rule under pressure".
- **What it doesn't have:** no scripts, no references folder, no benchmark machinery. A skill should carry only the weight its failure modes require.
