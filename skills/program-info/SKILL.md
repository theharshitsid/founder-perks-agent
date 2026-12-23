---
name: program-info
description: "Answer a founder's question about any startup program (AWS Activate, Mixpanel for Startups, an accelerator, a government grant): what it gives, who qualifies, how to apply, catches, and whether this startup fits. Use when the founder names a program or company and asks about it, compares programs, or asks \"can I get credits from X?\"."
---

# Program info

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

Answer from sources, never from memory. Program terms change often.

## 1. Look it up
In this order, stopping when you have the facts:
1. **Our own notes.** Check for a `grants/<slug>.md` file and its row in `grants/tracker.md`. If it was checked within 30 days, start from it.
2. **startupcredits.fyi.** Use the `startupcredits` MCP server:
   - call `search_programs` with the vendor or program name (never the startup's own name);
   - then call `get_program` with the slug it returns.

   Without the MCP server, read `https://startupcredits.fyi/md/deals/<slug>.md`, or search `https://startupcredits.fyi/deals.json`.
3. **The official page.** Do this always for grants and accelerators. For credits, do it when the record is older than 60 days or the founder's case is borderline.

If the program isn't in the directory and no official page turns up, say so. Don't describe it from memory.

## 2. Answer
Lead with the answer to what was asked, then:
- **What you get:** the amount or value, the tiers, and how long it lasts.
- **Who qualifies:** the rules, word for word where short.
- **For this startup:** run `../find-programs/go-no-go.md` against `profile/project.md`. Give a clear yes, no, or "yes if...", with the rule that decides it.
- **How to apply:** the link, whether it needs an account, and roughly how long it takes.
- **Catches:**
  - paid-plan-only discounts;
  - usage deadlines;
  - expiry;
  - ownership rules;
  - partner referrals.
- **Sources:** official URL and date checked; startupcredits.fyi link and its verified date.

For comparisons, use one small table: program, value, qualifies (yes/no/if), catch, link.

## 3. Remember it
If the program is new to the tracker and the founder is interested, or it fits (High or Medium), write `grants/<slug>.md` and add a tracker row with status `new`. Then offer to draft (`draft-application`) or fill (`fill-form`) it.
