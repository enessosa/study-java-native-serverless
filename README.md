# Java Native Compilation on Serverless Containers

> **Status:** 🟡 Pre-registered – hypotheses and test design defined, **no measurements yet**.
> Hypotheses are committed *before* any measurement. The commit history serves as proof that they were not adjusted afterwards.

Does native compilation (GraalVM) make Java services fit for scale-to-zero, and is it worth more in a microservice architecture, where cold starts add up along the call chain?

The study compares **Spring Boot vs. Quarkus × JVM vs. native** on Azure Container Apps and gives solution and enterprise architects a decision rule for Java runtime standards.

## Phases

| Phase | Question | Topology |
|-------|----------|----------|
| **1** | Which runtime/framework combination performs best on serverless? | Modular monolith |
| **2** | How does the benefit of native compilation change when cold starts chain across services? | Microservices |

## Key Hypotheses

- **H1–H2:** Native starts ≥ 5× faster and uses ≤ 50 % of the idle memory.
- **H3:** Paid for with ≤ 20 % worse p95 latency and ≥ 3× longer builds.
- **H4–H5:** Native is cheaper for sporadic traffic; Quarkus starts faster than Spring Boot.
- **H6–H7:** Cold starts add up in microservices, and native saves more there.

Exact thresholds and rejection criteria: [docs/hypotheses.md](docs/hypotheses.md).

## Documentation

| Document | Content |
|----------|---------|
| [Hypotheses](docs/hypotheses.md) | Research questions, hypotheses, rejection criteria |
| [Study design](docs/study-design.md) | Context, variables, test object, metrics, scenarios, fairness rules |
| [Validity & translation](docs/validity-and-translation.md) | Threats to validity, lifting results to architecture level |
| [Plan](docs/plan.md) | Timebox, budget, scope, repository structure |
| [Results](docs/results.md) | Measured results (pending) |

## Related

- System under test: [`webshop-reference-app`](https://github.com/enessosa/webshop-reference-app)
- [Break-even of Scale-to-Zero](https://github.com/enessosa/study-scale-to-zero-breakeven)
- [Modular Monolith vs. Microservices](https://github.com/enessosa/study-modulith-vs-microservices)
