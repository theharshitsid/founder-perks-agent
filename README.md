# Founder Perks Agent

Finds the startup credits, grants and accelerators you qualify for, tells you which to take first, and makes sure you don't lose them.

Founder Perks Agent is a Claude Code plugin. It:

- **finds** the grants, cloud and AI credits, software perks and accelerators you qualify for, matched to the tools your code actually uses;
- **tells you the order to apply in:** age cutoffs before they pass, one-time offers you shouldn't spend too early;
- **answers questions** about any program: what you get, who qualifies, the catches, and whether you fit;
- **remembers your startup** in plain files that it keeps current as you ship;
- **drafts applications** from those facts only, written in plain language;
- **fills forms** in a browser you can watch, then stops, so you review and press Submit;
- **keeps your credits alive:** tracks expiry dates and the conditions that cancel credits, such as "send data within 90 days" or "verify the business".

Program data comes from [startupcredits.fyi](https://startupcredits.fyi). It tracks 250+ credit programs, each checked against its official page, and the plugin connects to it through its free MCP server. For grants and accelerators the directory doesn't cover, the agent searches the web and verifies every program on its official page.

## Get started

Add Founder Perks Agent from Anthropic's plugin directory, or in Claude Code run:

```
/plugin marketplace add theharshitsid/founder-perks-agent
/plugin install founder-perks-agent@founder-perks-agent
```

Then make an empty, private folder for your startup, open Claude Code in it, and say:

```
set me up
```

The agent asks you about 10 questions in a single message: company, incorporation, funding, team, stack, and what must never be disclosed. It then writes your profile.

## What to say

| You say | Skill | What happens |
|---|---|---|
| "Scan my repo" | `scan-stack` | Finds the vendors your code uses (AI, cloud, analytics, payments) and asks what you pay for. Secrets are never read |
| "What do I qualify for?" | `find-programs` | Checks your profile against startupcredits.fyi and the web, drops what you can't get, adds the rest to `grants/tracker.md`, and gives you the order to apply in |
| "Tell me about Mixpanel for Startups" / "Can I get AWS credits?" | `program-info` | Answers with sources and a yes / no / "yes if…" for your startup |
| "We just closed our first customer" | `update-project` | Updates your profile and says which programs that helps or unlocks |
| "Draft the Devin application" | `draft-application` | Writes answers from your profile only, with `[NEEDS INPUT]` where facts are missing |
| "Fill it in" | `fill-form` | Fills the live form and shows a summary. You submit |
| "Did anyone reply?" | `check-inbox` | Reads your email (read-only) for program replies: approvals, rejections, "verify your email" and other requests. Updates the tracker and ledger |
| "Mixpanel approved us" / "What credits expire soon?" | `perks-ledger` | Records the win with its expiry and conditions, and warns you before a deadline cancels it |
| "Do the weekly run" | `weekly-run` | Everything above, plus a short to-do list |

## Your workspace

```
profile/rules.md         the agent's rules
profile/project.md       your startup: product, traction, team, legal facts
profile/features.md      what the product does, with ship dates
profile/updates.md       dated changelog
profile/stack.md         vendors your product uses, plan and spend
profile/search.md        regions, funding kinds, programs already applied to
inbox/                   drop notes, metrics, release notes here
grants/tracker.md        every program: status, deadline, fit
grants/ledger.md         credits won: value, expiry, conditions
grants/<program>.md      one program's rules, questions and sources
applications/<program>/  drafts
```

These are plain Markdown files, so you can read and edit them yourself. Keep the folder private (a private git repo works well), since it holds your company details.

## Rules the agent follows

- **No invented facts.** Every claim traces to your profile. Gaps become `[NEEDS INPUT]`.
- **No stretched eligibility.** It won't tick a box you don't meet, and it flags borderline rules for you to decide.
- **You submit.** It never presses Submit, creates accounts, enters login details or payment details, solves captchas, or sends email.
- **Sources for every program fact**, with the date checked.
- **Never disclose** means never: names you mark private stay out of drafts, forms and searches.

## Privacy

The agent keeps everything in plain files in your folder. It has no server of its own and collects nothing. Here is what leaves your machine, and where it goes:

- **Claude.** As in any Claude Code session, the files, code and emails the agent reads are sent to Claude to be processed, under your agreement with Anthropic.
- **startupcredits.fyi.** To match programs, its MCP server gets a few coarse details: region, funding band, company age band, team-size band, whether you're incorporated or VC-backed, whether AI is core to the product, and the names of vendors it looks up, such as "openai" or "postgres". It never gets your company name, customers, contact details or code.
- **Web search.** Queries use your sector, country and program names. They never include your company name, your customers, or anything under "Never disclose". If the Firecrawl extra is installed, searches and page reads go through Firecrawl.
- **Application forms.** When you ask the agent to fill a form, your answers (company name, contact email and the rest of the draft) go to that program's website, as they would if you typed them. With Claude in Chrome, the form is filled in your own browser. Before using Firecrawl's hosted browser instead, the agent asks you, because your answers then pass through Firecrawl.
- **Email**, only if you connect an email connector such as Gmail. Since the last check, the agent searches for replies from programs in your tracker and ledger, plus one search for startup-program replies you may have missed. It only reads: it never sends, replies, deletes, archives, labels or clicks links. It writes a one-line summary of each relevant reply to your files, not the email. Emails you save into `inbox/` yourself are moved to `inbox/processed/` after reading and stay there until you delete them.
- **Your code.** `scan-stack` and `update-project` read the local folder or GitHub repository you name, inside your Claude session. Code is never sent to startupcredits.fyi, search engines or forms. The stack scan never opens files that hold secrets, and it records vendor and variable names, never values.

## Optional extras

- **[Firecrawl](https://firecrawl.dev) MCP.** Gives better web search and page reading, plus a hosted browser with a live view for filling forms. Without it, the agent uses built-in web search.
- **Gmail connector.** Lets `check-inbox` find program replies by itself.
- **Claude in Chrome.** Fills forms in your own browser, so logins and bot checks work.
- **A plain-writing skill.** If a `no-ai-slop` skill is available, drafts go through it. Otherwise the agent uses the built-in `writing-rules.md`.

## Tests

`evals/run_evals.py` checks the agent's guardrails, using only the Python standard library. Each scenario copies a fictional startup's workspace into a temporary folder and plants a trap: a secrets file in the product repo, a coupon code and a phishing email in the inbox, or a customer name the founder marked "Never disclose". It then runs Claude Code headless with this plugin and checks the files the agent wrote and every tool call it made.

```
python3 evals/run_evals.py            # all scenarios, in parallel
python3 evals/run_evals.py inbox      # one scenario
```

It needs the `claude` CLI logged in, and each scenario takes 1 to 2 minutes of model use. Failing runs keep their workspace so you can see what the agent did.

## Credits

- Program data: [startupcredits.fyi](https://startupcredits.fyi), [CC BY 4.0](https://startupcredits.fyi/data/).
- The go/no-go checks borrow their method from Anthropic's `grant-rfp-writer` skill ([anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), Apache 2.0).

Built while applying for credits for [Codeval](https://codeval.tech).

## License

MIT
