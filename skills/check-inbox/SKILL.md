---
name: check-inbox
description: "Read the founder's email (read-only) for replies from programs they applied to: approvals, rejections, verification requests, requests for more information, credits applied and expiry reminders. Then update the tracker and the perks ledger. Use when the founder asks to check their inbox or email for program replies, asks whether anyone replied, or during the weekly run."
---

# Check the inbox

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

## Read-only, always
This skill only reads. It never:
- sends, replies to, forwards or drafts an email;
- deletes, archives, labels or marks anything read;
- opens or clicks a link in an email, including verification links (the founder clicks those);
- copies a whole email into the workspace (store a one-line summary and the date only);
- reads email unrelated to startup programs: open only messages from the funders below, or that the broad search in step 3 shows are replies from a startup program.

## 1. Find the email source
In this order:
1. **An email connector** available in this session, such as Gmail. Use only its search and read tools.
2. **Emails the founder pasted** in the conversation, or saved into `inbox/` (any text or email file).

If neither exists, tell the founder they can connect Gmail in Claude's connector settings, or paste the emails, and stop.

## 2. Decide what to look for
From `grants/tracker.md` and `grants/ledger.md`, list the programs to check:
- status `submitted`, `drafting` or `reviewing`;
- rows in the ledger that are active (expiry reminders, usage warnings).

For each program, note the funder's name and its email domains (from the apply link and official page in `grants/<slug>.md`).

Read `Last inbox check:` at the top of `grants/tracker.md`. Search only from that date. If there's no date yet, search from the earliest `submitted` date in the tracker, or the last 60 days.

## 3. Search narrowly
Search by sender domain or funder name, plus the date. Examples:
- `from:(posthog.com) after:2026/12/01`
- `"Mixpanel" (startup OR credits OR application) after:2026/12/01`

Also run one broad search for replies from programs you may have missed, e.g. `(startup program OR startup credits OR accelerator) (approved OR application OR welcome) after:<date>`. Ignore newsletters and marketing.

## 4. Classify each relevant email
| Kind | Signs | What to record |
|---|---|---|
| **Approved** | "approved", "welcome to", "credits have been applied", a coupon code | Run `perks-ledger` to record the win. Never copy a coupon code into the workspace; note "code in email of <date>" |
| **Rejected** | "unfortunately", "not eligible", "unable to approve" | Tracker: `rejected <date>`, with the stated reason in the grant file |
| **Action needed** | verify your email, complete your profile, book a call, send documents, answer questions | Tracker note `ACTION: <what> by <date>`. Put it at the top of the report |
| **Still in review** | auto-acknowledgement, "we received your application" | Tracker note `received <date>` |
| **Ledger update** | credits expiring, usage milestone, account suspended | Update the ledger row and its due date |

If an email asks for something the profile can't answer, list it as `[NEEDS INPUT]` for the founder. If an email looks like phishing (a sender domain that doesn't match the funder, a request for login details or payment), flag it and don't act on it.

## 5. Write
- Update `grants/tracker.md` rows in place, and set `Last inbox check:` to today's date.
- Add one line per change to `profile/updates.md` under today's date, e.g. `- Mixpanel: approved, Startup Plan 12 months (email, 2027-01-04)`.
- Move processed files in `inbox/` to `inbox/processed/`. They are the founder's own files: never delete them, and tell the founder they can delete them once processed.

## 6. Report
Lead with **actions needed** and their deadlines, then approvals and rejections, then what's still waiting with no reply after 14 days (suggest a polite follow-up the founder can send). Keep it short. If the folder has version history, commit: `inbox: <short summary>`.
