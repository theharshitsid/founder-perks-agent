---
name: draft-application
description: "Draft answers to a grant, credits or accelerator application using only facts from the startup's profile, written so they read as the founder's own words. Use when the founder asks to draft, write, improve or prepare an application. Argument is the program slug from grants/tracker.md, or a program name."
---

# Draft an application

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

The output is a draft the founder reviews. Nothing gets submitted from this skill.

## 1. Load
- `grants/<slug>.md`. If it doesn't exist, run `program-info` first. If it doesn't list the questions, open the official apply page and read the form. If the form is behind a login, ask the founder to paste the questions.
- All of `profile/` and any notes in `inbox/`.
- `applications/<slug>/draft.md` if it exists. Revise it; don't start over.

## 2. Requirements list first
Before writing anything, list every:
- field and question;
- word or character limit;
- attachment;
- eligibility box the form asks the founder to tick.

If the funder publishes how applications are scored, add the criteria and their weights. Put this list at the top of the draft, and spend words in proportion to the weights.

For every eligibility checkbox, note whether the profile supports ticking it. If it doesn't, mark it `[FOUNDER DECIDES: rule vs. fact]`. Never tick it in the draft.

## 3. Draft each answer
In the form's order:
- The first sentence answers the question. Reviewers skim.
- Use only facts from `profile/` or `inbox/`. Specifics beat claims: numbers, dates, what the product does, what the credits will run.
- Tie the answer to what this funder wants, as stated in its eligibility and focus.
- Never use anything listed under **Never disclose**.
- Missing fact → `[NEEDS INPUT: what's needed]`.
- Note the limit next to each heading and stay under it.
- For simple fields (company name, URL, team size, country), list the value and its source line.

## 4. Edit for plain language
If a `no-ai-slop` skill is available, run it on the answers. Otherwise apply `writing-rules.md` (next to this file). Then check again:
- every limit is still met (count words or characters);
- no fact was added or changed;
- every `[NEEDS INPUT]` marker is still there.

## 5. Save
Write `applications/<slug>/draft.md`:
```
# <Program>: application draft
Program: grants/<slug>.md · Deadline: <date> · Updated: <today>

## Requirements
| Field / question | Limit | Answered | Source |
|---|---|---|---|

## Founder decides
- [ ] <eligibility box>: rule says "...", profile says "..."

## Missing inputs
- [ ] ...

## <Question 1> (limit: 150 words · now: 132)
<answer>
```
In `grants/tracker.md`, set the program's status to `drafting`.

## 6. Report
Tell the founder:
- which answers are ready;
- what you need from them, as exact questions;
- the deadline.

Offer `fill-form` to put the answers into the live form. If the folder has version history, commit: `applications: draft <slug>`.
