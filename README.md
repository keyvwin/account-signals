# Account Signals for Cursor, Claude Code and Grok Bot

<img src="assets/logo.png" width="64" height="64" alt="Account Signals logo">

Account Signals gives your agent the account-based marketing signals for a list of
target accounts: new hires and job change alerts (who joined, at what level, and the
employer they came from), champion tracking (where people who left your customers work
now), lookalike companies built from your best customers and the decision makers there,
a company's email format before anyone guesses an address, and firmographics plus the
roster for any company domain. Seven b2bsearch Actors on Apify do the work through
Apify's hosted MCP server; you pay per row delivered and misses are free.

| Signal | Tool |
|---|---|
| New hires and job changes at your accounts, with the previous employer | `new-hires-finder` |
| Champion tracking: where people who left a company work now | `former-employees-finder` |
| Lookalike companies from seed domains, with the criteria matched | `lookalike-company-finder` |
| A company's work email format, from addresses on record | `company-email-format-finder` |
| Firmographics: headcount, industry, HQ, founding year, last funding round | `domain-to-company` |
| The roster, by seniority or title words; profiles and contacts on request | `company-employees` |
| Founders, C-level, VPs and directors, with the email that reaches them | `domain-to-decision-makers` |
| Any other [b2bsearch Actor](https://apify.com/b2bsearch) by id | `call-actor` |

Seven skills teach the agent the method: pick the tool, state the cost before the run,
read the free status rows, set up weekly checks. See [skills/](skills/).

<!-- recipes:start -->
## Commands and ready-made tasks

Type `/` in Cursor or Claude Code (Claude Code shows them with the plugin prefix, such as
`/account-signals:new-hires`). Each command runs the free count or preview first, says the
most the run can cost, waits for your yes and then runs with a spend cap.

| Command | What it does |
|---|---|
| `/new-hires` | Find new senior hires at your target accounts by company domain, with the start month, new title and the company and title they came from: a job change signal for outbound. |
| `/champion-moves` | Find your champions who moved. |
| `/decision-makers` | Find the decision makers at a list of companies by website domain, ranked per company (founder and CEO first, or the leaders of one function such as marketing, engineering or sales), with an email that reaches them today where one is on record. |

The `ready-made-tasks` skill holds 4 tested inputs, each a public Apify task page:

- [21. New senior hires at your target accounts](https://apify.com/b2bsearch/new-hires-finder/examples/new-hires-at-target-accounts)
- [22. Former employees and where they are now](https://apify.com/b2bsearch/former-employees-finder/examples/former-employees-of-a-company)
- [26. Companies like your best customers](https://apify.com/b2bsearch/lookalike-company-finder/examples/companies-similar-to-your-best-customers)
- [29. Where do your customer contacts work now](https://apify.com/b2bsearch/profile-lookup/examples/where-do-my-contacts-work-now)

Generated from [recipes/tasks.json](https://github.com/b2bsearch/b2bsearch-plugin/blob/main/recipes/tasks.json).
<!-- recipes:end -->

## Install

### Cursor

Import this repository as a team marketplace (**Dashboard → Plugins & MCPs → Add
Marketplace → Import from Repo**), or copy the folder to `~/.cursor/plugins/local/account-signals` and
reload the window. Connect the `account-signals` MCP server when Cursor asks; the
browser opens the Apify sign-in.

### Claude Code

```bash
claude plugin marketplace add b2bsearch/account-signals
claude plugin install account-signals@account-signals
```

Run `/mcp` to sign in to the `account-signals` server.

### Grok Bot

Connect the official Apify plugin (**Settings → Plugins → Apify → Add**) and sign in
with Apify. Then ask for the Actors by id, for example "run b2bsearch/new-hires-finder
on stripe.com for the last 6 months".

### Any MCP client

Apify's hosted MCP server with the account-signals tools pre-selected:

```
https://mcp.apify.com/?tools=call-actor,fetch-actor-details,b2bsearch/new-hires-finder,b2bsearch/former-employees-finder,b2bsearch/lookalike-company-finder,b2bsearch/company-email-format-finder,b2bsearch/domain-to-company,b2bsearch/company-employees,b2bsearch/domain-to-decision-makers&client=account-signals
```

Streamable HTTP, OAuth 2.1 with dynamic client registration; an `Authorization:
Bearer <apify token>` header works where OAuth is not available.

## Try it

- "Who joined our 40 target accounts in the last 3 months at director level or above,
  and where did they come from?"
- "Which new hires at these prospects came from one of our customers?" (paste both
  lists)
- "How many former employees of acme.com are on record?" (free)
- "Where do people who left our top 10 customers since 2024 work now? VPs and directors
  only."
- "Find 25 companies like linear.app, then the founders and VPs of Sales at each."
- "What email format do n26.com, klarna.com and linear.app use?"
- "Research stripe.com before my call: company card, then its marketing leadership."
- "Every Monday, tell me which new VPs started at my account list."

## Pricing and the Free plan

Per row delivered, Free-plan prices on the Apify Store on 2026-10-30:

| Tool | Price | Free |
|---|---|---|
| `new-hires-finder` | $3.20 per 1,000 new hires | companies with nobody new |
| `former-employees-finder` | $0.10 per page of up to 50 people per company (about $2 per 1,000) | the count preview, empty results |
| `lookalike-company-finder` | $1.50 per 1,000 lookalikes | the seed, duplicates, unresolved seeds |
| `company-email-format-finder` | $0.02 per domain with a confirmed pattern | weak and unknown domains |
| `domain-to-company` | $5.50 per 1,000 companies found | unresolved and ambiguous domains |
| `company-employees` | $1.50 roster, $3.20 profile, $8 with contacts, per 1,000 ($2.25, $6, $9 from 8 Nov 2026) | unresolved domains, skipped rows |
| `domain-to-decision-makers` | $3.20 per 1,000 people, email included | domains with nobody found |

Each run also has an Actor start fee of $0.0002. The tool description's price applies
if it differs. On the Free Apify plan each Actor gives an account 500 rows a month
(found rows and misses alike) and up to 100 rows per run; counts and previews stay free;
any paid Apify plan lifts the limits.

## Data and use

Rows come from a database of professional profile and company records; rows about
people carry the date the person's record was last updated. For B2B research and outbound only: not
for recruiting, consumer lists or looking up private individuals, and the skills say so
to the agent. Apify terms and privacy apply to the account you connect:
[General terms](https://docs.apify.com/legal/general-terms-and-conditions) ·
[Privacy policy](https://docs.apify.com/legal/privacy-policy).

## Disclosure

Maintained by the author of the b2bsearch Actors on Apify; no referral parameters.

## More b2bsearch plugins

Same data and the same Apify account, split by job:

- [Full ICP Search](https://github.com/b2bsearch/full-icp-search): size an ideal customer profile for free, then people, leads, decision makers, companies and job postings
- [Contact Finder](https://github.com/b2bsearch/contact-finder): emails and phone numbers for people you already have, reverse email lookup, bulk enrichment
- [B2B Leads Finder](https://github.com/b2bsearch/b2b-leads-finder): lead lists with emails and phones, saved-search import, weekly top-ups
- [Hiring Signals](https://github.com/b2bsearch/hiring-signals): who is hiring for a role, postings that mention a technology, decision makers at hiring companies

All of them install from one Claude Code marketplace: `claude plugin marketplace add b2bsearch/b2bsearch-plugin`.

## License

MIT, see [LICENSE](LICENSE). Issues and requests: the GitHub issue tracker of this
repository.
