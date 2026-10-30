---
name: new-hires-signal
description: Find who recently joined your target accounts and where they came from, with b2bsearch--new-hires-finder. Company website domains in (up to 50 per run), one row per new hire out with the new title, seniority, start month, location, profile URL and the previous employer and title. Use for job change alerts on an account list, "who joined acme.com in the last 6 months", "new VP or director at my target accounts", "which new hires at these prospects came from our customers", or a weekly new-hires check. Pay per new hire delivered; companies with nobody new are free. Not for people who left a company (champion-tracking) and not for job postings.
---

# New hires at target accounts

A new VP in the buyer persona is a reason to reach out; a hire who came from one of the
user's customers already knows the product. `b2bsearch--new-hires-finder` turns company
domains into those people, with the employer each one came from on the same row.

## Input

```json
{
  "companyDomains": ["stripe.com", "klarna.com"],
  "sinceMonths": 6,
  "seniority": ["cxo", "vp", "director"],
  "maxPerCompany": 30,
  "maxResults": 200
}
```

- `companyDomains` (required): website domains, up to 50 per run. Brand domains
  resolve to the company that owns them.
- `sinceMonths`: how far back a start date counts as new (default 6, 1–36). `since`
  (`2026-04` or `2026-04-15`) sets an exact month instead and wins when both are set.
- `seniority`: `cxo`, `vp`, `director`, `manager`, `founder`, `other`. Empty means
  everyone.
- `jobTitles`: keep titles containing any of these words (3–64 characters each, up to
  10).
- `countries`: two-letter codes for where the new hires live.
- `maxPerCompany` (default 50) and `maxResults` (default 200, maximum 10,000): the
  spend caps.

## Price

$0.0032 per new hire delivered ($3.20 per 1,000). Free: a company with nobody new in
the window (`no_results`), people over the per-company cap (`skipped_per_company`), a
person whose position here is older than the window (`outside_window`), a person whose
record now lists another employer (`left_already`), an unknown domain or an invalid
entry. Ceiling: `min(maxResults, domains × maxPerCompany) × $0.0032`; 50 companies at
the defaults cost at most $0.64.

## What to expect

The Actor README reports a run on 2026-10-09: `stripe.com`, last 6 months, cap 30, 25
new hires in 39 seconds, 24 of them with the previous employer on the row.

Start dates are dense through 2025 and thinner for the most recent two or three months:
a hire reaches the data once the person's profile shows the new position. For small
companies or a 3-month window, widen the window before concluding nobody joined.

## Output

Give back, in this order: `companyName`, `fullName`, `jobTitle`, `seniority`,
`startedAt`, `previousCompany`, `previousTitle`, `previousEndedAt`, `location`, the
profile URL, `hasWorkEmail`. `_detail` is `profile` when the previous role could be read
and `row` when it could not. A promotion inside the same company is not a "came from".

No emails or phones on the row; `hasWorkEmail` and `hasPersonalEmail` are flags only.

## Turning rows into signals

- **Warm introductions**: match `previousCompany` against the customer list the user
  gives you. Say "unclear" when names differ only loosely (a subsidiary, a rebrand).
- **Buyer-persona alerts**: keep `seniority` to `cxo`, `vp`, `director` and the title
  words the user sells to.
- **Contacts for the hires the user picked**: pass their profile URLs to
  `b2bsearch/linkedin-email-finder` through `call-actor` (`profileUrls`, up to 1,000).
  $8 per 1,000 profiles with an address at the current employer, $3 when only older
  company addresses are on record (labelled `work_other`), nothing on record is free.
  State that cost as a separate line before running it.

## Troubleshooting

- **`no_results` for a domain**: nobody on record started inside the window. Widen
  `sinceMonths` or drop the seniority filter.
- **`left_already` and `outside_window` rows**: delivered free so the user sees them;
  not hires. Leave them out of the count.
- **The run stopped early**: `maxResults` or the run's charge limit was hit; only rows
  already delivered are charged.
- **A brand returns the parent's hires**: expected; use the subsidiary's own domain if
  it has one.
