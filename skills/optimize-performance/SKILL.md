---
name: optimize-performance
description: "Use to diagnose and improve measured application performance, responsiveness, throughput and resource usage."
---

# Performance optimization

## Baseline first
Define target workload, hardware, runtime, environment, critical user journeys and performance budgets/SLOs. Inspect available profiler/benchmark setup. Record baseline (e.g. LCP, INP, CLS, bundle size, TTFB, p95 latency, throughput, memory, slow queries) only when measured or provided with a reliable source. Avoid made-up numbers.

## Analyze
1. Reproduce an actual slow journey, query, endpoint or background job where possible; record version/environment and method.
2. Investigate relevant bottlenecks: redundant network requests, excessive JS, slow rendering, images/fonts, caching, algorithmic complexity, N+1 queries, blocking I/O, memory leaks, avoidable serialization or synchronization.
3. Propose changes sorted by expected benefit, risk, implementation effort and regression hazards.
4. With permission, implement focused edits and benchmark with the same test inputs and environment; compare before/after with variability caveats.
5. Guard against performance improvements that harm accessibility, correctness, security or maintainability.

## Output
Performance report: workload, observed baseline, top bottlenecks with evidence, applied/proposed changes, before/after metrics (if available), reproducible commands, tradeoffs and remaining unknowns. When unable to benchmark, clearly say recommendations are hypotheses rather than verified improvements.
