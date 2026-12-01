# Day 05 — Microservices, Resilience & Security

**Program:** Java Full Stack + Agentic AI Interview Mastery  
**Focus:** Service boundaries, synchronous/asynchronous communication, timeout, retry, circuit breaker, bulkhead, OAuth2/JWT

## 1. Learning objectives

By the end of this lesson, you should be able to:
- Explain the main concepts in this lesson without relying on framework buzzwords.
- Implement or design a small working example.
- Describe failure modes, security implications and trade-offs.
- Connect the topic to the Enterprise Agentic AI Assistant capstone.
- Answer interview questions at explanation, implementation and architecture levels.

## 2. Core concepts

### What to understand

Service boundaries, synchronous/asynchronous communication, timeout, retry, circuit breaker, bulkhead, OAuth2/JWT

Treat this lesson as an engineering topic, not a vocabulary exercise. Start with the problem being solved, identify the inputs and outputs, understand the control flow, and then examine correctness, security, performance and operational behaviour.

### Engineering reasoning

For each design choice, ask:
1. What requirement does this solve?
2. What assumptions am I making?
3. What can fail, and how will the system recover?
4. What data is sensitive or access-controlled?
5. How will I test correctness?
6. What metrics or logs will prove that it works?
7. What is the simplest design that meets the requirement?

## 3. Practical implementation guidance

Use the following implementation sequence:
1. Create a small reproducible example with synthetic data.
2. Define input/output contracts before implementation.
3. Implement the happy path.
4. Add validation and explicit error handling.
5. Add tests for edge cases and failure paths.
6. Add structured logs and useful metrics.
7. Document how to run the example locally.
8. Record one design trade-off and one limitation.

**Suggested assignment:** Design a resilient service-to-service flow; implement bounded retries and idempotency; explain authentication versus authorization.

**Expected deliverable:** A microservice design and a failure-handling implementation.

## 4. Interview questions and model answers

### Q1. How would you explain the main purpose of this topic?

**Answer:** Explain the business or engineering problem first, then describe the mechanism and the conditions under which the approach is useful. A strong answer includes one concrete example and at least one limitation.

### Q2. What trade-offs should an engineer consider?

**Answer:** Consider correctness, complexity, latency, throughput, cost, security, maintainability and operational support. The right choice depends on workload and constraints; avoid claiming that one technology is universally best.

### Q3. How would you test the implementation?

**Answer:** Test the normal path, boundary conditions, invalid inputs, dependency failures and concurrency where relevant. Keep deterministic logic in unit tests; use integration tests for real boundaries and explicit evaluation datasets for probabilistic AI behaviour.

### Q4. How would you make the solution production-ready?

**Answer:** Add authentication and authorization, input validation, bounded timeouts/retries, observability, resource limits, deployment automation, rollback strategy and documented operational procedures. Define measurable success criteria before launch.

### Q5. How would you explain the design to a stakeholder?

**Answer:** Start with the user problem and expected outcome. Show the simplest architecture, explain the key trade-offs in business terms, identify risks and demonstrate how success will be measured.

## 5. Capstone connection

Relate today's concepts to the Enterprise Agentic AI Assistant:
- Java/Spring Boot provides the enterprise API and business boundary.
- Python/FastAPI hosts retrieval and agent orchestration.
- The LLM proposes language-based reasoning or tool selection, but does not grant permissions.
- Retrieval and tools must enforce user authorization.
- State-changing actions require explicit policy checks and, where appropriate, human approval.
- Tests and telemetry must cover both software behaviour and AI quality.

## 6. Hands-on assignment

Design a resilient service-to-service flow; implement bounded retries and idempotency; explain authentication versus authorization.

### Submission checklist
- [ ] Code or design artifact is committed.
- [ ] README explains prerequisites and run instructions.
- [ ] Tests cover normal and failure cases.
- [ ] Security and access-control assumptions are documented.
- [ ] One trade-off and one limitation are written down.
- [ ] I can explain the result in three minutes.

## 7. Self-assessment

Rate yourself honestly:
- **Strong:** I can explain, implement and defend the design.
- **Working:** I have implemented it but need revision.
- **Learning:** I understand the concept but need hands-on practice.
- **Not started:** I need to learn it from the beginning.

## 8. End-of-day interview drill

Give a two-minute answer covering:
1. The problem.
2. The chosen design.
3. How it works.
4. Failure and security handling.
5. How you tested it.
6. What you would improve next.

---

**Next lesson:** Day 06 — SQL, Persistence, Testing & Delivery.
