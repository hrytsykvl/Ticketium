# Ticketium: Deployment Model

This document shows how Ticketium is deployed to **Microsoft Azure**: which Azure resources
run each part of the system, how they are placed in regions, availability zones and subnets,
and how traffic, data and secrets flow between them.

It turns the logical design of [Architecture](./ARCHITECTURE.md) and the component diagram
of the [Resiliency Model](./RMA.md) into concrete Azure services, and applies the
infrastructure controls required by the [Security Model](./SECURITY_MODEL.md) and the
[Data Model](./DATA_MODEL.md) (private networking, secrets, backups, retention).

## 1. Deployment Diagram

![Ticketium Azure deployment diagram](./deployment/azure-deployment.png)

The diagram uses the official
[Microsoft Azure Architecture Icons](https://learn.microsoft.com/azure/architecture/icons/),
unchanged, and the Azure Architecture Center conventions: a gray box is a region, the green
box is the virtual network, gray boxes inside it are subnets, and blue dashed columns are
availability zones. A resource drawn inside a zone column is pinned to that zone; a resource
drawn across columns or outside them is zone-redundant (Azure spreads it over the zones).

A vector version is in [azure-deployment.svg](./deployment/azure-deployment.svg).

## 2. Flows

The numbers match the blue badges in the diagram.

| # | Flow | Details |
|---|------|---------|
| 1 | Browser → Azure DNS | `ticketium.app` is a public Azure DNS zone; the apex/`www` records point to the Front Door endpoint. DNS records are managed as code (Bicep) with a low TTL (RMA interaction 1). |
| 2 | Browser → Front Door | Every request (HTTPS and WebSocket) enters at the nearest Front Door point of presence. TLS 1.2+ terminates at the edge with a Front Door managed certificate. The WAF policy applies the OWASP rule set, bot manager rules and rate limits (`POST /auth/*`, `POST /events/{id}/holds`), and Azure's edge DDoS protection absorbs volumetric floods. |
| 3 | Front Door → Storage (SPA) | The SPA bundle is a static website in a Storage account. Front Door caches it at the edge, so browsing traffic during a ticket drop never reaches the API. Hashed file names allow long cache lifetimes; `index.html` is not cached. |
| 4 | Front Door → Application Gateway | Routes `/api/*` and `/ws/*` go to the regional origin, the Application Gateway. Its public IP only accepts traffic from the `AzureFrontDoor.Backend` service tag (NSG rule), and a listener rule rejects requests whose `X-Azure-FDID` header is not our Front Door profile, so the WAF cannot be bypassed. |
| 5 | Application Gateway → AKS pods | The Application Gateway Ingress Controller (AGIC) sends traffic straight to pod IPs in all three zones. Readiness probes (`/health/ready`) take an unhealthy or not-ready pod out of rotation; WebSocket connections are kept open by the gateway. |
| 6 | Pods → Azure Managed Redis | Seat locks (Lua scripts, TTL, `{eventId}` hash tags), the 6-seat limit counters, rate-limit counters and the `seats:channel:{eventId}` pub/sub backplane (Concurrency Patterns S1, S7). Reached only through a private endpoint, over TLS, with Microsoft Entra authentication of the pod's managed identity. |
| 7 | Pods → PostgreSQL | SQL over TLS to the primary server in zone 1, which holds the system of record, the outbox, saga state and idempotency keys. A synchronous standby in zone 2 takes over automatically under the same host name. Connections go through the server's built-in PgBouncer to keep the pool bounded during drops. |
| 8 | Pods → Payment Gateway | Authorize, capture, void and refund calls leave the VNet through the NAT Gateway, so the gateway sees one static IP that can be allow-listed. The calls are protected by timeout, retry, circuit breaker and bulkhead in the code (Error Handling §8.4). |
| 9 | Pods → Communication Services Email | The Notification module sends tickets, receipts and cancellation notices through Azure Communication Services Email, from a custom domain with SPF, DKIM and DMARC records. |
| 10 | Pods → Key Vault | JWT signing keys, the payment-gateway API key and TLS certificates are mounted from Key Vault by the Secrets Store CSI driver, using AKS workload identity (no secret in configuration or images). |
| 11 | CI/CD → ACR → AKS | GitHub Actions authenticates to Azure with OIDC (no stored credentials), builds and scans the image, pushes it to Azure Container Registry and deploys it with Helm. AKS nodes pull images over the ACR private endpoint. |
| 12 | Telemetry | The API exports OpenTelemetry traces, logs and metrics to Application Insights (Log Analytics workspace); Container Insights and Managed Prometheus collect cluster metrics. Azure Monitor alert rules raise the SEV1/SEV2 alerts defined in the RMA; Application Insights availability tests are the external synthetic probe. |
| 13 | Region → paired region | PostgreSQL geo-redundant backups, the GZRS archive storage account and the ACR geo-replica keep a copy of everything needed to rebuild the service in North Europe (§6). |
| 14 | Pods → archive Storage | Audit exports (signed CSV/JSON), archived logs and the GDPR deletion-tombstone log are written to blob containers with time-based immutability policies and lifecycle rules (Data Model §3.2, §3.4). |

## 3. Azure Resources

Names follow the
[Cloud Adoption Framework abbreviations](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
(`<type>-ticketium-<env>-<region>`). Production uses the SKUs below; other environments are
listed in §8.

### 3.1 Edge and networking

| Resource | Azure resource type | SKU / configuration | Purpose |
|----------|---------------------|---------------------|---------|
| `ticketium.app` | DNS zone (`Microsoft.Network/dnsZones`) | Public zone | Public name of the service; also holds the SPF, DKIM and DMARC records for e-mail and the Front Door domain-validation record. |
| `afd-ticketium-prod` | Front Door profile (`Microsoft.Cdn/profiles`) | **Premium** | Global entry point: TLS termination, edge cache for the SPA, routing of `/api/*` and `/ws/*` to the region, health probes to the origin. Premium is required for the bot manager rule set. |
| `waf-ticketium-prod` | Front Door WAF policy (`Microsoft.Network/frontdoorWebApplicationFirewallPolicies`) | Prevention mode, Default rule set + Bot Manager | Blocks OWASP attacks and bad bots, rate-limits sign-up, sign-in and hold requests per IP (Security Model TH-201, TH-205). |
| `vnet-ticketium-prod-weu` | Virtual network | `10.10.0.0/16` | Private network for the gateway, the cluster and the data tier (§4). |
| `agw-ticketium-prod-weu` | Application Gateway | **Standard_v2**, zones 1–3, autoscale 2–10 | Regional layer-7 load balancer and AKS ingress (AGIC). WAF runs once at Front Door, so the gateway does not need the WAF_v2 SKU. |
| `pip-agw-ticketium-prod-weu` | Public IP address | Standard, zone-redundant | Front end of the Application Gateway; reachable only from Front Door (flow 4). |
| `ng-ticketium-prod-weu` | NAT gateway | Standard, with a static public IP | Outbound traffic of the AKS subnet; one stable egress IP for the payment gateway allow-list. |
| `pe-*` | Private endpoints | One per PaaS service | Private IPs in `snet-private-endpoints` for Redis, Key Vault, ACR and the archive Storage account; public network access on these services is disabled. |
| `privatelink.*` | Private DNS zones | Linked to the VNet | Resolve each PaaS host name to its private endpoint IP inside the VNet. |

### 3.2 Compute

| Resource | Azure resource type | SKU / configuration | Purpose |
|----------|---------------------|---------------------|---------|
| `aks-ticketium-prod-weu` | Azure Kubernetes Service | **Standard tier** (uptime SLA), Azure CNI Overlay, Azure RBAC with Microsoft Entra ID, workload identity, Key Vault CSI driver | Runs the Ticketium API. The cluster control plane is managed by Azure. |
| System node pool | AKS node pool (VM scale set) | 3 × `Standard_D2ds_v5`, zones 1–3 | Cluster add-ons only (CoreDNS, AGIC, CSI drivers, monitoring agents). |
| User node pool | AKS node pool (VM scale set) | 3–12 × `Standard_D4ds_v5`, zones 1–3, cluster autoscaler | Ticketium API pods. |
| `ticketium-api` | Kubernetes Deployment | 3–30 pods, HPA on CPU and requests per second, topology spread across zones, PodDisruptionBudget `minAvailable: 2` | The modular monolith: every pod serves all modules (Identity, Catalog, Booking, Payment, Notification), the Realtime Hub and the background workers (hold expiry, outbox relay, saga recovery, capture, refunds). The workers coordinate through `SELECT … FOR UPDATE SKIP LOCKED`, so they need no leader (Data Model §4.1). |

The **Message Bus** of the Architecture document is in-process (a bounded channel inside each
pod fed by the outbox relay), so it is not a separate Azure resource. When the system moves to
separately deployed services ([Architecture §7](./ARCHITECTURE.md#7-evolution-path)), it is
replaced by **Azure Service Bus** (Premium, zone-redundant) without changing the outbox design.

### 3.3 Data

| Resource | Azure resource type | SKU / configuration | Purpose |
|----------|---------------------|---------------------|---------|
| `psql-ticketium-prod-weu` | Azure Database for PostgreSQL – Flexible Server | General Purpose `D4ds_v5`, **zone-redundant HA** (primary zone 1, standby zone 2), VNet-integrated in a delegated subnet, built-in PgBouncer, PITR 30 days, geo-redundant backup, Microsoft Entra authentication | Relational system of record (SRS D-1): users, events, holds, tickets, transactions, outbox, sagas, idempotency keys, audit log. |
| `redis-ticketium-prod-weu` | Azure Managed Redis | Balanced, high availability (replicas in different zones), private endpoint, TLS only, Entra authentication | Seat-lock store and pub/sub backplane (SRS D-2). Its data is reconstructible: after a total loss, active holds are rebuilt from `HOLD` rows while the API fails closed with `503` (Data Model §3.4). |
| `stticketiumwebprod` | Storage account | StorageV2, ZRS, static website | SPA bundle (origin of Front Door). |
| `stticketiumarchprod` | Storage account | StorageV2, **GZRS**, private endpoint, immutable containers with time-based retention, lifecycle rules (Cool → Archive) | Audit exports and archived financial records (7 years), archived security logs (1 year), deletion-tombstone log kept outside the database backups (Data Model §3.4). |

### 3.4 Application and platform services

| Resource | Azure resource type | SKU / configuration | Purpose |
|----------|---------------------|---------------------|---------|
| `acs-ticketium-prod` | Azure Communication Services + Email Communication Service | Custom domain `mail.ticketium.app` | E-mail service of the Architecture document (flow 9). |
| `kv-ticketium-prod-weu` | Key Vault | Standard, RBAC authorization, soft delete + purge protection, private endpoint | JWT signing keys (with `kid` rotation), payment-gateway API key, e-mail and TLS certificates (Security Model TH-103, TH-204). |
| `crticketiumprod` | Container Registry | **Premium**, zone redundancy, geo-replica in North Europe, private endpoint for pulls | Container images; image scanning by Defender for Containers. |
| `id-ticketium-api-prod` | User-assigned managed identity | Federated with the `ticketium-api` service account | The single identity of the API pods for Key Vault, Redis, PostgreSQL and Storage, with least-privilege role assignments. |
| `appi-ticketium-prod` / `log-ticketium-prod-weu` | Application Insights / Log Analytics workspace | Workspace-based, 90 days interactive retention, export to the archive account | Traces, logs, metrics, availability tests; request bodies with passwords or payment tokens are never logged (Error Handling §8.3). |
| Azure Monitor | Alert rules, action groups, Managed Prometheus | — | Alerts from the RMA: p95 latency, 429/503 rates, circuit breaker open, DB failover, Redis errors, outbox age, certificate expiry. Full list in the [Monitoring & Alerting Model](./MONITORING_MODEL.md). |
| `amg-ticketium-prod` | Azure Managed Grafana | Standard, managed private endpoint to PostgreSQL, Entra sign-in | Operational dashboards ([Monitoring §3](./MONITORING_MODEL.md#dashboards-azure-managed-grafana)) and product analytics dashboards over the analytics aggregates ([Analytics §6](./ANALYTICS_MODEL.md#6-how-the-data-is-collected)). |
| Microsoft Defender for Cloud | Defender plans | Containers, Databases (PostgreSQL), Key Vault, Storage | Threat detection and posture management. |
| Azure Policy | Policy assignments | Azure Security Benchmark + custom rules | Guardrails: no public network access on data services, allowed regions (EU only, GDPR), required tags, AKS pod security baseline. |

## 4. Network Layout

| Subnet | Address range | Contains | Network rules |
|--------|---------------|----------|---------------|
| `snet-appgw` | `10.10.0.0/24` | Application Gateway instances | Inbound 443 from `AzureFrontDoor.Backend` only, plus the `GatewayManager` ports required by Azure. |
| `snet-aks-nodes` | `10.10.4.0/22` | AKS system and user node pools (pods use the overlay range `192.168.0.0/16`) | Inbound only from `snet-appgw`; outbound through the NAT gateway. Kubernetes network policies allow only the API's own ports between pods. |
| `snet-postgres` | `10.10.8.0/24` | PostgreSQL Flexible Server (subnet delegated to `Microsoft.DBforPostgreSQL/flexibleServers`) | Inbound 5432 from `snet-aks-nodes` only. |
| `snet-private-endpoints` | `10.10.9.0/24` | Private endpoints of Redis, Key Vault, ACR and archive Storage | Inbound from `snet-aks-nodes` only. |

Nothing in the data tier has a public IP or public network access (Security Model TH-207).
The only public entry points are Front Door and the Front Door–restricted Application
Gateway IP; the only egress is the NAT gateway. Operators manage the cluster through the AKS
API with Microsoft Entra ID and Privileged Identity Management, not through open ports.

## 5. Availability

The region has three availability zones, and every stateful or traffic-bearing component
survives the loss of one zone:

| Component | Zone strategy | On the loss of one zone |
|-----------|---------------|-------------------------|
| Front Door, DNS | Global services | Not affected. |
| Application Gateway | Instances in zones 1–3 | Remaining instances take the traffic; autoscaling adds more. |
| AKS | Node pools in zones 1–3, pods spread with topology constraints | About a third of the pods are lost; HPA and the cluster autoscaler replace them in the other zones within minutes. |
| PostgreSQL | Primary in zone 1, synchronous standby in zone 2 | Automatic failover, typically within 1–2 minutes, with no data loss (RPO 0). The API returns `503` + `Retry-After` meanwhile (RMA interaction 3). |
| Azure Managed Redis | Primary and replica shards in different zones | Automatic failover in seconds. Locks written just before an asynchronous failover can be lost; the database unique index on valid tickets still prevents a double sale (RMA interaction 2). |
| Storage, Key Vault, ACR | ZRS / zone-redundant by default | Not affected. |

**Composite SLA.** With the published Azure SLAs (Front Door 99.99%, Application Gateway v2
99.95%, VMs across zones 99.99%, zone-redundant PostgreSQL 99.99%, Azure Managed Redis with
HA 99.99%), the browsing and booking path reaches about **99.91%** and checkout, which also
depends on the payment gateway (99.95%), about **99.86%**. Both are above the **99.5%**
target of SRS NFR-8, which leaves room for deployments and incidents caused by the
application itself.

## 6. Disaster Recovery

Production runs in one region (**West Europe**), which keeps all personal data in the EU
(SRS C-2). The paired region **North Europe** holds copies for a full regional outage:

| Scenario | RPO | RTO | Recovery |
|----------|-----|-----|----------|
| Pod or node failure | 0 | seconds | Kubernetes restarts or reschedules the pod; sagas resume from `checkout_sagas` (S2). |
| Zone failure | 0 | ≤ 2 min | Automatic failover of PostgreSQL and Redis; see §5. |
| Data corruption (bad migration, operator error) | ≤ 5 min | ≤ 2 h | Point-in-time restore of PostgreSQL to a new server (30-day window), then reapply the deletion tombstones before opening traffic (Data Model §3.4). |
| Region failure | ≤ 1 h | ≤ 8 h | Deploy the same Bicep templates to North Europe, geo-restore PostgreSQL from the geo-redundant backup, pull images from the ACR geo-replica, rebuild Redis state from `HOLD` rows, switch the Front Door origin. Holds open at the time of the outage expire; payments are reconciled with the gateway (RMA interaction 4). |

A warm standby region is not used: an outage of hours is acceptable for 99.5% and costs far
less than a second running copy. The runbook is tested twice a year by restoring into the
staging subscription.

## 7. Security Controls in the Infrastructure

| Threat (Security Model) | Infrastructure control |
|-------------------------|------------------------|
| TH-201 Scalping and hold hoarding | Front Door WAF bot manager and per-IP rate limits on sign-up, sign-in and holds; JavaScript challenge for suspicious clients; a waiting room can be added at the edge before major drops. |
| TH-205 Ticket-drop DDoS and WebSocket exhaustion | Edge DDoS protection and WAF at Front Door; the SPA and static assets served from the edge cache; Application Gateway reachable only from Front Door; autoscaling of gateway, pods and nodes. |
| TH-207 Direct access to the database or lock store | Delegated subnet for PostgreSQL and private endpoints for Redis, Key Vault, ACR and Storage; public network access disabled and enforced by Azure Policy; TLS only; Entra authentication with a least-privilege managed identity. |
| TH-204, TH-103 Secret leakage, JWT forgery | All secrets and signing keys in Key Vault with RBAC, soft delete and purge protection; mounted by workload identity; rotation with overlapping versions; no secret in pipelines (OIDC). |
| TH-209 Spoofed e-mails | Communication Services Email from a custom domain with SPF, DKIM and DMARC `p=reject` records in Azure DNS. |
| C-1 PCI DSS | Card data never enters Azure: it is collected by the payment gateway's SDK in the browser; only the token reaches the API (flow 8). |
| C-2 GDPR, C-3 audit | EU-only regions enforced by Azure Policy; encryption at rest with platform keys on every data service; immutable archive storage for audit records. |

## 8. Environments

Each environment is a separate resource group deployed from the same Bicep templates;
production has its own subscription.

| Setting | dev | staging | prod |
|---------|-----|---------|------|
| Subscription | Ticketium-NonProd | Ticketium-NonProd | Ticketium-Prod |
| Front Door | Standard, no bot manager | Premium | Premium |
| Application Gateway | Standard_v2, 1 instance | Standard_v2, autoscale 2–4, zones 1–3 | Standard_v2, autoscale 2–10, zones 1–3 |
| AKS | Free tier, 1 pool of 2 nodes, no zones | Standard tier, zones 1–3, 3–4 user nodes | Standard tier, zones 1–3, 3–12 user nodes |
| PostgreSQL | Burstable `B2s`, no HA, 7-day PITR | General Purpose `D2ds_v5`, zone-redundant HA | General Purpose `D4ds_v5`, zone-redundant HA, geo-redundant backup |
| Azure Managed Redis | Balanced, no HA | Balanced, HA | Balanced, HA, sized for drop load tests |
| Payment gateway | Sandbox account | Sandbox account | Live account |
| Disaster recovery | — | Restore target for DR tests | Geo-redundant copies in North Europe |

Load tests of ticket drops (SRS NFR-1, NFR-2) run against staging with Azure Load Testing;
the production sizes above come from those tests and are pre-scaled (higher HPA minimum)
before an announced drop.

## 9. Delivery Pipeline

1. A pull request runs build, unit tests and container image scanning in GitHub Actions.
2. A merge to `main` builds the image once, signs it and pushes it to ACR with the commit SHA
   as its tag.
3. The same image is deployed with Helm to staging, then, after approval, to production
   as a rolling update (`maxUnavailable: 0`), so capacity never drops during a release.
4. Database migrations follow expand/contract and run as a Kubernetes Job before the
   rollout; a pod whose schema check fails stays not-ready and the rollout stops (RMA
   interaction 3).
5. Infrastructure changes are Bicep templates in the same repository, applied by a separate
   workflow with `what-if` review.

## 10. Traceability

| Requirement / document | Covered by |
|------------------------|------------|
| SRS D-1, D-2 | PostgreSQL Flexible Server, Azure Managed Redis (§3.3) |
| SRS D-3 | Storage static website + Front Door for the SPA; REST and WebSocket routes (flows 2–5) |
| SRS D-4, NFR-7 | NAT gateway egress to the payment gateway, circuit breaker in code (flow 8) |
| SRS NFR-1, NFR-2 | Edge cache, autoscaling of gateway, pods and nodes, PgBouncer, pre-scaling (§3, §8) |
| SRS NFR-3, NFR-4, NFR-5 | TLS everywhere, Key Vault, WAF and bot manager (§7) |
| SRS NFR-8 | Three availability zones, composite SLA (§5), disaster recovery (§6) |
| SRS C-1, C-2, C-3 | §7, immutable archive storage, EU-only regions |
| RMA CID interactions 1–8 | Flows 2–5 (1, 6), 6 (2, 7), 7 (3), 8 (4), 9 (5); interaction 8 is in-process (§3.2) |
| Security Model TH-103, TH-201, TH-204, TH-205, TH-207, TH-209 | §7 |
| Data Model §3.2, §3.4 | Archive storage, PITR and geo-backups, tombstone log (flow 14, §6) |
