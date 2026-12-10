# Scope, Timebox & Budget

| | Phase 1 | Phase 2 |
|---|---|---|
| **Timebox** | 5 weeks | 3 weeks |
| **Budget** | max. $25 Azure credit | max. $15 Azure credit |
| **Done when** | H1–H5 confirmed or rejected, raw data in the repo, interim results in [results.md](results.md) | H6–H7 confirmed or rejected, decision rule, framework assessment and portfolio projection in [results.md](results.md) |

Budget alerts are set at 50 % and 80 % of each phase budget.

**Out of scope:** cost curve across traffic levels (→ [Break-even of Scale-to-Zero](https://github.com/enessosa/study-scale-to-zero-breakeven)), detailed comparison of modular monolith vs. microservices beyond cold start (→ [Modular Monolith vs. Microservices](https://github.com/enessosa/study-modulith-vs-microservices)), other cloud providers, other languages.

## Planned Repository Structure

```
├── README.md            # overview
├── versions.md          # pinned versions and settings
├── notes.md             # lab journal, incl. developer friction
├── infra/               # Terraform (Azure Container Apps, PostgreSQL, Kafka, monitoring)
├── variants/
│   ├── phase1/          # build configuration per runtime variant (V1–V5)
│   └── phase2/          # microservice deployment configuration (M-JVM, M-NAT)
├── load-tests/          # k6 scripts for S1–S4 and C1–C3
├── data/raw/            # raw measurement data
├── analysis/            # evaluation scripts and charts
└── docs/                # study design, hypotheses, results, ADRs
```

The application code itself lives in the separate repository [`webshop-reference-app`](https://github.com/enessosa/webshop-reference-app).
