---
name: skill-authoring
description: Create, improve, and verify agent skills (SKILL.md playbooks). Use when the user wants to create a skill from scratch, turn a workflow from the current conversation into a skill, edit or fix an existing skill, check whether a skill actually works before publishing it, or improve a skill's description so it triggers at the right times. Trigger on phrases like "create a skill", "make this a skill", "スキルを作りたい", "スキルを改善したい". Do not use for ordinary coding tasks that merely happen inside a project that contains skills.
license: Apache-2.0
metadata:
  author: Lil4AI Labs
  version: 1.0.0
---

# Skill Authoring

A skill is a **proven playbook**, not a story about how a problem was solved once. It captures a technique, pattern, or reference that future agents can find and apply to new situations.

The work follows one loop:

1. Decide whether it should be a skill at all
2. Capture the intent
3. Draft the SKILL.md
4. Match the guidance form to the failure it prevents
5. Test it — baseline first, then with the skill
6. Benchmark it, if its outputs can be scored
7. Improve from what the tests showed, and re-test
8. Tune the description, the skill's trigger

**Improving an existing skill?** Don't restart from zero. Snapshot the current version first — it becomes the baseline — then enter at Step 4: classify what is failing, and test old against new in Steps 5–6. Steps 1–2 apply only when the skill's purpose itself is changing. This shortcut exists so a small fix doesn't trigger a full interview.

## Step 1: Decide whether it should be a skill

**Create a skill when:**

- The technique wasn't intuitively obvious — an agent left alone gets it wrong
- You would reach for it again across projects
- The pattern is broad, not tied to one codebase
- Other people would benefit from it

**Don't create one when:**

- It's a one-off solution — there is no second use
- It's standard practice documented everywhere
- It's a project-specific convention — that belongs in the project's instruction file (AGENTS.md / CLAUDE.md), not a portable skill
- The rule can be enforced mechanically (a regex, a linter, a validator script). Automate it instead; save skills for judgment calls

## Step 2: Capture the intent

Answer these four questions before writing anything. If the conversation already contains the workflow to capture, extract the answers from it — the tools used, the order of steps, the corrections the user made, the input/output formats — and ask only about the gaps.

1. What should this skill enable the agent to do?
2. When should it trigger? (Which user phrases, which situations?)
3. What does a good output look like?
4. Can success be checked objectively (file transforms, data extraction, fixed workflow steps), or is it a matter of judgment (style, design)? This decides how you test in Step 5 and whether Step 6 applies.

## Step 3: Draft the SKILL.md

### Anatomy

```
skill-name/
├── SKILL.md          # required: frontmatter + instructions
├── references/       # optional: heavy docs, read on demand
├── scripts/          # optional: executable helpers
└── assets/           # optional: templates and files used in output
```

Keep everything the skill needs inside its own folder. A skill that references another skill or an external file breaks the moment someone copies the folder alone.

### Progressive disclosure

Skills load in three levels, and each level costs context:

1. **Frontmatter** (name + description) — always loaded, for every installed skill
2. **SKILL.md body** — loaded only when the skill triggers
3. **Bundled files** — read only when the body points to them

So: keep the body lean (under ~500 lines), move heavy reference material into `references/` with a clear pointer saying when to read it, and never put "when to use" information in the body — by the time the body is read, that decision is already made. It belongs in the description.

### The description is the trigger

The description is both the catalog entry and the only thing an agent sees when deciding whether to load the skill. Write it to include:

- **What** the skill does, in one or two sentences
- **When** it should trigger — concrete phrases and situations, including cases where the user never says the word "skill"
- **When not** to use it, if a neighbouring skill or a plain approach could be confused with it

Agents tend to *under*-trigger skills, so write the description a little pushy: name the neighbouring phrases and contexts that should still route here. Put searchable keywords (error names, symptoms, tool names) early — discovery is a search before it is a read.

### Writing the body

- Use the imperative form ("Read the diff first", not "You should read the diff")
- Explain **why** each step matters. An agent that understands the reason handles the unlisted case well; an agent following bare MUSTs cannot. Treat all-caps ALWAYS/NEVER as a smell — keep them for the rare hard rule
- Give **one excellent example**, complete and realistic, instead of several sketchy ones or the same example in five languages
- If the output has a required shape, state it as a positive template ("the report has these parts, in this order"), not as a list of prohibitions
- Stay general: write for the hundred future situations, not for the one example in front of you

This skill practices what it preaches: a complete worked example — frontmatter, a positive output template, and a rationalization table inside a real (small) skill — is in [references/example-skill.md](references/example-skill.md). Read it before drafting your first skill.

## Step 4: Match the form to the failure

Before choosing how to phrase guidance, classify what goes wrong without it. The wrong form doesn't just fail — it can make the behaviour worse.

| Baseline failure | Right form | Wrong form |
| --- | --- | --- |
| Breaks a known rule under pressure (time, sunk cost, authority) | Prohibition + a table of the rationalizations it will use, with counters | Soft suggestions ("prefer…", "consider…") |
| Follows the rule, but the output has the wrong shape | A positive recipe: what the output IS, its parts in order | A prohibition list ("don't restate", "never narrate") — the agent negotiates with prohibitions |
| Omits a required element from something it already produces | A structural slot: a required field in the template it fills in | A prose reminder parked near the template |
| Behaviour should depend on a condition | A conditional keyed to something observable ("if X exists, do Y") | An unconditional rule plus exemption clauses — exemptions don't scope, they leak |

And avoid nuance clauses ("don't X unless it matters"). They reopen the negotiation the guidance was meant to close. A real exception gets its own conditional, keyed to an observable fact.

## Step 5: Test it — baseline first

**If you didn't watch an agent fail without the skill, you don't know whether the skill teaches the right thing.** Testing is not a courtesy pass; it is how you find out what the skill actually needs to say.

1. Write 2–3 **test prompts** — realistic ones, the kind a real user would type, with real context and rough edges. Not "format this data", but the messy version with the file name, the deadline, and the typo.
2. Run each prompt **without the skill** (baseline). Record what the agent did and, for discipline-type skills, the exact rationalizations it used. This is the failure your skill must fix — write it down verbatim.
3. Run the same prompts **with the skill**. Compare against the baseline.
4. Judge the results:
   - Objectively checkable skills: write down verifiable assertions (named, so a reader instantly sees what each checks) and score pass/fail
   - Judgment skills: a human reads the outputs side by side. Don't force numbers onto taste
5. For wording that shapes behaviour, a cheap pre-check: run the single tempting scenario in a fresh context, several times, **including a no-guidance control**. If the control doesn't fail, there is nothing to fix. If the guided runs disagree with each other wildly, the wording isn't binding yet — tighten the form (Step 4) before adding more words.

Success is not "the agent complied on the training prompt". Success is "the agent applies the technique correctly to a scenario it hasn't seen".

**When separate runs aren't possible** — a single chat with no subagents or second session — adapt instead of stopping:

- Run the prompts yourself in sequence, baseline mindset first, then with the skill. Say plainly in your report that the runs were not independent, so the human's review carries the verdict
- Or desk-check: list the concrete ways an agent could fail, misread, or over-apply the skill, and verify the text answers each one
- If the user asks for a draft *now*, deliver the draft, label it **untested**, and offer the test pass as the explicit next step. An honestly labelled untested draft beats a blocked one

## Step 6: Benchmark (for checkable skills)

If the skill's outputs can be scored, turn the test cases into a small benchmark, so improvements are measured rather than vibes.

- **Freeze the eval set.** The Step 5 prompts plus their assertions, saved as one file in a workspace folder next to the skill — not inside the published skill folder. Never change the eval set in the same round as the skill: if both move, the delta means nothing.
- **Run both arms.** Each eval runs with the skill and without it; when improving an existing skill, the old version is the baseline arm. If runs are cheap, do 3 repetitions — a single sample lies, and the spread is information.
- **Score and record.** Assertions pass/fail per run. Note time and token use when the environment reports them.
- **Report in this shape:**

  | Eval | With skill | Baseline | Notes |
  | --- | --- | --- | --- |
  | login-form-validation | 5/5 assertions | 2/5 | Baseline skipped the error-summary case |
  | csv-cleanup | 4/5 | 4/5 | Passes both ways — see below |

  Plus the overall pass rate per arm (mean ± spread across repetitions).

- **Read the table like an analyst.** Assertions that pass in *both* arms don't discriminate — sharpen them or drop them. Evals that swing wildly between repetitions are flaky evals, not yet a bad skill. A change that raises the mean but doubles the spread is not a clean win.

For judgment-based skills, skip the benchmark. The side-by-side human read in Step 5 is the measurement.

## Step 7: Improve, then re-test

- **Generalize from feedback.** You are iterating on a few examples so you can move fast, but the skill must work on prompts you never tested. Prefer a better explanation or a different pattern over a fiddly patch for one example.
- **Keep it lean.** Read what the agent actually did, not just the final output. If parts of the skill made it waste steps, cut those parts and see if results hold.
- **Bundle repeated work.** If test runs keep reinventing the same helper (the same script, the same multi-step detour), write it once into `scripts/` and have the skill call it.
- Re-run the tests (and the benchmark, if you have one) after every meaningful change — new failure modes appear as old ones close. Stop when feedback comes back empty, the user is satisfied, or changes stop helping.
- **Keep the report short.** The user wants the skill and the verdict, not a narrated audit trail. Name the steps you took in a line or two, then show the deliverable.

## Step 8: Tune the description

After the body works, check the trigger itself:

1. Write ~10 prompts that **should** trigger the skill — varied phrasings, formal and casual, including ones that never name the skill
2. Write ~10 that **should not** — and make them near-misses: same keywords, wrong need. An obviously unrelated prompt ("write a fibonacci function" against a PDF skill) tests nothing
3. Check which side each prompt lands on, and revise the description for the misses: sharpen the boundary, add the missing phrase family, or add an explicit "do not use for…"

## Anti-patterns

- **Narrative examples** — "In our session on the 3rd, we found that…" is a diary entry, not a reusable technique
- **Multi-language dilution** — the same mediocre example in five languages; one great example ports fine
- **Fill-in-the-blank templates** as the main content — they teach the shape and none of the judgment
- **Batching skills** — writing three skills and testing none. One skill, tested, beats three skills, plausible

## Final checklist

- [ ] Folder name = frontmatter `name` (lowercase, hyphens)
- [ ] Description states what + when (+ when not, if confusable), with keywords early
- [ ] Skill is self-contained inside its folder
- [ ] Body is lean; heavy material is in `references/` with pointers
- [ ] Guidance form matches the failure type it prevents
- [ ] Baseline failures observed and recorded before the draft was finalized
- [ ] Test prompts pass with the skill, on scenarios beyond the ones that inspired it
- [ ] Benchmark run for checkable skills, with the eval set frozen while the skill changed
- [ ] Trigger check done with near-miss negatives
- [ ] License and author are set in the frontmatter

---

*Method distilled from Anthropic's `skill-creator` (Apache License 2.0) and the `writing-skills` skill from superpowers by Jesse Vincent (MIT License), rewritten as an original, compact workflow.*
