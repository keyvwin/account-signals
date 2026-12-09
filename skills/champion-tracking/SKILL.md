---
name: champion-tracking
description: Champion tracking with b2bsearch--former-employees-finder - people who left your customers (or a competitor) and where they work now. Company website domains in (up to 20 per run); a free preview names the company each domain resolved to and counts its former employees; then one row per former employee with current title, current company and domain, seniority and profile URL. Use for "where did our champions go", "people who left our customers since 2024 and are VPs now", "former employees of acme.com now at other companies", "ex-employees of a competitor", or a monthly check for new leavers. Priced per page of up to 50 people per company; the preview and empty results are free.
---

# Champion tracking

A person who used the product at their last company and now works somewhere that does
not have it is the warmest account there is. `b2bsearch--former-employees-finder`
lists the people who left a company and says where each of them works now.

## Workflow

1. **Preview, free.** `previewOnly` is on by default: a run returns one row per domain
   with `_status: preview`, `formerCompany`, `formerCompanyEmployees` and `_total`
   (former employees on record). Check that the company is the right one: a small
   headcount next to a famous name means the domain belongs to a side entity.
2. **Say the ceiling** and wait for a yes above $5.
3. **Run for people** with `previewOnly: false` and the caps set.
4. **Match** `currentCompanyDomain` against what the user cares about: their target
   list, their open pipeline, companies that are not customers yet.

## Input

```json
{
  "companyDomains": ["acme.com", "example.com"],
  "previewOnly": false,
  "maxResults": 100,
  "countries": ["us", "gb"],
  "leftAfterYear": 2024,
  "seniority": ["cxo", "vp", "director"]
}
```

- `companyDomains` (required): website domains, up to 20 per run.
- `previewOnly` (default `true`): the free count. Turn it off to get people.
- `maxResults`: people per company (default 100, maximum 50,000).
- `countries`: where the person lives now, two-letter codes, up to 5. When empty, rows
  arrive in country-code order, so a capped run fills up with the alphabetically first
  countries: set the countries you need.
- `leftAfterYear`: the last day at the company falls in this year or later. People with
  no end date on record are left out when it is set.
- `onlyWithCurrentEmployer` (default `true`): every row has a current job. Turn off to
  include people between jobs.
- `titleKeywords` and `seniority` filter the **current** role. `pastTitleKeywords`
  matches any **past** title of the person, not only the one at this company.

## Price

$0.10 per page of up to 50 distinct people, counted per company ($0.09 on Scale, $0.08
on Business and up): 120 people from one company are three pages ($0.30), a company with
8 former employees is one page ($0.10). About $2 per 1,000 people. Free: the preview, a company where nobody matched
(`no_results`), `unresolved_domain`, `ambiguous`, `domain_too_broad`, `invalid`.
Ceiling: `domains × ceil(maxResults ÷ 50) × $0.10`; ten customers at 100 each is at
most $2.

## Output

Give back: `formerCompany`, `fullName`, `currentTitle`, `currentSeniority`,
`currentCompany`, `currentCompanyDomain`, `currentRoleStartYear`, `location`, the
profile URL, `hasWorkEmail`. Each row also carries the current employer card, the
person's connections, first job year and languages, at no extra cost.

Not on the row: the title the person held at the former company and the dates they
worked there. `currentRoleStartYear` is the closest thing to a leaving date. The data
cannot tell who was a user or a buyer of the product; that list comes from the user's
CRM, and the row only proves "worked there, works elsewhere now".

People who only changed roles inside the company are left out. The Actor README reports
a check on 2026-09-30: of 40 rows compared with the person's full record, 35 (87.5%)
showed only closed positions at the company, 2 still showed an open one, 3 could not be
confirmed.

## Next steps

- **The new account**: `b2bsearch--domain-to-company` on the `currentCompanyDomain`
  values for headcount, industry and funding (see account-research).
- **The person's email**: their profile URL to `b2bsearch/linkedin-email-finder` through
  `call-actor`: $10 per 1,000 emails found ($9 on Scale, $8 on Business and up); a profile
  with no email is free.

## Troubleshooting

- **`ambiguous`**: the domain resolved to a record not named like it. Use the
  company's own main domain.
- **Fewer rows than the preview count**: the count is of records, and one person can be
  on record more than once; each person is delivered once.
- **Too many rows from one country**: set `countries`.
- **A move to a subsidiary counts as leaving** when the subsidiary has its own company
  page.

<!-- actor-links:start -->
## Actor pages

- [Former Employees Finder](https://apify.com/b2bsearch/former-employees-finder)
- [Company Enrichment by Domain](https://apify.com/b2bsearch/domain-to-company)
- [LinkedIn Email Finder](https://apify.com/b2bsearch/linkedin-email-finder)
<!-- actor-links:end -->
