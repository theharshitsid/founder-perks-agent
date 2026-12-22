---
name: scan-stack
description: "Read the startup's product code to find which cloud, AI, data and software vendors it actually uses, then record them in profile/stack.md so program matching uses real usage instead of guesses. Use when the founder asks to scan their stack or repo, during setup when a product repo is given, or when find-programs has no stack on record."
---

# Scan the stack

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

Credit programs are worth most for tools a startup already uses. Many also exclude existing paying customers. Knowing the real stack helps in both directions: it finds the right programs and drops the ones that would fail.

## 1. Find the code
Use "Product repo" in `profile/project.md`: a local folder, or a GitHub `owner/name` you can read. If it's `TODO`, ask for it. If there's no code (no-code product, or the founder declines), skip to step 3 and ask instead.

## 2. Read, without touching secrets
Never open files that hold real secrets. Never copy a value from any configuration into the workspace. Variable **names** are fine, values are not.

Look at:
- **Dependency lists:** the files each language uses to declare its libraries. Vendor SDKs show up there (AI model providers, analytics, payments, email, auth, error tracking, databases).
- **Container and infrastructure files:** service images (databases, queues, caches), cloud provider resources, deployment targets.
- **CI and deploy configuration:** where the code is built and hosted.
- **Example configuration templates:** variable names that reveal vendors, for example names that start with a provider's name.
- **Source imports:** search for well-known SDK names when the lists above are unclear.

Group what you find by vendor. Note the evidence (file and line) for each, and skip libraries that don't imply a vendor relationship (plain open-source frameworks).

## 3. Ask once
Show the vendor list and ask in **one** message:
- Which of these do you pay for today, and roughly how much a month?
- Which are on a free tier?
- Anything missing that isn't in the code (design tools, CRM, workspace tools, cards)?

## 4. Write `profile/stack.md`
```
# Stack
Scanned: <today> from <repo>

| Vendor | Category | Evidence | Plan | Monthly spend | Source |
|---|---|---|---|---|---|
| OpenAI | AI models | SDK in the API service's dependency list | paid | ~$400 | founder, <date> |
```
Also update **Cloud and AI providers, monthly spend** and **Tools already paid for** in `profile/project.md`, citing `profile/stack.md`.

## 5. Report
List the vendors found. Name the programs this opens or rules out (call `search_programs` on startupcredits.fyi for each vendor with meaningful spend). Offer to run `find-programs`. If the folder has version history, commit: `profile: stack scan`.
