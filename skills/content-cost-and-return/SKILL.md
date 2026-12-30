---
name: content-cost-and-return
description: Works out what content really costs, including staff time, freelancers, tools and promotion, and what it plausibly earns, using the business's own conversion and customer value figures, shown as a range with every assumption visible. Use when someone asks "content marketing ROI", "is content worth the money", "cost per article", "what is a blog post worth", "justify content budget", "measure content marketing ROI", "content attribution", or must decide whether to hire a writer or cut the content program.
license: MIT
---

# Content Marketing ROI and Cost per Article

People ask "what is our content ROI?" expecting one number. The honest answer is a range built from assumptions the business can see and argue with. This skill adds up the full cost, estimates the value content contributes from the business's own figures, and presents both so the user can make a real decision: keep, grow, change or cut.

## Gather the inputs

Ask for real figures, and mark any estimate as an estimate.

**Cost side**

- Staff time per piece by role (writing, editing, design, review, publishing, promotion), and a loaded hourly cost for each role that includes more than salary, as the user's finance person defines it.
- Freelancer and agency fees.
- Tools and subscriptions used for content, shared fairly if they serve other work too.
- Paid promotion spend.
- Update and maintenance time for existing pages.

**Value side**

- The action content leads to: signups, enquiries, trials, purchases, subscriber growth, tickets avoided.
- Conversion rates from that action to a customer, from the business's own data.
- Average value of a customer: first order, or gross margin over a period the user chooses. Use margin, not revenue, if they have it.
- How content gets credit: last-click, first-touch, self-reported, or a mix.
- For support content: tickets avoided and the cost of handling a ticket. "Avoided" is hard to prove; a fair proxy is help page visits that end without a ticket being opened in the same session or day, and it is still an estimate.

## Calculate the cost

```text
cost_per_piece = sum(hours_by_role x hourly_cost_by_role)
               + freelancer fees + promotion for that piece
               + share of tools
monthly_cost   = new pieces x cost_per_piece
               + update hours x hourly cost of whoever does them
               + tools not already shared out per piece
```

Teams often count only writing time and the freelancer invoice. Editing, review meetings and promotion can be a large part of the real cost. Ask the user to time one or two pieces honestly if they do not know.

## Estimate the value as a range

Content keeps working after the month it was published, and credit is uncertain, so give a low, middle and high case.

```text
value = actions credited to content
      x action-to-customer rate
      x value per customer (margin)
```

Low case: last-click credit only. Middle: a blend the user agrees with, for example including first-touch or self-reported. High: every customer whose path touched content. Show all three and say which one you think is most defensible for their business and why.

## Worked example

All numbers are hypothetical and only show the method.

Say a team spends 30 hours on one guide at a loaded cost of 50 an hour (1,500), plus 300 of design and 200 of promotion. Cost: 2,000.

In its first six months the guide is credited with 40 trial signups on last-click and 90 when first-touch and self-reported credit are included. Say 10% of trials become customers and a customer is worth 400 in margin over the first year.

```text
low:    40 x 0.10 x 400 = 1,600
middle: 65 x 0.10 x 400 = 2,600   (blend agreed with the user)
high:   90 x 0.10 x 400 = 3,600
cost:   2,000
```

As return on cost, (value - cost) / cost: low (1,600 - 2,000) / 2,000 = -20%, middle +30%, high +80%. So in the first six months the guide did not pay back, roughly paid back, or clearly paid back, depending on the credit model. Most of its value may still lie ahead if traffic holds. That is the honest summary. Quoting only the high case, "ROI of 80%", would hide the uncertainty.

Two traps in this sum. First, the middle case must be a rule agreed before looking at the result, not a number picked because it looks good. Second, use the same customer value window on every piece: 400 is margin over the first year, so do not compare it with a figure built on lifetime value elsewhere in the report.

## Time matters

- Search-led content often builds slowly and keeps earning; social and email spike and fade. Compare like with like.
- Look at payback: how many months until the cumulative value in the chosen case passes the cost.
- Judge the program on groups of pieces over a longer period, not on any single article in its first month.
- Count the cost of keeping pages up to date. A library with no maintenance budget slowly loses value.

## Use it to decide

Compare groups, not single pieces: themes, formats, channels, in-house versus freelance. Typical decisions:

- A theme with steady action and modest cost: do more.
- An expensive format that brings reach but few actions: fix the call to action or stage fit before cutting.
- A channel with high spend and no action after a fair test: stop.
- Hiring: compare the yearly cost of a hire with the current spend and the expected extra output, and show the payback range.

## Limits to state in the result

- The figures depend on tracking that undercounts and on credit rules that are choices, not facts.
- Credit is not the same as cause. Some customers credited to content would have bought anyway, so even the high case is not proof of extra sales. Only a controlled test (for example, promoting a theme in some markets and not others) can show the true lift, and most small teams cannot run one; say so.
- Content also does things this model does not price: sales enablement, trust, hiring, support load. Mention them; do not invent values for them.
- This is a planning estimate, not accounting. Budgets and hires should be checked with whoever owns finance at the business.
