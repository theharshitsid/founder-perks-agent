---
name: fill-form
description: "Fill a program's online application form in a live browser the founder can watch, using the draft and profile, then stop before submit so the founder reviews and submits. Use when the founder asks to fill, apply to, or enter an application into a form."
---

# Fill a form

**Before anything else, check the workspace.** If `profile/project.md` is missing, run the `setup` skill and stop. Otherwise, create any of these that are missing by copying from this plugin's `skills/setup/templates/` folder (`../setup/templates/` from this file), and tell the founder in one line which you added:
- `workspace-rules.md` → `profile/rules.md`
- `stack.md` → `profile/stack.md`
- `ledger.md` → `grants/ledger.md`

Never change files that already exist. Then follow the rules in `profile/rules.md` throughout.

The founder always submits. The agent fills fields and stops. It never:
- clicks the final submit button;
- creates an account or enters login details;
- solves a captcha;
- enters payment details or a two-factor code.

## 1. Prepare
- Load `grants/<slug>.md`, `applications/<slug>/draft.md` (run `draft-application` first if there's none), and `profile/project.md`.
- If the apply flow starts with creating an account, or signing in, stop. Give the founder the link, the email to use (from the profile) and the answers, and let them do it. Offer to fill the rest once they're signed in, if the browser tool shares their session.

## 2. Open the form where the founder can see it
Use the browser tool available, in this order of preference:
1. **Claude in Chrome**, or the desktop app's built-in browser. These run in the founder's own browser, so logins and bot checks work.
2. **Firecrawl's `firecrawl_interact`**, a hosted browser. Ask the founder first, in one line: their answers will pass through Firecrawl's servers. Use it only if they agree; otherwise go to step 5.
   - open the live view link it returns in the founder's browser, so they can watch and take over;
   - keep the `conversationId` across calls.

   Hosted browsers often fail bot checks (reCAPTCHA, Cloudflare Turnstile). If a check appears, stop and hand the form to the founder (step 5). Don't try to get around it.

## 3. Fill
Work field by field, in page order. Take each value from the draft or profile, never from a guess.
- **Dropdowns:** pick the closest honest option. If none fits, choose "Other" and explain, or leave it for the founder.
- **Eligibility checkboxes:** tick a box only if the profile clearly supports it. If it's unclear, leave it unticked and add it to the summary.
- **Required fields you can't answer:** leave them empty and list them. Don't type placeholders unless you remove them before handing over.
- **Multi-step forms:** fill one step and go to the next. Never press the final "Submit", "Apply" or "Enroll".

Patterns for common form builders:
- **HubSpot:**
  - forms sit in an iframe; find the frame whose URL contains `hsforms`;
  - IDs that start with a digit need an attribute selector, `[id="..."]`, not `#id`;
  - some "dropdowns" are text inputs, so type the value and press Tab.
- **Typeform and Tally:** one question per screen; press Enter to move on, and check that each answer stuck before going on.
- **Comboboxes (React Select and similar):** click the input, type, then choose the visible `[role=option]` that matches.
- **Radios styled as buttons:** use `check({force: true})` or click the label.
- **Notion forms and Google Forms:** fill by the question text, since IDs are generated.

## 4. Summary before submit
Show one summary:
- program and link;
- every field and the value entered;
- anything left blank, and why;
- each eligibility box ticked or left for the founder;
- conditions after approval, e.g. "send data within 90 days".

Then say: "It's filled in the open browser. Review it and press Submit yourself."

## 5. If the agent can't fill it
For bot checks, logins, or fields the browser tool can't reach, give the founder a copy-paste block: field name, then value, one per line, in page order.

## 6. After the founder submits
When they confirm:
- set the tracker status to `submitted <date>`;
- add a `## Submitted` note with the date to the draft;
- note any follow-up, e.g. "check for a verification email".

Close any hosted browser session you opened. If the folder has version history, commit.
