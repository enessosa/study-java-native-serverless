# Threats to Validity & Architecture Translation

## Threats to Validity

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

## From Service to Landscape

The measurements are made on **one** application. The conclusion is lifted to the **architecture and portfolio level**:

1. **Decision rule for solution architects:** *"Native compilation is recommended for services with traffic profile X, topology Y and build constraints Z."*
2. **Framework standard assessment for enterprise architects:** Should an organisation move from Spring Boot to Quarkus as its standard for new Java services? The measured results are combined with non-measured criteria:
   - adherence to open standards (Jakarta EE / MicroProfile) and vendor lock-in
   - availability of skills on the job market
   - migration effort for an existing Spring Boot portfolio
   - ecosystem maturity and long-term support
3. **Portfolio projection:** A model portfolio of 50 Java services with a realistic distribution of traffic profiles and topologies is used to estimate the overall effect of a native-by-default standard on operating cost, build infrastructure and required skills.
4. **Technology radar entry:** The result is expressed as a recommendation in the form *Adopt / Trial / Assess / Hold* for defined service classes.
