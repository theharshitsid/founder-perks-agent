---
name: update-project
description: "Fold new information about the startup into its memory files (profile/project.md, features.md, updates.md). Sources are the product repo's recent commits, notes in inbox/, and anything the founder says. Use when the founder shares product news, metrics, milestones, funding or a program outcome, or asks to refresh the profile."
---

# Update project memory

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

## 1. Find what's new since the last update
The date of the newest entry in `profile/updates.md` is the last update. Gather, in this order (if `updates.md` has no entries, use the last 90 days):

1. **Anything the user said** in the arguments or this conversation (a pasted update, a metric, a new customer). This is the most reliable source.
2. **`inbox/`**: every file except `README.md` and `processed/`. Emails from programs (approvals, rejections, requests) belong to `check-inbox`; leave those for it.
3. **Product repo** from `profile/project.md` → "Product repo":
   - Local folder: read its commit history since the last update date, leaving out merge commits. If the history is noisy, read merged pull requests or release tags instead.
   - GitHub `owner/name`: read the pull requests merged and the releases published since that date.
   - If it's still `TODO`, skip it and mention that in the report.

## 2. Turn raw changes into facts
Commits are written for developers. Translate them into what a grant reviewer would care about:
- **User-facing features** (new capability, integration, platform) → `features.md`
- **Milestones** (launch, paying customers, user counts, partnerships, awards, funding, hires) → `project.md` traction/team sections
- **Internal work** (refactors, CI, dependency bumps, fixes) → skip unless it's notable (e.g. "passed security audit")

Group many commits about one thing into one feature. If it's unclear whether something shipped to users, ask instead of guessing.

## 3. Write
- `features.md`: add or edit rows. Delete rows for removed features.
- `project.md`: update fields in place. Replace a `TODO` only with a fact from a source; never fill it with an inference.
- `updates.md`: add one entry at the top under today's date, e.g.
  ```
  ## 2026-12-06
  - Shipped Python support for the evaluator (repo: a1b2c3d..f4e5d6a)
  - 1,200 monthly active users (user, in chat)
  ```
- Move processed inbox files to `inbox/processed/`.

- **Program outcomes** the founder reports: for an approval, run `perks-ledger` to record the win and its conditions. For a rejection, move the tracker row to **Closed / done** with the outcome and date.
- **Eligibility changes** (new funding, incorporation, an accelerator, a new tool; for a new vendor, update `profile/stack.md` too): update the legal facts. Then check **Not yet eligible** in the tracker; anything that's now unlocked goes back to Open as `new`.

## 4. Report
List what changed in the profile. Then name which open programs in `grants/tracker.md` this news helps (e.g. a new traction number for a draft) and which it unlocks or rules out. If the folder has version history, commit: `profile: <short summary>`.
