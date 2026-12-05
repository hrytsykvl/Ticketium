# Ticketium: Analytics Model

This document defines the **product analytics** of Ticketium: which functional metrics the
team collects, how each one is calculated, which requirement it measures and which decision
it supports, and how the metrics combine into **funnels**. It answers the question *"do
buyers and organizers succeed with Ticketium, and where do they stop?"*.

Whether the servers, the database and the payment gateway work is a different question,
answered by the [Monitoring & Alerting Model](./MONITORING_MODEL.md). Operational metrics
(latency, 5xx, queue age) are not repeated here.

Summary: **15 metrics** in three areas and **3 funnels**:

- **A. Buyer acquisition and catalog** (`M-1xx`): how buyers arrive and find events.
- **B. Booking and checkout** (`M-2xx`): how holds turn into paid tickets ([FR-8 – FR-12](./SRS.md#32-functional-requirements)).
- **C. Organizers and event lifecycle** (`M-3xx`): how organizers sell their events.

## 1. Counting Rules

These rules apply to every metric and funnel below.

| Rule | Definition |
|------|------------|
| Reporting period | ISO calendar week in **UTC** (Monday 00:00 – Sunday 24:00). Dashboards also show a daily view; targets are reviewed weekly. |
| Cohort | A metric with a time window (M-105, funnels) assigns each unit to the week of its **first** step and is published only when the window has closed for the whole cohort, so the last weeks never look artificially low. |
| Buyer | A signed-in account with the `Buyer` role. Anonymous catalog traffic is counted only as totals (§6.2), never per person. |
| Excluded accounts | `Admin` accounts and accounts the administrator tagged as **internal** (team and QA accounts) are excluded from every metric. Staging and dev have their own databases, so test traffic never reaches production analytics ([Deployment §8](./DEPLOYMENT.md#8-environments)). |
| Organizer's own actions | Holds and purchases an organizer makes for **their own** event (`hold.user_id = event.organizer_id`) are excluded from buyer metrics (M-2xx, F-1); they are usually tests before sales open. |
| Sales phase | `drop` = the first **60 minutes** after `EVENT.sales_open_at`; `regular` = any later time. Every booking metric is split by this dimension, because a ticket drop behaves very differently from normal sales ([NFR-2](./SRS.md#331-performance)). |
| Device class | `mobile` / `tablet` / `desktop`, derived on the server from the `User-Agent` header. The raw header is never stored. |
| Money | Amounts are summed per `currency` (ISO 4217) and never converted; a dashboard shows one currency at a time. |
| Empty denominator | A ratio with a zero denominator shows **"no data"**, not 0% or 100%. |
| History older than 130 days | Raw `analytics_events` are kept 130 days (§7). Facts a metric needs from further back are read by the nightly job from the system of record instead: a buyer's **first purchase** from `TICKET` (2 years online), an event's **capacity**, `sales_open_at` and `starts_at` from `EVENT`, valid tickets of an event from `TICKET`. |
| Unit counted once | A buyer, hold or event is counted once per step even if the action is repeated (e.g. a retried payment with the same `Idempotency-Key` is one attempt, see [Concurrency Patterns S3](./CONCURRENCY_PATTERNS.md#3-s3-duplicate-and-retried-payment-requests)). |

## 2. Metric Summary

| ID | Metric | Unit | FR | Decision it supports |
|----|--------|------|----|----------------------|
| [M-101](#m-101) | New buyers | Account | FR-1, FR-3 | Is the user base growing; did a marketing campaign work |
| [M-102](#m-102) | Weekly active buyers | Buyer | FR-6, FR-7, FR-8, FR-14 | Do existing buyers come back, not only register |
| [M-103](#m-103) | Event view-to-hold rate | Buyer × event | FR-6, FR-7, FR-8 | Are event pages and the seat map convincing; which events need better presentation |
| [M-104](#m-104) | Zero-result search rate | Search | FR-6 | Is catalog search good enough; which filters fail |
| [M-105](#m-105) | 90-day repeat purchase rate | Buyer | FR-12, FR-14 | Do buyers buy again after their first event |
| [M-201](#m-201) | Hold success rate and rejection reasons | Hold attempt | FR-8, FR-9 | Are buyers losing seats to contention, limits or outages |
| [M-202](#m-202) | Hold-to-purchase conversion and release reasons | Hold | FR-8, FR-10, FR-11, FR-12 | Where held seats are lost: expiry, abandonment or payment failure |
| [M-203](#m-203) | Time from hold to completed payment | Paid hold | FR-8, FR-11, NFR-9 | Is the 10-minute hold too short or too long |
| [M-204](#m-204) | Payment authorization rate and decline categories | Payment attempt | FR-10, NFR-7 | Which declines to explain to buyers; whether to add a payment method or provider |
| [M-205](#m-205) | Seats per order | Paid hold | FR-8, FR-12 | Is the 6-seat limit right for group purchases |
| [M-301](#m-301) | Events created per active organizer | Event | FR-4 | Are organizers using Ticketium regularly |
| [M-302](#m-302) | Sell-through rate | Event | FR-4, FR-12, FR-13 | Are capacities and prices realistic; which events need promotion |
| [M-303](#m-303) | Time to sell out | Event | FR-12, NFR-2 | Which events will be ticket drops; when to pre-scale and open a waiting room |
| [M-304](#m-304) | Event cancellation rate and refund completion time | Event | FR-15, FR-16 | How often buyers are hit by cancellations; is the refund process fast enough |
| [M-305](#m-305) | Net ticket revenue (GMV) | Currency | FR-10, FR-12, FR-15 | The overall business result per week, organizer and venue |

## 3. Metric Definitions

Event names in the *Source* column are defined in the [event catalog](#62-event-catalog).

### A. Buyer acquisition and catalog

| ID | Metric | How it is calculated | Dimensions | Source | Decision |
|----|--------|----------------------|------------|--------|----------|
| <a id="m-101"></a>M-101 | New buyers | Count of accounts created in the week (`user_registered`). | Week, device class | `user_registered` | Growth of the user base; compared before and after a campaign or a big on-sale. |
| <a id="m-102"></a>M-102 | Weekly active buyers | Count of distinct buyers with at least one **meaningful action** in the week: signed-in event view, hold attempt, payment attempt or opening *My tickets*. Signing in alone does not count. | Week, new (registered this week) / returning, device class | `event_viewed` (signed in), `hold_requested`, `payment_attempted`, `my_tickets_viewed` | Shows whether buyers return. Growing M-101 with flat M-102 means people register for one event and leave. |
| <a id="m-103"></a>M-103 | Event view-to-hold rate | 100% × distinct (buyer, event) pairs with a `hold_created` within 24 h after their first signed-in `event_viewed` of that event / all (buyer, event) pairs with a signed-in `event_viewed`. | Week, event, venue, sales phase, device class | `event_viewed`, `hold_created` | A low rate for one event points at its page (price, description, seat map); a low rate for all events on `mobile` points at the mobile seat map (SRS §3.1.1). |
| <a id="m-104"></a>M-104 | Zero-result search rate | 100% × `events_searched` with `result_count = 0` / all `events_searched` with at least one filter. Only the **kind** of filter is stored (`q`, `venueId`, `from`/`to`), never the search text. | Week, filter kinds used | `events_searched` | High values for `q` mean name search is too strict (e.g. no fuzzy matching); for `from`/`to` they mean buyers look for dates with no events. |
| <a id="m-105"></a>M-105 | 90-day repeat purchase rate | 100% × buyers of the cohort (week of their **first** purchase ever) with another `tickets_issued` for a **different event** within 90 days / all buyers of the cohort. Whether a purchase is the buyer's first is checked against `TICKET`, not against `analytics_events`, which would forget purchases older than 130 days. | Cohort week, first event's venue | `tickets_issued`, `TICKET` | Loyalty. A low rate means buyers come for one event and do not discover others; leads to work on recommendations and e-mails. |

### B. Booking and checkout

| ID | Metric | How it is calculated | Dimensions | Source | Decision |
|----|--------|----------------------|------------|--------|----------|
| <a id="m-201"></a>M-201 | Hold success rate and rejection reasons | 100% × `hold_requested` with `outcome = created` / all `hold_requested`. Rejections are split by `outcome`: `seat_unavailable` (409), `hold_limit_exceeded` (422), `event_not_on_sale` (409), `rate_limited` (429), `unavailable` (503). Validation errors (400) are excluded: they are client bugs, not buyer behavior. | Week, event, sales phase, outcome, seats requested | `hold_requested` | `seat_unavailable` during a drop is expected; outside a drop it means the seat map is stale ([FR-13](./SRS.md#32-functional-requirements), S7). Many `hold_limit_exceeded` support raising the limit (see M-205). `unavailable` is lost revenue caused by the platform. |
| <a id="m-202"></a>M-202 | Hold-to-purchase conversion and release reasons | 100% × holds that reached `Paid` / all holds created, counted when the hold reached its final status. Unpaid holds are split by `end_reason`: `Expired` (hold status `Expired`), or the `release_reason` of a `Released` hold: `Buyer` (released by the buyer), `PaymentFailed`, `EventCancelled` ([Data Model §2.1](./DATA_MODEL.md#4-hold)). | Week of hold creation, event, sales phase, device class, end reason | `hold_created`, `tickets_issued`, `hold_ended` | Many `Expired` holds mean buyers do not finish in 10 minutes (compare with M-203) or that seats are hoarded ([TH-201](./SECURITY_MODEL.md#4-minimal-mitigation-plan-top-12-critical--high-threats)). Many `PaymentFailed` holds lead to M-204. |
| <a id="m-203"></a>M-203 | Time from hold to completed payment | Distribution (p50, p90, p99) of `tickets_issued.occurred_at − hold_created.occurred_at` for paid holds, in seconds. | Week, sales phase, device class, payment attempts needed (1 / 2+) | `hold_created`, `tickets_issued` | If p90 is close to 600 s, the 10-minute hold ([FR-8](./SRS.md#32-functional-requirements)) is too short for many buyers; if p99 is far below it, a shorter hold would free seats faster during drops. Also checks NFR-9 (checkout in four steps). |
| <a id="m-204"></a>M-204 | Payment authorization rate and decline categories | 100% × `payment_attempted` with `outcome = authorized` / all `payment_attempted`. Failures are split by `outcome`: `declined` (402, further by `decline_category`: `insufficient_funds`, `card_expired`, `fraud_suspected`, `do_not_honor`, `other`), `payment_unavailable` (503, breaker open), `gateway_error` (502), `gateway_timeout` (504), `hold_expired` (410). | Week, sales phase, outcome, decline category, device class, currency | `payment_attempted` | Platform-caused failures (`payment_unavailable`, `gateway_*`) are the cost of gateway outages and justify a second provider ([RMA §5](./RMA.md#5-act-work-items), *Payment gateway outage*). High `insufficient_funds` or `card_expired` lead to clearer messages in the SPA; high `fraud_suspected` is checked with the gateway. |
| <a id="m-205"></a>M-205 | Seats per order | Distribution of `seat_count` (1–6) over paid holds, and the share of paid holds with exactly 6 seats. | Week, event, sales phase | `tickets_issued` | If many orders hit 6 and M-201 shows `hold_limit_exceeded`, groups are being split; consider a higher limit for selected events. If almost all orders are 1–2 seats, the limit can be lowered during drops against scalping. |

### C. Organizers and event lifecycle

| ID | Metric | How it is calculated | Dimensions | Source | Decision |
|----|--------|----------------------|------------|--------|----------|
| <a id="m-301"></a>M-301 | Events created per active organizer | Count of `event_created` in the week / count of distinct organizers with at least one action in the week (create, edit, cancel an event). | Week, organizer tenure (first 90 days / later) | `event_created`, `event_updated`, `event_cancelled` | Shows whether organizers use Ticketium for all their events. A drop after the first 90 days suggests problems in the organizer experience. |
| <a id="m-302"></a>M-302 | Sell-through rate | 100% × valid tickets sold / venue capacity, measured at two moments: **24 h after `sales_open_at`** and **at `starts_at`**. Cancelled events are excluded. | Event, venue, organizer, price band | `event_started`; capacity from `EVENT`, valid tickets from `TICKET` (events are often created more than 130 days before they start) | Low sell-through at the start shows over-sized capacity or too high a price; organizers see it on their own events. The 24-hour value is an early warning that still leaves time to promote the event. |
| <a id="m-303"></a>M-303 | Time to sell out | `event_sold_out.occurred_at − sales_open_at` per event that sold out; share of events selling out within 1 h. | Week of `sales_open_at`, venue, capacity band | `event_sold_out` | Events that sell out in minutes are ticket drops. Their history guides when to pre-scale the API ([Deployment §8](./DEPLOYMENT.md#8-environments)) and enable the waiting room ([Deployment §7](./DEPLOYMENT.md#7-security-controls-in-the-infrastructure), [RMA §5](./RMA.md#5-act-work-items), *Traffic spike*). |
| <a id="m-304"></a>M-304 | Event cancellation rate and refund completion time | (a) 100% × events cancelled after `sales_open_at` / events whose sales opened in the period. (b) Distribution of `refunds_completed.occurred_at − event_cancelled.occurred_at` (p50, p95) and the number of tickets refunded. | Month, organizer, venue | `event_cancelled`, `refunds_completed` | (a) A high rate for one organizer is a business or trust problem ([TH-303](./SECURITY_MODEL.md#33-wf-3-organizer-event-lifecycle--mass-refund-cancellation)). (b) Long refund times mean the batch size or the refund bulkhead (S6) should be revisited; buyers wait for their money. |
| <a id="m-305"></a>M-305 | Net ticket revenue (GMV) | Σ `amount` of `tickets_issued` in the week − Σ `amount` refunded (`refunds_completed`) in the same week, per currency. | Week, currency, organizer, venue, sales phase | `tickets_issued`, `refunds_completed` | The main business result. It is product analytics, not accounting: the financial records of truth stay in `TRANSACTION` ([C-3](./SRS.md#34-compliance)). |

## 4. Funnels

Funnels count **the same unit** moving through ordered steps within a time window. Let
`N1 … Nk` be the number of units that reached a step **and all steps before it**, so
`Nk ≤ … ≤ N1`. The conversion of a step is `100% × N(i+1) / N(i)`; the overall conversion is
`100% × Nk / N1`. They are not ratios of independent event counters.

No targets are set before real data exists; the drop-off notes are hypotheses to check first.

### 4.1 F-1: Buyer Checkout Funnel (event view → tickets)

**Unit:** a (buyer, event) pair. **Start:** the buyer's first signed-in `event_viewed` of that
event. **Window:** 24 hours. **Split by:** sales phase (`drop` / `regular`), device class.

```mermaid
flowchart LR
    S1["1. Viewed event<br/>event_viewed"] --> S2["2. Tried to hold<br/>hold_requested"]
    S2 --> S3["3. Hold placed<br/>hold_created"]
    S3 --> S4["4. Submitted payment<br/>payment_attempted"]
    S4 --> S5["5. Tickets issued<br/>tickets_issued"]
    S5 --> S6["6. Opened My tickets<br/>my_tickets_viewed"]
```

| Step | Event and condition | FR | Explained by |
|------|---------------------|----|--------------|
| 1. Viewed event | `event_viewed` by a signed-in buyer | FR-6, FR-7 | M-102 |
| 2. Tried to hold seats | `hold_requested` for this event (any outcome except 400) | FR-7, FR-8 | M-103 |
| 3. Hold placed | `hold_requested` with `outcome = created` | FR-8, FR-9 | M-201 |
| 4. Submitted payment | First `payment_attempted` for a hold of this pair | FR-10 | M-202, M-203 |
| 5. Tickets issued | `tickets_issued` for a hold of this pair | FR-12 | M-204, M-205 |
| 6. Opened *My tickets* | `my_tickets_viewed` after step 5, within the window | FR-14, FR-16 | M-102 |

A buyer who gets `409 seat-unavailable` and then holds other seats passes step 3 with the
second attempt; several holds of the same pair count once. Buyers who browse anonymously and
sign in later start the funnel at their first **signed-in** view, so step 1 under-counts
anonymous interest; the anonymous view totals (§6.2) show its size.

**Expected drop-off (hypotheses):**

- **1 → 2:** normal browsing; compare with M-103 per event. A much lower rate on `mobile` points at the seat map.
- **2 → 3:** in the `drop` phase mostly `seat_unavailable` (contention, expected); in the `regular` phase a large loss means a stale seat map or an outage (`unavailable`). M-201 shows which.
- **3 → 4:** buyers who hold seats and never pay: hoarding bots ([TH-201](./SECURITY_MODEL.md#4-minimal-mitigation-plan-top-12-critical--high-threats)) or buyers comparing prices. M-202 `Expired` / `Buyer` shows which.
- **4 → 5:** declines and gateway problems, M-204.
- **5 → 6:** many buyers rely on the e-mail with tickets (FR-16) and never open *My tickets*; this step shows whether the SPA ticket view is needed on event day.

### 4.2 F-2: New Buyer Activation Funnel (sign-up → first purchase)

**Unit:** a buyer. **Start:** `user_registered`. **Window:** 30 days. **Cohort:** week of
registration. **Split by:** device class at registration.

| Step | Event and condition | FR | Explained by |
|------|---------------------|----|--------------|
| 1. Registered | `user_registered` | FR-1 | M-101 |
| 2. Signed in | First `user_signed_in` (the automatic sign-in after sign-up counts) | FR-2 | — |
| 3. Viewed an event | First signed-in `event_viewed` | FR-6, FR-7 | M-102 |
| 4. Placed a first hold | First `hold_created` | FR-8 | M-103, M-201 |
| 5. First purchase | First `tickets_issued` | FR-10, FR-12 | M-202, M-204 |
| 6. Second purchase | `tickets_issued` for a different event (window for this step: 90 days, see M-105) | FR-12 | M-105 |

Step 6 uses the longer 90-day window of M-105 and is published separately, so the 30-day
funnel can be reported a month after registration.

**Expected drop-off (hypotheses):** most buyers register to buy for one specific event, so
3 → 4 and 4 → 5 should be high; a low 1 → 3 means sign-up happens before the buyer has chosen
an event (e.g. a forced sign-in too early). A low 5 → 6 is the loyalty problem of M-105.

### 4.3 F-3: Organizer Funnel (Organizer role → held event)

**Unit:** an organizer. **Start:** `organizer_role_granted`. **Window:** 120 days (events are
usually announced weeks before they take place). **Cohort:** month the role was granted.

| Step | Event and condition | FR | Explained by |
|------|---------------------|----|--------------|
| 1. Became an organizer | `organizer_role_granted` | FR-3 | — |
| 2. Created a first event | First `event_created` | FR-4 | M-301 |
| 3. Sales opened | `sales_open_at` of one of their events passed and the event was not cancelled before it (`event_sales_opened`) | FR-4, FR-6 | — |
| 4. First ticket sold | First `tickets_issued` for one of their events | FR-12 | M-302 |
| 5. Event half sold | Sell-through ≥ 50% for the same event before `starts_at` | FR-12 | M-302, M-303 |
| 6. Event took place | `event_started` for the same event without cancellation | FR-4, FR-15 | M-304 |

From step 4 on, the steps refer to **the same event**; if the organizer has several events,
one complete chain is enough.

**Expected drop-off (hypotheses):** 1 → 2 is the onboarding of organizers (venues are set up
by an administrator, FR-5, which can block the first event); 3 → 4 means the event is not
promoted or not found (compare M-104); 5 → 6 is cancellations (M-304).

## 5. Traceability

| Requirement | Metrics | Funnels |
|-------------|---------|---------|
| FR-1, FR-2, FR-3 | M-101, M-102 | F-2 steps 1–2, F-3 step 1 |
| FR-4 | M-301, M-302, M-304 | F-3 steps 2–3, 6 |
| FR-6, FR-7 | M-102, M-103, M-104 | F-1 steps 1–2, F-2 step 3 |
| FR-8, FR-9 | M-201, M-202, M-203, M-205 | F-1 steps 2–3, F-2 step 4 |
| FR-10, FR-11 | M-202, M-203, M-204 | F-1 step 4 |
| FR-12 | M-105, M-205, M-302, M-303, M-305 | F-1 step 5, F-2 steps 5–6, F-3 steps 4–5 |
| FR-13 | M-201 (`seat_unavailable` outside drops), M-302 | — |
| FR-14, FR-16 | M-102 | F-1 step 6 |
| FR-15 | M-304, M-305 | F-3 step 6 |
| NFR-2 | M-201, M-303 (split by sales phase) | F-1 (`drop` split) |
| NFR-9 | M-203 | F-1 steps 3–5 |

FR-5 (venues) is administered outside API v1 and has no buyer-facing metric.

## 6. How the Data Is Collected

### 6.1 Principles

- **Server-side only.** The API records analytics; the SPA has no analytics script, no
  analytics cookies and no fingerprinting. Every event in the catalog is a fact the API
  already knows while serving a request or running a background worker.
- **Same transaction as the state change.** Events that describe a state change (`hold_created`,
  `tickets_issued`, `hold_ended`, `event_cancelled`, …) are inserted into `analytics_events`
  **in the same database transaction** as the change itself, exactly like the
  [transactional outbox](./CONCURRENCY_PATTERNS.md#5-s5-ticket-issuance-side-effects). If the
  change is rolled back, the event disappears with it; a retried request that changes nothing
  (idempotent replay, S3) writes nothing. Business counts therefore match the system of record.
- **Rejected attempts and views are best-effort.** A rejected hold or payment rolls its
  transaction back, and page views change no state, so `hold_requested` (non-`created`
  outcomes), `payment_attempted` (failures), `event_viewed`, `events_searched` and
  `my_tickets_viewed` are written after the response outcome is known, through a bounded
  in-process buffer that flushes in batches every 5 s. Under overload the buffer drops events
  rather than slowing requests ([NFR-2](./SRS.md#331-performance)); dropped events are counted
  by a monitoring metric, so a gap in analytics is visible.
- **No analytics on the hot path of a drop.** A batch insert of the buffer is one statement per
  pod every 5 s, so analytics adds no per-request database round trip during a ticket drop.

```mermaid
flowchart LR
    subgraph pod["Ticketium API pod (every instance)"]
        h["Request handlers<br/>Booking · Payment · Catalog · Identity"]
        w["Background workers<br/>expiry sweeper · saga · refunds"]
        buf["Bounded analytics buffer<br/>(views, rejected attempts)<br/>flush every 5 s"]
    end

    db[("PostgreSQL<br/>analytics_events")]
    agg[("PostgreSQL<br/>analytics_daily<br/>(aggregates)")]
    job["Nightly aggregation job<br/>(Kubernetes CronJob, 02:00 UTC)"]
    graf["Azure Managed Grafana<br/>product dashboards"]

    h -->|"state change: same ACID transaction"| db
    w -->|"same ACID transaction"| db
    h -->|"views, rejections"| buf -->|"batch insert"| db
    db --> job --> agg
    agg -->|"read-only role"| graf
```

The **nightly aggregation job** computes daily and weekly aggregates and closed cohorts from
`analytics_events` into `analytics_daily`, idempotently (`INSERT … ON CONFLICT DO UPDATE` per
day and dimension set), so a rerun after a failure gives the same result. Dashboards read only
the aggregates, through a read-only database role, so analytics queries never compete with
booking for the primary's resources during the day. Grafana reaches PostgreSQL through a
managed private endpoint; it is the same Grafana workspace that shows the monitoring
dashboards ([Monitoring §2](./MONITORING_MODEL.md#2-stack-and-collection)).

### 6.2 Event Catalog

Every event row has: `id` (uuid), `name`, `occurred_at` (UTC, database clock), `user_id`
(nullable), `device_class`, `sales_phase` (for booking events) and a small `props` object whose
keys are **fixed per event** (listed below). Unknown keys are rejected by the writer.

| Event | Written by / when | How | `props` |
|-------|-------------------|-----|---------|
| `user_registered` | Identity, `POST /auth/sign-up` → 201 | Same tx | — |
| `user_signed_in` | Identity, `POST /auth/sign-in` → 200 | Same tx as the `SECURITY_AUDIT_LOG` row with action `SignIn` (the JWT itself is stateless) | — |
| `organizer_role_granted` | Admin role change | Same tx | — |
| `event_viewed` | Catalog, `GET /events/{eventId}` → 200 | Buffer. Anonymous views: only a per-event per-hour counter, no row per view | `event_id` |
| `events_searched` | Catalog, `GET /events` → 200 with at least one filter | Buffer | `filter_kinds[]`, `result_count` |
| `hold_requested` | Booking, `POST /events/{eventId}/holds` (any outcome except 400) | Same tx for `created`, buffer otherwise | `event_id`, `seats_requested`, `outcome` |
| `hold_created` | Booking, hold committed | Same tx | `event_id`, `hold_id`, `seat_count` |
| `hold_ended` | Booking / expiry sweeper / cancellation, hold → `Released` or `Expired` | Same tx | `hold_id`, `end_reason` (`Expired`, or the hold's `release_reason`) |
| `payment_attempted` | Payment, `POST /holds/{holdId}/payment` (first attempt per `Idempotency-Key`) | Same tx for `authorized`, buffer otherwise | `hold_id`, `outcome`, `decline_category` |
| `tickets_issued` | Payment saga pivot (S2) | Same tx | `event_id`, `hold_id`, `seat_count`, `amount`, `currency` |
| `my_tickets_viewed` | `GET /me/tickets` → 200 | Buffer | — |
| `event_created` / `event_updated` | Catalog, `POST` / `PUT /events…` | Same tx | `event_id`, `venue_id`, `capacity`, `price_band` |
| `event_sales_opened` | Nightly job, for events whose `sales_open_at` passed while `Active` | Same tx as the aggregate | `event_id` |
| `event_sold_out` | Catalog consumer, event → `SoldOut` (S5) | Same tx | `event_id` |
| `event_cancelled` | Catalog, `POST /events/{eventId}/cancellation` → 201 | Same tx | `event_id`, `tickets_affected` |
| `refunds_completed` | Refund coordinator, `REFUND_CHECKPOINT` → `Completed` (S6) | Same tx | `event_id`, `tickets_refunded`, `amount`, `currency` |
| `event_started` | Nightly job, for events whose `starts_at` passed while not cancelled | Same tx as the aggregate | `event_id`, `tickets_valid` |

`price_band` is one of `free`, `<20`, `20–50`, `50–100`, `>100` in the event's currency, so
exact prices are not needed for dimensions.

## 7. Personal Data and Retention

Analytics needs to know **how many** people did something and **at which step**, not **who**
they are. The rules below follow the [Data Model classification](./DATA_MODEL.md#3-data-classification--retention-policy).

- **Never collected:** e-mail, password or tokens, `paymentToken`, card data, IP address, the
  full `User-Agent`, search text, seat labels, cancellation reasons, Problem Details texts.
- **Identifiers:** only internal random UUIDs (`user_id`, `event_id`, `hold_id`), with no
  meaning outside Ticketium. Raw events are therefore **pseudonymous personal data (Tier 2)**:
  they are kept short and are covered by GDPR requests.
- **No consent banner is needed:** there are no analytics cookies or client-side trackers; the
  processing is server-side, limited to improving the service, and described in the privacy
  notice (legitimate interest, [C-2](./SRS.md#34-compliance)).

| Data | Classification | Retention | Disposal |
|------|----------------|-----------|----------|
| `analytics_events` (raw, with `user_id`) | Tier 2, pseudonymous | **130 days**: the longest window (F-3, 120 days) plus 10 days, so the nightly job closes every cohort before its first events are purged (M-105 and F-2 step 6 need 90 days) | Nightly chunked `DELETE`, 1,000 rows per transaction, like the other purgers ([Data Model §4.2](./DATA_MODEL.md#42-batching--back-pressure)) |
| Anonymous view counters | Tier 4 | 130 days | Same purger |
| `analytics_daily` aggregates without a person dimension | Tier 4, anonymous (counts only, no identifiers) | No limit | — |
| `analytics_daily` rows with the `organizer` dimension (M-302, M-304, M-305) | Tier 2: the organizer's `user_id` identifies a person | While the organizer's account exists | Deleted by the GDPR erasure job; the same numbers stay in the rows without the organizer dimension |

- **GDPR erasure** ([Data Model §3.3](./DATA_MODEL.md#33-gdpr-erasure-vs-financial-record-keeping)):
  when an account is erased, its rows in `analytics_events` are deleted in the same job that
  anonymizes the user. Contributions already in `analytics_daily` stay, because aggregates
  contain only numbers from which no person can be identified; the exception is rows with the
  `organizer` dimension, which are deleted when that organizer's account is erased. A data-subject access request
  exports the user's raw analytics events together with the rest of their data.
- **Backups** contain the analytics tables and follow the same restore rule as all other data:
  deletion tombstones are re-applied after a point-in-time restore
  ([Deployment §6](./DEPLOYMENT.md#6-disaster-recovery)).

## 8. Validating the Model

- **Reconciliation.** Weekly, the job compares `tickets_issued` counts and amounts with
  `TICKET` and `TRANSACTION` rows of the same week; any difference is a bug in the writer,
  because both are written in one transaction.
- **Buffer loss.** The monitoring metric of dropped buffered events must stay at 0 outside
  overload; when it is not 0, view-based metrics (M-102, M-103, M-104, F-1 step 1) for that
  period are marked as incomplete on the dashboard.
- **Staging test.** Before release, an end-to-end test on staging walks a buyer through F-1 and
  F-2 and an organizer through F-3 and checks that the aggregates show exactly one unit at
  every step.
