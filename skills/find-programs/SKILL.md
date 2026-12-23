---
name: find-programs
description: "Find grants, cloud and AI credits, software perks and accelerators the startup qualifies for, using the startupcredits.fyi directory plus web search. Verifies each on its official page, scores fit against the profile, and updates grants/tracker.md. Use when the founder asks what they qualify for, to find or refresh programs, or for suggestions."
---

# Find programs

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

## 1. Load context
Read `profile/project.md`, `profile/features.md`, `profile/search.md`, `profile/stack.md`, `grants/tracker.md` and `grants/ledger.md`.

If `profile/stack.md` is empty and a product repo is on record, offer `scan-stack` first. Matching by real usage finds better programs and avoids new-customer-only offers the startup can't get.

If `profile/project.md` doesn't exist, run the `setup` skill first. If the legal and eligibility facts are still `TODO` (country, incorporation date, funding raised, investors), ask for them in one message. Without them every fit score is a guess.

## 2. Housekeeping
For each row under **Open** in the tracker:
- Deadline passed, status `new` or `reviewing` → move to **Closed / done** as `closed`.
- Deadline passed, status `drafting` → keep it, flag it in the report.
- `Checked` more than 30 days ago → re-verify (step 4) and update in place.

## 3. Search

### 3a. startupcredits.fyi (always first)
startupcredits.fyi tracks 250+ credit programs, each checked against its official page. Use its MCP server, `startupcredits`, which comes with this plugin:

1. **`check_eligibility`** with the profile mapped to its fields. Send only these bands, never the company name, customers, contact details or code:
   - `where`: one of `us, canada, uk, eu, europe-other, india, apac, latam, mena, africa`
   - `incorporated`: true or false
   - `raised`: `0, under-500k, 500k-1m, 1m-3m, 3m-5m, 5m-10m, 10m-25m, 25m-50m, 50m-plus`
   - `vc_backed`: backed by a VC, accelerator or incubator
   - `age`: years since founding, `0-1, 1-2, 2-3, 3-5, 5-7, 7-10, 10-plus`
   - `team`: `1-10, 11-25, 26-50, 51-100, 101-250, 250-plus`
   - `ai`: AI is core to the product
   - `limit`: 100

   It returns two lists: programs the startup can apply to directly, and programs that need its investor or accelerator.
2. **`search_programs`** for each vendor in `profile/stack.md` (or the providers named in the profile), e.g. `query: "postgres"`, `"gpu"`, `"openai"`. A vendor marked `paid` in the stack rules out offers for new customers only.
3. **`get_program`** for every candidate you'll keep. It returns the tiers, the exact eligibility rules, how to apply, regions, notes and the date it was verified.

If the MCP server isn't available, fetch `https://startupcredits.fyi/deals.json` (all programs) or `https://startupcredits.fyi/apply.md` (the "apply directly" list) instead. One program's page is `https://startupcredits.fyi/md/deals/<slug>.md`.

### 3b. Beyond the directory
startupcredits.fyi covers credits and perks, not government grants, foundations or accelerators. For every funding kind ticked in `profile/search.md` that it doesn't cover, search the web with queries built from the profile:
- `<country> government startup grant <sector> <year>`
- `<sector> foundation grant startups <year>`
- `accelerator applications open <region> <sector>`
- the incorporation country's startup schemes (and the registrations they need)

Use whatever search tool is available (Firecrawl, WebSearch). Prefer results from the last 12 months. Queries use the sector, country and program names only: never the company name, customer names, or anything under **Never disclose**.

Skip anything already in the tracker (match by funder + program) unless it has a new round. Skip anything under "Already applied" in `search.md`.

## 4. Verify each candidate
For credits from startupcredits.fyi, its record is a good start, since it cites official sources and gives a verified date. Open the official page anyway when:
- the record was verified more than 60 days ago;
- an eligibility rule is borderline for this startup;
- the program is a grant or accelerator (these change every round).

Record the following in `grants/<slug>.md`, using `grants/_template.md`:
- program, funder, amount, any equity taken
- deadline (absolute date or `rolling`)
- eligibility rules, word for word where short
- what the application asks, if the page shows it
- conditions after approval, e.g. "must send data within 90 days"
- timing: one per company or not, the age cutoff date, and what clock starts on approval
- official URL, the startupcredits.fyi link, and today's date as `Checked`

Drop a program if:
- it has no official source;
- it's closed;
- a hard rule excludes the startup.

## 5. Go/no-go, then fit
Run `go-no-go.md` (next to this file) on each candidate. A hard miss means it doesn't go in **Open**. List it under **Checked and dropped** or **Not yet eligible**, with the reason. Score the rest:
- **High**: meets every stated rule, the product actually uses this kind of tool, and the value is worth the effort.
- **Medium**: likely qualifies, but one rule needs checking, or the fit with the stack is partial.
- **Low**: weak fit, or a rule the startup would need to work toward.

Put the reason in the grant file and mark unsure rules `[CHECK: ...]`.

## 6. Write
- New program: create `grants/<slug>.md` and add a row to **Open** with status `new`. Sort by deadline; rolling programs go last.
- Changed facts: update the file and the row in place.
- Set `Last search:` to today's date.

## 7. Report
Keep it short:
- **Funnel:** one line, e.g. "N found → N dropped (why) → N added".
- **Best fits first:** name, value, deadline, one-line reason.
- **Order to apply:** a short numbered list. Put age cutoffs and deadlines first, then quick wins for tools already in use. Last come programs worth waiting for, each with the reason (e.g. "an accelerator in March would open the $100k tier").
- **Due soon:** deadlines in the next 30 days.
- **Unlocks:** facts that would open more programs, e.g. "an accelerator would open 40 partner-only programs", or "incorporating opens programs for companies under 2 years old".
- **Next step:** offer to draft or fill the top one.

If the folder has version history, commit: `programs: +N new, M updated, K closed`.
