---
name: weekly-run
description: "The full routine for Founder Perks Agent. Refresh the startup's profile, search for new programs, and summarise what needs attention. Use when the founder says run the agent, do the weekly run, or catch up."
---

# Weekly run

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

1. Run the `update-project` skill.
2. Run the `find-programs` skill.
3. Review the ledger with the `perks-ledger` skill.
4. Give the founder one short summary:
   - **Act this week:** deadlines and age cutoffs in the next 14 days; ledger conditions coming due (e.g. "send Mixpanel data by 2027-03-10"); drafts with open `[NEEDS INPUT]` items.
   - **Credits:** total active value, and anything expiring in the next 60 days.
   - **New this run:** programs added, best fit first.
   - **Waiting on replies:** programs `submitted` more than 14 days ago with no outcome. Suggest checking the inbox or following up.
   - **Profile:** what changed.
   - **Blocked:** missing facts, and what each would unlock.
5. If the folder has version history, commit.

