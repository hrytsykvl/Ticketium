# Ticketium — Security Model & Threat Analysis

This document defines the **security model** for **Ticketium**: the system-wide data flows
and trust boundaries, a **STRIDE** threat model across Ticketium's three primary workflows,
and a **minimal mitigation plan** prioritizing the 12 highest-risk threats.

It builds directly on the [Software Requirements Specification](./SRS.md),
[Architecture](./ARCHITECTURE.md), [Error Handling Design](./ERROR_HANDLING.md),
[OpenAPI Specification](./openapi.yaml), and [Concurrency Patterns](./CONCURRENCY_PATTERNS.md).

> **Scope note:** Ticketium is currently at the specification and architecture phase (no
> production source code is deployed yet). Risk scores represent **inherent (pre-mitigation)
> risk** of each attack scenario, alongside the expected **residual risk** once the planned
> controls are implemented. The *Design Coverage* column tracks what is already specified in
> existing design documents versus what must be added during implementation.

## Table of Contents

- [1. Methodology, Risk Scale & Assets](#1-methodology-risk-scale--assets)
  - [1.1 Threat Identification (STRIDE + OWASP API Top 10)](#11-threat-identification-stride--owasp-api-top-10)
  - [1.2 Risk Scoring Matrix](#12-risk-scoring-matrix)
  - [1.3 Protected Assets & Security Objectives](#13-protected-assets--security-objectives)
- [2. System-Level Data Flow & Trust Boundaries](#2-system-level-data-flow--trust-boundaries)
- [3. Workflow Threat Models](#3-workflow-threat-models)
  - [3.1 WF-1: Authentication, JWT Sessions & Access Control](#31-wf-1-authentication-jwt-sessions--access-control)
  - [3.2 WF-2: Seat Reservation, Checkout Saga & Real-Time Drops](#32-wf-2-seat-reservation-checkout-saga--real-time-drops)
  - [3.3 WF-3: Organizer Event Lifecycle & Mass-Refund Cancellation](#33-wf-3-organizer-event-lifecycle--mass-refund-cancellation)
- [4. Minimal Mitigation Plan (Top 12 Critical & High Threats)](#4-minimal-mitigation-plan-top-12-critical--high-threats)
- [5. Coverage & Traceability](#5-coverage--traceability)
- [6. Security Verification Checklist](#6-security-verification-checklist)

---

## 1. Methodology, Risk Scale & Assets

### 1.1 Threat Identification (STRIDE + OWASP API Top 10)

Threats are elicited systematically by walking each data flow across trust boundaries using
**STRIDE**:

| Letter | Category | Security Property Violated |
|--------|----------|----------------------------|
| **S** | **Spoofing** | Authentication (impersonating another user, service, or sender) |
| **T** | **Tampering** | Integrity (modifying requests, prices, seat locks, database rows, or rendered output) |
| **R** | **Repudiation** | Non-repudiation (denying a sign-in, purchase, or cancellation without audit proof) |
| **I** | **Information Disclosure** | Confidentiality (exposing PII, other buyers' holds/tickets, payment tokens, or secrets) |
| **D** | **Denial of Service** | Availability (starving real buyers via bots, DDoS, WebSocket floods, or tripped breakers) |
| **E** | **Elevation of Privilege** | Authorization (acting as an `Organizer` or `Admin`, or mutating another organizer's event) |

Because Ticketium exposes a JWT-secured REST API and WebSocket hub, each threat is also
cross-referenced to the relevant category in the
[OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
(e.g., `API1` Broken Object-Level Authorization, `API2` Broken Authentication,
`API6` Unrestricted Access to Sensitive Business Flows).

### 1.2 Risk Scoring Matrix

Each threat is rated using a **4 × 4 qualitative scale**: **Risk = Likelihood × Impact**
(range **1–16**).

| Score | Likelihood (`L`) | Impact (`I`) |
|------:|------------------|--------------|
| **1** | **Rare** — requires internal network access, insider privilege, or chaining multiple defects | **Minor** — localized UX friction; no data, inventory, or financial loss |
| **2** | **Possible** — requires stolen credentials, narrow race timing, or specific preconditions | **Moderate** — degraded single feature, temporary unavailability, or missing audit trail |
| **3** | **Likely** — achievable by any authenticated user or low-skill automated script | **High** — unauthorized access to private user records, event tampering, or financial/inventory distortion |
| **4** | **Very Likely** — trivial, unauthenticated, or routinely exploited during high-demand ticket drops | **Critical** — system-wide compromise, mass double-selling, PCI DSS / GDPR breach, or mass unauthorized charges/refunds |

Priority tiers used for mitigation ranking:

- **Critical (12–16):** Must be mitigated before launch; blocks production release.
- **High (8–9):** Required for MVP or pre-drop hardening; included in the minimal mitigation plan.
- **Medium (4–6):** Addressed through standard engineering hygiene and defense-in-depth.
- **Low (1–3):** Accepted or monitored with baseline logging.

When two threats share the same risk score, higher **Impact** takes priority over higher
Likelihood.

### 1.3 Protected Assets & Security Objectives

| Asset ID | Asset | Description | Primary Requirement / Compliance |
|----------|-------|-------------|----------------------------------|
| `A-1` | **User Accounts & JWT Signing Keys** | `User` credentials (`email`, `password_hash`, `role`) and asymmetric/symmetric signing material used to mint bearer tokens | `FR-1`–`FR-3`, `NFR-3`, `NFR-4`, `C-2` |
| `A-2` | **Seat Inventory & Hold Exclusivity** | Distributed seat locks (`seat:{eventId}:{label}`), buyer hold counters (`holds:{eventId}:{userId}`), `Hold` rows, and unique valid `Ticket` records | `FR-8`, `FR-9`, `FR-11`, `NFR-6` |
| `A-3` | **Payment Integrity & PCI Scope** | Single-use `paymentToken`, `Transaction` amounts/statuses, `gateway_auth_id`, `Idempotency-Key` records, and Payment Gateway API credentials | `FR-10`, `FR-12`, `FR-15`, `NFR-7`, `C-1`, `C-3` |
| `A-4` | **Event Catalog & Organizer Authority** | `Event` metadata (`title`, `price`, `starts_at`, `status`, `version`), `Venue` seat maps, and cancellation controls | `FR-4`, `FR-6`, `FR-7`, `FR-15` |
| `A-5` | **Buyer PII & Order History** | User emails, active holds, purchased tickets (`GET /me/tickets`), and outbound notification e-mails | `FR-14`, `FR-16`, `C-2`, `C-3` |
| `A-6` | **Platform Availability During Drops** | Ticketium API instances, Relational DB connections, Seat-Lock Store memory, Realtime WebSocket Hub, and Payment Gateway quota | `NFR-1`, `NFR-2`, `NFR-5`, `NFR-8` |

---

## 2. System-Level Data Flow & Trust Boundaries

Rectangles represent processes, cylinders represent data stores, stadiums represent external
actors or third-party services, and dashed arrows denote asynchronous internal messaging.

```mermaid
flowchart LR
    subgraph internet["Untrusted Zone — Public Internet"]
        buyer(["Ticket Buyer<br/>(Web SPA)"])
        organizer(["Event Organizer<br/>(Web SPA)"])
        attacker(["Attacker / Scalper Bot<br/>(Scripts / Headless Browsers)"])
    end

    subgraph edge["Public API Zone — Ticketium API (Container Apps)"]
        router["API Gateway / Router<br/>TLS, Rate Limit, JWT Auth, RBAC"]
        auth["Identity & Auth Module"]
        catalog["Catalog Module"]
        booking["Booking Module"]
        payment["Payment Module<br/>Checkout Saga, Bulkhead, CB"]
        rt["Realtime / WebSocket Hub"]
        workers["Background Workers<br/>Hold Expiry, Outbox Relay,<br/>Saga Recovery, Refund Coord."]
        notify["Notification Module"]
    end

    subgraph data["Internal Data Plane — Private Network Only"]
        db[("Relational DB<br/>users, events, venues, holds,<br/>tickets, transactions, outbox,<br/>sagas, idempotency_keys")]
        lock[("Seat-Lock Store &<br/>Pub/Sub Backplane")]
        logs[("Structured Logs &<br/>Audit Trail")]
    end

    subgraph external["External Third-Party Services"]
        pg[["External Payment Gateway<br/>(PCI DSS Card Capture / Auth / Refund)"]]
        mail[["External E-mail Service<br/>(Ticket & Cancellation Notices)"]]
    end

    buyer -->|"TB-1 · HTTPS: credentials, JWT,<br/>seat selections, paymentToken"| router
    organizer -->|"TB-1 · HTTPS: JWT, event data,<br/>If-Match ETag, cancellation reason"| router
    attacker -->|"TB-1 · HTTPS / WSS: brute force,<br/>bot holds, tampered requests"| router
    buyer <-->|"TB-1 · WSS: SeatsChanged deltas"| rt

    router -->|"TB-5 · Verified claims & role"| auth
    router -->|"TB-5 · Verified claims & role"| catalog
    router -->|"TB-5 · Verified claims & role"| booking
    router -->|"TB-5 · Verified claims & role"| payment

    auth -->|"TB-2 · SQL"| db
    catalog -->|"TB-2 · SQL"| db
    booking -->|"TB-2 · SQL + Lua lock scripts"| db
    booking -->|"TB-2 · Locks & Pub/Sub"| lock
    payment -->|"TB-2 · Saga & Idempotency SQL"| db
    workers -->|"TB-2 · SKIP LOCKED / Outbox"| db
    workers -->|"TB-2 · Lock cleanup"| lock
    workers -. "Internal Bus: TicketsIssued,<br/>EventCancelled" .-> notify
    workers -. "Internal Bus" .-> catalog
    workers -. "Internal Bus" .-> rt
    rt <-->|"TB-2 · Pub/Sub seat deltas"| lock

    router -->|"TB-2 · traceId, masked logs"| logs
    workers -->|"TB-2 · Audit & failure events"| logs

    payment -->|"TB-3 · HTTPS + API Secret:<br/>authorize, capture, void"| pg
    workers -->|"TB-3 · HTTPS + API Secret:<br/>batch refunds / voids"| pg
    notify -->|"TB-4 · TLS SMTP/API:<br/>buyer email, tickets, reason"| mail
```

### Trust Boundaries

| ID | Boundary | Data Crossing | Why It Matters |
|----|----------|---------------|----------------|
| **TB-1** | Untrusted Internet ↔ Ticketium API (HTTPS / WSS) | Credentials, JWTs, query filters, seat labels, `Idempotency-Key`, `paymentToken`, `ETag`, WebSocket handshakes | Every byte from the browser or client script is attacker-controlled. All authentication, rate limiting, input validation, and anti-bot enforcement happen here. |
| **TB-2** | Ticketium API & Workers ↔ Internal Data Plane | SQL queries, atomic lock scripts, Pub/Sub messages, outbox payloads, audit logs | The Relational DB and Seat-Lock Store do not enforce end-user roles or business rules. Direct exposure or injection here bypasses every API guarantee. |
| **TB-3** | Payment Module / Refund Coordinator ↔ External Payment Gateway | Gateway API credentials, `paymentToken`, amounts, currencies, `holdId` / `transactionId` references, `gateway_auth_id` | Moves real money and defines Ticketium's PCI DSS boundary (`C-1`). Failures, timeouts, or manipulated inputs can cause double charges, unauthorized refunds, or tripped circuit breakers. |
| **TB-4** | Notification Module ↔ External E-mail Service | Buyer email addresses, ticket details, organizer-supplied `cancellationReason`, e-mail API/SMTP credentials | Sensitive buyer PII and user-authored text leave the internal boundary; unvalidated input or weak domain authentication enables phishing, spoofing, or HTML injection. |
| **TB-5** | Privilege & Ownership Boundary (inside API) | JWT claims (`sub`, `role`), target resource IDs (`eventId`, `holdId`) | Separates anonymous browsers, `Buyer`, `Organizer`, and `Admin` capabilities, and isolates one user's private resources (holds, tickets, owned events) from another's (`FR-3`, `NFR-4`). |

---

## 3. Workflow Threat Models

Three main workflows cover Ticketium's full attack surface:

| Workflow | Scope | Primary Endpoints / Channels | Threats |
|----------|-------|------------------------------|--------:|
| **WF-1** | Authentication, JWT Sessions & Access Control | `POST /auth/sign-up`, `POST /auth/sign-in`, `GET /me/tickets`, JWT middleware | 6 (`TH-101`–`TH-106`) |
| **WF-2** | Seat Reservation, Checkout Saga & Real-Time Drops | `GET /events/{id}`, `wss://.../ws/events/{id}`, `POST /events/{id}/holds`, `DELETE /holds/{id}`, `POST /holds/{id}/payment` | 9 (`TH-201`–`TH-209`) |
| **WF-3** | Organizer Event Lifecycle & Mass-Refund Cancellation | `POST /events`, `PUT /events/{id}`, `POST /events/{id}/cancellation` | 5 (`TH-301`–`TH-305`) |

---

### 3.1 WF-1: Authentication, JWT Sessions & Access Control

**Workflow Summary.** A new user registers via `POST /auth/sign-up` (always assigned the
`Buyer` role; `Organizer` and `Admin` are provisioned out-of-band by an Administrator).
Registered users authenticate via `POST /auth/sign-in` to receive a Bearer JWT, which the Web
SPA attaches to protected REST requests — including `GET /me/tickets` and all booking,
payment, and organizer endpoints.

**Threat Actors & Assumptions.**
- *External unauthenticated attacker* with leaked credential lists (credential stuffing) or
  automated registration scripts.
- *Authenticated malicious Buyer* attempting horizontal access to another buyer's tickets or
  vertical escalation to `Organizer` / `Admin`.
- *XSS payload or compromised client device* attempting to exfiltrate a live JWT from the
  browser.
- *Assumptions:* TLS 1.2+ terminates at the edge; the Administrator provisioning channel is
  separate from public API v1 (`SRS.md §3.4`).

#### WF-1 Data Flow Diagram

```mermaid
flowchart LR
    subgraph internet["Untrusted Zone"]
        user["Buyer / Organizer<br/>(Web SPA)"]
        attacker["External / Authenticated<br/>Attacker"]
    end

    subgraph api["Ticketium API"]
        rl["Rate Limiter<br/>(Per-IP, Per-Email, Per-User)"]
        auth["Identity & Auth Module<br/>Sign-up, Sign-in, JWT Issuer"]
        mw["AuthN / AuthZ Middleware<br/>JWT Verify + Role Check"]
        tickets["Tickets Endpoint<br/>GET /me/tickets"]
    end

    subgraph data["Internal Data Plane"]
        db[("Relational DB<br/>users, tickets, transactions")]
        secrets[("Secrets Manager<br/>JWT Signing Keys")]
        audit[("Security Audit Log")]
    end

    user -->|"TB-1 · HTTPS: email, password"| rl
    attacker -->|"TB-1 · Credential stuffing /<br/>forged JWT / guessed IDs"| rl
    rl --> auth
    rl --> mw
    auth -->|"TB-2 · Hash verify & user lookup"| db
    auth -->|"TB-2 · Read signing key"| secrets
    auth -->|"TB-1 · 200 TokenResponse (JWT)"| user
    mw -->|"TB-5 · Verified sub + role"| tickets
    tickets -->|"TB-2 · SELECT WHERE user_id = sub"| db
    tickets -->|"TB-1 · 200 TicketPage"| user
    auth -->|"TB-2 · Auth events (no secrets)"| audit
```

#### WF-1 Threat Table

| ID | STRIDE / OWASP | Threat & Boundary | Target Asset | Attack Scenario | L | I | Risk | Planned Mitigation | Design Coverage |
|---|---|---|---|---|---:|---:|---:|---|---|
| **TH-101** | **S** · API2 | Credential stuffing & brute-force sign-in (`TB-1`) | `A-1` Accounts | An attacker runs leaked email/password pairs against `POST /auth/sign-in` across rotating IPs to hijack buyer or organizer accounts (enabling unauthorized purchases or event cancellations). | 4 | 3 | **12** | Hash passwords with **Argon2id** (or bcrypt cost ≥ 12) with per-user salts (`NFR-3`). Enforce layered rate limits: per-IP, per-email, and per-(IP, email) sliding windows returning `429 rate-limited` + `Retry-After`. Return uniform `401 invalid-credentials` (`ERROR_HANDLING.md §3`). Require strong password policy (min 12 chars recommended over current 8-char OpenAPI minimum) and breach-list check; enforce MFA for `Organizer` and `Admin` accounts. | Partial: `NFR-3`, per-IP/per-email limits, and uniform `401` are designed; Argon2id parameters, 12-char min, and Organizer MFA are new. |
| **TH-102** | **S** · API2 | Stolen JWT replay & SPA token exfiltration (`TB-1`) | `A-1` Sessions, `A-5` PII | If the SPA stores a long-lived JWT in `localStorage`, any XSS flaw or malicious browser extension steals it and replays it until expiry, because stateless JWTs cannot be immediately revoked. | 3 | 4 | **12** | Keep access JWTs short-lived (10–15 min) and store them in **memory only** (never `localStorage`/`sessionStorage`). Pair with a rotating refresh token in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie (with CSRF protection on refresh). Enforce a strict `Content-Security-Policy` (CSP) without `unsafe-inline`. Support immediate session revocation via refresh-token family invalidation and a short-lived deny-list / security stamp for compromised accounts. | New: `openapi.yaml` defines Bearer JWT `TokenResponse` without short-TTL/refresh/revocation lifecycle. |
| **TH-103** | **E** · API2/API5 | JWT forgery or self-assigned role escalation (`TB-1`, `TB-5`) | `A-1` Signing Keys, `A-4` Events | An attacker submits `{"role": "Organizer"}` in `POST /auth/sign-up` (mass assignment), or tampers with JWT headers (`alg: none`, HS256/RS256 key confusion) or cracks a weak HS256 secret to forge an `Organizer`/`Admin` token. | 2 | 4 | **8** | Sign JWTs with an asymmetric algorithm (**RS256** or **ES256**), store private keys in a secrets manager, and rotate via `kid`/JWKS. Hard-code allowed algorithms and validate `iss`, `aud`, `exp`, and `nbf` strictly. Ignore any client-supplied `role` field on `POST /auth/sign-up` using explicit DTO binding (server always persists `Buyer`). Never ship default signing keys in source control. | Partial: `SRS FR-3` and `openapi.yaml` restrict sign-up to `Buyer`; JWT algorithm, claims validation, and key management are new. |
| **TH-104** | **I** · API1 | Broken Object-Level Authorization on private buyer resources (`TB-5`) | `A-5` Holds & Tickets | An authenticated buyer substitutes another user's `holdId` in `DELETE /holds/{holdId}` or `POST /holds/{holdId}/payment`, or probes ticket endpoints to discover or tamper with another buyer's reservations. | 3 | 3 | **9** | Derive caller identity exclusively from the verified JWT `sub` claim (never from request parameters). Scope every query on holds and tickets by `WHERE user_id = @callerId` (`GET /me/tickets` has no user-id parameter). Return uniform `404 not-found` (never `403`) for unknown or another user's private `holdId` to prevent existence leakage (`ERROR_HANDLING.md §3`). Use unguessable UUIDv4 identifiers. | Designed: `ERROR_HANDLING.md §3` and `openapi.yaml` specify `404` policy and `/me/tickets`; must be verified in every data-access handler. |
| **TH-105** | **I** · API2 | Account enumeration via sign-up & login timing (`TB-1`) | `A-5` Buyer Emails | `POST /auth/sign-up` returns `409 email-already-registered` echoing the email address, letting attackers harvest valid customer emails for phishing or targeted credential stuffing; fast-failing unknown emails on `/auth/sign-in` creates a timing oracle. | 3 | 2 | **6** | On `/auth/sign-in`, run a dummy password hash verification when the email does not exist so response time is constant. On `/auth/sign-up`, apply strict per-IP rate limiting + CAPTCHA/bot challenge and remove the raw email from `detail` text; for high-privacy deployments, replace `409` with an e-mail verification flow that always returns `202 Accepted`. | Partial: `/auth/sign-in` returns uniform `401`; `/auth/sign-up` currently specifies `409 email-already-registered` echoing the email. |
| **TH-106** | **R** · API10 | Unattributed authentication & role changes (`TB-2`, `TB-5`) | `A-1` Auditability | After an account takeover or unauthorized `Organizer` role grant, operators cannot determine when or from where the account signed in or who elevated its role. | 2 | 2 | **4** | Emit append-only security audit events (`timestamp`, `userId`, `action`, `outcome`, `ip`, `userAgent`, `traceId`) for sign-up, sign-in success/failure, password resets, and admin role changes. Never log plaintext passwords or raw JWTs (`ERROR_HANDLING.md §8.3`). Retain logs per compliance policy (`C-3`). | Partial: `ERROR_HANDLING.md §8.3` defines error logging and secret exclusion; dedicated security audit events are new. |

---

### 3.2 WF-2: Seat Reservation, Checkout Saga & Real-Time Drops

**Workflow Summary.** During a high-demand ticket drop, thousands of buyers fetch the seat
map (`GET /events/{eventId}`) and subscribe to live deltas (`wss://.../ws/events/{eventId}`).
A buyer locks up to 6 seats via `POST /events/{eventId}/holds` (atomic Seat-Lock Store script +
DB hold insert, 10-minute TTL, see `CONCURRENCY_PATTERNS.md S1`), optionally cancels via
`DELETE /holds/{holdId}`, or pays via `POST /holds/{holdId}/payment` carrying a client-side
gateway `paymentToken` and `Idempotency-Key`. The Checkout Saga (`S2`–`S5`) authorizes funds
through the External Payment Gateway (bulkhead + circuit breaker), commits tickets + outbox in
one ACID pivot transaction, promotes seat locks to `sold`, captures funds asynchronously, and
e-mails tickets via the Notification module.

**Threat Actors & Assumptions.**
- *Ticket scalper / bot operator* running distributed headless browsers and hundreds of
  disposable `Buyer` accounts at drop time (`NFR-5`).
- *Malicious Buyer* attempting to manipulate checkout payloads, race hold expiration, replay
  idempotency keys, or starve the Payment Gateway circuit breaker.
- *External DDoS attacker* flooding REST catalog reads and persistent WebSocket connections.
- *Lateral attacker / misconfiguration* reaching the internal Seat-Lock Store or Relational DB.
- *Assumptions:* Card PAN/CVV capture and 3-D Secure occur exclusively in the Payment
  Gateway's client SDK (`SRS C-1`, `openapi.yaml`).

#### WF-2 Data Flow Diagram

```mermaid
flowchart LR
    subgraph internet["Untrusted Zone"]
        buyer["Buyer SPA<br/>+ Payment Gateway SDK"]
        bot["Scalper Bot /<br/>Malicious Buyer"]
    end

    subgraph api["Ticketium API"]
        edge["Rate Limiter, Bot Check,<br/>JWT Auth & Buyer RBAC"]
        booking["Booking Module<br/>Hold / Release / Confirm"]
        payment["Payment Module<br/>Idempotency + Checkout Saga<br/>+ Bulkhead / Circuit Breaker"]
        rt["Realtime / WebSocket Hub<br/>Snapshot Cache + 250ms Coalescer"]
        workers["Expiry Sweeper, Outbox Relay,<br/>Capture & Notify Workers"]
    end

    subgraph data["Internal Data Plane"]
        lock[("Seat-Lock Store &<br/>Pub/Sub Backplane")]
        db[("Relational DB<br/>holds, tickets, transactions,<br/>sagas, idempotency_keys, outbox")]
    end

    subgraph ext["External Services"]
        pg[["Payment Gateway<br/>Authorize / Capture / Void"]]
        mail[["E-mail Service<br/>Ticket Delivery"]]
    end

    buyer -->|"TB-1 · HTTPS: JWT, seats[]"| edge
    buyer -->|"TB-1 · HTTPS: JWT, Idempotency-Key,<br/>paymentToken"| edge
    bot -->|"TB-1 · Bot swarm holds,<br/>WS floods, failing payments"| edge
    buyer <-->|"TB-1 · WSS: SeatsChanged"| rt

    edge -->|"TB-5 · Buyer role + sub"| booking
    edge -->|"TB-5 · Buyer role + sub"| payment

    booking -->|"TB-2 · Atomic Lua script<br/>(6-seat limit + TTL locks)"| lock
    booking -->|"TB-2 · ACID hold / pivot tx"| db
    payment -->|"TB-2 · Idempotency & saga state"| db
    payment -->|"TB-3 · HTTPS + Secret:<br/>Authorize(amount, ref=holdId)"| pg
    workers -->|"TB-2 · SKIP LOCKED expiry & outbox"| db
    workers -->|"TB-2 · Lock release & Pub/Sub"| lock
    workers -->|"TB-3 · Capture / Void"| pg
    workers -->|"TB-4 · TLS: buyer email + tickets"| mail
    rt <-->|"TB-2 · Seat deltas"| lock
```

#### WF-2 Threat Table

| ID | STRIDE / OWASP | Threat & Boundary | Target Asset | Attack Scenario | L | I | Risk | Planned Mitigation | Design Coverage |
|---|---|---|---|---|---:|---:|---:|---|---|
| **TH-201** | **D** · API6 | Automated scalping & seat-hold hoarding (`TB-1`) | `A-2` Seat Inventory, `A-6` Availability | A scalper registers hundreds of disposable `Buyer` accounts and scripts `POST /events/{id}/holds` to lock 6 seats per account, then re-locks them every 10 minutes as holds expire, locking out legitimate fans (`NFR-5`). | 4 | 4 | **16** | Layer anti-bot controls before hold acquisition: edge WAF/bot-management scoring, proof-of-work or invisible CAPTCHA challenge on `sign-up` and `POST /holds`, verified email/phone friction before holding high-demand events, virtual waiting room (queue token) for ticket drops, and anomaly detection flagging accounts that repeatedly let holds expire without paying (cooling-off / ban). Retain atomic 6-seat per-buyer-per-event limit (`S1`). | Partial: `NFR-5`, per-IP/user rate limits, and 6-seat atomic limit (`S1`) exist; bot-challenge, waiting room, and hold-churn detection are new. |
| **TH-202** | **T** · API1/API6 | Checkout tampering & payment / idempotency replay (`TB-1`, `TB-5`) | `A-3` Payment Integrity, `A-2` Inventory | An attacker attempts to pay for another buyer's `holdId`, sends a fabricated price/currency in the request body, or reuses an `Idempotency-Key` across different holds or tokens to confuse billing or obtain unpaid tickets. | 3 | 4 | **12** | Compute total charge **strictly server-side** from the persisted `Hold` seats × `Event.price` (note `PaymentRequest` accepts only `paymentToken`). Enforce `hold.user_id == jwt.sub` before invoking the gateway, returning `404` on mismatch. Scope `idempotency_keys` by `(user_id, key)` and store a SHA-256 hash of `(method, path, canonical body)` — mismatch returns `409 idempotency-key-reused` (`S3`). Enforce single-use `paymentToken` validation at the gateway. | Designed: `PaymentRequest` omits price, `S3` scopes idempotency by `(user_id, key)` + request hash, and `ERROR_HANDLING.md §6.2` defines checks. |
| **TH-203** | **T** · API6 | Concurrency race exploitation at hold-expiry / checkout pivot (`TB-1`, `TB-2`) | `A-2` Seat Exclusivity, `A-3` Payment | An attacker sends simultaneous `POST /holds/{id}/payment` and `DELETE /holds/{id}` requests right at `expiresAt`, or exploits clock skew between API nodes, attempting to trigger double ticket issuance or receive tickets while voiding authorization. | 2 | 4 | **8** | Enforce all state transitions atomically inside the Relational DB using the **DB clock** (`now()`), never API node clocks (`S4`). Guard the pivot transaction with `UPDATE holds SET status='Paid' WHERE id=@id AND status='Active' AND expires_at + grace > now()` and enforce a partial **UNIQUE index** on `tickets(event_id, seat_label) WHERE status = 'Valid'` as the last line of defense (`S1`). Fence all Seat-Lock Store promotions/releases by `owner = holdId` (`S1`) and set lock TTL > `expires_at + grace`. | Designed: Fully specified in `CONCURRENCY_PATTERNS.md S1–S4`. Requires dedicated concurrency/fault-injection testing (`SRS §4`). |
| **TH-204** | **I** · API3 | PCI DSS scope creep & payment secret leakage (`TB-1`, `TB-3`) | `A-3` PCI Scope & Secrets | A misconfigured client posts raw PAN/CVV to the API, or diagnostic middleware logs `paymentToken`, gateway API keys, or raw gateway error bodies in centralized logs or RFC 9457 `ProblemDetails`. | 3 | 4 | **12** | Never accept or persist raw card fields (`C-1`); reject unexpected JSON fields via strict schema validation. Exclude request bodies containing passwords or `paymentToken` from all HTTP/exception logs (`ERROR_HANDLING.md §8.3`) and scrub gateway headers/keys via structured log redaction. Keep gateway credentials in a cloud secrets manager with rotation. Return only mapped `declineCode` enums and generic `5xx` Problem Details (`ERROR_HANDLING.md §1`). | Partial: `C-1`, `PaymentRequest`, and log exclusion (`ERROR_HANDLING.md §8.3`) are designed; strict unknown-field rejection and automated log-redaction rules are new. |
| **TH-205** | **D** · API4 | Ticket-drop DDoS, WebSocket flood & cache stampede (`TB-1`) | `A-6` Platform Availability | An attacker opens tens of thousands of idle WebSocket connections to `wss://.../ws/events/{id}` or hammers `GET /events` / `GET /events/{id}` with random query parameters to exhaust file descriptors, memory, or DB connections. | 4 | 3 | **12** | Terminate volumetric L3/L4/L7 floods at an edge CDN/WAF. Cap concurrent WebSocket connections per IP and per instance, enforce idle timeouts + server ping/pong heartbeats, validate `eventId` existence before upgrading WS, and bound outbound per-connection queues (drop slow consumers). Keep `GET /events/{id}` behind double-checked locking (`SemaphoreSlim` + short-TTL snapshot cache, `S7`) and enforce `pageSize <= 100` and query-length limits (`openapi.yaml`). | Partial: `S7` defines double-checked cache, `Reactor`, and 250 ms coalescing; edge WAF, WS per-IP caps, and slow-consumer eviction are new. |
| **TH-206** | **D** · API4/API10 | Payment Gateway circuit-breaker / bulkhead starvation (`TB-1`, `TB-3`) | `A-6` Checkout Availability | A malicious buyer acquires holds and submits invalid/stolen cards or rapid failing payments to saturate the payment bulkhead or trip the checkout circuit breaker, causing `503 payment-unavailable` for all legitimate buyers. | 3 | 3 | **9** | Configure the circuit breaker (`Polly`) so **card declines (`402`) and 4xx validation responses NEVER count as breaker failures** — only network errors, timeouts, and gateway `5xx` trip the breaker. Enforce strict per-user and per-IP payment-attempt rate limits and block accounts with repeated `fraud_suspected` / decline spikes. Keep refunds on a completely separate bulkhead and circuit breaker (`S2`, `S6`). | Partial: Separate refund bulkhead/CB is designed (`S2`, `S6`); explicit breaker exception filter excluding declines and per-user payment fraud throttling are new. |
| **TH-207** | **E** *(T)* · API8 | Unauthorized direct access to Seat-Lock Store or Relational DB (`TB-2`) | `A-2` Locks, `A-1` DB | If the Seat-Lock Store (e.g., Redis) or Relational DB is accidentally exposed publicly, runs without authentication/TLS, or uses a shared admin role, an attacker can flush seat locks, forge `sold` states, or dump all user password hashes and transactions. | 2 | 4 | **8** | Place the Relational DB and Seat-Lock Store in a **private subnet** with zero public ingress. Require TLS in transit and strong per-service credentials (ACL-restricted Redis user limited to required keys/commands; least-privilege DB role with no DDL/superuser rights in runtime). Enable encryption at rest and maintain fail-closed behavior (`503 service-unavailable`) if the lock store is unreachable (`S1`). | Partial: Fail-closed lock behavior (`S1`) and secrets manager (`SRS §3.5.1`) are designed; private networking, Redis ACLs, and TLS/at-rest encryption are new. |
| **TH-208** | **R** · API10 | Buyer repudiation of payment or ticket issuance (`TB-1`, `TB-3`) | `A-3` Financial Records | A buyer disputes a chargeback claiming they never authorized the purchase or never received valid tickets, or claims a hold was erroneously released. | 2 | 2 | **4** | Preserve immutable `Transaction`, `Ticket`, and `Hold` audit records (`C-3`) storing `user_id`, `gateway_auth_id`, `created_at`, `Idempotency-Key`, `traceId`, and 3-D Secure authentication reference from the gateway SDK. Retain released holds internally for audit (`ARCHITECTURE.md §4`). | Designed: `C-3`, `ARCHITECTURE.md §4`, and `S2`–`S3` retain transactions, released holds, and `gateway_auth_id`. |
| **TH-209** | **S** *(I)* · API10 | Spoofed or intercepted ticket e-mails across e-mail boundary (`TB-4`) | `A-5` Buyer Tickets & Trust | Attackers spoof Ticketium's sender domain to phish buyers with fake cancellation links, or eavesdrop on unencrypted SMTP to steal ticket QR/IDs, or inject headers/HTML via unescaped event fields. | 2 | 3 | **6** | Enforce TLS (HTTPS API or STARTTLS with strict cert verification) to the E-mail Service. Publish **SPF, DKIM, and DMARC (`p=reject`)** DNS records for the sending domain. Pass `event.title` and `cancellationReason` only through auto-escaping e-mail templates (strip CR/LF from subject headers). Avoid embedding sensitive credentials or bearer tokens in e-mails. | New: `SRS FR-16` and `S5`/`S6` define e-mail notifications; transport/domain authentication and template escaping are new. |

---

### 3.3 WF-3: Organizer Event Lifecycle & Mass-Refund Cancellation

**Workflow Summary.** An authenticated `Organizer` creates an event (`POST /events`), edits
metadata (`PUT /events/{eventId}` protected by optimistic concurrency via `ETag`/`If-Match`
and the `price-change-after-sales-open` rule), or cancels an event
(`POST /events/{eventId}/cancellation` with a `reason` shown to buyers). Cancellation performs
an atomic DB transition, releases all active holds, marks sold tickets `Cancelled`, writes an
`EventCancelled` outbox event, triggers buyer e-mails, and launches the **Refund Coordinator**
to void or refund up to thousands of transactions in checkpointed batches of 100 (`S6`).

**Threat Actors & Assumptions.**
- *Malicious Buyer* attempting to invoke organizer-only endpoints (`POST /events`, `PUT`,
  `cancellation`).
- *Rival / Rogue Organizer* attempting to edit or cancel another organizer's event, or inject
  malicious scripts/content into public event titles and buyer cancellation e-mails.
- *Compromised Organizer account* triggering mass cancellation of a sold-out event to cause
  financial and reputational damage.
- *Assumptions:* Venues are created by `Admin` outside API v1 (`openapi.yaml`); `cancelled_by`
  and `cancelled_at` are recorded on `Event` (`ARCHITECTURE.md §4`).

#### WF-3 Data Flow Diagram

```mermaid
flowchart LR
    subgraph internet["Untrusted Zone"]
        org["Owning Organizer<br/>(Web SPA)"]
        rogue["Rival Organizer /<br/>Malicious Buyer"]
        buyers["Ticket Holders<br/>(Web SPA & E-mail)"]
    end

    subgraph api["Ticketium API"]
        mw["Rate Limit, JWT Auth,<br/>Organizer RBAC"]
        catalog["Catalog Module<br/>Ownership Check, ETag,<br/>Business Rules, Cancel"]
        rc["Refund Coordinator<br/>Bounded Pool (max 8)<br/>+ Separate Bulkhead/CB"]
        notify["Notification Module"]
    end

    subgraph data["Internal Data Plane"]
        db[("Relational DB<br/>events, holds, tickets,<br/>transactions, outbox, checkpoints")]
        lock[("Seat-Lock Store")]
        audit[("Organizer Audit Log")]
    end

    subgraph ext["External Services"]
        pg[["Payment Gateway<br/>Void / Refund (ref=txId)"]]
        mail[["E-mail Service<br/>Cancellation Notices"]]
    end

    org -->|"TB-1 · HTTPS: JWT, If-Match,<br/>title, price, reason"| mw
    rogue -->|"TB-1 · Unauthorized PUT/Cancel,<br/>XSS payload in title/reason"| mw
    mw -->|"TB-5 · Organizer role + sub"| catalog
    catalog -->|"TB-2 · Ownership & ETag SQL<br/>+ Outbox EventCancelled"| db
    catalog -->|"TB-2 · Delete released hold locks"| lock
    catalog -->|"TB-2 · Cancellation & edit audit"| audit
    db -. "TB-2 · Outbox Relay" .-> rc
    db -. "TB-2 · Outbox Relay" .-> notify
    rc -->|"TB-3 · HTTPS + Secret:<br/>Void / Refund batches"| pg
    notify -->|"TB-4 · TLS: escaped title & reason"| mail
    mail -->|"Cancellation e-mail"| buyers
    catalog -->|"TB-1 · Event details (JSON)"| buyers
```

#### WF-3 Threat Table

| ID | STRIDE / OWASP | Threat & Boundary | Target Asset | Attack Scenario | L | I | Risk | Planned Mitigation | Design Coverage |
|---|---|---|---|---|---:|---:|---:|---|---|
| **TH-301** | **E** · API1/API5 | Unauthorized event modification or cancellation (`TB-5`) | `A-4` Events, `A-3` Refunds | A `Buyer` invokes `POST /events` or `POST /events/{id}/cancellation` (BFLA), or Organizer B calls `PUT /events/{id}` or `/cancellation` on Organizer A's event (BOLA) to sabotage a competing concert and trigger mass refunds. | 3 | 4 | **12** | Enforce two-tier authorization on every organizer write: (1) middleware verifies `role == Organizer` (else `403 forbidden`), and (2) domain handler verifies `event.organizer_id == jwt.sub` loaded from the DB (else `403 forbidden`). Never trust a client-supplied `organizerId` field (`CreateEventRequest` already omits it). Cover every organizer endpoint with negative authorization tests. | Designed: `ERROR_HANDLING.md §3, §5` and `openapi.yaml` define role and ownership `403` checks; must be strictly enforced in code. |
| **TH-302** | **T** · API8 | Stored XSS & HTML/e-mail injection in `title` or `cancellationReason` (`TB-1`, `TB-4`) | `A-1` Buyer/Admin Sessions, `A-5` Buyer Trust | A malicious or compromised organizer puts `<script>...</script>` or phishing HTML links in `title` (max 200 chars) or `cancellationReason` (max 500 chars), executing script in every buyer's SPA or injecting deceptive content into cancellation e-mails. | 3 | 3 | **9** | Treat `title` and `cancellationReason` strictly as **plain text**: reject control characters on input, render exclusively with framework text-binding in the SPA (never `innerHTML` / raw HTML), auto-escape in HTML e-mail templates (and prefer plain-text-safe rendering without clickable raw HTML), and enforce a strict `Content-Security-Policy` + `X-Content-Type-Options: nosniff`. | Partial: Length limits exist in `openapi.yaml`; SPA/e-mail output encoding, control-char stripping, and CSP are new. |
| **TH-303** | **D** *(T)* · API5/API6 | Malicious or accidental mass-refund trigger from compromised organizer (`TB-1`, `TB-3`) | `A-3` Gateway Funds & Quota, `A-4` Events | An attacker with a hijacked Organizer JWT calls `POST /events/{id}/cancellation` on a sold-out event with thousands of tickets, triggering immediate irreversible refunds and e-mailing all attendees. | 2 | 4 | **8** | Require **step-up authentication** (fresh password re-entry or MFA challenge) for `POST /events/{id}/cancellation`, especially when `ticketsToRefund > threshold`. Enforce atomic single-execution cancellation (`S6`), idempotent per-transaction refund references (`ref = txId`), and isolated refund bulkhead/circuit breaker (max 8 workers, `S6`) so refund runs never starve checkouts of other events. Alert operators (`Actor 3`) immediately on high-volume cancellations. | Partial: Atomic cancellation, idempotent refunds, and separate bulkhead are in `S6`; step-up auth / MFA and high-volume alerts are new. |
| **TH-304** | **T** · API6 | Post-sales price manipulation or lost-update race (`TB-1`, `TB-2`) | `A-4` Event Pricing, `A-3` Payment | An organizer (or concurrent sessions) sends `PUT /events/{id}` omitting `If-Match` or racing right as `sales_open_at` passes to alter ticket prices after buyers have already started holding or purchasing seats. | 2 | 3 | **6** | Require `If-Match` (`428 precondition-required` if missing) and enforce conditional DB update `WHERE id=@id AND version=@etag` (`412 precondition-failed` on mismatch). Evaluate `sales_open_at` against the **DB clock** inside the same update transaction (returning `422 price-change-after-sales-open` if sales have opened). | Designed: `ERROR_HANDLING.md §5`, `openapi.yaml`, and `ARCHITECTURE.md §4` (`version`) specify ETag and sales-open rule. |
| **TH-305** | **R** · API10 | Organizer repudiation of event edits or cancellation (`TB-2`, `TB-5`) | `A-4` Governance & Audit | An organizer disputes cancelling an event or changing its schedule/price after buyer complaints or financial reconciliation. | 2 | 2 | **4** | Persist `cancelled_by`, `cancelled_at`, and `cancellation_reason` immutably on `Event` (`ARCHITECTURE.md §4`) — events are never hard-deleted (`ERROR_HANDLING.md §5`). Record an append-only audit entry for every `POST /events`, `PUT /events/{id}` (old/new diff), and `POST /events/{id}/cancellation` with `organizerId`, UTC timestamp, and `traceId`. | Partial: `cancelled_by`, `cancelled_at`, `cancellation_reason`, and no hard-delete are designed; full edit diff audit log is new. |

---

## 4. Minimal Mitigation Plan (Top 12 Critical & High Threats)

All 20 identified threats were ranked by **Inherent Risk** (breaking ties by higher Impact).
The minimal plan below covers **all 7 Critical threats (score 12–16)** plus the **5 highest-priority
High threats (score 8–9)** that require explicit security controls beyond the concurrency
mechanisms already engineered in [Concurrency Patterns](./CONCURRENCY_PATTERNS.md).

*(Note on the remaining two High threats scored 8: `TH-203` is already fully mitigated at the
design level by the atomic DB pivot, partial unique ticket index, and owner-fenced locks in
`CONCURRENCY_PATTERNS.md S1–S4`; `TH-303` is substantially reduced once `TH-101`/`TH-102`/
`TH-301` protect organizer accounts, with step-up MFA added in Phase 2.)*

| Rank | Threat ID | Inherent Risk | Minimal Concrete Mitigation | Control Type | Owner / Component | Target Residual Risk | Phase |
|---:|---|---:|---|---|---|---:|---|
| **1** | **[TH-201](#wf-2-threat-table)** Scalping & seat-hold hoarding | **16** (4×4) | Enforce edge bot-management + invisible CAPTCHA on `sign-up` and `POST /holds`; require verified email before holding; deploy a drop waiting-room queue token; track repeated expired-hold churn per account/IP and apply progressive cooldowns alongside the atomic 6-seat lock limit (`S1`). | Preventive, Detective | Edge WAF, Booking, Identity | **6** (2×3) | Phase 1 (MVP) / Phase 2 (Queue) |
| **2** | **[TH-102](#wf-1-threat-table)** Stolen JWT replay & XSS exfiltration | **12** (3×4) | Issue short-lived access JWTs (10–15 min) stored in SPA memory only; use rotating `HttpOnly`, `Secure`, `SameSite=Strict` refresh cookies; enforce strict CSP (`default-src 'self'`, no `unsafe-inline`); implement refresh-token revocation on logout, password reset, or reuse detection. | Preventive, Corrective | Web SPA, Identity Module | **4** (1×4) | Phase 1 (MVP) |
| **3** | **[TH-202](#wf-2-threat-table)** Checkout tampering & payment replay | **12** (3×4) | Compute charge totals strictly server-side from DB `Hold` + `Event.price`; verify `hold.user_id == jwt.sub` before calling gateway; enforce `(user_id, Idempotency-Key)` uniqueness with SHA-256 request-hash matching (`409 idempotency-key-reused`, `S3`). | Preventive | Booking, Payment Module | **3** (1×3) | Phase 1 (MVP) |
| **4** | **[TH-204](#wf-2-threat-table)** PCI DSS scope creep & secret leakage | **12** (3×4) | Accept only gateway-issued `paymentToken` (strict DTO validation rejecting unknown fields); keep gateway secrets in a cloud secrets manager; enforce structured log redaction so passwords, `paymentToken`, and gateway keys never appear in logs, traces, or Problem Details. | Preventive | API Pipeline, Payment, Ops | **3** (1×3) | Phase 1 (MVP) |
| **5** | **[TH-301](#wf-3-threat-table)** Unauthorized event edit/cancellation | **12** (3×4) | Enforce middleware role check (`role == Organizer`) AND domain-layer ownership check (`event.organizer_id == jwt.sub`) on `PUT /events/{id}` and `POST /events/{id}/cancellation`; derive `organizer_id` only from JWT `sub` on `POST /events`; gate CI with negative RBAC/BOLA integration tests. | Preventive | AuthZ Middleware, Catalog Module | **3** (1×3) | Phase 1 (MVP) |
| **6** | **[TH-101](#wf-1-threat-table)** Credential stuffing & brute-force | **12** (4×3) | Hash passwords with Argon2id (or bcrypt cost ≥ 12); enforce distributed per-IP, per-email, and per-(IP, email) login rate limits (`429 rate-limited`); return uniform `401 invalid-credentials`; enforce ≥ 12-char passwords (breach-list checked) and MFA for `Organizer`/`Admin` accounts. | Preventive, Detective | Identity Module, Rate Limiter | **4** (2×2) | Phase 1 (MVP) |
| **7** | **[TH-205](#wf-2-threat-table)** Ticket-drop DDoS & WS exhaustion | **12** (4×3) | Place API and WSS behind edge DDoS/WAF protection; cap concurrent WebSocket connections per IP/instance with idle timeouts, ping/pong heartbeats, and slow-consumer disconnect; keep `GET /events/{id}` behind double-checked snapshot cache (`S7`) and strict `pageSize <= 100`. | Preventive, Corrective | Edge WAF, Realtime Hub, Catalog | **4** (2×2) | Phase 1 (Limits) / Phase 2 (WAF) |
| **8** | **[TH-104](#wf-1-threat-table)** BOLA/IDOR on private holds & tickets | **9** (3×3) | Bind all queries on `holds` and `tickets` to `jwt.sub` (`WHERE user_id = @callerId`); return uniform `404 not-found` for non-existent and foreign private holds (`ERROR_HANDLING.md §3`); generate all entity IDs as random UUIDv4. | Preventive | Booking, Tickets, Payment | **3** (1×3) | Phase 1 (MVP) |
| **9** | **[TH-206](#wf-2-threat-table)** Payment circuit-breaker / bulkhead starvation | **9** (3×3) | Configure `Polly` circuit breaker to trip **only** on transport/timeout/`5xx` errors (never `402` declines or `4xx`); add per-user payment attempt throttling and automatic cooldown on repeated declines/`fraud_suspected`; isolate refund traffic on its own bulkhead and breaker (`S2`, `S6`). | Preventive, Corrective | Payment Module, Rate Limiter | **4** (2×2) | Phase 1 (MVP) |
| **10** | **[TH-302](#wf-3-threat-table)** Stored XSS & HTML injection in event fields | **9** (3×3) | Strip control characters and validate lengths on `title` and `cancellationReason`; render exclusively via text-encoded bindings in the Web SPA (no `innerHTML`); auto-escape in e-mail templates; send `Content-Security-Policy` and `X-Content-Type-Options: nosniff` headers. | Preventive | Web SPA, Catalog, Notification | **3** (1×3) | Phase 1 (MVP) |
| **11** | **[TH-103](#wf-1-threat-table)** JWT forgery & role privilege escalation | **8** (2×4) | Sign JWTs with **RS256/ES256** using vaulted private keys with `kid` rotation; enforce strict algorithm allowlist and `iss`/`aud`/`exp`/`nbf` validation; bind `SignUpRequest` strictly to `{email, password}` and hard-code `Buyer` role server-side. | Preventive | Identity, AuthN Middleware | **2** (1×2) | Phase 1 (MVP) |
| **12** | **[TH-207](#wf-2-threat-table)** Direct access to DB or Seat-Lock Store | **8** (2×4) | Isolate Relational DB and Seat-Lock Store on a private network with zero public exposure; enforce TLS + least-privilege service accounts (Redis ACLs, non-superuser DB role) + encryption at rest; maintain fail-closed `503` if the lock store is unavailable (`S1`). | Preventive | Cloud Infra / Container Hosting | **2** (1×2) | Phase 1 (MVP) |

### Phased Rollout Summary

- **Phase 1 — MVP Launch Blockers (before opening public checkout):** `TH-101`, `TH-102`,
  `TH-103`, `TH-104`, `TH-202`, `TH-204`, `TH-206`, `TH-207`, `TH-301`, `TH-302`, plus core
  rate/WS connection limits (`TH-205`) and CAPTCHA/email-verification anti-bot gates (`TH-201`).
- **Phase 2 — High-Demand Drop Hardening (before major ticket drops):** Edge WAF tuning and
  virtual waiting-room queue (`TH-201`, `TH-205`), Organizer step-up MFA for mass cancellations
  (`TH-303`), DMARC `p=reject` e-mail authentication (`TH-209`), and centralized SIEM alerting
  on `401`/`403`/`429`/`503` spikes (`TH-106`, `TH-305`).

---

## 5. Coverage & Traceability

### 5.1 STRIDE Coverage Across Workflows

Counts below reflect each threat's **primary** STRIDE category (so every row sums exactly to
its threat total); secondary categories are noted in parentheses in the workflow tables
(`TH-207`: E/T, `TH-209`: S/I, `TH-303`: D/T).

| Workflow | Total Threats | S | T | R | I | D | E | Critical (12–16) | High (8–9) | Medium (4–6) |
|----------|--------------:|:-:|:-:|:-:|:-:|:-:|:-:|---:|---:|---:|
| **WF-1** Auth, Sessions & Access Control | 6 | 2 | — | 1 | 2 | — | 1 | 2 | 2 | 2 |
| **WF-2** Seat Holds, Checkout & Real-Time Drops | 9 | 1 | 2 | 1 | 1 | 3 | 1 | 4 | 3 | 2 |
| **WF-3** Event Lifecycle & Mass Cancellation | 5 | — | 2 | 1 | — | 1 | 1 | 1 | 2 | 2 |
| **Total** | **20** | **3** | **4** | **3** | **3** | **4** | **3** | **7** | **7** | **6** |

All **6 of 6 STRIDE categories** are explicitly analyzed and mitigated.

### 5.2 Requirements & Specification Traceability

| Source Requirement / Pattern | Addressed By Threat(s) |
|------------------------------|------------------------|
| `SRS FR-1, FR-2` (Registration & JWT Auth) | `TH-101`, `TH-102`, `TH-103`, `TH-105`, `TH-106` |
| `SRS FR-3, NFR-4` (Role-Based Access Control) | `TH-103`, `TH-104`, `TH-301` |
| `SRS FR-4, FR-15` (Event Management & Mass Refunds) | `TH-301`, `TH-302`, `TH-303`, `TH-304`, `TH-305` |
| `SRS FR-8, FR-9, FR-11, NFR-6` (Holds & No Double-Selling) | `TH-201`, `TH-202`, `TH-203`, `TH-207` |
| `SRS FR-10, FR-12, NFR-7` (Resilient Payment Saga) | `TH-202`, `TH-203`, `TH-204`, `TH-206`, `TH-208` |
| `SRS FR-13, NFR-1, NFR-2` (Real-Time Drops & Scaling) | `TH-201`, `TH-205` |
| `SRS FR-14, FR-16` (Order History & E-mail Notifications) | `TH-104`, `TH-209`, `TH-302` |
| `SRS NFR-3` (Password Hashing & TLS) | `TH-101`, `TH-102`, `TH-207`, `TH-209` |
| `SRS NFR-5` (Anti-Bot / Scalping & DDoS Mitigation) | `TH-201`, `TH-205`, `TH-206` |
| `SRS C-1` (PCI DSS Token-Only Handling) | `TH-204` |
| `SRS C-2, C-3` (GDPR Privacy & Financial Audit Retention) | `TH-104`, `TH-105`, `TH-106`, `TH-208`, `TH-305` |
| `CONCURRENCY_PATTERNS.md S1–S7` | `TH-201`, `TH-202`, `TH-203`, `TH-205`, `TH-206`, `TH-303` |

---

## 6. Security Verification Checklist

The following acceptance checks extend [SRS §4 Verification](./SRS.md#4-verification) and
must pass in automated CI or pre-release security testing before launch:

1. **Authentication & JWT Hardening (`TH-101`, `TH-102`, `TH-103`, `TH-105`):**
   - `POST /auth/sign-in` returns identical `401 invalid-credentials` payloads and comparable
     latency for unknown emails vs. wrong passwords; exceeding per-IP or per-email limits
     returns `429 rate-limited` with `Retry-After`.
   - `POST /auth/sign-up` with an injected `"role": "Organizer"` or `"role": "Admin"` field
     either rejects with `400` or creates a `Buyer` account — never an elevated role.
   - Tokens signed with `alg: none`, wrong key, expired `exp`, or tampered claims are rejected
     with `401 unauthenticated`.
   - SPA network/storage audit confirms no JWT is written to `localStorage` or
     `sessionStorage`, and revoking a refresh token invalidates subsequent refreshes.
2. **Authorization & Isolation (`TH-104`, `TH-301`):**
   - Automated integration tests with two `Buyer` accounts verify that Buyer B receives
     `404 not-found` (not `403` and not `200`) when attempting `DELETE /holds/{id}` or
     `POST /holds/{id}/payment` on Buyer A's hold, and `GET /me/tickets` returns only caller
     tickets.
   - Automated tests with a `Buyer` and two `Organizer` accounts verify `403 forbidden` when a
     Buyer attempts `POST /events` or when Organizer B attempts `PUT /events/{id}` or
     `POST /events/{id}/cancellation` on Organizer A's event.
3. **Booking, Payment & PCI Integrity (`TH-202`, `TH-203`, `TH-204`, `TH-206`):**
   - Replaying `POST /holds/{id}/payment` with the same `Idempotency-Key` and identical body
     returns the original `201` without a second gateway authorization; changing the path or
     `paymentToken` with the same key returns `409 idempotency-key-reused`.
   - Concurrency stress tests racing `POST /holds/{id}/payment`, `DELETE /holds/{id}`, and
     expiry sweeper confirm zero duplicate valid tickets per `(event_id, seat_label)`.
   - Submitting 50 consecutive `402 payment-declined` sandbox cards does **not** open the
     checkout circuit breaker for other buyers.
   - Automated log inspection over an end-to-end checkout run confirms zero occurrences of
     raw passwords, `paymentToken`, or gateway API secrets in application logs and responses.
4. **Anti-Abuse, XSS & Infrastructure (`TH-201`, `TH-205`, `TH-207`, `TH-302`):**
   - Creating/updating an event with `<img src=x onerror=alert(1)>` in `title` or
     `cancellationReason` renders literally as escaped text in the SPA and in sandbox e-mail
     HTML; response headers include strict `Content-Security-Policy` and
     `X-Content-Type-Options: nosniff`.
   - Load test opening excessive WebSocket connections from one IP triggers per-IP connection
     rejection without degrading `GET /events/{id}` p95 below the 300 ms target (`NFR-1`).
   - Infrastructure scan confirms Relational DB and Seat-Lock Store have no public endpoints,
     require authentication + TLS, and API fails closed (`503`) if the Seat-Lock Store is
     stopped.
