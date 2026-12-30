---
name: content-refresh-update
description: Finds published pages that are losing readers or have gone out of date, works out why each one slipped, and updates it at the right depth (light fix, rework or merge) on the same URL, with honest dates, a change log and a before and after check. Use when someone says "our traffic is dropping on old posts", "update old blog posts", "content decay", "refresh outdated content", "historical optimisation", "why did my blog traffic drop", or has a list of stale pages from an audit.
license: MIT
---

# Update Old Blog Posts and Fix Content Decay

Old pages often carry links and history that a new page would take a long time to earn. Updating a page that already has those is often cheaper than writing a new one. But a refresh only helps if it fixes the real reason the page slipped. Changing the date and adding a paragraph rarely does. This skill finds pages worth refreshing, diagnoses each one and plans the right fix.

## Find the candidates

Ask the user for analytics and search data over a long window, and compare like with like:

- Compare the last three months to the same three months a year earlier, not to the previous three months, so seasonal topics are not mistaken for decline.
- Look for pages where search clicks, impressions or average position fell steadily, or where engaged visits fell while impressions held.
- Add pages with known problems regardless of traffic: outdated facts, old screenshots, discontinued features, broken links, old prices.
- Add pages that matter to the business (convert, or are used by sales and support) even if traffic is stable.

## Diagnose before editing

For each page, find which of these happened. More than one can apply.

| What changed | How to tell | Fix |
| --- | --- | --- |
| Facts went stale | Old dates, prices, steps, screenshots, rules | Update facts, check each against a current source |
| Searcher intent shifted | The pages now ranking are a different kind (tools, lists, videos) | Change format or angle to match, or accept and move on |
| Better answers appeared | Competing pages are deeper, newer or show real experience | Add your first-hand material, examples and clearer steps |
| Your own pages compete | Two of your URLs swap places for the same phrase | Merge into one and redirect the other |
| Technical issue | Page not indexed, slow, broken on phones, lost internal links | Fix the technical problem first; content may be fine |
| Demand fell | The topic itself is searched less | Light check only; do not invest heavily |

Check what is ranking now yourself, or ask the user to, and note the date and market. Tool position data is an estimate and moves day to day.

## Choose the depth of the update

- **Light fix:** correct facts, links, screenshots and dates; tighten the intro. An hour or two.
- **Rework:** keep the URL and the best material; rebuild the structure around the current question; add new sections, examples and expert input. Treat like a new piece with a brief.
- **Merge:** combine overlapping pages into the stronger URL, redirect the rest, and update internal links to point at the final URL.
- **Leave or retire:** if demand fell and the page has no business use, a light accuracy check is enough, or send it to the audit.

## Doing the update

1. Copy the current version before changing anything, so it can be restored.
2. Keep the URL. Changing it throws away much of what makes a refresh worthwhile.
3. Keep what already works: sections that answer well, sections that carry links from other sites.
4. Re-check every fact, number and rule. Where a rule differs by country or changes over time, say so and link the official source.
5. Update the title and description only if the page's promise changed or the old one undersold it.
6. Add links to newer related pages, and add links to this page from newer pages.
7. Show the date honestly. Change the "updated" date only for meaningful changes, and consider a short note saying what changed. Do not change a date to look fresh with no real update. If the page has structured data with a modified date, keep it the same as the visible date; a mismatch looks careless to readers and to search engines.

## Record and measure

Keep a refresh log:

```text
url | date updated | depth | what changed | reason | metrics before (window)
| check date | metrics after (same length window) | note
```

Wait long enough before judging: search results can take weeks to reflect a change. Compare the same length of time before and after, and note other site changes in the same period that could explain a shift. One page moving up or down proves little; look at the pattern across a batch.

## Ask first

Show the user the list of pages, the diagnosis and the planned depth. Get their OK before editing live pages, changing URLs, adding redirects or unpublishing anything. Work in batches so the effect of each batch can be seen.
