# Research Questions & Hypotheses

Thresholds are deliberately concrete so that each hypothesis can be **clearly confirmed or rejected**.

## Phase 1 – Runtime comparison (modular monolith)

| ID | Research question | Hypothesis | Rejected if |
|----|-------------------|------------|-------------|
| **RQ1** | How much does native compilation reduce cold start time? | **H1:** Native variants reach the first successful response after scale-from-zero at least **5× faster** than the JVM variant of the same framework (median). | Median speed-up < 5× |
| **RQ2** | How much memory does native compilation save? | **H2:** Native variants use at most **50 %** of the idle memory (working set) of the JVM variant of the same framework. | Native idle memory > 50 % of JVM |
| **RQ3** | What does native compilation cost elsewhere? | **H3a:** Under steady load, the p95 latency of native variants is at most **20 % worse** than that of the JVM variant of the same framework. <br> **H3b:** Native builds take at least **3× longer** than JVM builds of the same framework. | H3a: p95 more than 20 % worse <br> H3b: build-time factor < 3× |
| **RQ4** | Is native compilation cheaper for sporadically used services? | **H4:** For a sporadic traffic profile (S4), native variants cause at most **70 %** of the operating cost of the JVM variant of the same framework. | Native cost > 70 % of JVM |
| **RQ5** | Is Quarkus better suited for serverless than Spring Boot? | **H5:** Quarkus Native has a lower median cold start than Spring Boot Native, **and** Quarkus JVM has a lower median cold start than Spring Boot JVM – each by at least **20 %**. | One of the two comparisons shows less than 20 % difference or favours Spring Boot |

## Phase 2 – Cold start chains (microservices)

| ID | Research question | Hypothesis | Rejected if |
|----|-------------------|------------|-------------|
| **RQ6** | Do cold starts add up in a microservice call chain? | **H6:** With all services scaled to zero, the end-to-end cold start of the checkout flow in the microservice topology is at least **2× longer** than in the modular monolith (same runtime). | Factor < 2× |
| **RQ7** | Is native compilation more valuable for microservices than for a monolith? | **H7:** The **absolute** time saved by native compilation (median JVM − median native) on the checkout cold start is at least **2× larger** in the microservice topology than in the modular monolith. | Factor < 2× |

> The detailed cost curve (*at what traffic level does scale-to-zero stop paying off?*) is **not** part of this study. It is covered in the study [Break-even of Scale-to-Zero](https://github.com/enessosa/study-scale-to-zero-breakeven).
