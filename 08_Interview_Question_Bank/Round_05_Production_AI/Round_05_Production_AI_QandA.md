# Round 5 — Production AI Engineering — Interview Questions and Answers

**Question count:** 34

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. What is an AI guardrail?

**Answer:** A policy and technical control that constrains inputs, outputs or actions to reduce unsafe, unauthorized or non-compliant behaviour.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. How do you defend against prompt injection?

**Answer:** Treat user and retrieved content as untrusted, separate instructions from data, constrain tools, validate outputs and enforce permissions outside the model.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. Can prompt wording alone secure an agent?

**Answer:** No. Security must be enforced by application authorization, tool allowlists, validation, isolation, auditing and human approval where needed.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. How do you prevent data leakage in RAG?

**Answer:** Apply identity-aware retrieval filters, tenant isolation, document permissions and output controls before context reaches the model.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. What is least privilege for tools?

**Answer:** Give each tool and service only the minimum permissions required; separate read-only from write operations and scope credentials.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. How do you secure a state-changing tool?

**Answer:** Validate the request, authenticate the user, authorize the specific action, enforce business rules and idempotency, require approval when appropriate, and audit execution.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. What is red teaming for AI?

**Answer:** Structured adversarial testing that probes prompt injection, data exfiltration, unsafe outputs, tool misuse, policy bypass and boundary conditions.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. How do you test non-deterministic output?

**Answer:** Use fixed datasets, schema and invariant checks, rubric-based scoring, tolerance thresholds and human review rather than relying only on exact string equality.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. What is an offline evaluation?

**Answer:** Testing a model/prompt/retrieval version against a curated dataset before release, allowing comparison without exposing users to the change.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. What is online evaluation?

**Answer:** Monitoring real production behaviour through telemetry, user feedback, sampled review and task outcomes under privacy and consent policies.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. What is a golden dataset?

**Answer:** A versioned set of representative inputs with expected evidence, labels or scoring criteria used for regression evaluation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. How do you measure tool reliability?

**Answer:** Track tool-call rate, valid-argument rate, authorization denials, success/error rate, latency, retries and downstream business outcome.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. What is an SLO for an AI service?

**Answer:** A measurable target for service behaviour, such as availability or latency, potentially supplemented with quality and safety targets.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. Why measure end-to-end latency?

**Answer:** Users experience the whole chain—gateway, retrieval, model calls and tools—not just model response time. Trace each span to find bottlenecks.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. What is a correlation ID?

**Answer:** An identifier propagated across services and logs to connect events belonging to one request or workflow.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. What should AI telemetry include?

**Answer:** Model/provider/version, prompt version, token counts, latency, retrieval IDs, tool outcomes and errors, while redacting secrets and sensitive content.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. How do you handle provider outage?

**Answer:** Use bounded retries, circuit breaking, queues where appropriate, an approved fallback or graceful degradation, and clear user messaging.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. What is graceful degradation?

**Answer:** Providing a reduced but safe capability when a dependency fails, such as returning retrieved sources without a generated summary.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. How should retries be configured?

**Answer:** Use a bounded attempt count, exponential backoff with jitter, an overall deadline and retryable error classification; avoid duplicate side effects.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. What is a token budget?

**Answer:** A per-request or per-workflow limit on input/output tokens and associated cost, enforced before and during execution.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. How do you control LLM cost?

**Answer:** Measure cost per successful task, choose appropriate models, reduce unnecessary context and calls, cache safe results and set quotas.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. What is caching risk in AI applications?

**Answer:** Responses may be user-specific, stale or permission-dependent. Cache keys must include relevant identity, data version and prompt/model version, or avoid caching.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. How do you manage model changes?

**Answer:** Version models and prompts, run regression evaluations, compare quality/cost/latency and roll out gradually with rollback criteria.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What is canary deployment?

**Answer:** Releasing a change to a small portion of traffic, observing metrics and quality, then expanding or rolling back.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. How do you handle PII?

**Answer:** Minimize collection, classify and redact where possible, restrict access, encrypt in transit/at rest, define retention and comply with applicable policy.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q26. How do you test authorization?

**Answer:** Test allowed and denied users across tenants, documents and tools; include negative cases and ensure authorization is checked server-side on every action.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q27. What is a contract test?

**Answer:** A test that verifies a service provider and consumer agree on request/response structure and semantics, reducing integration surprises.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q28. Unit versus integration test?

**Answer:** Unit tests isolate a component; integration tests exercise real boundaries such as database, HTTP client or framework wiring.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q29. How do you test an LLM provider wrapper?

**Answer:** Mock provider responses for deterministic unit tests, then use limited contract/smoke tests against the provider and track schema/latency behaviour.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q30. What is a fallback model strategy?

**Answer:** A controlled alternate model path with compatibility checks, explicit trigger conditions and evaluation of quality and policy differences.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q31. What is backpressure?

**Answer:** A mechanism to slow or reject incoming work when downstream capacity is saturated, preventing unbounded queues and resource exhaustion.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q32. How do you protect downstream APIs?

**Answer:** Use rate limits, concurrency caps, timeouts, circuit breakers, bulkheads and queue-based buffering where suitable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q33. What is a runbook?

**Answer:** An operational guide describing symptoms, dashboards, diagnostics, safe mitigation, escalation and recovery steps.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q34. What should be in a production readiness review?

**Answer:** Security, privacy, reliability, capacity, cost, quality evaluation, observability, deployment/rollback, ownership and incident response.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
