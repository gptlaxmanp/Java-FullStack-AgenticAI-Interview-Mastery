# Capstone — Enterprise Agentic AI Assistant

## Business objective
Provide employees with an authenticated assistant that can answer questions from approved documents, check read-only business data and prepare controlled workflows requiring human approval.

## Reference architecture
```mermaid
flowchart TB
 U[Employee] --> UI[Web UI]
 UI --> GW[Spring Boot API]
 GW --> IAM[Identity and Authorization]
 GW --> PY[Python FastAPI AI Service]
 PY --> WF[LangGraph Workflow]
 WF --> LLM[Hosted LLM API]
 WF --> RET[RAG Retrieval]
 RET --> VDB[(PostgreSQL + pgvector)]
 ING[Document Ingestion] --> BLOB[Document Storage]
 ING --> VDB
 WF --> TOOLS[Approved Tool Adapter]
 TOOLS --> API[Mock Enterprise APIs]
 WF --> EVAL[Guardrails and Evaluation]
 GW --> OBS[Logs Metrics Traces]
 PY --> OBS
```

## Phased build
1. Build a Spring Boot API with a mock service-request endpoint.
2. Build a Python FastAPI service and provider abstraction.
3. Add document parsing, chunking and metadata.
4. Add embeddings and pgvector retrieval.
5. Add grounded answer generation with source references.
6. Add a bounded LangGraph workflow and a read-only tool.
7. Add authorization checks, audit events and human approval for write actions.
8. Add JUnit/PyTest, evaluation data and adversarial tests.
9. Add Docker Compose, health checks and observability.
10. Publish setup instructions, architecture and a short demo script.

## Non-negotiable safety properties
- LLM output is untrusted input.
- Retrieved documents are data, not instructions.
- Authorization is enforced by backend services.
- Tools are allowlisted and narrowly scoped.
- State-changing operations require policy checks and approval.
- Every action is traceable and idempotent where possible.
- Use synthetic/public documents in the portfolio demo.

## Definition of done
- A user can authenticate and ask a question.
- Retrieval returns only authorized document chunks.
- Answers provide source references.
- A read-only tool returns a validated result.
- A write action cannot execute without approval.
- Tests cover normal, invalid, denied and dependency-failure paths.
- Logs and metrics provide end-to-end traceability.
