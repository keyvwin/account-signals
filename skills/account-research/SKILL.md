---
name: account-research
description: Research a target account from its website domain - the company card first (b2bsearch--domain-to-company - name, company page URL, headcount, industry, country, HQ, founding year, description, last funding round), then the people, either the decision makers with the email that reaches them (b2bsearch--domain-to-decision-makers) or the roster filtered by seniority and title words (b2bsearch--company-employees, with optional full profiles and contacts). Use for "research acme.com before my call", "firmographics for these 200 domains", "who runs marketing at these accounts", "list the engineering leadership at stripe.com", "enrich my CRM accounts that only have a website". Pay per company or person delivered; unresolved domains are free.
---

# Account research: domain → company card → people

Card first. It costs under a cent, confirms the domain resolves to the company the user
means, and tells you its size before you spend on people.

## 1. Company card: `b2bsearch--domain-to-company`

```json
{ "domains": ["stripe.com", "https://www.linear.app/about"] }
```

`domains` is the only field: up to 1,000 per run; scheme, `www`, path and capitals are
ignored and repeats are looked up once.

Price: $6.50 per 1,000 companies found on the Free and Starter plans, $5.50 on Scale,
$4.40 on Business and up (about two thirds of a cent per company on Free). Free: `not_found`, `ambiguous` (several unrelated
companies list the domain, or a shared hosting address), `invalid`, `error`.

Each row: `companyName`, the company page URL, `website`, `employeeCount`,
`employeeRange`, `industry`, `country`, `hqLocality`, `hqRegion`, `founded`,
`description`, `hasFunding`, `lastRoundType`, `lastRoundDate`, `lastRoundAmountUsd`, and
`_matchCandidates` when more than one company page lists the domain.

Read it carefully:

- The Actor README reports 60 of 69 test domains resolved (87%) on 2026-09-30, lower on
  very small local businesses. In those resolved rows `founded` was filled about half the
  time, `industry` 43%, the last round 53%.
- `hasFunding: false` means no round on record, not that the company never raised.
- `employeeCount` is the number of people who list the company as their employer; it can
  differ from the company's own figure.
- A high `_matchCandidates` on a big brand can mean a regional division was picked;
  check `companyName` when the legal entity matters.

## 2a. "Who do I talk to": `b2bsearch--domain-to-decision-makers`

```json
{ "domains": ["stripe.com"], "roles": ["cxo", "vp", "director"], "maxPerCompany": 10, "titleKeywords": ["marketing"] }
```

- `domains`: up to 500. `roles`: `cxo`, `founder`, `vp`, `director` (default all four).
- `maxPerCompany`: default 10, maximum 100; ranked founder plus CEO first.
- `titleKeywords`: keep titles with any of these words; C-level acronyms match as
  whole words.
- `includeEmails` (default on): off returns the rows without emails and without the
  email charge; `hasWorkEmail` and `hasPersonalEmail` still say what is on record.

Price: $3.20 per 1,000 people found, plus $4.80 per 1,000 people delivered with an
email ($4.30 on Scale, $3.80 on Business and up). A person without an email costs
nothing extra. With every person carrying an email, the ceiling on Free and Starter is
`domains x maxPerCompany` x $0.008. The email is `email` with `emailType` (`work` on the
company's domain, else `personal`), never an address at a past employer. Rows also
carry `fullName`, `jobTitle`, `seniority`, profile URL, `location`, `positionStartYear`,
`recordUpdatedAt`, and at no extra cost the company card (`companyIndustry`,
`companyWebsite`, `companyLinkedinUrl`, `companyFounded`, `companyCity`, `companyRegion`,
`companyCountry`, `companyDescription`, `fundingStage`, `lastFundingDate`,
`lastFundingAmountUsd`) and the person's `connectionsCount`, `totalExperienceYears`,
`currentTenureYears`, `experience`, `education`, `certifications`, `skills` and
`about`. Assistants and chiefs of staff are removed. Above about 5,000 employees the top
rows are mostly regional heads and carry a `_note`.

Two ways to run it. Look at the tool's own schema first: when it takes `method`, `path`
and `body`, it is a request tool and the split below applies. When it takes `domains`
and the other inputs directly (with `waitSecs`), it starts a run like `call-actor` does:
the run limits apply and rows are read with `get-dataset-items`.

- **The request tool** sends one HTTP request: `method: "POST"`, `path: "/"`, `body` = the
  input above. The people come back in the same response as `{ items, summary }`, with no
  run and no dataset. Up to **10 domains per request and 25 people per domain**, 250
  people at most. More than 10 domains is refused with an error and nothing is charged;
  a `maxPerCompany` above 25 is lowered to 25 without an error. An account may have two
  requests open at a time (one on the Free plan); more get a 429.
- **`call-actor`** with `actor: "b2bsearch/domain-to-decision-makers"`, the same input
  and `callOptions.maxTotalChargeUsd` starts a run: up to 500 domains and 100 people per
  company, rows in a dataset (`get-dataset-items`).

Use the request tool for a handful of companies. Use `call-actor` for a list of more than
10 domains, for more than 25 people per company, or when the user wants the dataset in
the Apify Console.

## 2b. The roster: `b2bsearch--company-employees`

Use it when the user wants a team, not the top: "everyone in sales at acme.com".

```json
{ "companies": ["stripe.com"], "roles": ["director", "manager"], "titleContains": ["sales"], "profileDetail": "roster", "maxRows": 100, "compact": true }
```

- `companies`: domains, or numeric company ids from an earlier run.
- `roles`: `cxo`, `founder`, `vp`, `director`, `manager`, `other`; empty is the whole
  roster.
- `titleContains` / `titleExcludes`: words in the raw title, applied before counting
  and charging. "President" is filed under `other`, so reach it with `titleContains`.
  The `cxo` bucket also holds assistants; `titleExcludes: ["assistant", "office of",
  "executive operations", "chief of staff"]` removes them.
- `excludeLowSignal`: drop profiles with under 10 connections and no start date.
- `profileDetail`: `roster` (the staff row), `profile` (plus the full career card),
  `contacts` (plus emails, phones, social links).
- `mustHave`: `email`, `personalEmail`, `workEmail`, `currentWorkEmail`, `phone`,
  `github`, `twitter`, `facebook`; people without them are skipped free. `phone`,
  `currentWorkEmail` and the social links need `contacts`.
- `compact: true`: about 2 KB per person instead of 10+ KB, same price.
- `maxRows`: the spend cap (default 1,000; 50,000 on roster, 10,000 on the profile
  tiers).

Price per 1,000 employees (Free and Starter / Scale / Business and up): roster $2.25 /
$1.85 / $1.10, profile $6 / $4.50 / $3, contacts $9 / $7.50 / $6. The contacts price
applies only to a person with a contact that reaches them today; everyone else ships at
the profile price. With `profileDetail: contacts`, a direct phone adds $10 per 1,000
phones found ($9 Scale, $8 Business and up) and social links add $3 per 1,000 people
who have them; `includePhones` and `includeSocialLinks` are on unless turned off, and
a row then says `phoneOnRecord` or `socialLinksOnRecord`. Ceiling on Free and Starter:
`maxRows` x $0.00225 roster, x $0.006 profile, x $0.009 contacts, plus the add-ons.
Free rows: `unresolved_domain`, `skipped_row_budget`, `skipped_must_have`,
`skipped_scan_limit`, `detail_unavailable`.

Roster rows: `fullName`, `title`, `seniority`, `headline`, `locality`, `countryCode`,
`hasWorkEmail`, `hasPersonalEmail`, `lowSignal`, `positionStartYear`, `personUpdatedAt`,
`profileUrl`. Rows of companies given by domain also name the employer, free
(`companyName`, `companyDomain`, `companyIndustry`, `companyEmployeeCount`). The
contacts tier adds `email`, `emailType`, `employerMatch`,
`workEmails`, `personalEmails`, `phone`, `phones`.

## Rules

- Prefer the decision-makers tool for "who do I talk to": it is ranked and carries the
  email on the row ($3.20 per 1,000 people plus $4.80 per 1,000 emails found).
- One run per list, not one run per domain: every tool here takes lists.
- Do not pay for `contacts` when the user only needs names and titles.
- Say which emails are work and which are personal, and how old the record is
  (`recordUpdatedAt`, `personUpdatedAt`).
- When a domain comes back `not_found` or with nobody, the company may run its record
  under another domain (`brand.com` vs `brand-group.com`); try that one before
  concluding.

<!-- actor-links:start -->
## Actor pages

- [Company Enrichment by Domain](https://apify.com/b2bsearch/domain-to-company)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [LinkedIn Company Employees Scraper](https://apify.com/b2bsearch/company-employees)
<!-- actor-links:end -->
