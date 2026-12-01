# Round 6 — Architecture and System Design — Interview Questions and Answers

**Question count:** 25

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. Design an enterprise document Q&A assistant.

**Answer:** Use authenticated API gateway, identity-aware ingestion, parser/chunker, embedding/index pipeline, metadata/ACL store, filtered retrieval, LLM answer generation with citations, evaluation and telemetry.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. How would you design an agent that checks service status?

**Answer:** Expose a narrowly scoped read-only tool behind an authenticated backend; validate request IDs, authorize user access, call the system with timeout and return typed results.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. How would you design a production change-request agent?

**Answer:** Agent drafts a request and gathers evidence; policy service validates it; authorized human approves; a separate execution service submits with idempotency and audit logging.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. How would you separate Java and Python responsibilities?

**Answer:** Java owns enterprise APIs, identity, business rules and integration contracts; Python owns AI orchestration and retrieval. Keep contracts versioned and avoid duplicating authorization.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. REST versus messaging for AI integration?

**Answer:** REST suits synchronous request/response and interactive tasks. Messaging suits durable, asynchronous, long-running or bursty work with explicit status tracking.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. How do you scale RAG ingestion?

**Answer:** Use event-driven jobs, bounded workers, idempotent document versions, batch embeddings, retry queues and separate ingestion from online query capacity.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. How do you scale online retrieval?

**Answer:** Index and partition according to workload, filter by tenant/ACL, tune ANN parameters, cache safe repeated queries and monitor recall and latency.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. How would you design multi-tenancy?

**Answer:** Carry authenticated tenant identity from the gateway, enforce tenant filters in every data access path, isolate secrets and audit cross-tenant denial tests.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. How would you design high availability for an AI app?

**Answer:** Use multiple service instances, health checks, resilient dependencies, durable queues for asynchronous tasks, provider fallback and graceful degradation; define SLOs.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. How do you avoid a single point of failure in the vector store?

**Answer:** Use managed/high-availability database deployment, backups, replicas where appropriate, tested restore procedures and a defined degraded mode.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. How would you design an LLM gateway?

**Answer:** Centralize authentication, provider routing, policy checks, rate limits, quotas, timeout/retry policy, model allowlists, telemetry and cost attribution.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. How do you choose between one agent and multiple agents?

**Answer:** Start with one bounded workflow. Split roles only when distinct context, tools, ownership or evaluation justify the coordination overhead.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. How would you design a human approval workflow?

**Answer:** Persist a pending action and immutable context, notify the authorized approver, revalidate policy at approval time, execute idempotently and record audit events.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. How do you make long-running agent jobs reliable?

**Answer:** Persist workflow state/checkpoints, use a durable queue, define deadlines and retries, make tools idempotent and expose job status and cancellation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. How would you handle model provider migration?

**Answer:** Use a provider abstraction, maintain prompt/schema tests, evaluate candidate models, compare latency/cost/quality, canary traffic and retain rollback.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. How do you design observability across services?

**Answer:** Propagate trace and correlation IDs; instrument gateway, Java, Python, retrieval, model and tools; use structured logs and metrics with sensitive-data redaction.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. What is a good AI service SLO?

**Answer:** Define availability and latency percentiles plus task-level measures such as retrieval success or human-rated quality; do not use one metric as a proxy for all quality.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. How would you reduce latency in a multi-step agent?

**Answer:** Remove unnecessary model calls, parallelize independent safe retrieval, choose smaller suitable models, stream output, cache permission-safe results and set step/time budgets.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. How would you control costs at architecture level?

**Answer:** Apply tenant quotas, model routing, token budgets, context compression, caching, batching and per-task cost dashboards; measure cost against successful outcomes.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. How would you design a safe incident investigation assistant?

**Answer:** Read-only integrations gather logs and runbooks; retrieval respects access; the agent produces evidence-linked hypotheses; a human approves any remediation action.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. How would you handle partial failure across services?

**Answer:** Define deadlines, retry only transient/idempotent operations, persist asynchronous work, return partial status where useful and use compensation for completed side effects.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. How do you version API contracts?

**Answer:** Use backward-compatible additive changes where possible, explicit versioning for breaking changes, schema validation and consumer contract tests.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. How would you protect against duplicate event processing?

**Answer:** Use stable event IDs, idempotent consumers, deduplication state and transactional/outbox patterns where required.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What is the strangler pattern?

**Answer:** Gradually replace a legacy system by routing selected capabilities to new services while keeping remaining functionality in the old system until migration completes.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. How would you present an architecture decision?

**Answer:** State context and constraints, compare viable options, explain chosen trade-offs, document consequences and define measures that could trigger reconsideration.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
