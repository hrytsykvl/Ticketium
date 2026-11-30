# Ticketium: Resiliency Model

This document models how Ticketium behaves when its parts fail, using **RMA (Resilience
Modeling and Analysis)**, a method adapted from FMEA (Failure Mode and Effects Analysis) for
cloud services. RMA does not try to prevent every failure; it assumes failures happen and
looks for ways to shorten the time to detect them and the time to restore service (TTD, TTR).

RMA has four phases, and this document follows them:

1. **Pre-work**: draw the Component Interaction Diagram (CID) and list its interactions.
2. **Discover**: for every interaction, list the failures that can happen and the system's response.
3. **Rate**: rate the impact and likelihood of each failure to get its risk.
4. **Act**: turn high and medium risks into work items.

The full failure model, with every rating and the risk formula, is kept in the
[RMA workbook](./RMA_WORKBOOK.xlsx) (sheets *Interactions* and *Failure Model*). This
document summarizes it: **8 interactions** and **31 failures** (at least
three per interaction).

## 1. Component Interaction Diagram (CID)

The CID shows every resource of the service and every interaction between them. Each arrow
goes from the caller to the resource and carries the number of its interaction; the number is
the interaction's ID in the workbook. Following the RMA guidance, the diagram shows instance
counts and the SLAs of external dependencies but no hardware (disks, switches, load
balancers): a hardware failure shows up in an interaction as an error or no response anyway.

```mermaid
flowchart LR
    Users([Buyers, organizers,<br/>admins])
    SPA[Web SPA<br/>in the browser]

    subgraph Region[Cloud region · 3 availability zones]
        subgraph API[Ticketium API · N ≥ 3 instances, one or more per zone · yield: rate limiter · cache: seat map]
            Booking[Booking]
            Payment[Payment]
            Notify[Notification]
            RT[Realtime Hub]
            Relay[Outbox Relay<br/>background worker]
        end
        Bus{{Message Bus}}
        DB[(Relational DB<br/>primary + hot standby<br/>incl. outbox, saga state)]
        Lock[(Seat-Lock Store<br/>locks with TTL + pub/sub backplane<br/>primary + async replica)]
    end

    PG[[Payment Gateway<br/>external · SLA 99.95% · yield]]
    Mail[[E-mail Service<br/>external · SLA 99.9% · yield]]

    Users --> SPA
    SPA -->|"1 · REST over HTTPS · cert"| API
    Booking -->|"2 · acquire / release locks · cert"| Lock
    API -->|"3 · SQL"| DB
    Payment -->|"4 · authorize / capture / void · cert"| PG
    Notify -->|"5 · send e-mail · cert"| Mail
    SPA -->|"6 · WebSocket"| RT
    Booking -->|"7 · publish seat changes"| Lock
    RT -->|"7 · subscribe"| Lock
    Relay -->|"8 · publish events"| Bus
```

| Mark | Meaning |
|------|---------|
| `1`–`8` | Interaction ID: one row in the *Interactions* sheet. |
| `cert` | The interaction depends on a certificate or a secret (TLS, API key, store password). Expired, untrusted or rotated credentials break it. |
| `yield` | **Yield**: the resource throttles callers (rate limiter, provider quotas), so the caller must handle `429`. |
| `cache` | Local cache used to keep serving when a dependency is slow or down. |
| N ≥ 3 instances | Every module runs in every API instance (modular monolith); losing one instance costs about 1/N of the capacity. |

Calls between modules inside one instance (e.g. Payment → Booking, Message Bus →
Notification) are in-process calls. They fail only together with the instance, which is
covered by interactions 1 and 3, so they are not numbered.

## 2. Pre-work: Interactions

| ID | Interaction | Description |
|----|-------------|-------------|
| 1 | Web SPA → Ticketium API | The SPA calls the REST API over HTTPS (TLS certificate, JWT bearer token) through the load balancer; a rate limiter at the entry throttles requests (Yield). Every API instance serves every module. |
| 2 | Booking → Seat-Lock Store | The Booking module acquires seat locks with a TTL when a hold is created, releases them on cancel, expiry or compensation, and promotes them to sold when the booking is confirmed. |
| 3 | API modules & Workers → Relational DB | All modules and background workers read and write the system of record: events, holds, tickets, transactions, checkout saga state, idempotency keys and the transactional outbox. |
| 4 | Payment → Payment Gateway | The Payment module authorizes, captures, voids and refunds payments in the external gateway over HTTPS with an API key and an idempotency key, behind a bulkhead and a circuit breaker. The gateway throttles (Yield). |
| 5 | Notification → E-mail Service | The Notification module, triggered by outbox events, sends tickets, payment receipts and cancellation notices through the external e-mail service API. The service throttles (Yield). |
| 6 | Web SPA → Realtime Hub | The SPA keeps a WebSocket connection to the Realtime Hub of one API instance to receive live seat-availability updates for the event it shows. |
| 7 | Booking & Realtime Hub → Pub/Sub Backplane | Seat changes are published to the pub/sub backplane (hosted in the seat-lock store); every instance's hub subscribes and pushes them to its own WebSocket connections. |
| 8 | Outbox Relay → Message Bus | The outbox relay worker reads committed outbox rows and publishes them to the internal message bus; subscribers (Catalog, Payment, Notification, Realtime Hub) process them at least once. |

## 3. Discover: Failures and Responses

Failures are grouped by category, in the order a caller meets them when component A calls
resource B: does B exist (**Non Existence**), is the call allowed (**BadAuth**), does B answer
in time (**Latency**), is the answer correct (**Incorrectness**), and does B have enough
capacity (**Degradation**). A failure describes the behavior the caller sees, not its root cause:
a crashed process, a broken network link and an update in progress all look like "no response".

### 1. Web SPA → Ticketium API

| Failure | Description | Response |
|---------|-------------|----------|
| **Non Existence::DNS failure or no healthy instance** | The API host name does not resolve (DNS outage, record deleted) or the load balancer has no healthy instance behind it, so the SPA cannot reach the API at all. | SPA shows a "service unavailable" page and retries with exponential backoff. External synthetic probe raises a SEV1 alert. DNS records are managed as code with a low TTL; readiness probes (/health/ready) put recovered instances back behind the load balancer automatically. |
| **BadAuth::Expired TLS certificate or JWT signing key** | The public TLS certificate expired, or the JWT signing key was rotated without publishing the new key, so browsers reject the connection or every request gets 401. | cert-manager renews the certificate 30 days before expiry and an alert fires 14 days before. Signing keys rotate with an overlap (old and new key both valid). On 401 the SPA refreshes the token once and then sends the user to sign-in. |
| **Degradation::Traffic spike at sales opening** | Thousands of buyers open a popular event when sales start (ticket drop); request rate exceeds what the instances can serve and response times grow. | Rate limiter returns 429 + Retry-After; a seat that is already held returns 409 at once (balking) without waiting. The seat map is served from cache. Autoscaling (HPA on CPU and RPS) adds instances; alert on p95 latency and the 429 rate. |
| **Latency::Instance hangs or responds slowly** | One API instance stops responding in time (thread-pool starvation, long GC pause, deadlock); its share of requests times out. | SPA uses a 10 s timeout and retries idempotent GETs; POST /holds/{holdId}/payment carries an Idempotency-Key, so a payment retry is safe. The readiness probe fails and the load balancer removes the instance; the liveness probe restarts it. |
| **Incorrectness::Incompatible API version** | After a deployment an SPA bundle still cached in the browser sends requests the new API version does not accept (renamed field, removed endpoint) and receives 400 Problem Details. | API changes are backward compatible for one release (expand/contract). The SPA checks the API version header and reloads itself when it is outdated. Alert on a jump in 400 responses after a release. |

### 2. Booking → Seat-Lock Store

| Failure | Description | Response |
|---------|-------------|----------|
| **Non Existence::Seat-lock store unavailable** | The seat-lock store is down, being failed over or unreachable from the API instances; no seat lock can be acquired or released. | Fail closed: POST /events/{eventId}/holds returns 503 + Retry-After and a seat is never sold without a lock. Existing holds keep their database record and expire by TTL. Readiness reports degraded; alert on the 503 spike. |
| **BadAuth::Store credentials or certificate rejected** | The store password/ACL was rotated or its TLS certificate expired, and every command fails with an authentication error. | Same fail-closed 503 as above. Credentials come from the secret store and are rotated with two valid credentials at once; any authentication error raises a SEV1 alert. |
| **Latency::Lock command timeout** | The store is overloaded or the network is partitioned; a lock command times out and its result is unknown (the lock may or may not have been taken). | 200 ms command timeout. On timeout the hold is treated as not acquired: locks are released with fencing by owner id (only the owner may delete), and the TTL frees any orphaned lock. The buyer gets 503 and retries. |
| **Incorrectness::Seat lock lost while the hold is active** | A failover of the asynchronously replicated store loses recent writes, so a seat lock disappears while its hold is still active and another buyer can lock the same seat. | The database is the final arbiter: a unique index on valid tickets (event_id, seat_label) rejects a second sale, and confirm checks that the hold is Active and not expired, so the second confirm fails and its authorization is voided. A reconciliation job compares locks with active holds after every failover. |

### 3. API modules & Workers → Relational DB

| Failure | Description | Response |
|---------|-------------|----------|
| **Non Existence::Primary database down** | The primary database server fails or is restarted; connections are refused until the standby takes over. | Automatic failover to the hot standby (synchronous replica) behind the same listener name. The data-access layer retries transient errors; during the failover the API returns 503 + Retry-After and readiness fails. SEV1 alert. |
| **Latency::No response mid-checkout** | An API instance crashes or loses its connection in the middle of a checkout, between saga steps; the open transaction is rolled back. | Saga state is stored in checkout_sagas in the same transaction as each step; the recovery worker resumes or compensates from the last step. The client retries with the same Idempotency-Key and gets the stored result. |
| **Degradation::Connection pool exhausted** | During a ticket drop many requests wait for connections or for row locks on the same event; queries time out. | Bounded connection pool with a short wait timeout; optimistic concurrency (version / ETag) instead of long row locks; seats_remaining is updated asynchronously by the Catalog from bus events. Alert on pool wait time and deadlocks. |
| **Incorrectness::Schema does not match the code** | A migration was not applied, or new code runs against the old schema during a rolling deployment; queries fail with invalid column or constraint errors. | Expand/contract migrations applied before rollout; a startup check compares the schema version and keeps the instance not ready on mismatch; the deployment is rolled back automatically when readiness fails. |

### 4. Payment → Payment Gateway

| Failure | Description | Response |
|---------|-------------|----------|
| **Latency::Authorize timeout** | The gateway does not answer an authorize request in time; the payment may or may not have been authorized. | 10 s timeout, up to 2 retries with the same idempotency key. If it still fails, any authorization is voided, the hold is released and the buyer gets 504. A reconciliation job matches gateway records with transactions. |
| **Degradation::Payment gateway outage** | The gateway is down or returns 5xx for most requests for a long time. | Circuit breaker opens and the API answers 503 payment-unavailable at once; the bulkhead caps concurrent gateway calls so other modules are not affected. The hold is kept until its TTL so the buyer can pay later. Alert when the breaker opens. |
| **BadAuth::API key revoked or certificate untrusted** | The gateway API key expired or was revoked, or the gateway's certificate is not trusted; every call returns 401/403 or fails the TLS handshake. | No retry for non-transient errors; the circuit breaker opens and checkout returns 503. Any 401 from the gateway raises a SEV1 alert. Keys are kept in the secret store and rotated with an overlap. |
| **Degradation::Gateway throttling (429)** | During a ticket drop the gateway rejects part of the calls with 429 because the merchant quota is exceeded. | Client-side token bucket keeps the call rate below the quota; 429 is retried after Retry-After. Capture and refunds run in the background, so only authorize is on the buyer's path. |
| **Incorrectness::Capture rejected** | Background capture of an authorized payment is rejected (authorization expired, amount mismatch). | The capture worker retries with backoff, then moves the transaction to a manual-review queue and raises an alert. The buyer's tickets stay valid. |

### 5. Notification → E-mail Service

| Failure | Description | Response |
|---------|-------------|----------|
| **Latency::E-mail service not responding** | The e-mail service times out or is down; tickets and receipts are not sent. | The outbox keeps the event and the worker retries with backoff and an idempotency key. Booking is not affected; tickets are always available in the SPA. Alert on the age of unsent e-mails. |
| **BadAuth::Sender rejected** | The e-mail API key is invalid, or the sender domain fails SPF/DKIM, so messages are rejected or land in spam. | 401 is not retried: the message goes to the dead-letter table and an alert fires. Domain records are managed as code. Buyers can download tickets from the SPA. |
| **Degradation::E-mail provider rate limit** | When an event is cancelled, thousands of notices are sent at once and the provider throttles the account. | The worker sends at a fixed rate below the provider limit, honors 429 Retry-After and spreads the batch over time. |
| **Incorrectness::Poison notification** | A notification cannot be built (template error, missing event data) and fails on every attempt. | After 5 attempts the message goes to the dead-letter table with an alert; other messages keep flowing. |

### 6. Web SPA → Realtime Hub

| Failure | Description | Response |
|---------|-------------|----------|
| **Latency::WebSocket connection dropped** | The connection breaks (instance restart, load balancer idle timeout, mobile network change) and the SPA stops receiving seat updates. | SPA reconnects with backoff and jitter and reloads the seat-map snapshot to cover missed updates. The seat map is only a hint: a hold on a taken seat still gets 409. |
| **Degradation::Reconnect storm** | After an instance fails, thousands of clients reconnect at the same moment and overload the remaining hubs. | Jittered backoff, a connection limit per instance and autoscaling; above the limit the SPA falls back to polling the seat map every 10 s. |
| **BadAuth::Token expires on a long-lived socket** | The access token expires while the WebSocket is open and the hub closes the connection. | The hub closes with an "unauthorized" close code; the SPA refreshes the token and reconnects. |

### 7. Booking & Realtime Hub → Pub/Sub Backplane

| Failure | Description | Response |
|---------|-------------|----------|
| **Non Existence::Backplane unavailable** | The backplane cannot be reached, so seat changes made on one instance do not reach clients connected to other instances. | The hub falls back to pushing a seat-map snapshot every 5 s; alert. The backplane shares the seat-lock store, so a full store outage is handled as interaction 2. |
| **Incorrectness::Update lost or out of order** | Pub/sub delivers at most once; an update is lost or arrives after a newer one, so the SPA shows a stale seat. | Each update carries a per-event version; the SPA ignores older versions and reloads the snapshot when it sees a gap. |
| **Degradation::Slow subscriber disconnected** | During a ticket drop a hub cannot read updates fast enough and the store drops its subscription (output buffer limit). | Updates are coalesced per event every 200 ms; per-connection send queues are bounded and keep only the latest state; the hub resubscribes and pushes a snapshot. |

### 8. Outbox Relay → Message Bus

| Failure | Description | Response |
|---------|-------------|----------|
| **Latency::Outbox relay stalled** | The instance running the relay crashes or loses its leader lease; events pile up in the outbox and e-mails, capacity updates and refunds are delayed. | The relay runs in every instance and a lease elects one leader; another instance takes over when the lease expires. Alert when the oldest unsent outbox row is older than 1 min. |
| **Incorrectness::Duplicate delivery** | The relay crashes after publishing but before marking the row as sent, so the event is published twice. | Delivery is at least once by design: every consumer records the message id in processed_messages and skips duplicates. |
| **Incorrectness::Poison message** | A subscriber throws for one event on every attempt (unexpected payload, bug). | Retries with backoff, then the message goes to the dead-letter table with an alert; other messages keep being processed. |

## 4. Rate: Risk of Each Failure

Each failure is rated on the scales of the workbook template:

| Column | Question | Levels (weight) |
|--------|----------|-----------------|
| Effects | How deeply are users affected? | No noticeable effect (0), Minor impairment (1), Some reduction of functionality (3), Major impairment of core functionality or data loss (7) |
| Portion affected | What share of users or transactions? | < 2% (1), 2–50% (2), > 50% (3) |
| Detection (TTD) | How long until we know? | < 5 min (0.5), 5–15 min (1), > 15 min (1.5) |
| Resolution (TTR) | How long until users have the function back? | < 5 min (0.5), 5–45 min (1), > 45 min (1.5) |
| Likelihood | How often does it happen? | Less than once a year (1), Multiple times a year (2), More than once a month (3) |

**Impact = Effects × Portion × (Detection + Resolution)**, **Risk = Impact × Likelihood**.
A risk of 0–18 is **Low**, 21–54 **Medium**, and 56–189 **High**. TTR is the time until the
function works again for users, not until the root cause is fixed. The ratings are the team's
estimates for a service that is not in production yet; they should be revisited with real
incident data.

| # | Failure | Effects | Portion | TTD | TTR | Likelihood | Risk |
|---|---------|---------|---------|-----|-----|------------|------|
| 1 | Degradation::Traffic spike at sales opening | Major | > 50% | < 5 min | 5–45 min | > 1/month | **High** (94.5) |
| 4 | Degradation::Payment gateway outage | Major | > 50% | < 5 min | > 45 min | Several/year | **High** (84) |
| 2 | Non Existence::Seat-lock store unavailable | Major | > 50% | < 5 min | 5–45 min | Several/year | **High** (63) |
| 1 | Non Existence::DNS failure or no healthy instance | Major | > 50% | < 5 min | 5–45 min | < 1/year | Medium (31.5) |
| 1 | BadAuth::Expired TLS certificate or JWT signing key | Major | > 50% | < 5 min | 5–45 min | < 1/year | Medium (31.5) |
| 2 | BadAuth::Store credentials or certificate rejected | Major | > 50% | < 5 min | 5–45 min | < 1/year | Medium (31.5) |
| 4 | Latency::Authorize timeout | Major | < 2% | < 5 min | 5–45 min | > 1/month | Medium (31.5) |
| 4 | BadAuth::API key revoked or certificate untrusted | Major | > 50% | < 5 min | 5–45 min | < 1/year | Medium (31.5) |
| 3 | Degradation::Connection pool exhausted | Some reduction | > 50% | < 5 min | 5–45 min | Several/year | Medium (27) |
| 3 | Non Existence::Primary database down | Major | > 50% | < 5 min | < 5 min | < 1/year | Medium (21) |
| 3 | Incorrectness::Schema does not match the code | Major | 2–50% | < 5 min | 5–45 min | < 1/year | Medium (21) |
| 4 | Degradation::Gateway throttling (429) | Some reduction | 2–50% | < 5 min | < 5 min | > 1/month | Low (18) |
| 6 | Degradation::Reconnect storm | Some reduction | 2–50% | < 5 min | 5–45 min | Several/year | Low (18) |
| 2 | Incorrectness::Seat lock lost while the hold is active | Major | < 2% | 5–15 min | > 45 min | < 1/year | Low (17.5) |
| 1 | Latency::Instance hangs or responds slowly | Some reduction | 2–50% | < 5 min | < 5 min | Several/year | Low (12) |
| 2 | Latency::Lock command timeout | Some reduction | 2–50% | < 5 min | < 5 min | Several/year | Low (12) |
| 7 | Incorrectness::Update lost or out of order | Minor | 2–50% | > 15 min | < 5 min | > 1/month | Low (12) |
| 7 | Degradation::Slow subscriber disconnected | Some reduction | 2–50% | < 5 min | < 5 min | Several/year | Low (12) |
| 3 | Latency::No response mid-checkout | Some reduction | < 2% | < 5 min | 5–45 min | Several/year | Low (9) |
| 7 | Non Existence::Backplane unavailable | Minor | > 50% | < 5 min | 5–45 min | Several/year | Low (9) |
| 1 | Incorrectness::Incompatible API version | Minor | 2–50% | 5–15 min | 5–45 min | Several/year | Low (8) |
| 5 | Degradation::E-mail provider rate limit | Minor | 2–50% | < 5 min | > 45 min | Several/year | Low (8) |
| 5 | BadAuth::Sender rejected | Minor | > 50% | > 15 min | 5–45 min | < 1/year | Low (7.5) |
| 6 | Latency::WebSocket connection dropped | Minor | 2–50% | < 5 min | < 5 min | > 1/month | Low (6) |
| 6 | BadAuth::Token expires on a long-lived socket | Minor | 2–50% | < 5 min | < 5 min | > 1/month | Low (6) |
| 8 | Latency::Outbox relay stalled | Minor | > 50% | < 5 min | < 5 min | Several/year | Low (6) |
| 5 | Incorrectness::Poison notification | Minor | < 2% | 5–15 min | > 45 min | Several/year | Low (5) |
| 8 | Incorrectness::Poison message | Minor | < 2% | 5–15 min | > 45 min | Several/year | Low (5) |
| 4 | Incorrectness::Capture rejected | None | < 2% | 5–15 min | > 45 min | Several/year | Low (0) |
| 5 | Latency::E-mail service not responding | None | > 50% | 5–15 min | > 45 min | Several/year | Low (0) |
| 8 | Incorrectness::Duplicate delivery | None | < 2% | < 5 min | < 5 min | Several/year | Low (0) |

**Summary:** 3 high, 8 medium, 20 low risks out of 31 failures.

## 5. Act: Work Items

Every high and medium risk gets a work item. Most of them reduce risk by shortening detection
or resolution, which is usually cheaper than making the failure less likely.

| # | Failure | Risk | Work items | Expected risk after |
|---|---------|------|------------|---------------------|
| 1 | Traffic spike at sales opening | High (94.5) | Spike and stress tests of a ticket drop (k6 / NBomber); pre-scale the API before a known `sales_open_at`; a virtual waiting room in front of hot events; CDN for the seat map. | Medium (40.5): the waiting room turns *major impairment* into *some reduction*. |
| 4 | Payment gateway outage | High (84) | Keep circuit breaker + bulkhead and the kept hold; add a second payment provider as an active-passive failover target; fault-injection test (e.g. Polly chaos strategies, exceptions on 5% of calls). | Medium (42): failover brings TTR under 5 min. |
| 2 | Seat-lock store unavailable | High (63) | Managed store with automatic failover to a replica in another zone; alert on the `503` rate of `POST /events/{eventId}/holds`; chaos test that kills the primary. | Medium (42): TTR under 5 min. |
| 1 | DNS failure or no healthy instance | Medium (31.5) | Synthetic probes from outside the region; DNS records as code; readiness/liveness probes on every instance. | Medium (21): TTR under 5 min. |
| 1 | Expired TLS certificate or JWT signing key | Medium (31.5) | cert-manager auto-renewal and expiry alerts; a test that rotates the signing key with overlap. | Medium (21): TTR under 5 min with a pre-staged key or certificate. |
| 2 | Store credentials or certificate rejected | Medium (31.5) | Dual-credential rotation runbook; alert on any store authentication error. | Medium (21): TTR under 5 min. |
| 4 | Authorize timeout | Medium (31.5) | Reconciliation job between gateway records and transactions; latency injection (10% of calls) to test timeout, retry and void. | Medium (21): the buyer can retry at once (TTR under 5 min). |
| 4 | API key revoked or certificate untrusted | Medium (31.5) | Key-expiry monitoring; rotation runbook with overlapping keys; SEV1 alert on gateway `401`. | Medium (21): TTR under 5 min. |
| 3 | Connection pool exhausted | Medium (27) | Load test of a ticket drop against the database; pool wait-time and deadlock alerts; read replica for catalog reads. | Low (18): fewer buyers affected. |
| 3 | Primary database down | Medium (21) | Quarterly failover drill; verify the transient-error retry policy with fault injection. | Medium (21): already the lowest rating for a full outage; the drill keeps it there. |
| 3 | Schema does not match the code | Medium (21) | Migration check in the CI pipeline; startup schema-version check keeps the instance not ready; canary rollout to one instance first. | Low (10.5): the canary limits it to under 2% of requests. |

Low risks keep the response described in section 3; their tests are part of the regular test
suite. The workbook's *Testing* column records which failures are already tested and which
need a new test or can only be observed in production.

## 6. Keeping the Model Current

The model is reviewed when the architecture changes (a new dependency, a module extracted
into a service, a new region) and after every production incident: the incident's TTD and TTR
replace the estimates in the workbook, and a failure that was not in the model is added to
it. Failures with a mitigation in their *Response* are candidates for fault-injection tests.

Related documents: [Architecture](./ARCHITECTURE.md),
[Error Handling](./ERROR_HANDLING.md) (status codes and Problem Details used in the
responses), [Concurrency Patterns](./CONCURRENCY_PATTERNS.md) (saga, idempotency, outbox and
real-time flows referenced above).
