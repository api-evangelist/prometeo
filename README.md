# Prometeo

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Prometeo is a LatAm-founded (Uruguay) fintech infrastructure company offering a single financial API over 7,500+ banking connections across the Americas. Products span banking data access, real-time account validation, cross-border pay-in / payout / FX, account-to-account payments, Mexican CURP identity, and fiscal data (DIAN / SAT / CEP / BCU). All products authenticate with an X-API-Key header and offer a mock-data sandbox.

**Areas:** Open Banking · Payments · Fintech · Latin America · Financial Data · Account Validation · Cross-Border

## Prometeo on APIs.io

Everything profiled for Prometeo is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/prometeo/](https://apis.io/providers/prometeo/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Prometeo Fiscal API](https://apis.io/apis/prometeo/prometeo-fiscal-api/) — Government / fiscal data access - Colombia DIAN, Mexico SAT and CEP (payment receipt), and Uruguay BCU (central bank) filings and statements. Sandbox host…
- [Prometeo Account Validation API](https://apis.io/apis/prometeo/prometeo-account-validation-api/) — Real-time bank account verification / ownership checks.
- [Prometeo Banking API](https://apis.io/apis/prometeo/prometeo-banking-api/) — Bank account access, movements, transfers, credit cards, providers.
- [Prometeo Cross-Border API](https://apis.io/apis/prometeo/prometeo-cross-border-api/) — Pay-in intents, payouts over local rails, and FX exchange.
- [Prometeo Identity API](https://apis.io/apis/prometeo/prometeo-identity-api/) — Mexico CURP query and reverse query.
- [Prometeo Payment API](https://apis.io/apis/prometeo/prometeo-payment-api/) — Account-to-account (open banking initiated) payment intents.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Prometeo Webhooks](https://apis.io/asyncapis/prometeo/prometeo-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [prometeo](https://apis.io/servers/prometeo/prometeo/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Prometeo Agentic Access](https://apis.io/agentic-access/prometeo/prometeo-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [AccountsResponse](https://apis.io/schemas/prometeo/prometeo-accounts-response/)
- [LoginRequest](https://apis.io/schemas/prometeo/prometeo-login-request/)
- [LoginResponse](https://apis.io/schemas/prometeo/prometeo-login-response/)
- [MovementsResponse](https://apis.io/schemas/prometeo/prometeo-movements-response/)
- [TransferPreprocessRequest](https://apis.io/schemas/prometeo/prometeo-transfer-preprocess-request/)
- [ValidateAccountRequest](https://apis.io/schemas/prometeo/prometeo-validate-account-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Prometeo Context](https://apis.io/jsonld/prometeo/prometeo-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [Prometeo Account Validation API](https://apis.io/collections/prometeo/open-prometeo-account-validation-api/)
- [Prometeo Account Validation Banking API](https://apis.io/collections/prometeo/open-prometeo-banking-api/)
- [Prometeo Account Validation Cross-Border API](https://apis.io/collections/prometeo/open-prometeo-cross-border-api/)
- [Prometeo Account Validation Identity API](https://apis.io/collections/prometeo/open-prometeo-identity-api/)
- [Prometeo Account Validation Payment API](https://apis.io/collections/prometeo/open-prometeo-payment-api/)
- [Prometeo Account Validation API](https://apis.io/collections/prometeo/postman-prometeo-account-validation-api/)
- [Prometeo Account Validation Banking API](https://apis.io/collections/prometeo/postman-prometeo-banking-api/)
- [Prometeo Account Validation Cross-Border API](https://apis.io/collections/prometeo/postman-prometeo-cross-border-api/)
- [Prometeo Account Validation Identity API](https://apis.io/collections/prometeo/postman-prometeo-identity-api/)
- [Prometeo Account Validation Payment API](https://apis.io/collections/prometeo/postman-prometeo-payment-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Prometeo Openapi Overlay](https://apis.io/overlays/prometeo/prometeo-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Prometeo API Rules](https://apis.io/rules/prometeo/prometeo-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Prometeo Authentication](https://apis.io/security/prometeo/prometeo-authentication/)
- [Prometeo Domain Security](https://apis.io/security/prometeo/prometeo-domain-security/)
- [Prometeo Trust Center](https://apis.io/security/prometeo/prometeo-trust-center/)
- [Prometeo Vulnerability Disclosure](https://apis.io/security/prometeo/prometeo-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Prometeo Plans Pricing](https://apis.io/plans/prometeo/prometeo-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Prometeo Rate Limits](https://apis.io/rate-limits/prometeo/prometeo-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Prometeo Finops](https://apis.io/finops/prometeo/prometeo-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://prometeoapi.com/en)
- [Documentation](https://docs.prometeoapi.com)
- [Getting started](https://docs.prometeoapi.com/docs/gu%C3%ADa-r%C3%A1pida)
- [API reference](https://docs.prometeoapi.com/reference)
- [Blog](https://prometeoapi.com/en/blog)
- [Terms of service](https://prometeoapi.com/en/legal/msa)
- [Privacy policy](https://prometeoapi.com/en/legal/privacy-notice-mexico)
- [GitHub](https://github.com/prometeoapi)

## API Evangelist rating

**Kin Score 47.6** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 52.0 |
| Contract governance | 31.8 |
| Operational transparency | 26.2 |
| Developer ergonomics | 62.5 |
| Access clarity | 38.3 |

**Agent readiness 37.1** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 25.2** — Banking & Open Finance

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/prometeo/](https://apis.io/providers/prometeo/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Prometeo: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/prometeo/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
