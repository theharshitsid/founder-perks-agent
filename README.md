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

Your profile stays on your machine. To match programs, the agent sends startupcredits.fyi's MCP server a few coarse details:
- region;
- funding band;
- company age band;
- team-size band;
- whether you're incorporated or VC-backed;
- whether AI is core to the product;
- the names of vendors it looks up, such as "openai" or "postgres".

Email is read only when you connect Gmail (or another email connector) in Claude, and only to find replies from programs in your tracker. The agent never sends, replies, deletes, archives or clicks links, and it stores a one-line summary of each reply, not the email itself. Without a connector, you can paste emails instead.

It never sends your company name, customers, contact details or code. The stack scan reads your code on your machine only, and it never opens files that hold secrets. Web searches use your sector and country, never anything listed under "Never disclose".

## Optional extras

- **[Firecrawl](https://firecrawl.dev) MCP.** Gives better web search and page reading, plus a hosted browser with a live view for filling forms. Without it, the agent uses built-in web search.
- **Gmail connector.** Lets `check-inbox` find program replies by itself.
- **Claude in Chrome.** Fills forms in your own browser, so logins and bot checks work.
- **A plain-writing skill.** If a `no-ai-slop` skill is available, drafts go through it. Otherwise the agent uses the built-in `writing-rules.md`.

## Credits

- Program data: [startupcredits.fyi](https://startupcredits.fyi), [CC BY 4.0](https://startupcredits.fyi/data/).
- The go/no-go checks borrow their method from Anthropic's `grant-rfp-writer` skill ([anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), Apache 2.0).

Built while applying for credits for [Codeval](https://codeval.tech).

## License

MIT
