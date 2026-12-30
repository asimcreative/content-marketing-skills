---
name: content-audit
description: "Runs an inventory of every existing article, guide and landing page, pulls traffic, conversion and link data for each, and gives each one a clear decision: keep, update, merge, redirect or retire, with the reason and the owner. Use when someone says \"audit our blog\", \"we have hundreds of old posts\", \"content audit spreadsheet\", \"should I delete old blog posts\", \"content pruning\", \"content inventory\", \"SEO content audit\", or is about to redesign or migrate a site and needs to know what to keep."
license: MIT
---

# Content Audit: Keep, Update, Merge or Delete Old Posts

An audit answers one question for every page: is this page earning its place, and if not, what is the cheapest fix? The output is a spreadsheet with one row per URL and a decision on each row. This skill builds that sheet and the decisions. It never changes, redirects or deletes a live page without the user's OK, because a wrong removal can cost links, rankings and pages that sales or support depend on.

## Scope it first

Ask the user:

- Which sections are in scope: blog, guides, help center, landing pages, resource library. Product and legal pages are usually out of scope.
- Why now: traffic drop, site migration, new strategy, too many thin pages, brand change. The reason sets which columns matter most.
- What data they can export: an analytics tool, a search console or webmaster report, a backlink tool, the CMS export, the CRM.
- Who can approve removals and redirects.
- The time window for the data. Twelve months is a sensible default because it covers seasonal topics. A shorter window hides pages that peak once a year. Check how far back each tool keeps data before promising a window; retention differs by tool and plan.

## Build the inventory

Start from a full list of URLs. A crawl of the site, the sitemap and a CMS export together catch most pages; each alone misses some. Remove duplicates, tracking parameters and paginated copies.

Columns to fill for each URL:

```text
url | title | content type | theme | publish date | last updated | author
| sessions (window) | entrances from search | search clicks | top query
| conversions or assisted conversions | linking domains | internal links in
| used by sales or support (y/n) | factual accuracy (ok / outdated / wrong)
| decision | reason | owner | due date
```

Fill the data columns from exports. Fill the judgement columns (theme, accuracy, decision) by reading the page. Do not guess accuracy from the title.

## Decide each row

Use these decisions and keep the reason to one line.

- **Keep.** Accurate, matches what the searcher wants, does its job. No work needed beyond a light check.
- **Update.** The topic is right but facts, examples, screenshots or depth are behind. Keep the URL. See the refresh skill for the work itself.
- **Merge.** Two or more pages cover the same question and split the attention. Combine the best parts into the strongest URL and redirect the others to it.
- **Redirect.** The page has no reason to exist but has links or traffic. Send it with a permanent redirect (301 or 308) to the closest relevant page, not to the home page. Search engines tend to treat a mass redirect to the home page like a removed page.
- **Retire.** No traffic, no links, no business use, and no closely related page. Remove it and let it return a "gone" (410) or "not found" (404) status, or keep it but add a noindex tag if it serves a small internal use. Do not also block that URL in robots.txt: a crawler that cannot fetch the page never sees the noindex.
- **Rewrite.** The topic matters to the strategy but the page is weak beyond updating. Treat it as a new piece on the same URL.

A quick rule of thumb for the first pass, then check each case by hand:

```text
traffic or links or business use?   no  -> retire (if no close page) or redirect
on strategy and accurate?           yes -> keep
on strategy, outdated or thin?      yes -> update or rewrite
overlaps another page?              yes -> merge into the stronger one
```

## Traps that cause damage

- **Removing pages with links.** A page with few visits may still carry links from other sites. Check linking domains before retiring anything.
- **Seasonal pages.** A page about year-end tasks looks dead in spring. Look at the full window.
- **Pages that convert quietly.** Low traffic, high intent pages (pricing explainers, comparisons, setup guides) can matter more than popular ones. Check conversions and ask sales.
- **Pages used outside the site.** Sales decks, onboarding emails, help replies and partner sites may link to old URLs. Ask the user to search their templates and macros.
- **Redirect chains.** When merging, point every old URL straight to the final one, and update internal links so they skip the redirect.
- **Judging by word count.** Short pages that answer a short question well are fine. Length is not quality.
- **Changing everything at once.** Big batches make it impossible to tell which change helped or hurt. Work in batches by theme and note the dates.

## Prioritise the work

Most audits produce more work than a team can do. Order the rows so the first month moves the most:

1. Pages that are factually wrong or risky (old prices, old legal or safety advice, discontinued products). Fix or pull these first.
2. Pages with high traffic or links that are outdated.
3. Merges inside the themes the strategy cares about most.
4. Redirects and retirements, in reviewed batches.
5. Everything else.

Give each batch an owner and a date, and estimate hours so the user can see if the plan fits their capacity.

## Before anything goes live

Show the user the decision list and the batch plan. Get their explicit approval before any page is changed, redirected, unpublished or deleted, and before anyone edits the site. Suggest they export a backup of the content and a list of current URLs first, so any change can be reversed.

## Deliverables

- The audit spreadsheet with a decision on every row.
- A one-page summary: number of pages per decision, the main patterns found (for example, "a third of posts are on topics outside our themes"), and the first three batches.
- A redirect map (old URL to new URL) for merges and redirects, ready for whoever manages the site.
- A note of the date each batch went live, so later reports can compare before and after.
