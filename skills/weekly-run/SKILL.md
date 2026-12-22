---
name: weekly-run
description: "The full routine for Founder Perks Agent. Refresh the startup's profile, search for new programs, and summarise what needs attention. Use when the founder says run the agent, do the weekly run, or catch up."
---

# Weekly run

Follow the rules in `profile/rules.md` throughout. If that file doesn't exist, run the `setup` skill first.

1. Run the `update-project` skill.
2. Run the `find-programs` skill.
3. Give the founder one short summary:
   - **Act this week:** deadlines in the next 14 days; drafts with open `[NEEDS INPUT]` items; post-approval conditions coming due (e.g. "send Mixpanel data by 2027-03-10").
   - **New this run:** programs added, best fit first.
   - **Waiting on replies:** programs `submitted` more than 14 days ago with no outcome. Suggest checking the inbox or following up.
   - **Profile:** what changed.
   - **Blocked:** missing facts, and what each would unlock.
4. If the folder has version history, commit.

