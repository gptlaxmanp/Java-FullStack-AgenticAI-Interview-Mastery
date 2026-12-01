# Round 1 — Java Full Stack — Interview Questions and Answers

**Question count:** 52

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. What is the difference between JDK, JRE and JVM?

**Answer:** JVM executes bytecode; the JRE is the runtime components needed to run Java applications; the JDK includes development tools such as the compiler plus runtime components.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. How does HashMap work internally?

**Answer:** HashMap hashes the key, maps the hash to a bucket and compares keys using hashCode and equals. Collisions are stored in a bucket structure; in modern Java, heavily populated buckets may become balanced trees.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. Why must equals and hashCode be consistent?

**Answer:** Equal objects must return the same hash code. Otherwise hash-based collections may search a different bucket and fail to find an equal key.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. HashMap versus ConcurrentHashMap?

**Answer:** HashMap is not thread-safe. ConcurrentHashMap supports concurrent access and updates with finer-grained coordination; it disallows null keys and values.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. ArrayList versus LinkedList?

**Answer:** ArrayList provides fast indexed access and good locality; middle insertion/removal requires shifting. LinkedList has cheap node relinking once positioned, but traversal and memory overhead are higher.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. What is fail-fast iteration?

**Answer:** Many collection iterators detect structural modification outside the iterator and may throw ConcurrentModificationException. It is a bug-detection mechanism, not a thread-safety guarantee.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. What is type erasure?

**Answer:** Java generics are mostly implemented by erasing type parameters at compile time and inserting casts or bridge methods where needed. Generic type arguments are therefore not generally available at runtime.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. What is the difference between == and equals?

**Answer:** For primitives, == compares values; for references it compares identity. equals is an overridable logical-equality contract.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. When should you use Optional?

**Answer:** Use Optional mainly to represent a possibly absent return value. Avoid using it indiscriminately for fields, method parameters or collection wrappers.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. What is a Java record?

**Answer:** A record is a concise data carrier with final component fields and generated accessors, equals, hashCode and toString. It is shallowly immutable, so referenced mutable objects can still change.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. What are sealed classes?

**Answer:** Sealed classes/interfaces restrict which types may extend or implement them, enabling controlled hierarchies and useful exhaustive pattern matching.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. Stream map versus flatMap?

**Answer:** map transforms each input to one output. flatMap transforms each input to a stream-like result and flattens those results into one stream.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. Are Java streams always faster than loops?

**Answer:** No. Streams can improve readability and composability but may add overhead. Parallel streams can hurt performance due to splitting, coordination and shared-resource contention.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. What is the purpose of immutability?

**Answer:** Immutable objects cannot change after construction, simplifying reasoning, safe sharing and caching. Ensure defensive copying for mutable inputs and outputs.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. Checked versus unchecked exceptions?

**Answer:** Checked exceptions must be declared or handled; unchecked exceptions extend RuntimeException. Choose based on whether callers can reasonably recover and on API design.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. What is try-with-resources?

**Answer:** It automatically closes AutoCloseable resources, including when exceptions occur, and preserves close failures as suppressed exceptions.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. synchronized versus ReentrantLock?

**Answer:** Both provide mutual exclusion. ReentrantLock adds features such as timed/interruptible acquisition and multiple conditions, but requires explicit unlock in finally.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. What is a race condition?

**Answer:** A race occurs when outcome depends on unpredictable timing of concurrent operations. Protect shared state with appropriate synchronization, atomic operations or confinement.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. AtomicInteger versus volatile int?

**Answer:** volatile provides visibility and ordering for individual reads/writes but not atomic compound updates. AtomicInteger offers atomic read-modify-write operations such as incrementAndGet.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. What is ConcurrentHashMap.computeIfAbsent useful for?

**Answer:** It atomically computes and installs a value when a key is absent, often used to initialize per-key state. Keep the mapping function short and avoid recursive updates.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. What is CompletableFuture?

**Answer:** It represents an asynchronous computation and supports composition, combination and exception handling without manually managing callback chains.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. thenApply versus thenCompose?

**Answer:** thenApply maps a completed value to another value. thenCompose flattens a returned CompletionStage, avoiding nested futures.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. How should CompletableFuture exceptions be handled?

**Answer:** Use exceptionally, handle or whenComplete according to whether recovery, transformation or observation is required; define executor and timeout behaviour explicitly.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What are virtual threads?

**Answer:** Virtual threads are lightweight threads scheduled by the JVM, useful for high-concurrency blocking workloads. They do not make CPU-bound work faster and do not remove downstream capacity limits.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. When should you not use virtual threads?

**Answer:** They are not a replacement for CPU parallelism, resource pooling or backpressure. Avoid creating unbounded work against constrained databases or APIs.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q26. What is garbage collection?

**Answer:** The JVM reclaims heap memory occupied by objects no longer reachable. Different collectors trade throughput, pause time and memory overhead.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q27. Heap versus stack?

**Answer:** The heap stores objects and is managed by garbage collection. Each thread has a stack for frames, local variables and call state; exact object placement can be optimized by the JVM.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q28. What causes a memory leak in Java?

**Answer:** Objects remain reachable unintentionally, for example through static collections, unbounded caches, listeners or ThreadLocal values. Heap dumps and dominator analysis help locate retaining references.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q29. How do you investigate high CPU?

**Answer:** Check process/container metrics, capture thread dumps during the spike, identify hot threads and stacks, correlate with traffic and profile code before changing it.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q30. What is Spring IoC?

**Answer:** Inversion of Control means the container manages object creation and dependencies rather than application code constructing every collaborator directly.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q31. What is dependency injection?

**Answer:** Dependencies are supplied to a component, commonly through constructor injection. This makes dependencies explicit and improves testability.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q32. Why prefer constructor injection?

**Answer:** It supports immutable required dependencies, makes incomplete construction harder and simplifies unit testing.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q33. What is a Spring bean lifecycle?

**Answer:** The container instantiates and populates a bean, invokes lifecycle callbacks and post-processors, then manages it according to its scope and destruction callbacks.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q34. What is Spring Boot auto-configuration?

**Answer:** Boot conditionally configures beans based on classpath, properties and existing beans, reducing boilerplate while allowing explicit overrides.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q35. What is the difference between @Component, @Service and @Repository?

**Answer:** All register components; Service and Repository communicate architectural intent. Repository also participates in persistence exception translation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q36. What is @Transactional?

**Answer:** It applies transaction boundaries through Spring transaction infrastructure, commonly via proxies. Self-invocation and thread changes can bypass expected proxy behaviour.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q37. What is transaction propagation?

**Answer:** Propagation defines how a method joins or creates a transaction, for example REQUIRED joining an existing transaction or creating one if absent.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q38. What is transaction isolation?

**Answer:** Isolation controls visibility of concurrent transaction changes and phenomena such as dirty reads, non-repeatable reads and phantom reads, subject to database implementation.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q39. How do you implement global exception handling?

**Answer:** Use @ControllerAdvice and @ExceptionHandler to map known exceptions to stable HTTP status codes and structured error bodies without leaking internals.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q40. What is DTO and why use it?

**Answer:** A Data Transfer Object defines an API contract separate from persistence entities. It avoids exposing internal schema and supports validation and versioning.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q41. PUT versus PATCH?

**Answer:** PUT generally replaces the resource representation and is intended to be idempotent. PATCH applies partial modifications; its idempotency depends on the patch semantics.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q42. What makes an HTTP method idempotent?

**Answer:** Repeating the same request has the same intended effect as performing it once. GET, PUT and DELETE are defined as idempotent in HTTP semantics.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q43. 401 versus 403?

**Answer:** 401 means valid authentication credentials are missing or invalid. 403 means the request is understood but the authenticated principal is not authorized.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q44. Authentication versus authorization?

**Answer:** Authentication establishes who the caller is; authorization determines what that caller may access or do.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q45. What is JWT?

**Answer:** A signed token containing claims that a recipient can validate. A signed JWT is not necessarily encrypted; sensitive data should not be placed in readable claims.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q46. What is the N+1 query problem?

**Answer:** An initial query loads parent rows, then one additional query per parent loads related data. Use fetch joins, entity graphs, batching or tailored queries after checking result size.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q47. What is an index trade-off?

**Answer:** Indexes speed selected reads but consume storage and add write/update overhead. Choose indexes from query patterns and verify with execution plans.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q48. How do you prevent SQL injection?

**Answer:** Use parameterized queries or ORM binding, validate input and avoid concatenating untrusted values into SQL.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q49. What is a circuit breaker?

**Answer:** It temporarily stops calls to a failing dependency after a threshold, allowing recovery and preventing cascading resource exhaustion.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q50. Retry versus circuit breaker?

**Answer:** Retry repeats a transiently failed operation; circuit breaker stops calls when a dependency is unhealthy. Use bounded retries with backoff and avoid retrying non-idempotent operations blindly.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q51. What is a bulkhead?

**Answer:** Bulkheads isolate resource pools or concurrency limits so failure or saturation in one dependency does not consume all capacity.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q52. How do you test a Spring service?

**Answer:** Use unit tests with mocks for isolated business logic, slice tests for MVC or persistence boundaries, and integration tests for real wiring and infrastructure where valuable.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
