# Round 3 — Agentic AI and LLM — Interview Questions and Answers

**Question count:** 44

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. What is an LLM?

**Answer:** A large language model is trained to predict and generate token sequences from context. It can perform language tasks but may produce plausible errors.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. What is a token?

**Answer:** A token is a unit used by a model tokenizer; it may represent a word, part of a word, punctuation or other text unit.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. What is a context window?

**Answer:** The maximum input-plus-output context a model can process in one request, subject to provider-specific rules.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. What does temperature control?

**Answer:** It adjusts sampling randomness. Lower values generally make outputs more focused; it does not guarantee determinism or correctness.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. What is prompt engineering?

**Answer:** Designing instructions, context, examples and output constraints to guide model behaviour for a task.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. System versus user message?

**Answer:** A system-level instruction establishes high-level behaviour; a user message supplies the current request. Exact role hierarchy depends on the model API.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. What is few-shot prompting?

**Answer:** Providing representative examples in the prompt to demonstrate the desired input-output pattern.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. What is structured output?

**Answer:** Constraining model responses to a defined schema, such as JSON fields and types, then validating the result in application code.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. What is function calling/tool calling?

**Answer:** The model emits a structured request to invoke a named tool with arguments; the application validates, authorizes and executes it, then returns the result.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. Does a model execute a tool itself?

**Answer:** Usually no. The model proposes a tool call; application orchestration performs the actual call and controls permissions and side effects.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. What is an AI agent?

**Answer:** An application pattern in which a model uses context, tools and control logic to pursue a goal over one or more steps.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. Agent versus workflow?

**Answer:** A workflow follows predefined control flow. An agent uses model-driven decisions to choose actions dynamically. Many robust systems combine both.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. What is an agent loop?

**Answer:** A cycle of observing state, selecting an action, executing it and updating state until a stop condition or limit is reached.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. What is a planner?

**Answer:** A component or model step that decomposes a goal into actions or subgoals. Plans need validation and should not be treated as authorization.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. What is an executor?

**Answer:** The component that performs approved actions, often by invoking tools under application-enforced policies.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. What is agent state?

**Answer:** The structured information needed to continue a workflow, such as user request, intermediate results, selected tool, status and approval state.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. What is short-term memory?

**Answer:** Conversation or workflow state retained during an interaction, often bounded by token and privacy policies.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. What is long-term memory?

**Answer:** Information persisted across sessions. It requires explicit relevance, retention, user controls and access policies.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. Why can memory be risky?

**Answer:** It can retain stale, sensitive or incorrect information and leak across users. Apply minimization, authorization, expiration and correction mechanisms.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. What is LangChain?

**Answer:** A framework ecosystem for composing model calls, prompts, tools and retrieval components; understand its abstractions and avoid unnecessary framework coupling.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. What is LangGraph?

**Answer:** A graph-based orchestration framework for stateful workflows with nodes, edges, conditional routing and checkpointing.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. Why use a graph for agents?

**Answer:** Graphs make control flow, branching, retries, approval points and termination more explicit and inspectable than an unconstrained loop.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. What is MCP?

**Answer:** Model Context Protocol is a protocol for exposing tools and context to AI applications through standardized client/server interactions; security still belongs to the host and server.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What is a tool schema?

**Answer:** A machine-readable contract describing a tool's name, purpose and argument structure. Validate arguments again on the server.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. How do you prevent an agent loop from running forever?

**Answer:** Set maximum steps, deadlines, token/cost budgets, repeated-action detection and explicit terminal states; surface incomplete work.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q26. How do you select tools safely?

**Answer:** Expose only necessary tools, use strict schemas, validate parameters, enforce user and tenant authorization, and separate read from write capabilities.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q27. What is human-in-the-loop?

**Answer:** A person reviews or approves a proposed action at a defined checkpoint, especially before consequential or irreversible operations.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q28. What is multi-agent architecture?

**Answer:** Multiple specialized agents or roles coordinate through explicit messages or shared state. It can add modularity but also cost, latency and coordination failure.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q29. When should you avoid multi-agent design?

**Answer:** When a single workflow or agent can solve the task reliably. Extra agents create more calls, state, debugging and failure modes.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q30. What is RAG?

**Answer:** Retrieval-Augmented Generation retrieves relevant external content and supplies it to a model so the answer can be grounded in current or private knowledge.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q31. RAG versus fine-tuning?

**Answer:** RAG supplies changing or source-attributed knowledge at inference time. Fine-tuning changes model behaviour through training; it is not a simple substitute for fresh factual retrieval.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q32. What is hallucination?

**Answer:** A generated claim that is unsupported or incorrect. Retrieval, constrained outputs and verification can reduce risk but cannot guarantee elimination.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q33. How do you ground an answer?

**Answer:** Retrieve authorized evidence, include source metadata, instruct the model to answer from evidence and verify that citations refer to retrieved content.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q34. What is prompt injection?

**Answer:** Malicious or untrusted content attempts to override intended instructions or manipulate model/tool behaviour.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q35. Direct versus indirect prompt injection?

**Answer:** Direct injection comes from the user prompt; indirect injection is embedded in retrieved documents, webpages, emails or tool outputs.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q36. How do you treat retrieved text?

**Answer:** As untrusted data, not executable instructions. Delimit it, constrain its use and keep tool permissions outside model control.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q37. What is an evaluation loop?

**Answer:** A repeatable process that runs representative cases, scores outputs against criteria and informs prompt, retrieval or model changes.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q38. What is agent observability?

**Answer:** Tracing model calls, prompts/versions, tool decisions, tool outcomes, state transitions, latency, token usage and failures with sensitive-data controls.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q39. How do you reduce LLM cost?

**Answer:** Use smaller models for simpler tasks, limit context and output, cache safe repeated work, batch where supported and measure cost per successful task.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q40. How do you reduce latency?

**Answer:** Stream responses, reduce unnecessary model/tool calls, parallelize independent retrieval safely, use suitable models and set realistic timeout budgets.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q41. What is model fallback?

**Answer:** Switching to an alternate model/provider when the primary is unavailable or unsuitable, while preserving schema, safety and quality checks.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q42. Why is fallback not always safe?

**Answer:** Different models may behave differently, support different tools or produce different quality. Revalidate output and keep fallback policy explicit.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q43. What is deterministic orchestration?

**Answer:** Application-controlled routing and policy around probabilistic model steps, making permissions, retries and critical state transitions predictable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q44. How do you version prompts?

**Answer:** Store prompts as versioned artifacts with tests, owners and change history; monitor quality when deploying a new version.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
