# Ticketium

> Event Ticketing & Seat Reservation System — a platform for organizing events and buying tickets.

**Team:** x53AIBoosted

**Members:**

- Vladyslav Hrytsyk
- Oleksandr Kuzmeniuk
- Danylo Kozlovskyi

Ticketium lets organizers create events and set seat capacities, while buyers browse events, pick seats, and pay. Its core challenge is concurrency: safely handling many users trying to buy the **same seat at the same time**.

## Documentation

- [Software Requirements Specification](docs/SRS.md) — functional specification, UML, identity management.
- [Architecture](docs/ARCHITECTURE.md) — architectural style and Mermaid diagrams.
- [Error Handling](docs/ERROR_HANDLING.md) — RFC 9457 Problem Details design and the [OpenAPI spec](docs/openapi.yaml) of 11 endpoints.
  View the spec in [Swagger Editor](https://editor.swagger.io/?url=https://raw.githubusercontent.com/hrytsykvl/Ticketium/main/docs/openapi.yaml).
- [Error Scenarios](docs/ERROR_SCENARIOS.md) ([PDF](docs/ERROR_SCENARIOS.pdf)) — request, error response and client reaction for every error of every endpoint.
- [Concurrency Patterns](docs/CONCURRENCY_PATTERNS.md) — 7 concurrency flows (sequence diagrams) using concurrency and distributed transaction patterns: distributed lock, saga, TCC, outbox, idempotency and more.
- [Data Model](docs/DATA_MODEL.md) — core & operational ER diagrams, entity descriptions and invariants, data classification & retention policy (PCI DSS / GDPR / financial audit), and consensus, batching, streaming & consistency architecture.
- [Resiliency Model](docs/RMA.md) ([RMA workbook](docs/RMA_WORKBOOK.xlsx)) — Component Interaction Diagram with 8 interactions and a failure model of 31 failures rated by risk (RMA).
- [Security Model](docs/SECURITY_MODEL.md) — system & workflow DFDs, trust boundaries, STRIDE / OWASP API Top 10 threat model across 3 core workflows (20 threats), and a minimal mitigation plan for the top 12 critical and high threats.
- [Deployment Model](docs/DEPLOYMENT.md) — Azure infrastructure diagram drawn with the official Azure icons (3 availability zones, private networking), resource catalog with SKUs, network layout, availability & disaster recovery, environments and delivery pipeline.
- [Analytics Model](docs/ANALYTICS_MODEL.md) — 15 functional product metrics (formula, dimensions, source events, linked requirements, the decision each one supports), 3 funnels (buyer checkout, new buyer activation, organizer), server-side collection and privacy/retention rules.
- [Monitoring & Alerting Model](docs/MONITORING_MODEL.md) — SLO and error budget, 16 operational metrics mapped to Azure resources and how they are collected, 13 alerts with allowed values, thresholds, alert kind and SEV1/SEV2 severity, notification routing and runbooks for the critical alerts.
