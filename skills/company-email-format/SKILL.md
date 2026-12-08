---
name: company-email-format
description: Find how a company writes its work email addresses (first.last@, flast@, first@) from the addresses on record for its current staff, with b2bsearch--company-email-format-finder. Website domains in (up to 5,000 per run), one row per domain out with the pattern, how many employees confirm it, agreement, coverage, other patterns in use and masked examples; no address leaves the tool. Use for "what is the email format at acme.com", "email pattern for these 300 target accounts", "will first.last work at this company", "check the convention before I build addresses". Pay only for a confirmed pattern; weak, unknown and shared-hosting domains are free. Not for a named person's address (route that to the email finders through call-actor).
---

# Company email format

Deprecated: `b2bsearch--company-email-format-finder` is no longer developed. It still
runs and is priced as below, but `b2bsearch/work-email-finder` through `call-actor` is
the current Actor ($8 per 1,000 names that produce candidates, $7.20 on Scale, $6.40 on
Business and up). Prefer it for a named person; use this one for a pattern per domain.

`b2bsearch--company-email-format-finder` reads a sample of a company's current staff,
keeps the addresses on record that sit on its domain, and counts which name-based format
each one follows. The format most people fit is the answer, with the count behind it.
It is the step before anyone builds an address from a name, and it says whether
building one will work at all.

## Input

```json
{ "domains": ["n26.com", "linear.app", "stripe.com"], "sampleLimit": 200 }
```

- `domains` (required): up to 5,000 per run; URLs are reduced to the domain, repeats
  removed.
- `sampleLimit`: current employees read for evidence (default 200, 50–500). Raise it for
  very large companies; the price per domain does not change.

## Price

$0.02 per domain with a confirmed pattern (two or more employees' addresses follow
it). Free: `weak_evidence` (one person fits; the pattern is still shown), `no_pattern`,
`no_addresses`, `no_staff`, `unresolved_domain`, `domain_too_broad`, `invalid`.
Ceiling: `domains × $0.02`. About 1–2 seconds per domain on a list.

The Actor README reports a run on 2026-10-09: `n26.com` → `first.last`, 66
confirmations, agreement 0.92; `linear.app` → `first`, 57, 0.97; `stripe.com` → `first`,
50, 0.60, with `fl`, `firstlast` and `flast` also in use.

## Reading the answer

- `confirmations`: distinct employees whose address follows the pattern. 20 at agreement
  0.9 is a convention; 3 at 0.5 is a hint.
- `agreement`: confirmations ÷ employees with an address on the domain. Below 0.7 show
  `otherPatterns` too: the company may use two conventions.
- `coverage`: employees with an address ÷ employees read. Low coverage with high
  agreement is still a usable pattern; the data sees a small part of the company.

Give back: `domain`, `pattern`, `patternExample`, `confirmations`, `agreement`,
`coverage`, `otherPatterns`, `_status`. `maskedSamples` (`j***.d**@acme.com`) are for
the user to see; never try to unmask them.

## What next, by status

| Status | Next step |
|---|---|
| `found`, agreement ≥ 0.8 | build addresses from names with the pattern, or pass `full_name` + `domain` as `lookups` to `b2bsearch/work-email-finder` through `call-actor` for ranked candidates ($8 per 1,000 names with candidates, $7.20 on Scale, $6.40 on Business and up; `verifyTopCandidate: true` adds $6 per 1,000 checks, $5.40 and $4.80) |
| `found` below 0.8, or `weak_evidence` | do not build addresses blind; for the people who matter use `b2bsearch/linkedin-email-finder` with profile URLs ($10 per 1,000 emails found, $9 on Scale, $8 on Business and up; no email, no charge) or `b2bsearch--domain-to-decision-makers`, which carries the email on the row ($4.80 per 1,000 emails on top of $3.20 per 1,000 people) |
| `no_pattern`, `no_addresses` | the data cannot vouch for this domain; say so, nothing was charged |
| `no_staff` | the company record may list another domain (`brand.com` vs `brand-group.com`); try that one |
| `domain_too_broad` | a hosting or platform domain shared by many companies; ask for the company's own domain |

A confirmed pattern says how the company writes addresses. It does not prove that a
built address exists; say so when the user plans to send to built addresses.

## Troubleshooting

- **A large company comes back `weak_evidence`**: raise `sampleLimit` to 500 and run
  that domain again (one more paid row at most).
- **Two formats with many confirmations each**: report both with their counts rather
  than picking one.
- **The user wants the real addresses**: this tool never returns them; chain the email
  tools above and state their price separately.
