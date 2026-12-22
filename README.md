# Startup Credits Agent

A Claude Code plugin that applies for startup programs the way a careful founder would. It:

- **finds** the grants, cloud and AI credits, software perks and accelerators you qualify for;
- **answers questions** about any program: what you get, who qualifies, the catches, and whether you fit;
- **remembers your startup** in plain files that it keeps current as you ship;
- **drafts applications** from those facts only, written in plain language;
- **fills forms** in a browser you can watch, then stops, so you review and press Submit.

Program data comes from [startupcredits.fyi](https://startupcredits.fyi). It tracks 250+ credit programs, each checked against its official page, and the plugin connects to it through its free MCP server. For grants and accelerators the directory doesn't cover, the agent searches the web and verifies every program on its official page.

## Install

In Claude Code:

```
/plugin marketplace add <github-user>/startup-credits-agent
/plugin install startup-credits-agent@startup-credits-agent
```

Then make an empty, private folder for your startup, open Claude Code in it, and say:

```
set me up
```

The agent asks you about 10 questions in a single message: company, incorporation, funding, team, stack, and what must never be disclosed. It then writes your profile.

## What to say

| You say | Skill | What happens |
|---|---|---|
| "What do I qualify for?" | `find-programs` | Checks your profile against startupcredits.fyi and the web, drops what you can't get, adds the rest to `grants/tracker.md` |
| "Tell me about Mixpanel for Startups" / "Can I get AWS credits?" | `program-info` | Answers with sources and a yes / no / "yes if…" for your startup |
| "We just closed our first customer" | `update-project` | Updates your profile and says which programs that helps or unlocks |
| "Draft the Devin application" | `draft-application` | Writes answers from your profile only, with `[NEEDS INPUT]` where facts are missing |
| "Fill it in" | `fill-form` | Fills the live form and shows a summary. You submit |
| "Do the weekly run" | `weekly-run` | Everything above, plus a short to-do list |

## Your workspace

```
CLAUDE.md                the agent's rules
profile/project.md       your startup: product, traction, team, legal facts
profile/features.md      what the product does, with ship dates
profile/updates.md       dated changelog
profile/search.md        regions, funding kinds, programs already applied to
inbox/                   drop notes, metrics, release notes here
grants/tracker.md        every program: status, deadline, fit
grants/<program>.md      one program's rules, questions and sources
applications/<program>/  drafts
```

These are plain Markdown files, so you can read and edit them yourself. Keep the folder private (a private git repo works well), since it holds your company details.

## Rules the agent follows

- **No invented facts.** Every claim traces to your profile. Gaps become `[NEEDS INPUT]`.
- **No stretched eligibility.** It won't tick a box you don't meet, and it flags borderline rules for you to decide.
- **You submit.** It never presses Submit, creates accounts, enters passwords or payment details, solves captchas, or sends email.
- **Sources for every program fact**, with the date checked.
- **Never disclose** means never: names you mark private stay out of drafts, forms and searches.

## Privacy

Your profile stays on your machine. To match programs, the agent sends startupcredits.fyi's MCP server a few coarse details:
- region;
- funding band;
- company age band;
- team-size band;
- whether you're incorporated or VC-backed;
- whether AI is core to the product.

It never sends your company name, customers or contact details. Web searches use your sector and country, never anything listed under "Never disclose".

## Optional extras

- **[Firecrawl](https://firecrawl.dev) MCP.** Gives better web search and page reading, plus a hosted browser with a live view for filling forms. Without it, the agent uses built-in web search.
- **Claude in Chrome.** Fills forms in your own browser, so logins and bot checks work.
- **A plain-writing skill.** If a `no-ai-slop` skill is installed, drafts go through it. Otherwise the agent uses the built-in `writing-rules.md`.

## Credits

- Program data: [startupcredits.fyi](https://startupcredits.fyi), [CC BY 4.0](https://startupcredits.fyi/data/).
- The go/no-go checks borrow their method from Anthropic's `grant-rfp-writer` skill ([anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), Apache 2.0).

Built while applying for credits for [Codeval](https://codeval.tech).

## License

MIT
