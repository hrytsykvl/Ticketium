# Ticketium — Data Model & Data Architecture

This document defines the **data model**, **data classification and retention policy**, and
**distributed data-engineering semantics** (consensus, batching, streaming, and consistency)
for **Ticketium**.

It extends the high-level schema in [Architecture §4](./ARCHITECTURE.md#4-data-model) and
aligns with the [SRS](./SRS.md), [OpenAPI Specification](./openapi.yaml),
[Error Handling Design](./ERROR_HANDLING.md), [Concurrency Patterns](./CONCURRENCY_PATTERNS.md),
and [Security Model](./SECURITY_MODEL.md).

## Table of Contents

- [1. Entity-Relationship Diagrams](#1-entity-relationship-diagrams)
  - [1.1 Core Domain ER Diagram](#11-core-domain-er-diagram)
  - [1.2 Operational & Concurrency Support ER Diagram](#12-operational--concurrency-support-er-diagram)
- [2. Entity Descriptions & Constraints](#2-entity-descriptions--constraints)
  - [2.1 Core Domain Entities](#21-core-domain-entities)
  - [2.2 Operational & Concurrency Entities](#22-operational--concurrency-entities)
  - [2.3 Ephemeral Seat-Lock Store & Cache Structures](#23-ephemeral-seat-lock-store--cache-structures)
  - [2.4 Critical Indexes & Database Invariants](#24-critical-indexes--database-invariants)
- [3. Data Classification & Retention Policy](#3-data-classification--retention-policy)
  - [3.1 Classification Tiers](#31-classification-tiers)
  - [3.2 Retention & Disposal Schedule](#32-retention--disposal-schedule)
  - [3.3 GDPR Erasure vs. Financial Record-Keeping](#33-gdpr-erasure-vs-financial-record-keeping)
  - [3.4 Backups, Archival & Audit Export](#34-backups-archival--audit-export)
- [4. Consensus, Batching, Streaming & Consistency](#4-consensus-batching-streaming--consistency)
  - [4.1 Consensus & Coordination](#41-consensus--coordination)
  - [4.2 Batching & Back-Pressure](#42-batching--back-pressure)
  - [4.3 Streaming & Event-Driven Data Flows](#43-streaming--event-driven-data-flows)
  - [4.4 Consistency Model & Failure Trade-offs](#44-consistency-model--failure-trade-offs)
- [5. Traceability Matrix](#5-traceability-matrix)

---

## 1. Entity-Relationship Diagrams

Ticketium stores its durable system of record in a **relational database** (PostgreSQL-style
ACID store, `SRS D-1`) and its volatile concurrency/pub-sub state in a **distributed
cache/lock store** (Redis-style store with TTL and Lua scripting, `SRS D-2`).

### 1.1 Core Domain ER Diagram

Six core business entities model identity, venues, events, seat holds, payments, and tickets:
**`USER`**, **`VENUE`**, **`EVENT`**, **`HOLD`**, **`TRANSACTION`**, and **`TICKET`**.

```mermaid
erDiagram
    USER ||--o{ EVENT : "organizes"
    USER ||--o{ EVENT : "cancels"
    VENUE ||--o{ EVENT : "hosts"
    USER ||--o{ HOLD : "places"
    EVENT ||--o{ HOLD : "reserves seats for"
    HOLD ||--o| TRANSACTION : "settled by"
    USER ||--o{ TRANSACTION : "pays"
    TRANSACTION ||--|{ TICKET : "issues"
    EVENT ||--o{ TICKET : "admits to"

    USER {
        uuid id PK
        varchar email UK "unique, normalized lowercase"
        varchar password_hash "Argon2id/bcrypt; NULL if anonymized"
        varchar role "Buyer | Organizer | Admin"
        varchar status "Active | Deleted"
        timestamptz created_at
        timestamptz deleted_at "nullable, GDPR erasure"
    }

    VENUE {
        uuid id PK
        varchar name
        int capacity "matches seat_map count"
        jsonb seat_map "canonical seat labels and layout"
        timestamptz created_at
    }

    EVENT {
        uuid id PK
        uuid venue_id FK
        uuid organizer_id FK
        varchar title "3..200 chars"
        timestamptz starts_at
        timestamptz sales_open_at
        timestamptz sales_close_at
        int seats_remaining "eventual catalog counter"
        numeric price "amount >= 0"
        char currency "ISO 4217 e.g. UAH"
        varchar status "Active | SoldOut | Cancelled"
        timestamptz cancelled_at "nullable"
        uuid cancelled_by FK "nullable"
        varchar cancellation_reason "nullable, 3..500 chars"
        int version "optimistic concurrency ETag"
        timestamptz created_at
    }

    HOLD {
        uuid id PK
        uuid event_id FK
        uuid user_id FK
        jsonb seat_labels "1..6 unique labels"
        varchar status "Active | Paid | Released | Expired"
        varchar release_reason "nullable: Buyer | PaymentFailed | EventCancelled"
        timestamptz expires_at "created_at + 10 min"
        timestamptz created_at
        timestamptz updated_at
    }

    TRANSACTION {
        uuid id PK
        uuid user_id FK
        uuid hold_id FK "unique per paid hold"
        numeric amount "server-calculated total"
        char currency "ISO 4217"
        varchar status "Authorized | Captured | Voided | RefundPending | Refunded"
        varchar gateway_auth_id "external gateway reference"
        timestamptz created_at
        timestamptz updated_at
    }

    TICKET {
        uuid id PK
        uuid event_id FK
        uuid transaction_id FK
        varchar seat_label
        numeric price "unit price snapshot"
        char currency "ISO 4217"
        varchar status "Valid | Cancelled | Refunded"
        timestamptz purchased_at
    }
```

> **Note on derived event status:** As specified in [Architecture §4](./ARCHITECTURE.md#4-data-model)
> and [openapi.yaml](./openapi.yaml), only terminal/explicit flags (`SoldOut`, `Cancelled`)
> are persisted in `EVENT.status` (stored as `Active` otherwise). Time-based states
> (`Scheduled`, `OnSale`, `SalesClosed`, `Started`) are derived at query time from
> `sales_open_at`, `sales_close_at`, `starts_at`, and the **database clock** (`now()`),
> eliminating state-flipping cron jobs and clock-skew bugs.

### 1.2 Operational & Concurrency Support ER Diagram

Five supporting tables in the same relational database back the distributed-transaction and
recovery patterns defined in [Concurrency Patterns](./CONCURRENCY_PATTERNS.md) (`S2`–`S6`),
plus an append-only **`SECURITY_AUDIT_LOG`** table supporting [Security Model](./SECURITY_MODEL.md).

```mermaid
erDiagram
    HOLD ||--o| CHECKOUT_SAGA : "orchestrated by"
    USER ||--o{ IDEMPOTENCY_KEY : "scopes"
    EVENT ||--o| REFUND_CHECKPOINT : "tracks progress for"
    USER ||--o{ SECURITY_AUDIT_LOG : "actor"

    CHECKOUT_SAGA {
        uuid id PK
        uuid hold_id FK "UK"
        varchar state "Started | Authorized | Confirmed | Completed | Compensated"
        varchar gateway_auth_id "nullable"
        varchar owner_instance "current runner id"
        timestamptz locked_until "lease for single-runner claim"
        timestamptz created_at
        timestamptz updated_at
    }

    IDEMPOTENCY_KEY {
        uuid user_id PK "composite PK with key"
        uuid key PK "Idempotency-Key header"
        char request_hash "SHA-256 of method+path+body"
        varchar state "InProgress | Completed"
        int response_status "nullable"
        jsonb response_body "nullable"
        timestamptz locked_until "crash takeover lease"
        timestamptz expires_at "created_at + 24 h"
    }

    OUTBOX_MESSAGE {
        uuid id PK
        varchar event_type "TicketsIssued | EventCancelled | RefundsCompleted"
        jsonb payload
        timestamptz created_at
        timestamptz locked_until "relay claim lease"
        timestamptz published_at "nullable"
    }

    PROCESSED_MESSAGE {
        uuid message_id PK "composite PK with consumer"
        varchar consumer PK "Catalog | Notification | RefundCoordinator | Realtime"
        timestamptz processed_at
    }

    REFUND_CHECKPOINT {
        uuid event_id PK "FK to EVENT"
        uuid last_transaction_id "cursor of last completed batch"
        int processed_count
        int pending_count
        varchar status "Running | RetryingPending | Completed"
        timestamptz updated_at
    }

    SECURITY_AUDIT_LOG {
        uuid id PK
        uuid actor_user_id FK "nullable for anonymous failures"
        varchar action "SignIn | SignUp | RoleChange | EventCancel | EventUpdate"
        varchar outcome "Success | Denied | Failed"
        varchar resource_type "nullable"
        uuid resource_id "nullable"
        inet source_ip "masked/retained per policy"
        varchar trace_id "W3C traceparent"
        timestamptz occurred_at
    }
```

---

## 2. Entity Descriptions & Constraints

### 2.1 Core Domain Entities

#### 1. `USER`
Represents an authenticated actor (`Buyer`, `Organizer`, or `Admin`, `SRS FR-1`–`FR-3`).

- **Primary Key:** `id` (`uuid`, generated as UUIDv4).
- **Key Attributes:**
  - `email` (`varchar(254)`, `UNIQUE`, `NOT NULL`): normalized to lowercase; used for sign-in and ticket/cancellation e-mails.
  - `password_hash` (`varchar(255)`, nullable only after GDPR anonymization): salted Argon2id/bcrypt hash (`NFR-3`); plaintext is never persisted or logged.
  - `role` (`Buyer | Organizer | Admin`, `NOT NULL`, default `Buyer`): self-registration always creates `Buyer`; elevated roles are provisioned by an Administrator outside API v1.
  - `status` (`Active | Deleted`) and `deleted_at`: supports GDPR erasure via anonymization while maintaining foreign-key referential integrity with financial records (§3.3).
- **Ownership & Isolation:** Owned by the **Identity & Auth Module**.

#### 2. `VENUE`
Represents a physical or virtual event space and its canonical seat layout (`SRS FR-5`).

- **Primary Key:** `id` (`uuid`).
- **Key Attributes:**
  - `name` (`varchar(200)`, `NOT NULL`): human-readable venue name.
  - `capacity` (`int`, `CHECK (capacity > 0)`): exact seat count derived from `seat_map`.
  - `seat_map` (`jsonb`, `NOT NULL`): structured seat layout containing the authoritative list of valid `seat_label` strings (e.g., `"A-12"`). Any hold request referencing a label outside `seat_map` returns `404 not-found` (`resource: seat`).
- **Immutability Rule:** Managed by Administrators outside API v1; an `EVENT`'s `venue_id` cannot be changed after event creation (`openapi.yaml`).

#### 3. `EVENT`
Represents a scheduled ticketed event created and managed by an `Organizer` (`SRS FR-4`, `FR-6`, `FR-7`, `FR-15`).

- **Primary Key:** `id` (`uuid`). **Foreign Keys:** `venue_id → VENUE(id)`, `organizer_id → USER(id)`, `cancelled_by → USER(id)`.
- **Key Attributes:**
  - `title` (`varchar(200)`, `NOT NULL`, 3–200 chars), `starts_at`, `sales_open_at`, `sales_close_at` (`CHECK (sales_open_at < sales_close_at AND sales_close_at <= starts_at)`).
  - `price` (`numeric(12,2)`, `CHECK (price >= 0)`) and `currency` (`char(3)`, ISO 4217 uppercase). Cannot be modified once `now() >= sales_open_at` (`422 price-change-after-sales-open`).
  - `seats_remaining` (`int`, `CHECK (seats_remaining >= 0)`): read-optimized counter initialized to `VENUE.capacity` and decremented asynchronously by the Catalog consumer of `TicketsIssued` (`S5`). Authoritative availability is enforced by `HOLD`/Seat-Lock Store and `TICKET`, not this counter.
  - `version` (`int`, `NOT NULL`, starting at 1): incremented on every `PUT /events/{eventId}` and exposed as the HTTP `ETag` header for optimistic concurrency (`412 precondition-failed` / `428 precondition-required`).
  - `status` (`Active | SoldOut | Cancelled`), `cancelled_at`, `cancelled_by`, `cancellation_reason` (3–500 chars): events are **never hard-deleted** so tickets, refunds, and audit history remain intact (`ERROR_HANDLING.md §5`, `SRS C-3`).
- **Business Rule:** A venue cannot host overlapping non-cancelled events (`422 venue-double-booking`).

#### 4. `HOLD`
Represents the durable record of a buyer's time-limited seat reservation during checkout (`SRS FR-8`, `FR-9`, `FR-11`).

- **Primary Key:** `id` (`uuid`). **Foreign Keys:** `event_id → EVENT(id)`, `user_id → USER(id)`.
- **Key Attributes:**
  - `seat_labels` (`jsonb`, `NOT NULL`): 1 to 6 unique valid seat labels for `event_id`.
  - `status` (`Active | Paid | Released | Expired`):
    - `Active → Paid`: only via the Checkout Saga pivot transaction (`S2`) while `expires_at + grace > now()` and event is not cancelled.
    - `Active → Expired`: via the Expiry Sweeper (`S4`) once `expires_at + grace <= now()`; later payment returns `410 hold-expired`.
    - `Active → Released`: via buyer `DELETE /holds/{id}` (`release_reason = 'Buyer'`, later payment returns `404`), payment failure (`release_reason = 'PaymentFailed'`), or event cancellation (`release_reason = 'EventCancelled'`, later payment returns `409 event-not-on-sale`).
  - `expires_at` (`timestamptz`, `created_at + 10 minutes`): evaluated strictly against the DB clock.
- **Audit Note:** Released and expired holds are retained internally for audit and dispute resolution, even though a buyer-released hold returns `404` on subsequent API calls (`ARCHITECTURE.md §4`).

#### 5. `TRANSACTION`
Represents one payment checkout covering all seats of a single `HOLD` (`SRS FR-10`, `FR-12`, `FR-15`, `C-1`, `C-3`).

- **Primary Key:** `id` (`uuid`). **Foreign Keys:** `user_id → USER(id)`, `hold_id → HOLD(id)` (`UNIQUE`).
- **Key Attributes:**
  - `amount` (`numeric(12,2)`, `NOT NULL`) and `currency` (`char(3)`): computed strictly server-side (`count(hold.seat_labels) × event.price`).
  - `gateway_auth_id` (`varchar(128)`, `NOT NULL`): external Payment Gateway identifier used for capture, void, refund, and reconciliation. **Raw card data (PAN, CVV, expiry) is never stored** (`SRS C-1`).
  - `status` (`Authorized | Captured | Voided | RefundPending | Refunded`): transitions as shown below.

```mermaid
stateDiagram-v2
    [*] --> Authorized : Pivot commit (S2)
    Authorized --> Captured : Background capture succeeds (S2)
    Authorized --> Voided : Event cancelled before capture (S6)
    Captured --> RefundPending : Event cancelled, refund queued/retry (S6)
    Captured --> Refunded : Event cancelled, immediate refund ok (S6)
    RefundPending --> Refunded : Retry succeeds (S6)
```

#### 6. `TICKET`
Represents an issued admission entitlement for one seat of an event (`SRS FR-12`, `FR-14`, `FR-15`).

- **Primary Key:** `id` (`uuid`). **Foreign Keys:** `event_id → EVENT(id)`, `transaction_id → TRANSACTION(id)`.
- **Key Attributes:**
  - `seat_label` (`varchar(32)`, `NOT NULL`): specific seat from the venue's seat map.
  - `price` (`numeric(12,2)`) and `currency` (`char(3)`): immutable snapshot of the unit price paid at checkout time.
  - `status` (`Valid | Cancelled | Refunded`): created as `Valid`; transitions to `Cancelled` atomically when the event is cancelled (`S6`) and to `Refunded` once its parent `TRANSACTION` is voided or refunded.
  - `purchased_at` (`timestamptz`, `NOT NULL`): matches the pivot commit timestamp; used to sort `GET /me/tickets` newest-first.

---

### 2.2 Operational & Concurrency Entities

| Entity | Purpose | Lifecycle & Key Columns |
|--------|---------|-------------------------|
| **`CHECKOUT_SAGA`** | Persists orchestrated checkout progress (`S2`) so crashed instances can resume or compensate without double-charging. | Unique `hold_id`; `state` (`Started → Authorized → Confirmed → Completed` or `Compensated`); `owner_instance` + `locked_until` lease for single-runner claim. |
| **`IDEMPOTENCY_KEY`** | Deduplicates retried `POST /holds/{id}/payment` calls (`S3`). | Composite PK `(user_id, key)`; `request_hash` (SHA-256 of method, path, body); `state` (`InProgress` / `Completed`); cached `response_status`/`response_body` for non-500/non-503 outcomes; `expires_at` = 24 h. |
| **`OUTBOX_MESSAGE`** | Guarantees atomic persistence of domain events (`TicketsIssued`, `EventCancelled`, `RefundsCompleted`) with DB commits (`S5`, `S6`). | `id`, `event_type`, `payload`, `locked_until` (relay claim lease), `published_at`. |
| **`PROCESSED_MESSAGE`** | Ensures idempotent, effectively-once consumption by at-least-once bus subscribers (`S5`). | Composite PK `(message_id, consumer)` inserted in the same DB transaction as the consumer's business update. |
| **`REFUND_CHECKPOINT`** | Tracks batch-by-batch refund progress for a cancelled event (`S6`) so crashes resume from the last barrier instead of restarting. | PK `event_id`; `last_transaction_id`, `processed_count`, `pending_count`, `status`. |
| **`SECURITY_AUDIT_LOG`** | Append-only trail of authentication, authorization, and organizer lifecycle actions ([Security Model](./SECURITY_MODEL.md)). | `actor_user_id`, `action`, `outcome`, `resource_type`, `resource_id`, `source_ip`, `trace_id`, `occurred_at`. Never stores passwords, JWTs, or `paymentToken`. |

---

### 2.3 Ephemeral Seat-Lock Store & Cache Structures

The distributed cache/lock store (`SRS D-2`) holds **volatile, reconstructible or time-bounded** state — never the sole financial system of record:

| Key / Channel Pattern | Data Type | TTL / Lifetime | Purpose & Pattern |
|-----------------------|-----------|----------------|-------------------|
| `seat:{eventId}:{seatLabel}` | String (`holdId` or `"sold"`) | Hold TTL (10 min) + grace (30 s) + margin; permanent until event end when `"sold"` | Fast atomic seat-lock lease with `{eventId}` cluster hash tag and owner-id fencing (`S1`, `S2`, `S4`). |
| `holds:{eventId}:{userId}` | Sorted Set (member = `seatLabel`, score = expiry epoch) | Auto-pruned on each script call + event end TTL | Atomically enforces the 6-seat-per-buyer-per-event limit across concurrent tabs (`S1`). |
| `ratelimit:{scope}:{key}` | Counter / Sliding Window | Window duration (1 s – 15 min) | Distributed per-IP, per-user, and per-email rate limiting (`NFR-5`, `ERROR_HANDLING.md §8.2`). |
| `seats:channel:{eventId}` | Pub/Sub Channel | Ephemeral (fire-and-forget) | Broadcasts `SeatsChanged` deltas across all API instances' Realtime Hubs (`S7`). |
| In-process `SeatMapSnapshot` | Memory cache per API node | 2 s TTL | Read-optimized seat map guarded by per-event `SemaphoreSlim` (double-checked lock) + `ReaderWriterLockSlim` (`S7`). |

---

### 2.4 Critical Indexes & Database Invariants

| Table | Constraint / Index | Purpose |
|-------|--------------------|---------|
| `tickets` | `UNIQUE (event_id, seat_label) WHERE status = 'Valid'` | **Hard invariant (`NFR-6`):** Guarantees at the storage layer that no seat can ever have two valid tickets, even if a lock-store bug occurs (`S1`). |
| `users` | `UNIQUE (lower(email)) WHERE status = 'Active'` | Prevents duplicate active registrations (`409 email-already-registered`) while allowing deleted tombstones. |
| `holds` | `INDEX (status, expires_at) WHERE status = 'Active'` | Keeps Expiry Sweeper `FOR UPDATE SKIP LOCKED LIMIT 100` queries fast (`S4`). |
| `transactions` | `UNIQUE (hold_id)` | Enforces 1:0..1 relationship between a hold and its payment transaction. |
| `transactions` | `INDEX (event_id_via_hold, status, id)` / join on `holds(event_id)` | Supports ordered cursor pagination in 100-row batches for `REFUND_CHECKPOINT` (`S6`). |
| `outbox_messages` | `INDEX (created_at) WHERE published_at IS NULL` | Keeps Outbox Relay polling fast (`S5`). |
| `events` | `EXCLUDE / check on (venue_id, starts_at)` for non-cancelled events | Guards `venue-double-booking` rule (`422`). |
| `tickets` | `INDEX (transaction_id)` + join to `transactions(user_id, created_at DESC)` | Serves `GET /me/tickets` newest-first pagination efficiently (`FR-14`). |

---

## 3. Data Classification & Retention Policy

Data handling is governed by three compliance requirements in [SRS §3.4](./SRS.md#34-compliance):
**`C-1` (PCI DSS)**, **`C-2` (GDPR)**, and **`C-3` (Financial Record-Keeping & Audit Export)**.

### 3.1 Classification Tiers

| Tier | Label | Definition | Handling Requirements | Ticketium Examples |
|------|-------|------------|-----------------------|--------------------|
| **Tier 0** | **Prohibited (Never Stored)** | Data explicitly excluded from Ticketium's storage and logging scope. | Must never touch Ticketium servers, databases, or logs; captured solely by the external Payment Gateway SDK. | Raw payment card PAN, CVV/CVC, magnetic stripe / full card expiry (`C-1`). |
| **Tier 1** | **Restricted (Secrets & Auth Material)** | Cryptographic credentials and single-use payment/auth tokens whose compromise grants direct access or financial control. | Stored only in a cloud secrets manager or hashed (`Argon2id`); redacted from all logs/traces; TLS in transit, KMS encryption at rest; zero retention after use for tokens. | `USER.password_hash`, JWT signing keys, Payment Gateway API keys, transient `paymentToken`, refresh-token hashes. |
| **Tier 2** | **Confidential — Personal Data (PII)** | Directly or indirectly identifiable personal information of Buyers and Organizers subject to GDPR (`C-2`). | Encrypted in transit and at rest; strict RBAC + `user_id == sub` isolation; subject to DSAR export and GDPR erasure/anonymization; minimized in logs. | `USER.email`, buyer-to-ticket/hold linkage, e-mail recipient payloads, `SECURITY_AUDIT_LOG.source_ip`. |
| **Tier 3** | **Regulated Financial & Audit Records** | Accounting, ticketing, and security audit records required for statutory tax/audit compliance and chargeback defense (`C-3`). | Append-only / immutable (no hard-delete during retention window); exportable in structured audit formats (CSV/JSON); decoupled from PII on GDPR erasure. | `TRANSACTION`, `TICKET`, `EVENT` cancellation fields (`cancelled_by`, `cancelled_at`, `cancellation_reason`), historical `HOLD` records, `SECURITY_AUDIT_LOG`. |
| **Tier 4** | **Internal Operational & Public Catalog** | Non-PII public event data and short-lived operational coordination records. | Public read for catalog (`GET /events`); private network access for operational tables and Seat-Lock Store; aggressive TTL-based purging. | `VENUE`, public `EVENT` details, `OUTBOX_MESSAGE`, `PROCESSED_MESSAGE`, `IDEMPOTENCY_KEY`, `CHECKOUT_SAGA`, `REFUND_CHECKPOINT`, Redis lock keys. |

### 3.2 Retention & Disposal Schedule

| Data Category / Table | Classification | Basis | Active Retention | Archive / Cold Storage | Disposal Method |
|-----------------------|----------------|-------|------------------|------------------------|-----------------|
| Raw card data (PAN, CVV) | **Tier 0** | `C-1` PCI DSS | **0 s** (never enters backend) | None | Blocked at API schema boundary; handled exclusively by gateway SDK. |
| `paymentToken` (in checkout request) | **Tier 1** | `C-1` PCI DSS | **Request lifetime only** (in memory) | None | Never persisted in DB, cache, or logs; discarded immediately after gateway call. |
| Seat locks & hold counters (`seat:*`, `holds:*`) | **Tier 4** | `FR-8`, `D-2` | **10 min + grace** (active hold) or until **event start + 24 h** (`sold`) | None | Automatic Redis TTL expiration / fencing deletion. |
| `IDEMPOTENCY_KEY` | **Tier 4** (body may contain `Transaction` ref) | `S3`, `openapi.yaml` | **24 hours** from `created_at` | None | Nightly chunked `DELETE WHERE expires_at < now()`. |
| `OUTBOX_MESSAGE` (published) | **Tier 4** (may reference `email` in payload — strip/lookup by `user_id` at send time) | `S5`, `S6` | **7 days** after `published_at` | None | Scheduled chunked `DELETE`; payloads store `userId`/`transactionId` rather than raw PII. |
| `PROCESSED_MESSAGE` | **Tier 4** | `S5` | **30 days** after `processed_at` | None | Scheduled chunked `DELETE` (exceeds max outbox/broker redelivery window). |
| `CHECKOUT_SAGA` (terminal) & `REFUND_CHECKPOINT` (completed) | **Tier 4** | `S2`, `S6` | **90 days** after completion | None | Scheduled chunked `DELETE` once reconciliation windows close. |
| `HOLD` (`Released` / `Expired`) | **Tier 3** (audit) | `ARCHITECTURE.md §4` | **90 days** online | **1 year** (dispute window) | Anonymized on user erasure; hard-deleted after 1 year. |
| `SECURITY_AUDIT_LOG` & App Error Logs | **Tier 2 / Tier 3** | `SECURITY_MODEL.md`, `C-3` | **90 days** hot search | **1 year** immutable archive (IPs masked after 90 d) | Automated lifecycle expiry on object storage / log sink. |
| `USER` (active account PII) | **Tier 1 / Tier 2** | `C-2` GDPR | **While account active** (or max **3 years** of inactivity with prior notice) | None | On GDPR deletion or inactivity expiry: **anonymize PII in place** (§3.3) or hard-delete if user has zero financial records. |
| `analytics_events` (raw product-analytics events, pseudonymous `user_id`) | **Tier 2** | `C-2`, [Analytics Model §7](./ANALYTICS_MODEL.md#7-personal-data-and-retention) | **130 days** | None (`analytics_daily` aggregates are kept; their rows with an organizer dimension are deleted with the organizer's account) | Nightly chunked `DELETE`; rows of an erased user are deleted with the GDPR erasure job. |
| `TRANSACTION`, `TICKET`, `HOLD (Paid)` | **Tier 3** | `C-3` Financial Law | **2 years** online (`GET /me/tickets` & reporting) | **5 additional years** (total **7 years** from fiscal year end) | Hard-purge from archive after 7-year statutory window expires. |
| `EVENT` & `VENUE` | **Tier 4** (Tier 3 for cancelled events) | `FR-4`, `C-3` | **2 years** after `starts_at` (or `cancelled_at`) | **5 additional years** if tickets were sold (7 years total) | Retained for financial/ticket referential integrity; purged alongside associated transactions. |

### 3.3 GDPR Erasure vs. Financial Record-Keeping

Ticketium must satisfy two seemingly competing obligations simultaneously: **GDPR Right to
Erasure (`SRS C-2`)** and **statutory financial record-keeping (`SRS C-3`)**.

```mermaid
flowchart TD
    req["GDPR Erasure Request<br/>(Admin-initiated, C-2)"] --> check{"Has any TRANSACTION<br/>or organized EVENT?"}
    check -- "No" --> hard["Hard-delete USER row,<br/>revoke refresh tokens,<br/>delete expired/released holds"]
    check -- "Yes" --> anon["Anonymize USER row in place:<br/>email = 'deleted-{id}@anonymized.invalid'<br/>password_hash = NULL, status = 'Deleted'<br/>revoke all active sessions/tokens"]
    anon --> keep["Retain pseudonymized TRANSACTION,<br/>TICKET, and EVENT records<br/>for 7-year statutory window (C-3)"]
    keep --> expire["After 7 years:<br/>automated purge removes<br/>remaining archive records"]
```

- **Data Subject Access Request (DSAR / Portability, `C-2`):** An Administrator exports the
  user's profile (`USER` excluding `password_hash`), active/past `HOLD` records, `TRANSACTION`
  history, and `TICKET` records in machine-readable JSON.
- **No PII in Outbox or Logs:** Outbox events (`TicketsIssued`, `EventCancelled`) reference
  `userId` rather than embedding raw e-mail addresses; the Notification module resolves the
  current e-mail at dispatch time, preventing stale PII from lingering in queues or logs.

### 3.4 Backups, Archival & Audit Export

- **Encrypted Backups:** Relational DB automated backups + Point-in-Time Recovery (PITR) are
  encrypted at rest with KMS-managed keys and retained for **30 days**. The Seat-Lock Store is
  not backed up for long-term recovery; active holds can be reconstructed from `HOLD` rows
  where `status = 'Active'` if the cache restarts (meanwhile the API fails closed with `503`).
- **Erasure Survival on Restore:** A compact **Deletion Tombstone Log** (`user_id`, `erased_at`)
  is kept outside the primary DB backup so that if a historical snapshot is restored within the
  30-day window, anonymization is automatically re-applied before reopening traffic.
- **Audit Export (`C-3`):** Financial records (`TRANSACTION` joined with `TICKET` and `EVENT`)
  are exportable by fiscal period in signed CSV/JSON bundles for external accounting audits.

---

## 4. Consensus, Batching, Streaming & Consistency

Ticketium is engineered around one overriding trade-off: **never double-sell a seat or charge
a buyer without issuing a ticket (`NFR-6`, `NFR-7`), while serving high-demand ticket drops
below 300 ms p95 (`NFR-1`, `NFR-2`)**. Below is how data coordination, batching, streaming,
and consistency work together to meet both goals.

### 4.1 Consensus & Coordination

Rather than running custom application-level consensus protocols (Raft/Paxos) or distributed
Two-Phase Commit (2PC) across services, Ticketium delegates **consensus** to its managed
storage engines and uses **lightweight, single-authority coordination** at the application
layer:

| Mechanism | Where Applied | How Agreement Is Reached | Why This Instead of 2PC / Leader Election |
|-----------|---------------|--------------------------|-------------------------------------------|
| **Single-Slot Atomic Script** | Seat holds & 6-seat limit (`S1`) | All keys of an event share the `{eventId}` hash tag in one Seat-Lock Store cluster slot. One Lua script checks availability + buyer count and acquires all locks atomically. | Serializes competing buyers across all API instances in sub-millisecond time without multi-node locks or deadlocks on multi-seat holds (`A-12, A-13` vs. `A-13, A-12`). |
| **Database Row Locks & Compare-and-Set** | Hold insert vs. cancel (`S1`/`S6`); Expiry vs. late payment (`S4`); Event `ETag` (`PUT /events`) | `SELECT ... FOR SHARE` on `events`; conditional `UPDATE ... WHERE status='Active' AND expires_at + grace > now()` using the **DB clock**; `UPDATE events ... WHERE version = @etag`. | Single ACID authority resolves races deterministically (`1 row` wins, `0 rows` loses and compensates) without inter-instance coordination or synchronized wall clocks. |
| **Leaderless Competing Consumers (`SKIP LOCKED`)** | Expiry Sweeper (`S4`), Outbox Relay (`S5`), Saga Recovery (`S2`) | Every API instance runs the same worker query with `SELECT ... FOR UPDATE SKIP LOCKED LIMIT N`. | Eliminates leader election, split-brain risk, and failover lag; scales horizontally by adding API containers. |
| **Leases & Fencing Tokens** | Seat locks (`owner = holdId`), `CHECKOUT_SAGA` & `IDEMPOTENCY_KEY` (`locked_until`) | Releases/promotions succeed only if stored value matches `holdId`; crashed workers' rows become claimable via `UPDATE ... WHERE locked_until < now()`. | Prevents a slow or resurrected node from releasing another buyer's lock or double-running a saga. |
| **TCC + Orchestrated Saga (No 2PC)** | Checkout (`S2`: Gateway + DB + Lock Store) | *Try* (hold seats + authorize funds) → single local ACID **pivot transaction** (*Confirm*) → asynchronous *Capture* or *Cancel* (void + release). | The external Payment Gateway cannot participate in XA/2PC, and 2PC would hold seat locks across slow third-party calls (`CONCURRENCY_PATTERNS.md S2`). |
| **Storage-Layer HA Consensus** | Relational DB & Seat-Lock Store clusters | Managed synchronous standby failover (DB) and replication quorum / Sentinel (Lock Store). | Keeps complex consensus protocols inside battle-tested infrastructure rather than application code. |

### 4.2 Batching & Back-Pressure

Batching prevents database lock storms, respects external Payment Gateway rate limits, and
keeps WebSocket bandwidth bounded during high-demand drops:

| Pipeline | Batch Unit / Cadence | Concurrency & Back-Pressure Control | Failure & Resume Strategy |
|----------|----------------------|-------------------------------------|---------------------------|
| **Hold Expiry Sweeper (`S4`)** | Up to **100 expired holds** per `PeriodicTimer` tick (**every 5 s** per instance) | `FOR UPDATE SKIP LOCKED LIMIT 100` prevents instances from contending on the same rows. | If a node crashes mid-batch, uncommitted row locks roll back immediately; Seat-Lock Store TTL acts as an automatic safety net. |
| **Outbox Relay (`S5`)** | Bounded claim batch polled **every 1 s** | Producers feed a **bounded `Channel<T>`** consumed by a fixed worker pool; when consumers lag, the channel fills and the relay pauses claiming new rows (back-pressure). | Lease (`locked_until`) expires on crash; at-least-once redelivery is absorbed by `PROCESSED_MESSAGE`. |
| **Mass Refunds on Event Cancellation (`S6`)** | **100 transactions per batch**, ordered by `transaction_id` | Fixed pool of **max 8 parallel refund workers** behind a **separate bulkhead & circuit breaker** (isolated from live buyer checkouts). A **Barrier** waits for all 100 calls to finish before committing batch results. | Failed items are marked `RefundPending` and retried with exponential backoff; `REFUND_CHECKPOINT` resumes from `last_transaction_id` after restarts; `ref = transactionId` guarantees gateway idempotency. |
| **WebSocket Delta Coalescing (`S7`)** | All seat state changes per event buffered over **250 ms** | One coalesced `SeatsChanged` JSON payload per event every 250 ms; slow WebSocket clients with full send buffers are disconnected rather than growing server memory. | Reconnecting clients reload the full snapshot via `GET /events/{eventId}`. |
| **Data Retention Purger (§3.2)** | **1,000 rows per transaction** during off-peak schedule | Short transactions with brief pauses between chunks avoid table locks, replication lag, and autovacuum spikes. | Idempotent predicate (`WHERE expires_at < now()`) safely resumes on next scheduled run. |

### 4.3 Streaming & Event-Driven Data Flows

Ticketium separates **durable domain event streaming** (where no event may be lost) from
**real-time UI state streaming** (where low latency and high fan-out matter more than
guaranteed delivery of every intermediate delta):

```mermaid
flowchart LR
    subgraph write["Authoritative Write Path"]
        tx["ACID DB Commit<br/>(Booking / Payment / Catalog)"]
        outbox[("OUTBOX_MESSAGE")]
    end

    subgraph durable["Durable Stream — At-Least-Once → Effectively-Once"]
        relay["Outbox Relay<br/>(Poll 1s, SKIP LOCKED)"]
        bus{{"Internal Message Bus<br/>(Bounded Channel)"}}
        cat["Catalog Consumer<br/>(seats_remaining, SoldOut)"]
        notif["Notification Consumer<br/>(E-mail w/ idempotency key)"]
        rc["Refund Coordinator<br/>(Batched S6 refunds)"]
        pm[("PROCESSED_MESSAGE")]
    end

    subgraph realtime["Real-Time UI Stream — Best-Effort / Bounded Lag"]
        pub["Booking Holds/Releases +<br/>Realtime Hub TicketsIssued"]
        bp[("Pub/Sub Backplane<br/>seats:channel:{eventId}")]
        hub["Realtime Hub (All Instances)<br/>RWLock Snapshot + 250ms Coalescer"]
        ws(["Connected Buyers<br/>WSS /ws/events/{eventId}"])
    end

    tx -->|"Same ACID tx"| outbox
    outbox --> relay --> bus
    bus --> cat --> pm
    bus --> notif --> pm
    bus --> rc
    bus --> pub

    pub -->|"Publish SeatsChanged"| bp
    bp -->|"Fan-out to every instance"| hub
    hub -->|"Reactor I/O · 250ms coalesced JSON"| ws
```

| Stream | Transport | Delivery Guarantee | Ordering | Recovery on Loss / Lag |
|--------|-----------|--------------------|----------|------------------------|
| **Durable Domain Events** (`TicketsIssued`, `EventCancelled`, `RefundsCompleted`) | Transactional Outbox → Internal Message Bus (evolvable to Kafka/RabbitMQ, `ARCHITECTURE.md §7`) | **At-least-once** at transport, **effectively-once** at DB consumers via `PROCESSED_MESSAGE` and at external providers via idempotency keys (`messageId` / `transactionId`). | Per-event ordering not strictly required; consumers are idempotent and check authoritative DB state. | Relay lease expiry triggers automatic redelivery; bounded channel applies back-pressure. |
| **Real-Time Seat Updates** (`SeatsChanged`) | Seat-Lock Store Pub/Sub Backplane → WebSocket (`wss://.../ws/events/{eventId}`) | **At-most-once (best-effort)** — pub/sub does not persist missed frames. | Coalesced per-event deltas every 250 ms reflect latest seat state (`Available`, `Held`, `Sold`). | In-memory snapshot reloads from DB after 2 s TTL; disconnected clients fetch `GET /events/{eventId}` on reconnect; checkout always checks authoritative lock (`S1`). |

### 4.4 Consistency Model & Failure Trade-offs

Ticketium uses a **hybrid consistency model** tailored per operation (framed via **CAP / PACELC**):

| Operation / Read Path | Consistency Level | Authority | Max Staleness | Rationale |
|-----------------------|-------------------|-----------|---------------|-----------|
| **Acquire seat hold (`POST /events/{id}/holds`)** | **Linearizable / Atomic (CP)** | Seat-Lock Store Lua script + DB `FOR SHARE` check | `0` (strictly serialized) | Prevents double-holding and enforces the 6-seat buyer limit (`FR-9`, `NFR-6`). Fails closed (`503`) if lock store is unreachable. |
| **Confirm checkout / issue tickets (`POST /holds/{id}/payment`)** | **Strong ACID + Unique Index (CP)** | Relational DB pivot transaction (`ux_tickets_valid_seat`) | `0` | Money and tickets cannot tolerate split-brain or lost updates (`NFR-6`, `NFR-7`). |
| **Cancel event (`POST /events/{id}/cancellation`)** | **Strong ACID (CP)** | Relational DB event row lock (`S6`) | `0` | Guarantees cancellation executes once and serializes cleanly with concurrent holds and checkout pivots. |
| **Edit event (`PUT /events/{id}`)** | **Optimistic Concurrency (CAS)** | Relational DB `EVENT.version` (`If-Match` / `ETag`) | `0` on write | Prevents lost updates between concurrent organizer sessions (`412 precondition-failed`). |
| **Buyer order history (`GET /me/tickets`)** | **Read-Your-Own-Writes** | Relational DB primary | `0` after `201` | Buyer immediately sees newly issued tickets after checkout completes (`FR-14`). |
| **Seat map read (`GET /events/{id}`)** | **Eventual (Bounded Staleness, AP-leaning)** | Per-instance snapshot cache (double-checked lock, `S7`) | `≤ 2 s` TTL | Keeps p95 reads `< 300 ms` during drops (`NFR-1`). A stale read can only cause `409 seat-unavailable`, never a double-sale. |
| **Live WebSocket updates (`SeatsChanged`)** | **Eventual (Best-Effort)** | Pub/Sub backplane + 250 ms coalescer (`S7`) | `≤ 250 ms` typical | Smooth UI updates under thousands of concurrent connections without coupling write commits to slow browsers. |
| **Catalog `seats_remaining` & `SoldOut`, E-mails, Background Capture, Mass Refunds** | **Eventual (Convergent)** | Transactional Outbox + Retry/Reconciliation workers (`S2`, `S5`, `S6`) | Seconds (seconds–minutes for mass refunds) | Decouples checkout latency from side effects while guaranteeing eventual convergence via outbox, checkpoints, and reconciliation jobs. |

#### Failure-Mode Trade-offs (When a Partition or Outage Occurs)

| Failed Component | System Behavior | Consistency vs. Availability Choice |
|------------------|-----------------|-------------------------------------|
| **Seat-Lock Store unreachable** | `POST /events/{id}/holds` returns `503 service-unavailable`; never falls back to unlocked booking (`S1`). | **CP (Consistency over Availability):** Protects `NFR-6` (no double-selling). |
| **Relational DB unreachable** | All writes and non-cached reads return `503 service-unavailable`. | **CP:** Preserves durable ACID guarantees (`D-1`). |
| **External Payment Gateway slow / down** | Bulkhead / Circuit Breaker opens and returns `503 payment-unavailable` (`holdReleased: false`, hold kept until TTL); ambiguous `502`/`504` responses trigger background `Void` + release hold (`S2`). | **Safety over Immediate Settlement:** Never charges without a ticket; keeps holds during open-circuit outages so buyers can retry. |
| **Pub/Sub Backplane or E-mail Service down** | Checkout still succeeds (`201`); WebSocket deltas degrade to 2 s snapshot TTL refreshes (`S7`); e-mails queue in `OUTBOX_MESSAGE` and send once the provider recovers (`S5`). | **AP (Availability over Immediate Propagation):** Side effects never block or corrupt core booking state. |

---

## 5. Traceability Matrix

| Requirement / Document | Covered In This Document |
|------------------------|--------------------------|
| `SRS FR-1 – FR-16` | §1.1 Core ER Diagram, §2.1 Core Entity Descriptions |
| `SRS NFR-1, NFR-2` (300 ms p95 reads, ticket-drop scaling) | §2.3 Snapshot Cache, §4.2 Batching & Coalescing, §4.3 Streaming, §4.4 Bounded Staleness |
| `SRS NFR-3, NFR-4, NFR-5` (Security & anti-abuse) | §2.2 `SECURITY_AUDIT_LOG`, §2.3 Rate-Limit Keys, §3.1 Classification Tiers |
| `SRS NFR-6, NFR-7` (Strong booking consistency, resilient payments) | §2.4 `ux_tickets_valid_seat`, §4.1 Consensus & Coordination, §4.4 Failure Trade-offs |
| `SRS C-1` (PCI DSS — no raw card data) | §2.1 `TRANSACTION`, §3.1 Tier 0 Prohibited, §3.2 Disposal Schedule |
| `SRS C-2` (GDPR consent, DSAR, erasure) | §3.1 Tier 2 PII, §3.2 Retention Schedule, §3.3 Anonymization Flow, §3.4 Erasure Tombstone |
| `SRS C-3` (Financial record retention & audit export) | §2.1 `EVENT`/`HOLD`/`TRANSACTION`/`TICKET`, §3.2 7-Year Retention, §3.4 Audit Export |
| `SRS D-1, D-2` (ACID DB + TTL Lock Store) | §1.1–§1.2 Relational Schema, §2.3 Ephemeral Seat-Lock Store |
| `CONCURRENCY_PATTERNS.md S1–S7` | §1.2 Operational ER Diagram, §2.2–§2.3 Structures, §4.1–§4.4 Coordination/Batching/Streaming/Consistency |
| `SECURITY_MODEL.md` | §1.2 `SECURITY_AUDIT_LOG`, §3.1–§3.4 Classification, Secret Redaction & PII Isolation |
