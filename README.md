# Depot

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

Depot is a fast container-image build and remote cache service. It runs Docker builds and GitHub Actions jobs on managed, single-tenant cloud compute with persistent BuildKit cache, and exposes Depot Cache as a remote cache backend for tools like Bazel, Go, Turborepo, Gradle, and sccache. Depot is programmable through a public API at api.depot.dev built on Connect (multiprotocol gRPC, gRPC-Web, and HTTP/JSON) for managing projects, tokens, and builds, plus the depot CLI.

**Areas:** Container Builds · Docker · Build Kit · Remote Cache · CI/CD · GitHub Actions · Developer Tools

## Depot on APIs.io

Everything profiled for Depot is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/depot-dev/](https://apis.io/providers/depot-dev/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Depot GitHub Actions Runners](https://apis.io/apis/depot-dev/depot-dev-github-actions-runners/) — Managed, single-tenant GitHub Actions runners selected via runner labels (e.g. depot-ubuntu-24.04, depot-ubuntu-24.04-arm) across Intel, Arm/Graviton4,…
- [Depot Cache](https://apis.io/apis/depot-dev/depot-dev-cache/) — Depot Cache is a remote build cache backend that plugs into tools supporting remote caching (GitHub Actions, Bazel, Go, Turborepo, Gradle, Pants, sccache).…
- [Depot BuildKitService API](https://apis.io/apis/depot-dev/depot-dev-buildkitservice-api/) — Acquire a low-level BuildKit machine connection (depot.buildkit.v1.BuildKitService).
- [Depot BuildService API](https://apis.io/apis/depot-dev/depot-dev-buildservice-api/) — Register, finish, get, and list builds (depot.build.v1.BuildService).
- [Depot ProjectService API](https://apis.io/apis/depot-dev/depot-dev-projectservice-api/) — Manage Depot projects and project tokens (depot.core.v1.ProjectService).
- [Depot CI API](https://apis.io/apis/depot-dev/depot-dev-ci-api/) — CI API providing run execution and management for Depot CI.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Depot Agentic Access](https://apis.io/agentic-access/depot-dev/depot-dev-agentic-access/)

#### JSON Schema (14)

The data models the API reads and writes.

- [Build](https://apis.io/schemas/depot-dev/depot-dev-build/)
- [CreateBuildRequest](https://apis.io/schemas/depot-dev/depot-dev-create-build-request/)
- [CreateBuildResponse](https://apis.io/schemas/depot-dev/depot-dev-create-build-response/)
- [CreateProjectRequest](https://apis.io/schemas/depot-dev/depot-dev-create-project-request/)
- [CreateProjectTokenRequest](https://apis.io/schemas/depot-dev/depot-dev-create-project-token-request/)
- [CreateProjectTokenResponse](https://apis.io/schemas/depot-dev/depot-dev-create-project-token-response/)
- [DeleteProjectTokenRequest](https://apis.io/schemas/depot-dev/depot-dev-delete-project-token-request/)
- [FinishBuildRequest](https://apis.io/schemas/depot-dev/depot-dev-finish-build-request/)
- [GetEndpointRequest](https://apis.io/schemas/depot-dev/depot-dev-get-endpoint-request/)
- [GetEndpointResponse](https://apis.io/schemas/depot-dev/depot-dev-get-endpoint-response/)
- [ListBuildsResponse](https://apis.io/schemas/depot-dev/depot-dev-list-builds-response/)
- [ListProjectTokensResponse](https://apis.io/schemas/depot-dev/depot-dev-list-project-tokens-response/)
- [ProjectIdRequest](https://apis.io/schemas/depot-dev/depot-dev-project-id-request/)
- [UpdateProjectRequest](https://apis.io/schemas/depot-dev/depot-dev-update-project-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Depot Dev Context](https://apis.io/jsonld/depot-dev/depot-dev-context/)

#### Collections (4)

Postman and Open Collection request collections.

- [Depot API](https://apis.io/collections/depot-dev/open-depot-dev/)
- [Depot BuildKitService API](https://apis.io/collections/depot-dev/open-depot-dev-buildkitservice-api/)
- [Depot BuildKitService BuildService API](https://apis.io/collections/depot-dev/open-depot-dev-buildservice-api/)
- [Depot BuildKitService ProjectService API](https://apis.io/collections/depot-dev/open-depot-dev-projectservice-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Depot API Rules](https://apis.io/rules/depot-dev/depot-dev-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Depot Authentication](https://apis.io/security/depot-dev/depot-dev-authentication/)
- [Depot Domain Security](https://apis.io/security/depot-dev/depot-dev-domain-security/)
- [Depot Vulnerability Disclosure](https://apis.io/security/depot-dev/depot-dev-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Depot Plans Pricing](https://apis.io/plans/depot-dev/depot-dev-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Depot Rate Limits](https://apis.io/rate-limits/depot-dev/depot-dev-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Depot Finops](https://apis.io/finops/depot-dev/depot-dev-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://depot.dev/)
- [Documentation](https://depot.dev/docs)
- [Getting started](https://depot.dev/docs/ci/quickstart)
- [Pricing](https://depot.dev/pricing)
- [Sign up](https://depot.dev/sign-up)
- [Support](https://depot.dev/help)
- [Changelog](https://depot.dev/changelog)
- [Blog](https://depot.dev/rss.xml)
- [Security](https://depot.dev/security)
- [Terms of service](https://depot.dev/terms-of-service)
- [Privacy policy](https://depot.dev/privacy-policy)
- [GitHub](https://github.com/depot)
- [Status](https://status.depot.dev)

## API Evangelist rating

**Kin Score 29.7** — thin · rubric 0.43.0 · scored 2026-12-26

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 48.9 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 37.7 |
| Access clarity | 6.4 |

**Agent readiness 25.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | verified |
| Well Known Catalog | — |
| Consent Identity | signal |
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
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |

**Regulatory alignment 7.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/depot-dev/](https://apis.io/providers/depot-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Depot: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/depot-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
