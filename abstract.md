# Circuit Breakers for Multi-Agent LLM Systems: Preventing Cascading Failures through Reasoning-Aware Fault Tolerance

**Abstract:** We present reasoning-aware circuit breakers for multi-agent LLM systems—an architectural pattern addressing cascading failure propagation in collaborative language model pipelines. Unlike single-inference failures that terminate gracefully, multi-agent errors cascade: one agent's hallucination corrupts downstream reasoning, creating compounding degradation. Our approach adapts distributed systems circuit breaker patterns with semantic failure detection (confidence scoring, reasoning consistency checks, context overflow detection) tailored to LLM agent characteristics. We evaluate five protection configurations across 275 experimental runs, demonstrating that AI-aware circuit breakers achieve 66.7% reduction in cascading failure rate (CFR) compared to timeout-only baselines (p<0.01), with adaptive variants showing greatest efficacy. These results validate circuit breakers as first-class reliability primitives for multi-agent LLM pipelines. We release experimental code and detailed results.

**Contributions:**
- First circuit breaker architecture designed for multi-agent LLM systems
- Quantitative validation showing 33-67% CFR reduction across configurations
- Statistical significance (chi-square, p<0.01)
- Open-source implementation

**Timeline:** Concept proposed March 2026; empirical validation completed March 2026.

**Submission:** arXiv preprint

**Keywords:** circuit breakers, multi-agent systems, LLM reliability, fault tolerance, cascading failures, AI safety