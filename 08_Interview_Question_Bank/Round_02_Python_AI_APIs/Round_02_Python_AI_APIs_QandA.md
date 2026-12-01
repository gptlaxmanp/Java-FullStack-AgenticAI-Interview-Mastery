# Round 2 — Python and AI APIs — Interview Questions and Answers

**Question count:** 34

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. List versus tuple?

**Answer:** Lists are mutable; tuples are immutable containers. Tuples are useful for fixed records and can be hashable if all their elements are hashable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. Set versus list?

**Answer:** A set stores unique hashable elements and supports efficient membership checks; a list preserves order and allows duplicates.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. What is a Python dictionary?

**Answer:** A hash table mapping hashable keys to values, with average-case efficient lookup, insertion and deletion.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. What is a generator?

**Answer:** A lazy iterator that yields values on demand, reducing memory use for large or streaming sequences.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. What does yield do?

**Answer:** It suspends a generator function and returns a value; execution resumes from that point on the next iteration.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. What is a decorator?

**Answer:** A callable that wraps another callable or class to add behaviour, often used for logging, authorization, caching or instrumentation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. What is a context manager?

**Answer:** An object that manages setup and cleanup around a with block, commonly used for files, locks and database resources.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. What is the GIL?

**Answer:** In standard CPython builds, the Global Interpreter Lock historically limits simultaneous execution of Python bytecode in one interpreter. It does not prevent I/O concurrency and implementation details vary by Python version/build.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. Threading versus multiprocessing?

**Answer:** Threads are useful for I/O-bound concurrency; processes can use multiple CPU cores for CPU-bound work but have higher communication and memory costs.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. What is asyncio?

**Answer:** A cooperative concurrency framework using an event loop and awaitable operations, especially useful for many concurrent I/O tasks.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. async def versus def?

**Answer:** Calling an async function returns a coroutine that must be awaited or scheduled. A normal def executes when called and returns its result.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. What happens if blocking code runs inside an async endpoint?

**Answer:** It blocks the event loop and delays other requests. Use async-compatible clients or offload blocking work appropriately.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. What is FastAPI?

**Answer:** A Python web framework built around type hints and ASGI, providing request validation, dependency injection and OpenAPI generation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. What is Pydantic?

**Answer:** A data validation and settings library that parses input into typed models and reports validation errors.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. How should an API key be managed?

**Answer:** Store it in a secret manager or protected environment configuration, restrict permissions, rotate it and never commit or log it.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. How do you handle API timeouts?

**Answer:** Set explicit connection and response timeouts based on an end-to-end budget; distinguish timeout types and return controlled errors.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. How do you implement retries safely?

**Answer:** Retry only transient failures, use bounded exponential backoff with jitter, respect Retry-After and require idempotency for state-changing requests.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. What is streaming in an LLM API?

**Answer:** The provider emits partial output as it is generated, reducing perceived latency. The client must handle incomplete streams, disconnects and final usage metadata.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. How do you validate an LLM JSON response?

**Answer:** Constrain output with a schema when supported, parse it, validate using Pydantic, handle invalid output and avoid treating syntactic validity as factual correctness.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. What is dependency injection in FastAPI?

**Answer:** The Depends mechanism supplies shared or request-scoped dependencies such as authenticated users, clients and configuration.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. How do you structure a FastAPI project?

**Answer:** Separate routers, schemas, service logic, data access, configuration and dependencies; keep route handlers thin and test core logic independently.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. How do you test FastAPI endpoints?

**Answer:** Use pytest and the framework test client or ASGI transport; test valid, invalid, unauthorized and dependency-failure cases.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. What is CORS?

**Answer:** A browser security mechanism controlling cross-origin access. Configure allowed origins, methods and headers narrowly; CORS is not authentication.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What is ASGI?

**Answer:** An asynchronous server interface for Python web applications, supporting async request handling and protocols such as HTTP and WebSocket.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. How do you manage long-running work?

**Answer:** Use a task queue or durable workflow for substantial jobs rather than holding an HTTP request open; expose status and retry semantics.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q26. How should an LLM client be isolated?

**Answer:** Wrap provider-specific SDK calls behind an interface, centralize timeout/retry/telemetry policy and keep prompts and response parsing testable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q27. What is prompt templating?

**Answer:** Separating prompt structure from variable inputs, enabling reuse, versioning, testing and safer escaping of untrusted content.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q28. How do you log AI requests safely?

**Answer:** Log correlation IDs, model/version, latency, token counts and outcome; redact secrets and sensitive user content and apply retention controls.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q29. What is rate limiting?

**Answer:** A policy that bounds request frequency or concurrency per user, tenant or key to protect capacity and cost.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q30. How do you handle provider rate limits?

**Answer:** Respect provider retry guidance, queue or throttle work, use jittered backoff and return a clear retryable response when capacity is unavailable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q31. How do you make an API idempotent?

**Answer:** Accept an idempotency key, persist request/result association and ensure repeated requests do not duplicate the business operation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q32. How should file uploads be validated?

**Answer:** Limit size, validate actual content type and file signature, scan where required, normalize filenames and store outside executable paths.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q33. How do you avoid secrets in source control?

**Answer:** Use secret scanning, environment-specific secret stores, least privilege and rotation; revoke any key that was committed.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q34. How would Python communicate with Spring Boot?

**Answer:** Use a versioned REST contract initially, with service authentication, request IDs, timeouts and explicit error mapping; use messaging for durable asynchronous workloads.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
