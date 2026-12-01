# Nexus AI Shop: a production storefront for AI smart glasses

## Executive summary

- **Purpose:** a live e-commerce storefront selling two AI smart-glasses products, Cyan and Da Echo, through hosted Stripe Checkout with automatic sales tax.
- **Status:** Live in production since November 2026. Last verified: 2026-12-01 (read-only checks).
- **Stack:** Next.js 16 · React 19 · TypeScript · PostgreSQL (Neon) · Stripe Checkout + Tax · Resend · Vercel · GitHub Actions.
- **Verified accomplishments:**
  - Relaunched as a two-product shop on its own domain in November 2026.
  - 1,305 automated tests passed (1 skipped) at the launched commit, including real-Postgres integration tests in CI.
  - Owner live test purchases of both products passed tax, receipt, merchant-email and webhook checks.
  - A production database snapshot was restored into an isolated branch and matched on record counts and checksums; the launch-night checkout incident was resolved in about 20 minutes with no order or payment affected.
- **My responsibilities:** requirements, architecture and release decisions, security policy, credentials, live testing and production approval.
- **Method:** human-directed, AI-assisted software engineering. AI coding agents did most of the implementation and separate AI review agents reviewed it; I directed, validated and approved the work.

```mermaid
flowchart LR
  S[Shopper] --> SF[Storefront]
  SF --> PP[Hosted checkout + tax]
  PP -->|signed event| WH[Webhook handler]
  WH --> DB[(Orders database)]
  DB --> OP[Operator admin]
  OP --> SUP[Supplier handoff]
```

## 1. Overview

The Nexus AI Shop is a live e-commerce storefront at aishop.nexusdynamics.vip offering two AI smart-glasses products, Cyan and Da Echo, through hosted Stripe Checkout with automatic sales tax. It began as a single-product site for Cyan and was relaunched in November 2026 as a multi-product shop on its own domain.

Status: Live in production since November 2026. Last verified: 2026-12-01 (read-only checks).

## 2. Business problem and objectives

The business needed a storefront that could accept card payments for physical products, with safeguards against lost or duplicated payment, tax and order records. The order flow also had to hand off cleanly to a dropship supplier.

Objectives:

- **Correct money handling.** Payments, tax, refunds and disputes are recorded from signed payment-provider events, and the supplier handoff is blocked when an order has been refunded or disputed.
- **Room to grow beyond one product.** Add a second product, and later others, without rebuilding checkout.
- **A simple operator workflow.** One person must be able to review orders, hand them to the supplier, mark them shipped and issue refunds.
- **Controlled releases.** Since November 2026, releases go through a private staging environment and an owner's explicit approval before production (emergency fixes excepted, with owner approval).

## 3. My role

I set the requirements, made the architecture and release decisions, set the acceptance criteria and security policies, and approved production releases. I also handled the business integrations and all credentials. I ran the launch's production database migrations myself from my own terminal, made the live test purchases with my own card, and encrypted and verified the off-device backup with a passphrase I kept to myself.

Claude Code wrote most of the implementation; OpenAI Codex led development from October to mid-November 2026. The written release procedure requires my separate, explicit approval for each production step an agent takes.

## 4. Technology stack

| Layer | Technology | Status |
|---|---|---|
| Framework | Next.js 16 (App Router, Turbopack build), React 19, TypeScript 5 | Live |
| Monorepo | Turborepo with a shared commerce package | Live |
| Database | PostgreSQL on Neon, `pg` driver, hand-written SQL migrations | Live |
| Payments | Stripe Checkout (hosted), Stripe Tax, signed webhooks | Live |
| Email | Resend, with a durable outbox table and retry tooling | Live |
| Analytics | Google Ads conversion tag, Meta Pixel (production hostnames only) | Live |
| Testing | Vitest, real-Postgres integration tests | Live (CI) |
| CI | GitHub Actions: typecheck, lint, build, tests, dependency audit gate | Live (CI) |
| Hosting | Vercel (production + private staging) | Live |
| Multi-item cart | Order-items and shipments model, cart UI | In development (not live) |

## 5. Architecture

### System overview

```mermaid
flowchart LR
  B[Shopper's browser] --> SF[Storefront<br/>Next.js on Vercel]
  SF -->|create session| PP[Payment provider<br/>hosted checkout + tax]
  B -->|pays| PP
  PP -->|signed webhook| WH[Webhook handler]
  WH --> DB[(PostgreSQL<br/>orders, events, ledger)]
  WH --> OB[Email outbox]
  OB --> EM[Email service]
  OP[Operator admin] --> DB
  OP -->|supplier handoff| SUP[Dropship supplier]
  SF -.->|live hosts only| AN[Ad conversion tags]
```

### Checkout to fulfillment

```mermaid
sequenceDiagram
  participant S as Shopper
  participant App as Storefront
  participant Pay as Payment provider
  participant W as Webhook handler
  participant DB as Database
  participant Op as Operator
  S->>App: Choose product and finish
  App->>Pay: Create hosted checkout session (server-side price)
  S->>Pay: Pay (tax calculated)
  Pay->>W: Signed event
  W->>W: Verify signature, API version, de-duplicate
  W->>W: Reject if tax status not complete
  W->>DB: Create order, record payment
  W->>DB: Queue receipt + merchant emails
  Op->>DB: Review order
  Op->>Op: Supplier handoff (blocked if refund/dispute)
  Op->>DB: Mark shipped, send shipment email
```

## 6. Key engineering decisions

**The webhook, not the browser, is the source of truth.**
- *Why:* a redirect back to the site can be lost or tampered with, while a provider event carries a signature the server verifies before acting on it. Refunds issued from the admin are also confirmed by the webhook before the order changes state.
- *Trade-off:* order state appears a moment after payment, and the webhook path needs heavy testing.

**Exact API-version allow-list for webhooks.**
- *Why:* silently accepting a payload shape the code was not written for is a common source of payment bugs. Two versions are accepted during a planned migration window.
- *Trade-off:* every provider version upgrade needs a deliberate, planned migration.

**A payment-safety ledger gates fulfillment.**
- *Why:* the supplier handoff is blocked for orders that have been refunded or disputed.
- *Trade-off:* one more table and state machine to maintain.

**New products ship behind a server-side launch flag.**
- *Why:* Da Echo's checkout was built and tested in production code while still closed, then opened by a separate owner approval.
- *Trade-off:* flag state is one more thing to verify at release.

**A least-privilege production database role.**
- *Why:* the running app's role has no delete permission on application data tables, which limits what a buggy or compromised request can do.
- *Trade-off:* grants have to be kept in step with new code. This caused the launch incident described below.

**One risky change per release, with the rollback decided in advance.**
- *Why:* when something breaks, it is clear which change did it and what to undo.
- *Trade-off:* slower, more numerous releases.

## 7. Challenges and how they were resolved

**Launch incident: missing database permissions.** Right after the November launch, live checkout failed. A new readiness check needed database privileges the least-privilege role did not have. It was fixed with two owner-approved permission grants within about 20 minutes, and no order or payment was affected. The underlying cause was permission drift between environments. Planned follow-ups are a narrower readiness check and permissions managed by migrations.

**Domain move before DNS was ready.** During the domain move, the domain was switched before DNS was ready. The change was reverted with Vercel's Instant Rollback, and no requests reached the bad deployment. I added the DNS record myself.

**Deployments landing as "staged".** Pushes to the main branch sometimes produced a staged deployment that had to be promoted by hand. This happened three times. The lesson was recorded: after each push, confirm that production is actually serving the new build.

**A tracking bug found in live verification.** The Meta Pixel missed page views on client-side navigation. A live check caught it, and it was fixed the same day.

## 8. Security and privacy

- **Payments:** webhook signature verification, an exact API-version allow-list, event de-duplication, and server-side price and product validation.
- **Abuse controls:** distributed rate limiting on checkout and admin sign-in, using salted identifiers.
- **CSRF:** cross-origin Server Action requests were tested against a running server and rejected. A regression test guards the configuration.
- **Headers:** baseline security headers, including frame denial.
- **Dependencies:** a CI gate fails the build on high-severity advisories in runtime dependencies. Framework upgrades closed published critical and high advisories promptly.
- **Least privilege:** the production database role has no delete permission on application data tables.
- **Staging isolation:** outgoing email from staging is restricted to an allow-listed test address, and sending is refused if that check does not pass (fail closed).
- **Analytics privacy:** ad tags load only on the live production hostnames. Advertising integrations exclude customer contact and payment-card details, send only order value, currency and a de-duplication ID with each purchase, and remove checkout query parameters from reported page addresses.
- **Secret handling for AI agents:** a written policy that forbids agents from outputting secret values, backed by command deny rules and a pre-execution hook. Settings are checked as present or missing only, and secrets are compared by truncated one-way fingerprint.
- **Reviews:** the review record includes eight numbered review packages (#005–#012) and at least five per-feature review rounds. Where a record names its reviewer, it is an independent AI review agent, not a human audit firm.

## 9. Testing and quality assurance

| Date | Measure | Label |
|---|---|---|
| 2026-11-15 | Launched commit: **1,305 automated tests passed (1 skipped)** | LIVE (launched build) |
| 2026-11-15 | Staging end-to-end run on the pre-launch candidate: 24 pass, 0 fail, 1 not verified | STAGING (pre-launch candidate) |
| 2026-11-18 | Owner live test purchases of both products: tax, receipts, merchant email and webhook all passed | LIVE |

The test suite grew from 115 tests in August 2026 to the launch figure above. CI runs real-Postgres integration tests against a Postgres 16 service container, alongside typecheck, lint, build and the dependency audit gate. These counts come from release and test records made at the time.

## 10. Deployment and infrastructure

Hosting is Vercel (production plus private staging), linked to GitHub. Since November 2026, staging has been a separate hosting project with its own database project, the payment provider's sandbox, and the email allow-list.

```mermaid
flowchart LR
  L[Local branch<br/>agent implementation] --> R[AI review agents]
  R --> CI[CI: typecheck, lint, build,<br/>tests with Postgres, audit gate]
  CI --> ST[Private staging, since Nov 2026<br/>sandbox payments, email allow-list]
  ST --> A{Owner approval}
  A -->|approved| P[Production]
  A -->|changes| L
  P -.->|pre-decided rollback| RB[Instant Rollback]
```

The release flow above has applied since private staging was introduced in November 2026. The written release procedure uses expand / switch / contract steps for schema changes, with a rollback decided in advance for each step. Before launch, a production database snapshot was restored into an isolated branch, and record counts and checksums matched. The release source bundle was encrypted, stored off-device, then downloaded, decrypted and integrity-checked.

## 11. Verified results

- Live in production on its own domain since November 2026, offering two products.
- 1,305 automated tests passed (1 skipped) at the launched commit.
- Owner live test purchases of both products passed tax, receipts, merchant email and webhook checks.
- Database recovery validated: the restored production snapshot matched on record counts and checksums.
- The launch incident was resolved in about 20 minutes with no order or payment affected.

## 12. Current status

- **Live:** the two-product storefront, Stripe Checkout with tax, signed webhooks, transactional email, operator admin (orders, refunds, shipping), supplier handoff workflow, and ad conversion tracking on production hostnames.
- **Last verified: 2026-12-01 (read-only checks)** of the production release and public pages. Checkout, webhooks and email were last verified end to end by owner test purchases in November 2026.
- **In development, not live:** a multi-item cart and further product lines.
- **Planned:** migration of the webhook endpoint to the newer payment API version.

## 13. What's next

- Make permission grants migration-managed and narrow the readiness check.
- Expand operational monitoring and recovery drills.
- Complete the webhook API-version migration.
- Ongoing security hardening.
- Finish and release the multi-item cart.
