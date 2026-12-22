---
name: perks-ledger
description: "Keep track of the credits and perks the startup has won: value, expiry, and the conditions that cancel them (send data within 90 days, verify the business, reach a usage milestone). Use when the founder says a program approved them or credits arrived, asks what credits they have or what is expiring, or during the weekly run."
---

# Perks ledger

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

Winning credits is half the job. Founders also lose them, by missing a condition, letting them expire unused, or never switching them on. The ledger, `grants/ledger.md`, is the one place that tracks all of it.

## 1. Record a win
When the founder reports an approval:
1. Read `grants/<slug>.md`, especially "Notes" and "After approval". If the program is on startupcredits.fyi, also call `get_program` and read its notes and validity, which usually list the conditions.
2. Ask, in **one** message, only what the sources don't say:
   - the amount actually granted (often less than the maximum);
   - the approval date;
   - the expiry date shown in the vendor's dashboard or email;
   - whether the account or workspace is already active.
3. Turn every condition into a dated line. Count from the approval date unless the program says otherwise. Examples:
   - "Send events within 90 days" → due approval date + 90 days.
   - "Verify the business within 90 days" → due approval date + 90 days.
   - "Reach usage milestone 3 within 180 days of verification" → due that date + 180 days.
   - "Case study or logo on your site" → due when the program asks; note who to contact.
4. Add or update the row in `grants/ledger.md`, keeping the columns of the template in `../setup/templates/ledger.md`. Move the tracker row to **Closed / done** as `won (<value>)`, with the date.

If a condition can't be met (for example, the product won't send analytics data in time), tell the founder now. They may prefer to pause enrollment rather than be removed and barred from rejoining.

## 2. Review the ledger
Run this when asked, and in every weekly run. For each active row:
- **Conditions due in the next 30 days:** list them with the date and the exact action, e.g. "Add the Mixpanel SDK to the web app and send one event by 2027-03-10."
- **Expiring in the next 60 days:** list them. If `profile/stack.md` or `profile/project.md` gives monthly spend on that vendor, estimate how much will go unused. For example: "$2,000 of Langfuse credits expire 2027-12-09; at about $50/month you'll use $600, so move more tracing there or accept the loss."
- **Never switched on:** credits approved more than 14 days ago whose account isn't active.
- **Spent or expired:** set the status to `used up` or `expired`, and keep the row for history.

## 3. Report
Lead with anything due within 14 days. Then give the total active credit value and the next expiry. Keep it to a few lines. If the folder has version history, commit: `ledger: <short summary>`.
