# Study 01 – Java Native Compilation on Serverless Containers

> **Status:** 🟡 Pre-registered – hypotheses and test design defined, **no measurements yet**.
> Hypotheses are committed *before* any measurement. The commit history serves as proof that they were not adjusted afterwards.

---

## 1. Context

Serverless container platforms (e.g. Azure Container Apps) can scale a service down to zero replicas when it is idle. This saves cost, but the first request after an idle period has to wait for a **cold start**.

Java services traditionally start slowly because the JVM loads and JIT-compiles classes at runtime. **Native compilation** (GraalVM Native Image, via Quarkus or Spring Boot) compiles the application ahead of time into a native binary. This promises much faster startup and lower memory usage, but it comes with trade-offs: longer builds, reduced peak performance and restrictions such as reflection.

In many organisations this is treated as a framework choice made by individual development teams. This study treats it as an **architecture decision**: should an organisation define native compilation as a standard for certain classes of Java services?

## 2. Goal (GQM)

**Analyse** Java runtime variants (JVM vs. native, Spring Boot vs. Quarkus)
**for the purpose of** comparison and decision support
**with respect to** cold start, resource consumption, performance, build effort and operating cost
**from the viewpoint of** a solution / enterprise architect
**in the context of** low-to-medium-traffic business services on Azure Container Apps with scale-to-zero.

## 3. Research Questions & Hypotheses

Thresholds are deliberately concrete so that each hypothesis can be **clearly confirmed or rejected**.

| ID | Research question | Hypothesis | Rejected if |
|----|-------------------|------------|-------------|
| **RQ1** | How much does native compilation reduce cold start time? | **H1:** Native variants reach the first successful response after scale-from-zero at least **5× faster** than the JVM variant of the same framework (median). | Median speed-up < 5× |
| **RQ2** | How much memory does native compilation save? | **H2:** Native variants use at most **50 %** of the idle memory (working set) of the JVM variant of the same framework. | Native idle memory > 50 % of JVM |
| **RQ3** | What does native compilation cost elsewhere? | **H3a:** Under steady load, the p95 latency of native variants is at most **20 % worse** than that of the JVM variant. <br> **H3b:** Native builds take at least **3× longer** than JVM builds. | H3a: p95 more than 20 % worse <br> H3b: build-time factor < 3× |
| **RQ4** | Is native compilation cheaper for sporadically used services? | **H4:** For a sporadic traffic profile (see S4), native variants cause at most **70 %** of the operating cost of the JVM variant. | Native cost > 70 % of JVM |

> The detailed cost curve (*at what traffic level does scale-to-zero stop paying off?*) is **not** part of this study. It is covered in Study 02 (Break-even of Scale-to-Zero).

## 4. Variables

### Independent variable (what is varied)

| Variant | Framework | Runtime |
|---------|-----------|---------|
| **V1** | Spring Boot | JVM |
| **V2** | Spring Boot | Native (GraalVM) |
| **V3** | Quarkus | JVM |
| **V4** | Quarkus | Native (GraalVM / Mandrel) |
| *V5 (optional)* | *Spring Boot* | *JVM + AOT cache (Project Leyden)* |

### Dependent variables (what is measured)

See [Section 6 – Metrics](#6-metrics).

### Constants (what stays the same)

| Constant | Value |
|----------|-------|
| Test object | `eam-testbed` – identical business logic and API (OpenAPI contract) in all variants |
| Platform | Azure Container Apps, consumption plan, `minReplicas = 0` |
| Region | *to be pinned* (e.g. Germany West Central) |
| Container limits | *to be pinned* (e.g. 0.5 vCPU / 1 GiB) – identical for all variants |
| Database | Same PostgreSQL instance, **always on** (so that DB cold start does not distort results) |
| DB connection pool | Same pool size in all variants |
| JDK / GraalVM version | *to be pinned* – same Java version for all variants |
| Framework versions | *to be pinned* in `versions.md` before the first measurement |
| Load scripts | Identical k6 scripts for all variants |
| Load generator | Runs in the same cloud region, never from a home connection |

## 5. Test Object

The service under test is a minimal EAM application (`eam-testbed`) with the entities **Application**, **Interface**, **Lifecycle** and **Owner**.

Endpoints used in the tests:

| Endpoint | Purpose in the test |
|----------|---------------------|
| `GET /health` | Readiness check, cold start detection |
| `GET /applications?page=…` | Typical read load (list) |
| `GET /applications/{id}` | Typical read load (detail) |
| `GET /applications/{id}/impact` | Dependency query ("what is affected if this application fails?") – produces realistic DB load |
| `POST /applications` | Write load |

Seed data: **2,000 applications, 5,000 interfaces** (generated, identical for all runs).

## 6. Metrics

| Metric | Definition | Tool | Unit |
|--------|-----------|------|------|
| **Cold start (end-to-end)** | Time from sending the first request (replicas = 0) until the first successful `200` response | k6 / custom script | ms |
| **App startup time** | Startup time reported by the application itself (separates app start from platform overhead) | App logs | ms |
| **Idle memory** | Working set memory after startup, without load | Azure Monitor | MiB |
| **Memory under load** | Peak working set memory during S2 | Azure Monitor | MiB |
| **Latency** | p50 / p95 / p99 response time | k6 | ms |
| **Throughput** | Successful requests per second | k6 | req/s |
| **Error rate** | Share of failed requests | k6 | % |
| **Build time** | Clean build (incl. container image) in CI | GitHub Actions | s |
| **Image size** | Size of the final container image | Container registry | MB |
| **Operating cost** | Cost per scenario, calculated from consumed vCPU-seconds and GiB-seconds × Azure list price | Azure Monitor + calculation | € |
| **Developer friction** *(qualitative)* | Number and type of changes needed to make the application native-compatible (e.g. reflection hints) | Log in `notes.md` | count + description |

## 7. Test Design

### Scenarios

| ID | Scenario | Procedure | Repetitions |
|----|----------|-----------|-------------|
| **S1** | Cold start | Wait until replica count = 0 (verified), then send a single request to `/applications` | 30 per variant |
| **S2** | Steady load | 5 min ramp-up → 15 min constant load (read/write mix 90/10) | 3 per variant |
| **S3** | Spike | Sudden jump to 10× load from scale-to-zero | 3 per variant |
| **S4** | Sporadic traffic (cost) | Simulated day: a few requests per hour with idle periods in between, so the service repeatedly scales to zero | 1 simulated day per variant |
| **B1** | Build | Clean build without cache in GitHub Actions | 5 per variant |

### Fairness rules

- Variants are measured in **randomised order**, not always V1 → V4.
- All runs of one scenario take place within the **same time window** (to limit platform noise).
- A **warm-up phase** precedes S2; its data is discarded.
- All versions, limits and settings are documented in `versions.md` **before** the first run.
- Contract tests against the OpenAPI specification must pass for every variant before measuring.

## 8. Threats to Validity

| Type | Threat | Mitigation |
|------|--------|------------|
| Internal | Cold start also depends on the platform (image pull, scheduling), not only on the app | Measure app startup time separately; compare image sizes |
| Internal | Variants differ in code quality, not only in runtime | Shared business logic module, contract tests, code review |
| Internal | Cloud platform noise (noisy neighbours, time of day) | Randomised order, repetitions, same time window |
| External | Test object is small; large applications may behave differently | State explicitly in the conclusion |
| External | Only one cloud provider and one region | State explicitly; possible follow-up study |
| Construct | "Cost" is calculated from metrics, not taken from the real invoice | Document the calculation method; cross-check with Azure Cost Management where possible |

## 9. From Service to Landscape (Architecture Translation)

The measurements are made on **one** service. The conclusion is lifted to the **portfolio level**:

1. **Decision rule for solution architects:** *"Native compilation is recommended for services with traffic profile X and build constraints Y."*
2. **Portfolio projection for enterprise architects:** A model portfolio of 50 Java services with a realistic distribution of traffic profiles is used to estimate the overall effect of a native-by-default standard on operating cost, build infrastructure and required skills.
3. **Technology radar entry:** The result is expressed as a recommendation in the form *Adopt / Trial / Assess / Hold* for defined service classes.

## 10. Scope, Timebox & Budget

| | |
|---|---|
| **Timebox** | 5 weeks |
| **Budget** | max. $25 Azure credit (budget alert at 50 % and 80 %) |
| **Done when** | All hypotheses are confirmed or rejected, raw data is in the repo, and this README contains results, decision rule and portfolio projection |
| **Out of scope** | Cost curve across traffic levels (→ Study 02), other cloud providers, other languages |

## 11. Planned Repository Structure

```
├── README.md            # this document
├── versions.md          # pinned versions and settings
├── notes.md             # lab journal, incl. developer friction
├── infra/               # Terraform (Azure Container Apps, PostgreSQL, monitoring)
├── variants/            # build configuration per variant (V1–V5)
├── load-tests/          # k6 scripts for S1–S4
├── data/raw/            # raw measurement data
├── analysis/            # evaluation scripts and charts
└── docs/adr/            # architecture decision records for the study design
```

## 12. Results

*To be filled in after measurement.*

| Hypothesis | Result | Confirmed / rejected |
|------------|--------|----------------------|
| H1 | – | – |
| H2 | – | – |
| H3a | – | – |
| H3b | – | – |
| H4 | – | – |

---

*Part of a series of architecture studies. Related: Study 02 – Break-even of Scale-to-Zero, Study 03 – Modular Monolith vs. Microservices.*
