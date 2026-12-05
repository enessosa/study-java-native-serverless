# Study 01 – Java Native Compilation on Serverless Containers

> **Status:** 🟡 Pre-registered – hypotheses and test design defined, **no measurements yet**.
> Hypotheses are committed *before* any measurement. The commit history serves as proof that they were not adjusted afterwards.

---

## 1. Context

Serverless container platforms (e.g. Azure Container Apps) can scale services down to zero replicas when they are idle. This saves cost, but the first request after an idle period has to wait for a **cold start**.

Java services traditionally start slowly because the JVM loads and JIT-compiles classes at runtime. **Native compilation** (GraalVM Native Image) compiles the application ahead of time into a native binary. This promises much faster startup and lower memory usage, but it comes with trade-offs: longer builds, potentially lower peak performance and restrictions such as reflection.

Two architecture questions follow from this:

1. **Runtime and framework standard:** Should an organisation define native compilation – and possibly a cloud-native framework such as Quarkus instead of Spring Boot – as a standard for certain classes of Java services?
2. **Interaction with service granularity:** In a microservice architecture, one user request can pass through several services. If every service scales to zero, cold starts may **add up along the call chain**. Native compilation could therefore be more valuable for microservices than for a single deployable (modular monolith).

## 2. Goal (GQM)

**Analyse** Java runtime variants (Spring Boot vs. Quarkus, JVM vs. native) in two deployment topologies (modular monolith vs. microservices)
**for the purpose of** comparison and decision support
**with respect to** cold start, resource consumption, performance, build effort and operating cost
**from the viewpoint of** a solution / enterprise architect
**in the context of** a business web application on Azure Container Apps with scale-to-zero.

## 3. Study Design Overview

The study is split into two phases so that Phase 1 produces a complete result on its own.

| Phase | Question | Topology | Variants |
|-------|----------|----------|----------|
| **Phase 1** | Which runtime/framework combination performs best on serverless? | Modular monolith (one deployable) | 4 (+1 optional) |
| **Phase 2** | How does the benefit of native compilation change when cold starts chain across services? | Microservices | 2 (best JVM + best native from Phase 1) |

## 4. Research Questions & Hypotheses

Thresholds are deliberately concrete so that each hypothesis can be **clearly confirmed or rejected**.

### Phase 1 – Runtime comparison (modular monolith)

| ID | Research question | Hypothesis | Rejected if |
|----|-------------------|------------|-------------|
| **RQ1** | How much does native compilation reduce cold start time? | **H1:** Native variants reach the first successful response after scale-from-zero at least **5× faster** than the JVM variant of the same framework (median). | Median speed-up < 5× |
| **RQ2** | How much memory does native compilation save? | **H2:** Native variants use at most **50 %** of the idle memory (working set) of the JVM variant of the same framework. | Native idle memory > 50 % of JVM |
| **RQ3** | What does native compilation cost elsewhere? | **H3a:** Under steady load, the p95 latency of native variants is at most **20 % worse** than that of the JVM variant of the same framework. <br> **H3b:** Native builds take at least **3× longer** than JVM builds of the same framework. | H3a: p95 more than 20 % worse <br> H3b: build-time factor < 3× |
| **RQ4** | Is native compilation cheaper for sporadically used services? | **H4:** For a sporadic traffic profile (S4), native variants cause at most **70 %** of the operating cost of the JVM variant of the same framework. | Native cost > 70 % of JVM |
| **RQ5** | Is Quarkus better suited for serverless than Spring Boot? | **H5:** Quarkus Native has a lower median cold start than Spring Boot Native, **and** Quarkus JVM has a lower median cold start than Spring Boot JVM – each by at least **20 %**. | One of the two comparisons shows less than 20 % difference or favours Spring Boot |

### Phase 2 – Cold start chains (microservices)

| ID | Research question | Hypothesis | Rejected if |
|----|-------------------|------------|-------------|
| **RQ6** | Do cold starts add up in a microservice call chain? | **H6:** With all services scaled to zero, the end-to-end cold start of the checkout flow in the microservice topology is at least **2× longer** than in the modular monolith (same runtime). | Factor < 2× |
| **RQ7** | Is native compilation more valuable for microservices than for a monolith? | **H7:** The **absolute** time saved by native compilation (median JVM − median native) on the checkout cold start is at least **2× larger** in the microservice topology than in the modular monolith. | Factor < 2× |

> The detailed cost curve (*at what traffic level does scale-to-zero stop paying off?*) is **not** part of this study. It is covered in Study 02 (Break-even of Scale-to-Zero).

## 5. Variables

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

See [Section 7 – Metrics](#7-metrics).

### Constants (what stays the same)

| Constant | Value |
|----------|-------|
| Test object | `shop-testbed` – identical business logic and API (OpenAPI contract) in all variants |
| Business logic | Framework-independent domain module shared by all variants; only the framework/infrastructure layer differs |
| Platform | Azure Container Apps, consumption plan |
| Scaling | `minReplicas = 0` for all services in the request path |
| Region | *to be pinned* (e.g. Germany West Central) |
| Container limits | *to be pinned* (e.g. 0.5 vCPU / 1 GiB per container) – identical for all variants |
| Database | Same PostgreSQL instance, **always on** (so that DB cold start does not distort results) |
| DB connection pool | Same pool size per service in all variants |
| Messaging | Kafka broker **always on**; same configuration in all runs |
| Authentication | Disabled (`AUTH_MODE=none`) – authentication overhead is examined in Study 03 |
| JDK / GraalVM version | *to be pinned* – same Java version for all variants |
| Framework versions | *to be pinned* in `versions.md` before the first measurement |
| Load scripts | Identical k6 scripts for all variants |
| Load generator | Runs in the same cloud region, never from a home connection |

## 6. Test Object

The application under test is a small webshop (`shop-testbed`). It is derived from an earlier university project with distributed services and was cleaned up for comparable measurements (see `docs/adr/`).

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

## 7. Metrics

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

## 8. Test Design

### Phase 1 scenarios (modular monolith, V1–V4/V5)

| ID | Scenario | Procedure | Repetitions |
|----|----------|-----------|-------------|
| **S1** | Cold start (read) | Wait until replica count = 0 (verified), then send a single `GET /products/{id}` | 30 per variant |
| **S1c** | Cold start (checkout) | Wait until replica count = 0, then send a single `POST /orders` | 30 per variant |
| **S2** | Steady load | 5 min ramp-up → 15 min constant load (mix: 85 % reads, 15 % checkouts) | 3 per variant |
| **S3** | Spike | Sudden jump to 10× load from scale-to-zero | 3 per variant |
| **S4** | Sporadic traffic (cost) | Simulated day: a few requests per hour with idle periods in between, so the service repeatedly scales to zero | 1 simulated day per variant |
| **B1** | Build | Clean build without cache in GitHub Actions | 5 per variant |

### Phase 2 scenarios (microservices, M-JVM and M-NAT)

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

## 9. Threats to Validity

| Type | Threat | Mitigation |
|------|--------|------------|
| Internal | Cold start also depends on the platform (image pull, scheduling), not only on the app | Measure app startup time separately; compare image sizes |
| Internal | Variants differ in code quality, not only in runtime | Shared domain module, contract tests, documented framework-specific code |
| Internal | Cloud platform noise (noisy neighbours, time of day) | Randomised order, repetitions, same time window |
| Internal | In Phase 2, network latency between services adds to the response time independently of cold starts | Measure warm request latency of the same chain and report cold start overhead separately |
| Internal | Framework and runtime effects could be mixed in Phase 2 | Fixed selection rule; same-framework comparison if best variants differ in framework |
| External | Test object is small; large applications may behave differently | State explicitly in the conclusion |
| External | Only one cloud provider and one region | State explicitly; possible follow-up study |
| External | Kafka broker and database run permanently and are excluded from cost comparison | State explicitly; cost results apply to the application tier only |
| Construct | "Cost" is calculated from metrics, not taken from the real invoice | Document the calculation method; cross-check with Azure Cost Management where possible |

## 10. From Service to Landscape (Architecture Translation)

The measurements are made on **one** application. The conclusion is lifted to the **architecture and portfolio level**:

1. **Decision rule for solution architects:** *"Native compilation is recommended for services with traffic profile X, topology Y and build constraints Z."*
2. **Framework standard assessment for enterprise architects:** Should an organisation move from Spring Boot to Quarkus as its standard for new Java services? The measured results are combined with non-measured criteria:
   - adherence to open standards (Jakarta EE / MicroProfile) and vendor lock-in
   - availability of skills on the job market
   - migration effort for an existing Spring Boot portfolio
   - ecosystem maturity and long-term support
3. **Portfolio projection:** A model portfolio of 50 Java services with a realistic distribution of traffic profiles and topologies is used to estimate the overall effect of a native-by-default standard on operating cost, build infrastructure and required skills.
4. **Technology radar entry:** The result is expressed as a recommendation in the form *Adopt / Trial / Assess / Hold* for defined service classes.

## 11. Scope, Timebox & Budget

| | Phase 1 | Phase 2 |
|---|---|---|
| **Timebox** | 5 weeks | 3 weeks |
| **Budget** | max. $25 Azure credit | max. $15 Azure credit |
| **Done when** | H1–H5 confirmed or rejected, raw data in the repo, interim results in this README | H6–H7 confirmed or rejected, decision rule, framework assessment and portfolio projection in this README |

Budget alerts are set at 50 % and 80 % of each phase budget.

**Out of scope:** cost curve across traffic levels (→ Study 02), detailed comparison of modular monolith vs. microservices beyond cold start (→ Study 03), other cloud providers, other languages.

## 12. Planned Repository Structure

```
├── README.md            # this document
├── versions.md          # pinned versions and settings
├── notes.md             # lab journal, incl. developer friction
├── infra/               # Terraform (Azure Container Apps, PostgreSQL, Kafka, monitoring)
├── variants/
│   ├── phase1/          # build configuration per runtime variant (V1–V5)
│   └── phase2/          # microservice deployment configuration (M-JVM, M-NAT)
├── load-tests/          # k6 scripts for S1–S4 and C1–C3
├── data/raw/            # raw measurement data
├── analysis/            # evaluation scripts and charts
└── docs/adr/            # architecture decision records for the study design
```

The application code itself lives in the separate repository `shop-testbed`.

## 13. Results

*To be filled in after measurement.*

| Hypothesis | Phase | Result | Confirmed / rejected |
|------------|-------|--------|----------------------|
| H1 | 1 | – | – |
| H2 | 1 | – | – |
| H3a | 1 | – | – |
| H3b | 1 | – | – |
| H4 | 1 | – | – |
| H5 | 1 | – | – |
| H6 | 2 | – | – |
| H7 | 2 | – | – |

---
