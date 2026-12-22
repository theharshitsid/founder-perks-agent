---
name: setup
description: "Set up a founder's workspace for Founder Perks Agent. Interviews the founder once, then creates profile/, grants/, applications/ and inbox/ with their answers, plus profile/rules.md with the agent's rules. Use when the founder first starts using the agent, says \"set me up\", or when profile/project.md doesn't exist yet."
---

# Set up the workspace

The workspace is the folder Claude Code is running in. Everything the agent knows about the startup lives there as plain files, so every run starts from the same memory.

## 1. Check what exists
If `profile/project.md` already exists, the workspace is set up. Don't overwrite anything, but add any template from step 2 whose target file is missing. That's how a workspace from an older version gets new files such as `profile/rules.md`, `profile/stack.md` and `grants/ledger.md`. If the workspace root has an older rules file from version 0.1, move its contents into `profile/rules.md`. Then tell the founder what was added, offer `update-project` to change facts, and stop.

## 2. Copy the templates
Copy every file from the `templates/` folder next to this SKILL.md into the workspace:

| Template | Goes to |
|---|---|
| `workspace-rules.md` | `profile/rules.md` |
| `project.md`, `features.md`, `updates.md`, `search.md` | `profile/` |
| `tracker.md` | `grants/tracker.md` |
| `ledger.md` | `grants/ledger.md` |
| `stack.md` | `profile/stack.md` |
| `grant.md` | `grants/_template.md` |
| (none) | create empty `applications/` and `inbox/` (with a one-line `inbox/README.md`: "Drop notes, metrics and release notes here.") |

## 3. Interview the founder, once
Ask everything below in **one message**, numbered, and say that "skip" or "don't know" is fine for any of them:

1. Startup name, website, and one line on what it does
2. The problem it solves and who pays for it (2-3 sentences)
3. Country and state of incorporation, entity type, and incorporation date. If not incorporated yet, say so and when you expect to.
4. Total funding raised, and the names of any investors, accelerators or incubators
5. Team size, founders and their roles
6. Stage and traction: live or not, users, customers or pilots, revenue. Which customers can be named publicly?
7. Is AI a core part of the product? Which cloud and AI providers do you use, and roughly what do you spend each month?
8. Tools you already pay for (some programs only take new customers)
9. Company email for applications, and links: LinkedIn, deck, product repo (local path or GitHub `owner/name`)
10. Regions to search, kinds of funding you want (grants, credits, accelerators, equity OK?), and programs you already applied to
11. Anything that should never go in an application (customer names under NDA, unannounced features)

Wait for the answers.

## 4. Write the profile
- Fill `profile/project.md` and `profile/search.md` with the answers. Every field gets a source in brackets, e.g. `(founder, 2026-12-23)`.
- Unanswered fields stay `TODO`. Never fill them with a guess.
- Anything from question 11 goes under **Never disclose** in `project.md`.
- If a product repo was given, run `scan-stack` to record the vendors it uses, then `update-project` to fill `features.md` from its history.
- Add the first entry to `profile/updates.md` with today's date.

## 5. Offer the first search
Suggest a first step and wait for the founder to choose:
- "Show me what I qualify for": run `find-programs`
- "Tell me about <program>": run `program-info`

Suggest keeping the folder in a **private** repository so every change has a history. It holds company details, so it must never be public.
