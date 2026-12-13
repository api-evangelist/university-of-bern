# University of Bern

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

The University of Bern (Universität Bern), founded in 1834, is a comprehensive public research university in the Swiss capital with around 16,000 students across eight faculties. It is a federation of buyers rather than an API producer: it operates no developer portal, publishes no OpenAPI, AsyncAPI, JSON Schema, apis.json, llms.txt or agent card on any host it controls, and offers no self-service API onboarding of any kind. What it does operate is protocol- and identity-shaped. Two OAI-PMH 2.0 harvesting endpoints run on its own hosts — BORIS Portal, the institutional repository and CRIS on DSpace, and BOP Serials, the Bern Open Publishing OJS platform — and both answered verb=Identify live. The University Library publishes an Upptime status page whose per-service JSON is the only genuinely open, machine-readable HTTP API in this profile. The university runs its own Shibboleth Identity Provider inside the SWITCHaai federation (entityID https://aai-idp.unibe.ch/idp/shibboleth, scope unibe.ch, 52 service providers), and it is a direct DataCite member (symbol UNIBE) with five registered repositories. Everything transactional is closed: BORIS Portal's DSpace REST API is not merely authenticated but deliberately suspended for the public — the whole host answers every anonymous request with a "Temporary Access Restriction" page citing automated-traffic volume and allowing only the University of Bern network, the Inselspital network and university VPN — and the OJS REST API returns api.403.unauthorized. Library discovery runs on a vendor platform under a Bern-specific tenant view (swisscovery / Ex Libris Primo VE), and the course system KSL sits behind SWITCH AAI. The library's much-linked "APIs" page is a curated guide to OTHER organizations' APIs (OpenAlex, Crossref, Scopus, Elsevier, IEEE), not to anything Bern operates.

**Areas:** University · Higher Education · Education · Switzerland · Public Research University · Research · Open Science · Open Access · Institutional Repository · Library · OAI-PMH · Identity Federation

## University of Bern on APIs.io

Everything profiled for University of Bern is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/university-of-bern/](https://apis.io/providers/university-of-bern/)** — or go straight to one of the APIs or properties below.

### APIs (26)

- [BORIS Portal OAI-PMH Endpoint](https://apis.io/apis/university-of-bern/boris-oai/) — OAI-PMH 2.0 metadata-harvesting endpoint for BORIS Portal, the University of Bern's institutional repository and current research information system. Runs…
- [BORIS Portal DSpace REST API (public access suspended)](https://apis.io/apis/university-of-bern/boris-rest/) — BORIS Portal runs DSpace with the DSpace-CRIS extension and, by design, exposes a HAL/JSON REST API at /server/api covering communities, collections, items,…
- [Bern Open Publishing (BOP Serials) OAI-PMH Endpoint](https://apis.io/apis/university-of-bern/bop-oai/) — OAI-PMH 2.0 endpoint for Bern Open Publishing, the University Library's diamond open-access journal platform, self-hosted on bop.unibe.ch on Open Journal…
- [Bern Open Publishing OJS REST API (token required)](https://apis.io/apis/university-of-bern/bop-rest/) — The Open Journal Systems REST API v1 on the University Library's Bern Open Publishing platform. Present and responding, but closed: an anonymous GET of…
- [University Library Public Services Status API](https://apis.io/apis/university-of-bern/ub-services-status/) — The University Library of Bern runs an Upptime uptime monitor over the 15 public applications it operates, publishing a live status site plus per-service…
- [University Library IIIF Image Server](https://apis.io/apis/university-of-bern/ub-iiif/) — A IIIF server operated by the University Library of Bern at iiif.ub.unibe.ch, serving images for its digitized collections (Collection Ryhiner, DigiBern,…
- [SWITCHaai Identity Federation — University of Bern IdP](https://apis.io/apis/university-of-bern/switchaai-idp/) — The University of Bern operates its own SAML 2.0 / Shibboleth Identity Provider, published as machine-readable metadata in the SWITCHaai federation…
- [DataCite Membership — University of Bern (UNIBE)](https://apis.io/apis/university-of-bern/datacite-member/) — The University of Bern is a DataCite direct member, registering DOIs for its research outputs. Verified 2026-09-01 at…
- [ROR Registry Record — University of Bern](https://apis.io/apis/university-of-bern/ror-record/) — The University of Bern's Research Organization Registry identifier, https://ror.org/02k7v4d05, verified live 2026-09-01. Domain unibe.ch, established 1834,…
- [swisscovery — University Library of Bern tenant view](https://apis.io/apis/university-of-bern/swisscovery-tenant/) — Library discovery for the University of Bern runs on swisscovery, the Swiss Library Service Platform's shared Ex Libris Alma / Primo VE installation. Bern…
- [University of Bern Activities API](https://apis.io/apis/university-of-bern/university-of-bern-activities-api/) — Activities
- [University of Bern Client Prefixes API](https://apis.io/apis/university-of-bern/university-of-bern-client-prefixes-api/) — Client Prefixes
- [University of Bern Clients API](https://apis.io/apis/university-of-bern/university-of-bern-clients-api/) — Clients
- [University of Bern Credentials API](https://apis.io/apis/university-of-bern/university-of-bern-credentials-api/) — The credentials API from University of Bern, for credentials.
- [University of Bern Doi API](https://apis.io/apis/university-of-bern/university-of-bern-doi-api/) — The Doi API from University of Bern, for doi.
- [University of Bern Dois API](https://apis.io/apis/university-of-bern/university-of-bern-dois-api/) — DOIs
- [University of Bern Events API](https://apis.io/apis/university-of-bern/university-of-bern-events-api/) — Events
- [University of Bern Heartbeat API](https://apis.io/apis/university-of-bern/university-of-bern-heartbeat-api/) — Heartbeat
- [University of Bern Media API](https://apis.io/apis/university-of-bern/university-of-bern-media-api/) — The Media API from University of Bern, for media.
- [University of Bern Metadata API](https://apis.io/apis/university-of-bern/university-of-bern-metadata-api/) — The Metadata API from University of Bern, for metadata.
- [University of Bern Prefixes API](https://apis.io/apis/university-of-bern/university-of-bern-prefixes-api/) — Prefixes
- [University of Bern Provider Prefixes API](https://apis.io/apis/university-of-bern/university-of-bern-provider-prefixes-api/) — Provider Prefixes
- [University of Bern Providers API](https://apis.io/apis/university-of-bern/university-of-bern-providers-api/) — Providers
- [University of Bern Reports API](https://apis.io/apis/university-of-bern/university-of-bern-reports-api/) — Reports
- [University of Bern Repositories API](https://apis.io/apis/university-of-bern/university-of-bern-repositories-api/) — The repositories API from University of Bern, for repositories.
- [University of Bern Usage Tracker API](https://apis.io/apis/university-of-bern/university-of-bern-usage-tracker-api/) — Usage Tracker Metric API

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [University of Bern Agentic Access](https://apis.io/agentic-access/university-of-bern/university-of-bern-agentic-access/)

#### JSON Schema (21)

The data models the API reads and writes.

- [Activity](https://apis.io/schemas/university-of-bern/university-of-bern-activity/)
- [ApiKey](https://apis.io/schemas/university-of-bern/university-of-bern-api-key/)
- [ApiKeyCreated](https://apis.io/schemas/university-of-bern/university-of-bern-api-key-created/)
- [certificate](https://apis.io/schemas/university-of-bern/university-of-bern-certificate/)
- [Client](https://apis.io/schemas/university-of-bern/university-of-bern-client/)
- [ClientPrefix](https://apis.io/schemas/university-of-bern/university-of-bern-client-prefix/)
- [client-type](https://apis.io/schemas/university-of-bern/university-of-bern-client-type/)
- [DoiDetailItem](https://apis.io/schemas/university-of-bern/university-of-bern-doi-detail-item/)
- [DoiListItem](https://apis.io/schemas/university-of-bern/university-of-bern-doi-list-item/)
- [Event](https://apis.io/schemas/university-of-bern/university-of-bern-event/)
- [Links](https://apis.io/schemas/university-of-bern/university-of-bern-links/)
- [MetaArray](https://apis.io/schemas/university-of-bern/university-of-bern-meta-array/)
- [MetaCore](https://apis.io/schemas/university-of-bern/university-of-bern-meta-core/)
- [Prefix](https://apis.io/schemas/university-of-bern/university-of-bern-prefix/)
- [Provider](https://apis.io/schemas/university-of-bern/university-of-bern-provider/)
- [ProviderPrefix](https://apis.io/schemas/university-of-bern/university-of-bern-provider-prefix/)
- [Report](https://apis.io/schemas/university-of-bern/university-of-bern-report/)
- [RepositoryResponse](https://apis.io/schemas/university-of-bern/university-of-bern-repository-response/)
- [repositoryType](https://apis.io/schemas/university-of-bern/university-of-bern-repository-type/)
- [subject](https://apis.io/schemas/university-of-bern/university-of-bern-subject/)
- [TotalsObject](https://apis.io/schemas/university-of-bern/university-of-bern-totals-object/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [University Of Bern Context](https://apis.io/jsonld/university-of-bern/university-of-bern-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [University of Bern API Rules](https://apis.io/rules/university-of-bern/university-of-bern-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [University of Bern Authentication](https://apis.io/security/university-of-bern/university-of-bern-authentication/)
- [University of Bern Domain Security](https://apis.io/security/university-of-bern/university-of-bern-domain-security/)
- [University of Bern Vulnerability Disclosure](https://apis.io/security/university-of-bern/university-of-bern-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [University of Bern Plans Pricing](https://apis.io/plans/university-of-bern/university-of-bern-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [University of Bern Rate Limits](https://apis.io/rate-limits/university-of-bern/university-of-bern-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [University of Bern Finops](https://apis.io/finops/university-of-bern/university-of-bern-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.unibe.ch/index_eng.html)
- [Documentation](https://www.ub.unibe.ch/services/digital_scholarship/apis/index_eng.html)
- [Support](https://www.ub.unibe.ch/about_us/contacts/index_eng.html)
- [Blog](https://www.unibe.ch/news/index_eng.html)
- [Terms of service](https://www.unibe.ch/legal_notice/index_eng.html)
- [GitHub](https://github.com/id-unibe-ch)

## API Evangelist rating

**Kin Score 24.2** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 62.5 |
| Contract quality | 16.8 |
| Contract governance | 18.2 |
| Operational transparency | 19.0 |
| Developer ergonomics | 16.7 |
| Access clarity | 21.3 |

**Agent readiness 0.6** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 28.4** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/university-of-bern/](https://apis.io/providers/university-of-bern/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for University of Bern: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/university-of-bern/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
