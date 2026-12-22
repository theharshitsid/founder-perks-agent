---
name: setup
description: "Set up a founder's workspace for Founder Perks Agent. Interviews the founder once, then creates profile/, grants/, applications/ and inbox/ with their answers, plus a CLAUDE.md with the agent's rules. Use when the founder installs the agent, says \"set me up\", or when profile/project.md doesn't exist yet."
---

# Set up the workspace

The workspace is the folder Claude Code is running in. Everything the agent knows about the startup lives there as plain files, so every run starts from the same memory.

## 1. Check what exists
If `profile/project.md` already exists, don't overwrite anything. Tell the founder setup is done, and offer `update-project` to change facts.

## 2. Copy the templates
Copy every file from the `templates/` folder next to this SKILL.md into the workspace:

| Template | Goes to |
|---|---|
| `workspace-rules.md` | `CLAUDE.md` in the workspace root (if one exists, append this file's contents to it instead) |
| `project.md`, `features.md`, `updates.md`, `search.md` | `profile/` |
| `tracker.md` | `grants/tracker.md` |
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
- If a product repo was given, run the `update-project` skill to fill `features.md` from it.
- Add the first entry to `profile/updates.md` with today's date.

## 5. Offer the first search
Suggest a first step and wait for the founder to choose:
- "Show me what I qualify for": run `find-programs`
- "Tell me about <program>": run `program-info`

If the workspace is not a git repo, suggest `git init` so every change shows up in history. Warn them to keep it **private**, because it holds company details.
