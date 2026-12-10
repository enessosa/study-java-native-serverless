# Study Design

## Context

Serverless container platforms (e.g. Azure Container Apps) can scale services down to zero replicas when they are idle. This saves cost, but the first request after an idle period has to wait for a **cold start**.

Java services traditionally start slowly because the JVM loads and JIT-compiles classes at runtime. **Native compilation** (GraalVM Native Image) compiles the application ahead of time into a native binary. This promises much faster startup and lower memory usage, but it comes with trade-offs: longer builds, potentially lower peak performance and restrictions such as reflection.

Two architecture questions follow from this:

1. **Runtime and framework standard:** Should an organisation define native compilation – and possibly a cloud-native framework such as Quarkus instead of Spring Boot – as a standard for certain classes of Java services?
2. **Interaction with service granularity:** In a microservice architecture, one user request can pass through several services. If every service scales to zero, cold starts may **add up along the call chain**. Native compilation could therefore be more valuable for microservices than for a single deployable (modular monolith).

## Goal (GQM)

**Analyse** Java runtime variants (Spring Boot vs. Quarkus, JVM vs. native) in two deployment topologies (modular monolith vs. microservices)
**for the purpose of** comparison and decision support
**with respect to** cold start, resource consumption, performance, build effort and operating cost
**from the viewpoint of** a solution / enterprise architect
**in the context of** a business web application on Azure Container Apps with scale-to-zero.

## Phases

The study is split into two phases so that Phase 1 produces a complete result on its own.

| Phase | Question | Topology | Variants |
|-------|----------|----------|----------|
| **Phase 1** | Which runtime/framework combination performs best on serverless? | Modular monolith (one deployable) | 4 (+1 optional) |
| **Phase 2** | How does the benefit of native compilation change when cold starts chain across services? | Microservices | 2 (best JVM + best native from Phase 1) |

## Variables

### Independent variables (what is varied)

**Phase 1 – modular monolith**

| Variant | Framework | Runtime |
|---------|-----------|---------|
| **V1** | Spring Boot | JVM |
| **V2** | Spring Boot | Native (GraalVM) |
| **V3** | Quarkus | JVM |
| **V4** | Quarkus | Native (GraalVM / Mandrel) |
| *V5 (optional)* | *Spring Boot* | *JVM + AOT cache (Project Leyden)* |

**Phase 2 – microservices**

| Variant | Framework / Runtime |
|---------|---------------------|
| **M-JVM** | The JVM variant with the lowest median cold start (S1) in Phase 1 |
| **M-NAT** | The native variant with the lowest median cold start (S1) in Phase 1 |

> The selection rule is fixed in advance. If both best variants come from different frameworks, the comparison in Phase 2 is additionally repeated with both variants of the *same* framework, so that framework and runtime effects are not mixed up.

### Dependent variables (what is measured)

See [Metrics](#metrics).

### Constants (what stays the same)

| Constant | Value |
|----------|-------|
| Test object | [`webshop-reference-app`](https://github.com/enessosa/webshop-reference-app) – identical business logic and API (OpenAPI contract) in all variants |
| Business logic | Framework-independent domain module shared by all variants; only the framework/infrastructure layer differs |
| Platform | Azure Container Apps, consumption plan |
| Scaling | `minReplicas = 0` for all services in the request path |
| Region | *to be pinned* (e.g. Germany West Central) |
| Container limits | *to be pinned* (e.g. 0.5 vCPU / 1 GiB per container) – identical for all variants |
| Database | Same PostgreSQL instance, **always on** (so that DB cold start does not distort results) |
| DB connection pool | Same pool size per service in all variants |
| Messaging | Kafka broker **always on**; same configuration in all runs |
| Authentication | Disabled (`AUTH_MODE=none`) – authentication overhead is examined in the study [Modular Monolith vs. Microservices](https://github.com/enessosa/study-modulith-vs-microservices) |
| JDK / GraalVM version | *to be pinned* – same Java version for all variants |
| Framework versions | *to be pinned* in `versions.md` before the first measurement |
| Load scripts | Identical k6 scripts for all variants |
| Load generator | Runs in the same cloud region, never from a home connection |

## Test Object

The application under test is a small webshop ([`webshop-reference-app`](https://github.com/enessosa/webshop-reference-app)). It is derived from an earlier university project with distributed services and was cleaned up for comparable measurements (see `docs/adr/` there).

### Business domains

| Domain | Responsibility |
|--------|----------------|
| **Webshop** | Entry point for the frontend, aggregates calls (backend for frontend) |
| **Product** | Product catalogue, search, stock |
| **Order** | Order creation and status |
| **Payment** | Payment processing (simulated, fixed processing time) |
| **Transport** | Shipment handling, triggered asynchronously via Kafka event |

### Topologies

| | Modular monolith (Phase 1 + 2) | Microservices (Phase 2) |
|---|---|---|
| Deployables | 1 | 5 (Webshop, Product, Order, Payment, Transport) |
| Communication between domains | In-process method calls / application events | Synchronous HTTP; Kafka for the shipment event |
| Database | One database, one schema per module | One database instance, one schema per service |

### Endpoints used in the tests

| Endpoint | Call chain (microservices) | Purpose in the test |
|----------|---------------------------|---------------------|
| `GET /products?page=…` | Webshop → Product | Typical read load (list) |
| `GET /products/{id}` | Webshop → Product | Typical read load (detail), cold start reference |
| `GET /products/search?q=…` | Webshop → Product | Read load with heavier DB query |
| `POST /orders` (checkout) | Webshop → Order → Product (stock reservation) → Payment | **Cold start chain**, write load |
| `GET /orders/{id}` | Webshop → Order | Read load |

The shipment event (Order → Kafka → Transport) is **not** part of the measured response time, because it happens asynchronously after the checkout response.

Seed data: **10,000 products, 1,000 customers, 50,000 historical orders** (generated deterministically, identical for all runs).

## Metrics

| Metric | Definition | Tool | Unit |
|--------|-----------|------|------|
| **Cold start (end-to-end)** | Time from sending the first request (all services in the call chain at 0 replicas) until the first successful response | k6 / custom script | ms |
| **App startup time** | Startup time reported by each application itself (separates app start from platform overhead) | App logs | ms |
| **Cold start per hop** *(Phase 2)* | Contribution of each service in the chain to the total cold start | Distributed tracing (OpenTelemetry) | ms |
| **Idle memory** | Working set memory after startup, without load | Azure Monitor | MiB |
| **Memory under load** | Peak working set memory during S2 | Azure Monitor | MiB |
| **Latency** | p50 / p95 / p99 response time | k6 | ms |
| **Throughput** | Successful requests per second | k6 | req/s |
| **Error rate** | Share of failed requests | k6 | % |
| **Build time** | Clean build (incl. container image) in CI | GitHub Actions | s |
| **Image size** | Size of the final container image | Container registry | MB |
| **Operating cost** | Cost per scenario, calculated from consumed vCPU-seconds and GiB-seconds × Azure list price | Azure Monitor + calculation | € |
| **Developer friction** *(qualitative)* | Number and type of changes needed to make the application native-compatible (e.g. reflection hints, library replacements) | Log in `notes.md` | count + description |

## Test Scenarios

### Phase 1 (modular monolith, V1–V4/V5)

| ID | Scenario | Procedure | Repetitions |
|----|----------|-----------|-------------|
| **S1** | Cold start (read) | Wait until replica count = 0 (verified), then send a single `GET /products/{id}` | 30 per variant |
| **S1c** | Cold start (checkout) | Wait until replica count = 0, then send a single `POST /orders` | 30 per variant |
| **S2** | Steady load | 5 min ramp-up → 15 min constant load (mix: 85 % reads, 15 % checkouts) | 3 per variant |
| **S3** | Spike | Sudden jump to 10× load from scale-to-zero | 3 per variant |
| **S4** | Sporadic traffic (cost) | Simulated day: a few requests per hour with idle periods in between, so the service repeatedly scales to zero | 1 simulated day per variant |
| **B1** | Build | Clean build without cache in GitHub Actions | 5 per variant |

### Phase 2 (microservices, M-JVM and M-NAT)

| ID | Scenario | Procedure | Repetitions |
|----|----------|-----------|-------------|
| **C1** | Checkout cold start – full chain | All services at 0 replicas (verified), then a single `POST /orders` | 30 per variant |
| **C2** | Checkout cold start – entry warm | Webshop service warm, all downstream services at 0 replicas, then a single `POST /orders` | 30 per variant |
| **C3** | Read cold start | All services at 0 replicas, then a single `GET /products/{id}` (2-hop chain) | 30 per variant |

The Phase 1 results of S1c for the same runtimes serve as the modular-monolith baseline for H6 and H7.

### Fairness rules

- Variants are measured in **randomised order**, not always in the same sequence.
- All runs of one scenario take place within the **same time window** (to limit platform noise).
- A **warm-up phase** precedes S2; its data is discarded.
- All versions, limits and settings are documented in `versions.md` **before** the first run.
- Contract tests against the OpenAPI specification must pass for every variant before measuring.
- The business logic is shared; differences in code between variants are limited to framework wiring and are documented.
