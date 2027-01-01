# Content Marketing Skills: 16 agent skills for content marketing: a content strategy, topic clusters, content briefs, an editorial calendar the team can keep and an honest read on content ROI

**Content Marketing Skills is a free, open-source collection of 16 agent skills for content marketing: a content strategy, audience research, topic clusters and pillar pages, content briefs, an editorial calendar, content audits, repurposing, distribution, refreshing old blog posts, reports and content marketing ROI. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the traps and the checks for one content marketing job. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/content-marketing-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/content-marketing-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/content-marketing-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/content-marketing-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/content-marketing-skills --skill content-strategy-document
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/content-marketing-skills
/plugin install content-marketing-skills@content-marketing-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 16 skills

| Skill | What it does |
| --- | --- |
| [audience-question-research](skills/audience-question-research/SKILL.md) | Collects the real questions a target audience asks, in their own words, from sales calls, support tickets, reviews, communities, search suggestions and short interviews, then groups them by buying stage and turns them into a ranked question bank for content. |
| [case-study-production](skills/case-study-production/SKILL.md) | Produces a customer case study from start to finish: choosing the right customer, getting written permission, interviewing them, verifying every result with them, writing the story around their decision, and getting their sign-off before anything is published. |
| [competitor-content-gap-analysis](skills/competitor-content-gap-analysis/SKILL.md) | Compares a business's content with the sources its audience already reads, finds the questions those sources answer badly or not at all, and ranks each gap by fit and by whether the business can genuinely do better, without copying anyone. |
| [content-audit](skills/content-audit/SKILL.md) | Runs an inventory of every existing article, guide and landing page, pulls traffic, conversion and link data for each, and gives each one a clear decision: keep, update, merge, redirect or retire, with the reason and the owner. |
| [content-brief-writer](skills/content-brief-writer/SKILL.md) | Writes a content brief that a writer can draft from without guessing: the reader and their situation, the one question the piece answers, the angle, what the reader should be able to do afterwards, required proof and sources, experts to talk to, structure notes, search notes, the call to action and what to avoid. |
| [content-cost-and-return](skills/content-cost-and-return/SKILL.md) | Works out what content really costs, including staff time, freelancers, tools and promotion, and what it plausibly earns, using the business's own conversion and customer value figures, shown as a range with every assumption visible. |
| [content-distribution-plan](skills/content-distribution-plan/SKILL.md) | Plans how a published piece reaches readers: owned channels such as email and the site, earned channels such as communities, partners and people quoted in the piece, and optional paid promotion, with a day by day timeline, tagged links, community rules and consent respected. |
| [content-performance-report](skills/content-performance-report/SKILL.md) | Builds a monthly content report that people act on: metrics chosen for each goal, clear definitions and data sources, comparisons against the business's own past rather than invented benchmarks, page groups by theme, honest limits of attribution, and three decisions for next month. |
| [content-production-workflow](skills/content-production-workflow/SKILL.md) | Designs the path a piece takes from idea to published: stages, one owner per stage, separate checks for facts, claims and style, review time limits, version handling and a pre-publish checklist, so content ships on time without risky errors. |
| [content-refresh-update](skills/content-refresh-update/SKILL.md) | Finds published pages that are losing readers or have gone out of date, works out why each one slipped, and updates it at the right depth (light fix, rework or merge) on the same URL, with honest dates, a change log and a before and after check. |
| [content-repurposing-plan](skills/content-repurposing-plan/SKILL.md) | Turns one strong source piece, such as a guide, webinar, podcast episode, talk or report, into a planned set of adapted pieces for other channels, each rewritten for how that channel is read, with rights checked and a schedule. |
| [content-strategy-document](skills/content-strategy-document/SKILL.md) | Writes a short content strategy that ties content to one business goal, names the main audience and the problems they bring, picks a few themes the business can own, sets an output the team can really keep up, and says how success will be judged. |
| [editorial-calendar-planning](skills/editorial-calendar-planning/SKILL.md) | Builds an editorial calendar that fits the team's real capacity: a cadence, a quarter of planned pieces mixed across themes and stages, dates that matter to the business, workflow statuses, owners and a buffer, plus a weekly review so the plan survives contact with real work. |
| [editorial-style-guide](skills/editorial-style-guide/SKILL.md) | Builds a short editorial style guide that writers actually use: voice described with do and don't examples, a terms list, formatting rules, numbers and dates, how to back claims and cite sources, inclusive wording, and who decides when the guide is silent. |
| [subject-matter-expert-interview](skills/subject-matter-expert-interview/SKILL.md) | Prepares and runs a short interview with an in-house or outside expert, pulls out the stories, numbers and judgement calls that make content credible, and turns the notes into a draft the expert checks for accuracy. |
| [topic-cluster-planning](skills/topic-cluster-planning/SKILL.md) | Plans a topic cluster: one pillar page that covers a broad subject, a set of focused supporting pages that each answer one question, and the internal links between them, with search intent checked and existing pages mapped in so nothing competes with itself. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| We publish every week but nothing happens. What should we be writing about? | [content-strategy-document](skills/content-strategy-document/SKILL.md) |
| Our blog has hundreds of old posts. Which ones should we keep, fix or delete? | [content-audit](skills/content-audit/SKILL.md) |
| I have a pile of blog topic ideas and no structure for them. | [topic-cluster-planning](skills/topic-cluster-planning/SKILL.md) |
| Freelance writers keep sending drafts that miss the point. | [content-brief-writer](skills/content-brief-writer/SKILL.md) |
| I published a blog post. How do I get people to read it? | [content-distribution-plan](skills/content-distribution-plan/SKILL.md) |
| My manager wants to know if our content is worth the money. | [content-cost-and-return](skills/content-cost-and-return/SKILL.md) |

## Who it is for

For in-house marketers, founders who do their own marketing, small content teams, freelancers and agencies who want content that serves a business goal instead of filling a posting schedule. You get skills that pick themes from real audience questions, structure them into clusters, brief writers so drafts land, plan output from real capacity, get more from each piece through repurposing and distribution, keep old pages accurate, and report results with honest limits on attribution. The agent drafts and plans; it never publishes, sends, deletes or spends without your OK.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the content-strategy-document skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a content marketing strategy?

A content marketing strategy is a short set of choices: the one business goal content serves, the main reader, the few themes the business can speak on from real experience, the output the team can sustain and how success will be measured. A list of post ideas is not a strategy.

### What is a topic cluster?

A topic cluster is a group of pages on one subject: a pillar page that gives the overview and the main decisions, and supporting pages that each answer one specific question in full. They link to each other so readers can go deeper and search engines can see the site covers the subject well.

### How often should a business publish blog posts?

There is no single right number. Publish as often as the team can sustain with good quality, worked out from real hours per piece, and keep time for updating old pages. A steady, smaller output usually does more than bursts followed by silence.

### How do you measure content marketing ROI?

Add up the full cost, including staff time, freelancers, tools and promotion, then estimate value from the actions content leads to, your own conversion rates and your margin per customer. Because credit for a sale is uncertain, show a low, middle and high case instead of one number.

### Should I delete old blog posts?

Only after checking a full year of traffic, links from other sites, conversions and whether sales or support use the page. Many old posts are better updated, or merged into a stronger page with a permanent redirect, and removals should be done in small, reviewed batches with a backup.

### What should a content brief include?

The reader and their situation, the one question the piece answers, what the reader can do afterwards, the angle, required points and proof, sources and experts, links, the call to action and who reviews it. Length should come from what the question needs, not from a word count copied from competitors.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/content-marketing-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
