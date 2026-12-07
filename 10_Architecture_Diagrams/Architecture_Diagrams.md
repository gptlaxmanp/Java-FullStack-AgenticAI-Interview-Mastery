# Architecture Diagrams

## Enterprise Agentic AI Assistant
```mermaid
flowchart LR
 User --> Frontend --> SpringBoot
 SpringBoot --> Auth[Identity and Authorization]
 SpringBoot --> FastAPI
 FastAPI --> Agent[Agent Workflow]
 Agent --> LLM[LLM API]
 Agent --> RAG[RAG Retrieval]
 RAG --> Vector[(PostgreSQL / pgvector)]
 Agent --> Tools[Allowlisted Tools]
 Tools --> Enterprise[Enterprise APIs]
 Agent --> Eval[Evaluation and Guardrails]
```

## RAG ingestion and query
```mermaid
flowchart TB
 Docs[Approved Documents] --> Parse[Parse and Normalize]
 Parse --> Chunk[Chunk + Metadata + ACL]
 Chunk --> Embed[Embedding Model]
 Embed --> Index[(Vector Index)]
 Query[User Query] --> Auth[Authenticate and Authorize]
 Auth --> Retrieve[Filtered Retrieval]
 Index --> Retrieve
 Retrieve --> Rerank[Optional Reranking]
 Rerank --> Context[Grounded Context]
 Context --> LLM[LLM]
 LLM --> Answer[Answer + Source References]
```

## Human approval for consequential action
```mermaid
flowchart TD
 Request[User Request] --> Draft[Agent Drafts Action]
 Draft --> Policy[Backend Policy Validation]
 Policy --> Pending[Persist Pending Action]
 Pending --> Human{Authorized Approval?}
 Human -->|No| Reject[Reject / Cancel]
 Human -->|Yes| Revalidate[Revalidate Authorization and State]
 Revalidate --> Execute[Idempotent Execution]
 Execute --> Audit[Audit Result]
```
