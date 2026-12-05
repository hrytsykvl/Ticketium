# Ticketium: Monitoring & Alerting Model

This document defines how the team knows that Ticketium **works**: which operational metrics
are collected from which Azure resources and how, which minimum and maximum values are
acceptable, which alerts fire when they are crossed, how critical each alert is, who receives
it, and what the on-call engineer does about the critical ones.

Whether buyers and organizers succeed with the product is a separate question, answered by the
[Analytics Model](./ANALYTICS_MODEL.md).

The model builds on three earlier documents:

- [Deployment Model](./DEPLOYMENT.md): the Azure resources and the telemetry flow (flow 12).
- [Resiliency Model](./RMA.md): the failures whose detection time (TTD) these alerts shorten,
  and the SEV1/SEV2 alerts its responses ask for.
- [SRS](./SRS.md#33-quality-of-service): the quality targets the thresholds come from, mainly
  NFR-1 (p95 ≤ 300 ms for catalog reads) and NFR-8 (99.5% monthly uptime).

Summary: **16 metrics** (`OM-1xx` edge and API, `OM-2xx` data tier, `OM-3xx` dependencies and
background work) and **13 alerts** (`AL-01` – `AL-13`), of which 9 can raise **SEV1**.

## 1. Service Level Objective

Most thresholds below follow from one objective, taken from NFR-8:

| SLO | Target | Measured as | Error budget |
|-----|--------|-------------|--------------|
| **Availability of core browsing and booking** | **99.5%** per calendar month | Share of API requests to `/api/v1/*` that do **not** end in `5xx`, plus failed runs of the external synthetic probe (OM-101) | 0.5% of requests, ≈ **3 h 36 min** of full outage per 30 days |
| **Catalog read latency** | p95 ≤ **300 ms** | p95 of `GET /events` and `GET /events/{eventId}` over 5 minutes (OM-103) | — |

A `503 payment-unavailable` while the circuit breaker is open counts against the budget: the
buyer cannot complete the purchase, even though the API behaves as designed. `4xx` responses
are expected business outcomes ([Error Handling §8.3](./ERROR_HANDLING.md#83-logging-and-monitoring))
and do not count.

The 5xx alert (AL-02) uses **burn rate**: how many times faster than allowed the budget is
being spent. A burn rate of 1 spends exactly the monthly budget in a month; 14.4 spends 2% of it
in one hour. This alerts fast on a real outage and stays quiet on a short blip.

## 2. Stack and Collection

All telemetry goes to Azure Monitor, as already planned in the deployment (flow 12). Nothing
in this model adds a new data path; it adds one resource, **Azure Managed Grafana**, for the
dashboards.

| Source | What it gives | How it is collected | Where it lands |
|--------|---------------|---------------------|----------------|
| Ticketium API pods (ASP.NET Core) | HTTP, rate limiting, Kestrel, Npgsql pool, Polly resilience and custom `ticketium.*` meters (§3) | OpenTelemetry SDK in the API; the Prometheus exporter exposes `/metrics` on the pod's internal port, scraped every **30 s** by the Azure Monitor metrics add-on (`ama-metrics`) | **Azure Monitor managed service for Prometheus** (Azure Monitor workspace) |
| Ticketium API pods | Requests, dependencies (SQL, Redis, gateway, e-mail), exceptions, logs with `traceId` | Azure Monitor OpenTelemetry Distro | **Application Insights** / Log Analytics (90 days, [Deployment §3.4](./DEPLOYMENT.md#34-application-and-platform-services)) |
| AKS cluster | Pod readiness, restarts, HPA replicas, node CPU and memory | `kube-state-metrics` and node exporter of the metrics add-on; Container Insights | Managed Prometheus, Log Analytics |
| PostgreSQL Flexible Server | CPU, memory, connections, PgBouncer waiting clients, deadlocks, `is_db_alive`, HA failover events | Azure platform metrics (enhanced metrics and PgBouncer metrics enabled), Activity Log / Resource Health | Azure Monitor metrics |
| Azure Managed Redis | Server load, memory, errors, connected clients | Azure platform metrics | Azure Monitor metrics |
| Front Door, Application Gateway | Edge request counts and error percentages, WAF blocks, healthy / unhealthy origin hosts | Azure platform metrics | Azure Monitor metrics |
| Key Vault | Secret and certificate near-expiry events | Key Vault events through Event Grid, plus a daily `days_to_expiry` gauge from the API's startup secret check | Azure Monitor |
| External probe | Reachability of the SPA and the API from outside Azure | Application Insights **standard availability tests** from 5 locations every 5 min: `GET https://ticketium.app/` and `GET /api/v1/events?pageSize=1` | Application Insights |

```mermaid
flowchart LR
    subgraph aks["AKS · ticketium-api pods"]
        otel["OpenTelemetry SDK<br/>/metrics (internal port)"]
        distro["Azure Monitor<br/>OpenTelemetry Distro"]
        ksm["kube-state-metrics<br/>node exporter"]
    end

    subgraph paas["Azure PaaS"]
        pg[("PostgreSQL<br/>Flexible Server")]
        redis[("Azure Managed Redis")]
        edge["Front Door ·<br/>Application Gateway"]
        kv["Key Vault"]
    end

    probe["Availability tests<br/>5 locations · every 5 min"]

    subgraph monitor["Azure Monitor"]
        prom[("Managed Prometheus<br/>Azure Monitor workspace")]
        appi[("Application Insights /<br/>Log Analytics")]
        plat[("Platform metrics<br/>Activity Log")]
        rules["Alert rules<br/>Prometheus rule groups ·<br/>metric alerts · log search alerts"]
        apr["Alert processing rules<br/>(planned maintenance, drops)"]
        ag1["Action group SEV1"]
        ag2["Action group SEV2"]
    end

    graf["Azure Managed Grafana<br/>dashboards"]
    oncall(["On-call engineer<br/>push · SMS · voice · e-mail"])
    teams(["Teams channel<br/>#ticketium-ops"])

    otel -->|"scrape 30 s"| prom
    ksm -->|"scrape 30 s"| prom
    distro --> appi
    pg --> plat
    redis --> plat
    edge --> plat
    kv -->|"Event Grid"| plat
    probe --> appi

    prom --> rules
    appi --> rules
    plat --> rules
    rules --> apr
    apr --> ag1 --> oncall
    ag1 --> teams
    apr --> ag2 --> teams

    prom --> graf
    appi --> graf
    plat --> graf
```

**Labels (dimensions) are bounded and contain no personal data** ([Security Model TH-204](./SECURITY_MODEL.md#4-minimal-mitigation-plan-top-12-critical--high-threats),
[C-2](./SRS.md#34-compliance)). Allowed labels: environment, pod, availability zone, HTTP
method, **route template** (`/api/v1/holds/{holdId}/payment`, never the real URL; unknown routes
become `unmatched`), status code or status class, Problem Details `type`, gateway operation,
outcome from a fixed list. User ids, event ids, hold ids, e-mails, IPs, tokens and exception
messages never become labels; per-event or per-user investigation uses the traces in
Application Insights, where the `traceId` links a request to its logs. The `/metrics` port is
not exposed by the Application Gateway, and a Kubernetes network policy allows it only from the
metrics add-on.

`/health/ready`, `/health/live`, `/metrics` and the availability-test requests are excluded
from the HTTP metrics, so probes do not inflate request counts or hide a real latency problem.

## 3. Metrics

| ID | Metric | Type | Dimensions | Resource | How it is collected | Why |
|----|--------|------|------------|----------|---------------------|-----|
| **OM-101** | Synthetic availability, % of successful test runs | gauge | test (SPA / API), location | Front Door → Application Gateway → AKS | Application Insights standard availability tests (5 locations, every 5 min, timeout 10 s, expect 200) | Detects "users cannot reach us at all" even when there is no traffic: DNS, certificate, Front Door, gateway or all pods down (RMA interaction 1) |
| **OM-102** | API requests | counter | method, route template, status class, pod, zone | Ticketium API | Count of the built-in `http.server.request.duration` histogram (OpenTelemetry) → Managed Prometheus; `rate()` over 5 min gives requests per second | Load; denominator of every error rate; input of the HPA (requests per second per pod) |
| **OM-103** | API request duration, seconds | histogram | method, route template, status class | Ticketium API | Built-in `http.server.request.duration` with explicit buckets including **0.3 s** and **1 s**; p95 by `histogram_quantile` over the buckets summed across all pods | NFR-1 (catalog reads p95 ≤ 300 ms); latency of holds and payments |
| **OM-104** | 5xx ratio and SLO burn rate | gauge, computed | route template, Problem Details `type` | Ticketium API | 5xx responses / all responses of OM-102 over a window; burn rate = ratio / 0.005 (the error budget of §1) | Error budget spending; the core availability signal |
| **OM-105** | Responses by Problem Details type | counter | `type` (`rate-limited`, `seat-unavailable`, `service-unavailable`, `payment-unavailable`, `payment-gateway-*`, …), route template | Ticketium API | Custom counter `ticketium.problems` incremented by the global exception handler, as required by [Error Handling §8.3](./ERROR_HANDLING.md#83-logging-and-monitoring) | Separates the cause of failures: throttling (429), lock store or DB down (503 `service-unavailable`), payment outage (503 `payment-unavailable`) |
| **OM-106** | API pods: ready / desired, restarts, HPA replicas vs. maximum | gauge | deployment, zone | AKS | `kube-state-metrics` (`kube_deployment_status_replicas_ready`, `kube_pod_container_status_restarts_total`, `kube_horizontalpodautoscaler_status_current_replicas`) | Capacity left; crash loops after a release; whether autoscaling has run out of room during a drop |
| **OM-107** | CPU and memory utilization, % | gauge | pod, node pool, zone | AKS nodes and pods | Container Insights / node exporter | Saturation of the user node pool; a node pool at its 12-node maximum cannot absorb a bigger drop |
| **OM-108** | Open WebSocket connections and slow-consumer disconnects | gauge / counter | pod | Realtime Hub (in the API pods) | Custom meters `ticketium.ws.connections` (up-down counter) and `ticketium.ws.disconnects{reason}`; `reason` ∈ `slow_consumer`, `limit_reached`, `unauthorized`, `client` | Fan-out load during drops (S7); reconnect storms (RMA interaction 6); WebSocket exhaustion attacks (TH-205) |
| **OM-201** | PostgreSQL connections: server-side used / maximum, PgBouncer waiting clients, app pool wait time | gauge / histogram | server, pod | PostgreSQL Flexible Server, API connection pools | Platform metrics `active_connections`, PgBouncer `client_connections_waiting`; Npgsql pool metrics (connections in use, pending requests, wait time) via OpenTelemetry | Pool exhaustion during drops (RMA 3 "Connection pool exhausted") |
| **OM-202** | PostgreSQL health: alive, CPU %, deadlocks, failover events | gauge / counter / event | server | PostgreSQL Flexible Server | Platform metrics `is_db_alive`, `cpu_percent`, `deadlocks`; Activity Log and Resource Health event of an HA failover | Primary down and failover (RMA 3 "Primary database down"); lock contention |
| **OM-203** | Seat-lock store: command duration, timeouts and authentication errors from the API; server load % | histogram / counter / gauge | operation (`acquire`, `release`, `promote`, `publish`), outcome (`ok`, `timeout`, `auth_error`, `error`) | Azure Managed Redis | Custom histogram `ticketium.seatlock.duration` around every lock script call (200 ms command timeout); platform metric *Server Load* | Lock store unavailable or slow (RMA interaction 2); the store also carries the pub/sub backplane (interaction 7) |
| **OM-301** | Payment gateway calls: duration and outcome; circuit breaker state; bulkhead rejections | histogram / gauge / counter | operation (`authorize`, `capture`, `void`, `refund`), outcome (`ok`, `declined`, `timeout`, `5xx`, `401`, `429`), breaker (`checkout`, `refunds`) | External payment gateway | Custom histogram `ticketium.gateway.duration`; Polly v8 telemetry (`OnCircuitOpened` / `OnCircuitClosed` events, rate-limiter rejections) as `ticketium.gateway.breaker_state` (0 closed, 1 half-open, 2 open) | Gateway outages, timeouts, revoked API keys and throttling (RMA interaction 4, NFR-7) |
| **OM-302** | Outbox: age of the oldest unpublished message, backlog, dead-lettered messages | gauge | event type | PostgreSQL (`OUTBOX_MESSAGE`) and the in-process message bus | The outbox relay reports after every poll: `now() − min(created_at) WHERE published_at IS NULL` (uses the partial index of [Data Model §2.4](./DATA_MODEL.md#24-critical-indexes--database-invariants)) and the dead-letter table count | One signal for all side effects: e-mails, `seats_remaining`, refunds (RMA interaction 8) |
| **OM-303** | Background work lag: expired holds not yet swept, stuck sagas, captures in manual review, pending refunds | gauge | worker (`expiry`, `saga`, `capture`, `refund`) | API background workers, PostgreSQL | Each worker reports once per minute: oldest `Active` hold with `expires_at + 30 s` grace in the past; count of non-terminal `CHECKOUT_SAGA` rows not updated for 5 min; transactions in manual review; `REFUND_CHECKPOINT.pending_count` | Seats that stay blocked after expiry (S4); payments that hang between saga steps (S2); refunds that do not finish (S6) |
| **OM-304** | E-mail delivery: age of the oldest unsent notification, send outcomes | gauge / counter | type (`tickets`, `receipt`, `cancellation`), outcome (`sent`, `429`, `401`, `failed`) | Azure Communication Services Email | Notification consumer reports the oldest `TicketsIssued` / `EventCancelled` message without a successful send, and counts send results | Tickets and cancellation notices not reaching buyers (RMA interaction 5, FR-16) |
| **OM-305** | Days to expiry of certificates and secrets | gauge | secret (`tls-frontdoor`, `jwt-signing`, `gateway-api-key`, `acs-key`) | Front Door, Key Vault | Daily job reads expiry dates from Key Vault and the Front Door managed certificate; Key Vault *NearExpiry* events as a second source | An expired certificate or key breaks every request or every payment (RMA interactions 1, 2, 4) |

The API also exports `ticketium.analytics.dropped`, the number of product-analytics events
dropped by the bounded analytics buffer under overload ([Analytics Model §6.1](./ANALYTICS_MODEL.md#61-principles)).
It is shown on the *Service overview* dashboard and has no alert: losing view events never
affects buyers.

Metric names of the built-in instruments must be checked against the OpenTelemetry, Npgsql
and Polly versions used, after export to Prometheus. For any ratio or percentile, a window with
no requests shows **"no requests"**, not 0% or 100%; a source that stops reporting shows **"no
data"**, which is caught by the availability alerts (AL-01, AL-11).

### Dashboards (Azure Managed Grafana)

| Dashboard | Contents | Used for |
|-----------|----------|----------|
| **Service overview** | SLO, error budget left this month, burn rate, OM-101 – OM-105, active alerts | Daily check, incident start |
| **Ticket drop** | Requests per second, p95 by route, 429 and `seat-unavailable` rates, pods vs. HPA max, nodes, WebSockets, DB pool, Redis load | Watched live during an announced drop |
| **Data tier** | OM-201 – OM-203, replication and failover events | Database and lock-store incidents |
| **Dependencies & background** | OM-301 – OM-305, breaker state timeline | Payment and e-mail incidents, refunds after cancellations |

## 4. Alerts

"Allowed values" is the range where the metric is considered normal (a minimum, a maximum or
both); "Condition" is when the alert fires. "Kind" is how the condition is evaluated:

- **Static threshold**: a fixed limit on a metric (a value, ratio or percentile above or below
  a number, or a count above 0) that must hold for a `for` period. Used for 11 of the 13 alerts,
  because each limit comes from a requirement (NFR-1, NFR-8), a capacity limit or the RMA.
- **Burn rate (multi-window)**: the 5xx ratio divided by the error budget, checked over a long
  and a short window at the same time (§1). Used only for AL-02.
- **Event**: fires on a single platform event, without a threshold: a PostgreSQL HA failover
  (AL-05) or a Key Vault *NearExpiry* event (AL-12). Both alerts combine it with a threshold rule.

Dynamic (anomaly-detection) thresholds are not used: traffic during a ticket drop is far
outside any learned baseline, so they would fire on every drop and learn the drops as normal. `for` means the condition must hold continuously
for that long. Ratios and percentiles require a minimum number of requests in the window, so
one failed request at night does not page anyone.

| ID | Alert | Metric | Allowed values | Condition | Kind | Rule type | Severity | Threshold source |
|----|-------|--------|----------------|-----------|------|-----------|----------|------------------|
| **AL-01** | Service unreachable from outside | OM-101 | Min: 100% successful runs | Test fails from **≥ 2 of 5** locations in the same 5-min run | Static threshold | Availability test alert | **SEV1** | RMA 1 "DNS failure or no healthy instance": external probe → SEV1. Two locations rule out a single location's network problem |
| **AL-02** | Error budget burning | OM-104 | Max: 5xx ratio 0.5% (burn rate 1) | **SEV1:** burn rate > 14.4 over **1 h and** over **5 min** (5xx > 7.2%). **SEV2:** burn rate > 6 over **6 h and** over **30 min** (5xx > 3%). At least 200 requests in the short window | Burn rate (multi-window) | Prometheus rule | **SEV1** / SEV2 | NFR-8 (99.5%). SEV1 = 2% of the monthly budget spent in an hour; SEV2 = 5% in six hours. The short window makes the alert stop soon after recovery |
| **AL-03** | Catalog reads slow | OM-103 | Max: p95 0.3 s for `GET /events`, `GET /events/{eventId}` | **SEV2:** p95 > 0.3 s, `for: 10m`. **SEV1:** p95 > 1 s, `for: 5m`. At least 500 such requests in 5 min | Static threshold | Prometheus rule | SEV2 / **SEV1** | NFR-1 (300 ms). 1 s is where the SPA becomes visibly unusable and drop buyers start reloading, multiplying the load |
| **AL-04** | Seat-lock store failing | OM-105, OM-203 | Max: 0 `service-unavailable` on holds; 0 auth errors | `service-unavailable` > **1%** of `POST /events/{eventId}/holds` for **2 min**, **or** any `auth_error` from the lock store (`for: 0`) | Static threshold | Prometheus rule | **SEV1** | RMA 2: "alert on the 503 spike"; "any authentication error raises a SEV1 alert". Holds fail closed, so every minute is lost sales |
| **AL-05** | Database down or failing over | OM-202 | Min: `is_db_alive` = 1 | `is_db_alive` = 0 for **1 min**, **or** an HA failover event | Static threshold + event | Metric alert + Activity Log alert | **SEV1** | RMA 3 "Primary database down": SEV1. Failover normally ends in 1–2 min ([Deployment §5](./DEPLOYMENT.md#5-availability)); the alert confirms it did |
| **AL-06** | Database connections saturated | OM-201 | Max: 80% of `max_connections`; PgBouncer waiting clients 0; pool wait p95 ≤ 100 ms | Connections > **80%** for **10 min**, **or** pool wait p95 > **200 ms** for **5 min**, **or** deadlocks > 0 in 5 min | Static threshold | Metric alert + Prometheus rule | SEV2 | RMA 3 "Connection pool exhausted": alert on pool wait time and deadlocks. 20% headroom for bursts and maintenance connections |
| **AL-07** | Payment gateway unavailable | OM-301 | Breaker closed; 0 gateway `401` | Checkout breaker **open for > 1 min**, **or** any gateway `401`/`403`, **or** authorize timeouts > 5% of calls for 5 min (≥ 50 calls) | Static threshold | Prometheus rule | **SEV1** | RMA 4: "alert when the breaker opens"; "any 401 from the gateway raises a SEV1 alert". 1 min ignores a single half-open probe cycle |
| **AL-08** | Many requests rate-limited | OM-105 | Max: `rate-limited` 10% of requests | `rate-limited` > **10%** for **10 min**, at least 500 requests in 5 min. Suppressed during announced drops (§5) | Static threshold | Prometheus rule | SEV2 | RMA 1 "alert on p95 latency and the 429 rate". Outside a drop, a high 429 rate means an attack (TH-201, TH-205) or limits that block real buyers |
| **AL-09** | Side effects delayed | OM-302 | Max: oldest unpublished outbox message 60 s; 0 dead letters | **SEV2:** oldest unpublished > **60 s** for **2 min**, or any new dead-lettered message. **SEV1:** oldest > **15 min** | Static threshold | Prometheus rule | SEV2 / **SEV1** | RMA 8: "alert when the oldest unsent outbox row is older than 1 min"; dead letter "with an alert" (RMA 5, 8). 15 min means refunds and tickets e-mails have stopped |
| **AL-10** | Background work stuck | OM-303 | Max: 60 s past expiry; 0 stuck sagas; 0 manual reviews | Expired holds not swept > **60 s** after `expires_at` + grace for **5 min**, **or** stuck sagas > 0 for **5 min**, **or** a new capture in manual review | Static threshold | Prometheus rule | SEV2 | S4 sweeps every 5 s, so 60 s means the sweeper is not running and seats stay blocked; RMA 4 "Capture rejected": "raises an alert" |
| **AL-11** | API capacity at risk | OM-106, OM-107 | Min: 2 ready pods (PodDisruptionBudget); max: HPA below its maximum, restarts ≤ 3 per 15 min | **SEV1:** ready pods < **2** for **2 min**. **SEV2:** HPA at maximum replicas or user node pool at 12 nodes for **10 min**, or a pod restarted > 3 times in 15 min | Static threshold | Prometheus rule | **SEV1** / SEV2 | `minAvailable: 2` of [Deployment §3.2](./DEPLOYMENT.md#32-compute); at the maximum, autoscaling can no longer absorb load (RMA 1 "Traffic spike") |
| **AL-12** | Certificate or secret expiring | OM-305 | Min: 14 days to expiry | **SEV2:** < **14 days**. **SEV1:** < **3 days** | Static threshold + event | Prometheus rule + Key Vault event | SEV2 / **SEV1** | RMA 1: "an alert fires 14 days before". Certificates and keys are renewed automatically before that point, so this alert means the automatic renewal failed |
| **AL-13** | E-mails not delivered | OM-304 | Max: oldest unsent ticket e-mail 15 min; 0 sender `401` | Oldest unsent > **15 min** for **5 min**, **or** any `401` from Communication Services | Static threshold | Prometheus rule | SEV2 | RMA 5: "alert on the age of unsent e-mails"; `401` is not retried and "an alert fires". Tickets stay available in the SPA, so not SEV1 |

**Severity levels** follow the RMA: **SEV1** means users cannot browse, hold or pay (or will not
be able to very soon) and needs action now, at any hour; **SEV2** means a degradation or a risk
that is handled in working hours, or within the next hours during a drop. In Azure Monitor,
SEV1 rules have severity 1 and SEV2 rules severity 2.

## 5. Notification and Routing

| Severity | Action group | Receivers | When | Repeats |
|----------|--------------|-----------|------|---------|
| SEV1 | `ag-ticketium-sev1` | On-call engineer (Azure mobile app push, SMS, voice call), on-call e-mail, the `#ticketium-ops` Teams channel (Teams workflow webhook) | Immediately when the rule fires | Every 30 min while active, until acknowledged |
| SEV2 | `ag-ticketium-sev2` | `#ticketium-ops` Teams channel | Immediately; handled in working hours | Once a day while active |

- **Message content.** Every notification has the alert ID, environment, current value and
  threshold, the time it started, a link to the Grafana dashboard and a link to the runbook
  section below. Resolved alerts send a *resolved* message, so the channel shows both the start
  and the end of an incident.
- **Only production pages.** Staging and dev alerts go to a separate Teams channel and never to
  the on-call engineer.
- **Root cause first.** Azure Monitor has no dependency-based inhibition, so the runbooks start
  with the root-cause alerts: when AL-05 (database) or AL-04 (lock store) is active, AL-02,
  AL-03 and AL-06 are its consequences, not separate incidents. The SEV1 message of AL-02 lists
  the other active SEV1 alerts.
- **Planned maintenance.** An alert processing rule with the maintenance window and its author
  suppresses notifications (alerts stay visible in Azure Monitor and Grafana). SEV1 rules
  AL-01 and AL-05 are never suppressed.
- **Announced ticket drops.** When an event is expected to be a drop (M-303 in the
  [Analytics Model](./ANALYTICS_MODEL.md#3-metric-definitions)), an alert processing rule
  suppresses AL-08 from `sales_open_at` for 60 minutes, because heavy rate limiting is the
  intended behavior then (NFR-2). The team watches the *Ticket drop* dashboard live instead, and
  all SEV1 alerts stay active.

## 6. Runbooks for SEV1 Alerts

Every runbook ends the same way: confirm on the dashboard that the metric is back inside its
allowed values, check one real flow (browse an event, place and release a hold, a payment in
the gateway sandbox on staging), and write a short incident note with the real TTD and TTR,
which replace the estimates in the [RMA workbook](./RMA_WORKBOOK.xlsx)
([RMA §6](./RMA.md#6-keeping-the-model-current)).

### AL-01: Service unreachable

1. Check which test fails: **SPA only** → Front Door or the static website storage account;
   **API only** → Application Gateway or pods; **both** → DNS, Front Door or a certificate (AL-12).
2. Check Front Door origin health and Application Gateway *Unhealthy host count*. If no pod is
   ready, go to AL-11. If pods are ready but the gateway marks them unhealthy, check the readiness
   probe (`/health/ready`) and the last deployment.
3. If the last release is the cause, roll back with Helm to the previous image (the same image
   was tested on staging). If Azure reports a platform incident, follow
   [Deployment §6](./DEPLOYMENT.md#6-disaster-recovery).
4. Escalate to a second engineer if not resolved within 15 min.

### AL-02: Error budget burning (SEV1)

1. Look at OM-105 by Problem Details `type`: `service-unavailable` → go to AL-04 / AL-05;
   `payment-unavailable` or `payment-gateway-*` → AL-07; `internal-error` → continue.
2. Find the failing route templates and pods; open a few failing traces in Application Insights
   by `traceId`. Errors on all pods right after a release → roll back. Errors on one pod or zone
   → delete the pod and let Kubernetes reschedule it; check the node.
3. For a schema error after a migration (RMA 3 "Schema does not match the code"), stop the
   rollout and roll back the code; contract steps of the migration are only applied after a
   successful release.
4. Escalate if the burn rate does not fall within 15 min.

### AL-03: Catalog reads slow (SEV1)

1. Check if a drop is in progress (*Ticket drop* dashboard). If the HPA is at its maximum, go
   to AL-11.
2. Check DB CPU (OM-202) and the number of SQL calls per `GET /events/{eventId}` in Application
   Insights dependencies: if the seat-map snapshot cache (S7) is not working after a release,
   every read goes to the database.
3. Check slow queries in Application Insights dependencies; if one query dominates after a
   release, roll back. Otherwise scale the user node pool or raise the HPA minimum manually.

### AL-04: Seat-lock store failing

1. Holds fail closed by design (no seat is sold without a lock). Check Azure Managed Redis
   resource health and *Server Load*; a failover usually ends within seconds.
2. If `auth_error`: check whether the Entra role assignment of the API identity or the Redis
   configuration changed; restore it (RMA 2 "Store credentials rejected").
3. After recovery, run the reconciliation job that compares locks with `Active` holds (RMA 2
   "Seat lock lost while the hold is active") and check that `seat-unavailable` returns to
   normal. If the store data was lost, holds are rebuilt from `HOLD` rows
   ([Data Model §3.4](./DATA_MODEL.md#34-backups-archival--audit-export)).

### AL-05: Database down or failing over

1. Check the server's HA status in the portal: if a failover is in progress, wait for it (1–2
   min); the API answers `503` with `Retry-After` meanwhile. Confirm the new primary is in the
   expected zone.
2. If the server does not come back within 5 min, open an Azure support request (severity A)
   and follow the restore scenario of [Deployment §6](./DEPLOYMENT.md#6-disaster-recovery).
3. After recovery, check that sagas resumed (OM-303 stuck sagas = 0) and that the outbox drains
   (OM-302).

### AL-07: Payment gateway unavailable

1. Check the gateway's status page and OM-301 by outcome: `timeout` / `5xx` → provider outage;
   `401` / `403` → our API key; `429` → our quota.
2. Outage: nothing to fix on our side; buyers keep their holds until expiry and see
   `payment-unavailable` (NFR-7). Post a notice in the SPA banner if it lasts longer than 15 min.
3. `401`: rotate to the second (overlapping) API key in Key Vault and restart the pods to
   remount the secret ([Deployment §2](./DEPLOYMENT.md#2-flows), flow 10).
4. After recovery, run the gateway reconciliation job for the outage period (RMA 4
   "Authorize timeout") so no authorization is left without a ticket or a void.

### AL-09 (SEV1), AL-11 (SEV1), AL-12 (SEV1)

- **AL-09, outbox older than 15 min:** check that at least one pod holds the relay lease and
  that the relay is not blocked by a poison message; move the poison message to the dead-letter
  table and restart the relay pod.
- **AL-11, fewer than 2 ready pods:** check pod events (`ImagePullBackOff`, `CrashLoopBackOff`,
  failed readiness). Roll back the release, or for node failures check the node pool and zone
  health.
- **AL-12, less than 3 days to expiry:** renew the certificate or create the new secret version
  manually in Key Vault, then find out why the automatic renewal failed.

## 7. Traceability

| Requirement / document | Metrics | Alerts |
|------------------------|---------|--------|
| NFR-1 (p95 ≤ 300 ms) | OM-103 | AL-03 |
| NFR-2 (ticket drops, horizontal scaling) | OM-102, OM-105, OM-106, OM-107, OM-108 | AL-08, AL-11 |
| NFR-5 (bots, DDoS) | OM-105 (`rate-limited`), OM-108 | AL-08 |
| NFR-6 (no double sale) | OM-203, OM-303 | AL-04, AL-10 |
| NFR-7 (gateway resilience) | OM-301 | AL-07 |
| NFR-8 (99.5% uptime) | OM-101, OM-104 | AL-01, AL-02 |
| FR-13 (real-time seats) | OM-108, OM-203 | AL-04 |
| FR-15, FR-16 (refunds, e-mails) | OM-302, OM-303, OM-304 | AL-09, AL-10, AL-13 |
| RMA interaction 1 (SPA → API) | OM-101 – OM-107, OM-305 | AL-01, AL-02, AL-03, AL-08, AL-11, AL-12 |
| RMA interaction 2 (Booking → lock store) | OM-203 | AL-04 |
| RMA interaction 3 (API → database) | OM-201, OM-202 | AL-05, AL-06 |
| RMA interaction 4 (Payment → gateway) | OM-301 | AL-07 |
| RMA interaction 5 (Notification → e-mail) | OM-304 | AL-13 |
| RMA interactions 6, 7 (WebSocket, backplane) | OM-108, OM-203 | AL-04 |
| RMA interaction 8 (outbox relay) | OM-302 | AL-09 |
| Security Model TH-201, TH-205 | OM-105, OM-108 | AL-08 |

Every high and medium risk of the [RMA](./RMA.md#5-act-work-items) that asks for detection has
an alert here: traffic spike (AL-03, AL-08, AL-11), payment gateway outage and revoked key
(AL-07), lock store unavailable and credentials rejected (AL-04), no healthy instance (AL-01),
expired certificate (AL-12), connection pool exhausted (AL-06), primary database down (AL-05),
schema mismatch (AL-02, AL-11 through failed readiness).

## 8. Verifying the Alerts

Alerts that never fired in a test are assumed not to work. On staging, before the first public
sale and then quarterly together with the database failover drill (RMA §5, *Primary database down*):

| Test | Expected alert |
|------|----------------|
| Scale the API deployment to 0 | AL-01, AL-11 (SEV1) within ~5 min |
| Fault injection: exceptions in 10% of requests (Polly chaos strategy) | AL-02 SEV1 |
| Load test of a ticket drop with Azure Load Testing above the HPA maximum | AL-03, AL-08, AL-11 SEV2 |
| Reboot Redis with forced failover; remove the Redis role assignment | AL-04 |
| PostgreSQL forced failover | AL-05, then *resolved* within ~2 min |
| Gateway sandbox returning 5xx, then a wrong API key | AL-07 (breaker open, then `401`) |
| Stop the outbox relay worker; publish a poison message | AL-09 SEV2, dead-letter alert |
| Stop the expiry sweeper | AL-10 |
| Key Vault secret with an expiry date 10 days ahead | AL-12 SEV2 |
| Communication Services with an invalid key | AL-13 |

For each test the team checks that the alert arrives after its `for` time, in the right
channel with the right severity, and is resolved after recovery. At zero traffic the
availability alerts (AL-01, AL-05, AL-11) must still work, because they do not depend on
requests.

The thresholds above (80%, 10%, 200 ms, 15 min and the minimum request counts) are starting
values. They are reviewed after the first load test on staging and after the first month of
production data.
