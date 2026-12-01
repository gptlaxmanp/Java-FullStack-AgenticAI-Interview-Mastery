# Round 4 — RAG and Vector Databases — Interview Questions and Answers

**Question count:** 41

> Model answers are concise interview starting points. Expand them with a real implementation, trade-off and example from your own experience.

## Q01. Describe a complete RAG pipeline.

**Answer:** Ingest documents, parse and normalize, chunk, attach metadata, embed, index, retrieve relevant authorized chunks, construct context, generate and cite an answer.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q02. What is an embedding?

**Answer:** A numeric vector representing semantic features of content in a model-specific vector space; similar meanings may be near each other.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q03. Why must query and document embeddings be compatible?

**Answer:** They should use compatible model/version and preprocessing so vectors occupy the same semantic space and distance comparisons are meaningful.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q04. What is chunking?

**Answer:** Splitting source documents into retrieval-sized units while preserving enough context and metadata to make each unit useful.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q05. Fixed-size versus semantic chunking?

**Answer:** Fixed-size chunking is simple and predictable; semantic chunking follows content boundaries but can be more complex and inconsistent.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q06. What is chunk overlap?

**Answer:** Repeating some text between adjacent chunks to preserve boundary context; too much overlap increases storage and duplicate retrieval.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q07. How do you choose chunk size?

**Answer:** Evaluate on representative questions and documents; balance semantic completeness, retrieval precision, context budget and model limits.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q08. Why preserve metadata?

**Answer:** Metadata enables source citations, filtering, access control, versioning, document type and traceability.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q09. What is cosine similarity?

**Answer:** A measure of the angle between vectors, commonly used to compare direction independent of vector magnitude.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q10. What is Euclidean distance?

**Answer:** The straight-line distance between vectors. Whether it is suitable depends on embedding model and index configuration.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q11. What is dot-product similarity?

**Answer:** The vector dot product; it is affected by magnitude unless vectors are normalized.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q12. What is top-k retrieval?

**Answer:** Return the k nearest candidate chunks. A larger k increases recall potential but can add noise and consume context.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q13. What is a metadata filter?

**Answer:** A predicate restricting candidates by attributes such as tenant, document type, version or permissions before or during vector search.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q14. Why filter by authorization before generation?

**Answer:** The model must never receive content the user is not permitted to access; post-generation filtering is too late.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q15. What is hybrid search?

**Answer:** Combining lexical search, such as BM25, with semantic vector search to benefit from exact terms and conceptual similarity.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q16. What is reranking?

**Answer:** A second-stage model or scoring function reorders retrieved candidates for relevance, usually improving precision at added latency and cost.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q17. What is MMR?

**Answer:** Maximal Marginal Relevance balances relevance with diversity to reduce near-duplicate retrieved chunks.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q18. What is pgvector?

**Answer:** A PostgreSQL extension that stores vector values and supports similarity search and vector indexes alongside relational data.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q19. Why choose pgvector?

**Answer:** It can simplify operations when PostgreSQL is already used and relational metadata matters; very large or specialized workloads may favour a dedicated vector service.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q20. What is an approximate nearest-neighbour index?

**Answer:** An index that trades exactness for faster search over large vector collections; tune it against recall, latency, memory and update requirements.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q21. What is recall@k?

**Answer:** The fraction of relevant items found within the top k retrieved results.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q22. What is precision@k?

**Answer:** The fraction of the top k retrieved results that are relevant.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q23. What is MRR?

**Answer:** Mean Reciprocal Rank averages the reciprocal rank of the first relevant result across queries.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q24. What is NDCG?

**Answer:** Normalized Discounted Cumulative Gain measures ranking quality while accounting for graded relevance and position.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q25. How do you evaluate generated answers?

**Answer:** Use a curated dataset and score correctness, groundedness, completeness, citation quality and safety, combining automated metrics with human review.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q26. What is faithfulness/groundedness?

**Answer:** The degree to which generated claims are supported by the retrieved evidence or approved source material.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q27. What is retrieval versus generation evaluation?

**Answer:** Retrieval evaluation checks whether useful evidence was found; generation evaluation checks whether the answer correctly uses that evidence.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q28. How do you handle document updates?

**Answer:** Use document IDs and versions, detect changes, reprocess affected chunks and remove or supersede stale vectors safely.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q29. How do you handle deletions?

**Answer:** Propagate deletion to source indexes, chunks, embeddings and caches, while respecting audit and retention requirements.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q30. How do you prevent duplicate ingestion?

**Answer:** Use stable document identifiers, content hashes, version tracking and idempotent upsert operations.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q31. What is a parent-child retrieval pattern?

**Answer:** Index smaller child chunks for precise matching but return a larger parent section to provide context.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q32. What is query rewriting?

**Answer:** Transforming a user query into a clearer retrieval query, potentially resolving references or expanding terms; evaluate that it does not change intent.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q33. What is multi-query retrieval?

**Answer:** Generating several query variants to improve recall, then merging and deduplicating results at additional cost.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q34. What is contextual compression?

**Answer:** Reducing retrieved passages to the portions relevant to the question; ensure compression does not remove qualifiers or distort meaning.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q35. How do you handle tables and PDFs?

**Answer:** Use format-aware extraction, preserve row/column relationships and page/source metadata, and inspect extraction quality on representative files.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q36. Why can OCR quality affect RAG?

**Answer:** Errors in extracted text corrupt chunks and embeddings, reducing retrieval and answer quality; assess OCR and retain source coordinates where possible.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q37. What is a vector index rebuild?

**Answer:** Recreating an index after changes to embedding model, dimensions, metric or index settings; re-embed content when the embedding space changes.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q38. How do you manage tenant isolation?

**Answer:** Include tenant identity in the data model and enforce server-side filters or physically separate stores where required; never trust client-supplied tenant filters alone.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q39. What is a citation in RAG?

**Answer:** A source reference linked to retrieved evidence, such as document ID, title and page/section; verify that each cited source supports the claim.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q40. How do you troubleshoot poor RAG answers?

**Answer:** Inspect parsing, chunk boundaries, query formulation, filters, top-k, ranking, retrieved evidence and prompt use separately; use a labelled evaluation set.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.

## Q41. When is RAG unnecessary?

**Answer:** For tasks needing no external/private knowledge or where a small fixed context is sufficient, a direct model call or conventional search may be simpler.

**Follow-up to practise:** Give a concrete example, explain one limitation, and describe how you would test or operate it.
