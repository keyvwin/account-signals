---
name: lookalike-accounts
description: Expand a few known companies into lookalike companies and, when asked, the decision makers at them. b2bsearch--lookalike-company-finder takes seed domains (up to 50) and returns similar companies (same industry, same country, half to twice the headcount by default), each with a company card and the criteria it matched on; b2bsearch--domain-to-decision-makers then gives founders, C-level, VPs and directors per lookalike with the email that reaches them. Use for "find companies like acme.com", "lookalikes of our 10 best customers", "build a target account list from these examples", "expand closed-won deals into their peers and get the VPs". Pay per company and per person delivered; seeds, duplicates and unresolved seeds are free. Not for semantic or product similarity.
---

# Lookalike accounts and their decision makers

Two tools, chained only when the user asks for people, so companies are paid for first
and people second.

## Step 1: lookalikes, `b2bsearch--lookalike-company-finder`

```json
{ "seedDomains": ["linear.app", "n26.com"], "maxPerSeed": 25, "sameCountry": true, "sameSize": true }
```

- `seedDomains` (required): up to 50. Keep the list distinct: two similar seeds can
  return the same company twice, and each delivery is paid.
- `maxPerSeed`: lookalikes per seed (default 25, maximum 500). The spend cap.
- `sameCountry` (default on): headquartered in the seed's country. Ignored when
  `countries` is set.
- `sameSize` (default on): half to twice the seed's headcount; not applied when the
  seed has fewer than 10 employees on record.
- `countries`: look in these countries instead, two-letter codes, up to 10.

Price: $1.50 per 1,000 lookalikes on the Free and Starter plans, $1.35 on Scale, $1.20
on Business and up. Free: the seed itself, duplicate records
of one company under a seed, `seed_not_found`, `ambiguous`, `seed_without_industry`,
`no_lookalikes`, `invalid`. Ceiling: `seeds × maxPerSeed × $0.0015`; 50 seeds at the
default 25 cost at most $1.88.

The Actor README reports a run on 2026-10-09: three seeds, 10 each, 20 lookalikes in 7
seconds. `linear.app` returned US software companies of 135–540 people, `n26.com`
German financial-services companies of 1,200–5,000 people, and `personio.de` came back
as a free `ambiguous` row.

Columns to keep: `seed`, `companyName`, `domain`, the company page URL, `industry`,
`employeeCount`, `country`, `hqLocality`, `founded`, `lastRoundType`,
`lastRoundAmountUsd`, `matchedOn`, `companyId`. `matchedOn` (for example
`industry, country, size`) is the explanation: give it instead of calling the list
"similar".

## Step 2 (only when asked): decision makers, `b2bsearch--domain-to-decision-makers`

Take the `domain` column of the `found` rows, dedupe it (by `companyId` when two seeds
returned the same company), and state the second ceiling before running.

```json
{ "domains": ["example.com", "example.org"], "roles": ["founder", "cxo", "vp"], "maxPerCompany": 5 }
```

- `domains`: up to 500 per run.
- `roles`: `cxo`, `founder`, `vp`, `director` (default all four). Rows come founder plus
  CEO first, then the rest of the C-level, VPs, directors, so a small cap returns the top.
- `maxPerCompany`: default 10, maximum 100. The spend cap per company.
- `titleKeywords`: keep titles containing any of these words (`sales`, `marketing`);
  C-level acronyms match as whole words.

Price: $3.20 per 1,000 people found, plus $4.80 per 1,000 people delivered with an
email ($4.30 on Scale, $3.80 on Business and up); `includeEmails: false` returns rows
without emails and without that charge. Ceiling on Free and Starter, every person with
an email: `domains × maxPerCompany × $0.008`. Each row: `fullName`, `jobTitle`, `seniority`,
profile URL, `location`, `email` with `emailType` (`work` on the company's domain, else
`personal`), `_rank`. Domains with nobody found are free rows.

## Deliver

Per seed: how many lookalikes, the country and size band they fell in, and free
statuses with the reason. If people were fetched, one flat table with the company
columns first. End with the cost per step and the dataset ids.

## Troubleshooting

- **`ambiguous` or `seed_not_found`**: the seed is accepted only when a record is named
  like the domain. Try the domain shown on the company's own page.
- **Too few lookalikes**: turn `sameSize` off or widen with `countries`; small
  industries have small peer sets.
- **"Similar" by product, not by industry, country and size**: this tool matches on
  those three facts only. Say so rather than promise more.
- **Companies above about 5,000 employees in step 2**: the first rows are mostly
  regional and divisional heads, marked with a `_note`.

<!-- actor-links:start -->
## Actor pages

- [Lookalike Company Finder](https://apify.com/b2bsearch/lookalike-company-finder)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
<!-- actor-links:end -->
