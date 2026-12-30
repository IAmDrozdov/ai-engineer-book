# RAG interview questions, senior AI / LLM engineer, 2025-2026

Research date: 2026-11-21. Method: WebSearch and WebFetch over candidate-report sites, interview-prep repos, hiring-manager blogs and system-design write-ups.

## Read this first: how solid the evidence is

- **Reddit was not reachable** (the fetch tool refuses reddit.com and old.reddit.com; the search tool refuses a reddit.com domain filter). No r/MachineLearning, r/LocalLLaMA, r/cscareerquestions or r/learnmachinelearning thread was read.
- **Hacker News**: the Algolia API was queried; it returned no candidate interview reports about RAG (only job ads and unrelated threads).
- **Blind** (HTTP 402), **LinkedIn** (HTTP 999), **LeetCode Discuss** (HTTP 403) and **Glassdoor** (no RAG hit surfaced) could not be opened. LinkedIn and LeetCode items below are known only from search-engine summaries and are marked so.
- What I could read: about ten **company-labelled candidate reports** (PracHub, Exponent/aced.io), one **aggregator that tallies reported questions** (aiengineeringinsider), a few **first-person-ish hiring-manager posts**, and many **listicles / vendor prep pages**.
- So: there is **no real frequency data**. Everything below says "seen in N sources", where N counts the sources I actually read, split by type. Reported-by-candidate evidence is labelled **[R]**; hiring-manager first-person posts **[H]**; aggregator **[A]**; listicle / vendor prep / unsigned explainer **[L]**.
- Candidate reports on PracHub and Exponent are short: they give the prompt and a topic list, rarely the verbatim follow-ups. The "follow-up" lines below come from those topic lists where a report gives them, otherwise from [H]/[L] sources, and say which.
- The "strong answer" bullets are a synthesis of what the cited sources say a good answer covers, not a transcript of an interviewer.

### The reported data points (the firmest part)

| Company / role | Round | What was asked | Source type |
|---|---|---|---|
| OpenAI, MLE | Onsite, ML system design (posted Dec 2025) | Design, optimize and evaluate a production RAG over a private corpus with mandatory citations: 13 parts from ingestion to monitoring; stated 10^6-10^7 chunks, p95 < 2 s to first token, freshness in minutes, per-user ACLs | [R] S1 |
| OpenAI, SWE | Technical screen, ML system design (Dec 2025) | Enterprise RAG assistant for internal docs: retriever, evaluator/reranker, cited generator, doc-level permissions | [R] S2 |
| Microsoft, MLE | Onsite (Jan 2026) | "Design a RAG-based assistant service": retrieval and indexing, access control and tenant isolation, freshness and observability, citations and hallucination, safety and PII | [R] S3 |
| Microsoft, MLE | Onsite, round 3 (Jun 2026) | Retrieval-grounded local sports news recommender; pushed on Azure AI Search vs self-run Milvus, fine-tune vs prompt, latency vs quality, hallucination and a validation layer | [R] S4 |
| Visa, SWE | Onsite, ML (Aug 2026) | Assemble a RAG pipeline from given Python interfaces; then embeddings and ANN; then RAG vs fine-tuning vs long context vs structured search | [R] S5 |
| Point72, MLE (GenAI) | Technical screen (Oct 2026) | Review an `answer()` function of a RAG system as a pull request, then write test cases | [R] S6 |
| Google, AI infra engineer | One technical round | "Design an enterprise-level RAG system", then troubleshooting questions (specific questions not listed) | [R] S8 |
| Teradata, senior AI engineer (Mar 2026) | Round 2 | Design a RAG system, then scale it up | [R] S9 (search summary only) |
| Sierra / Scale AI / Databricks | Various | "Explain how RAG works"; RAG insurance-claims agent with cost control; ingestion pipeline for heterogeneous documents | [R]-claimed by the Exponent guide, S7 |
| Generative AI engineer (LinkedIn post) | Interview "heavily focused on RAG" | RAG vs fine-tuning, chunk size and overlap, improving retrieval, reducing hallucinations, evaluating the retriever, scaling 100 to 100K+ queries, caching, monitoring, prompt injection, multi-tenancy | [R] S11 (search summary only, page not opened) |

The aggregator S10 ("50 RAG Interview Questions Reported From Real Loops") says 26 of its 50 questions come from candidate reports on Glassdoor, 1point3acres and Exponent and 24 from prep sites that tie them to named companies; it gives no per-question frequency. Its company tags: Microsoft 6, Google 5, OpenAI 5, NVIDIA 5, Amazon 4, Meta 3, Apple 3, Anthropic 3, others 1-2. I use its question titles below as "listed in S10"; the topic grouping is mine.

---

## 1. Ranked questions

Ranking = how many independent sources I read raise the topic, with candidate-reported and aggregator evidence weighted above listicles. It is a judgement, not a measured frequency.

### 1. "Design a RAG system for internal docs / a support assistant / enterprise search."
- **Where:** [R] OpenAI MLE (S1), OpenAI SWE (S2), Microsoft (S3, S4), Google (S8), Teradata (S9, summary only), Sierra/Scale/Databricks variants (S7); [A] S10 lists 6 of 50 titles as design prompts (Google, Meta, Databricks, OpenAI x2, Google internal tools); [H] S12 (a take-home style design brief: open-source models, 100+ concurrent users, latency < 2 s, evaluation plan, cost estimate); [L] many. Seen in 6+ report-type sources: the most reported item.
- **Strong answer:**
  - Starts by clarifying: corpus size and types, update rate, ACL model, query volume, latency and cost targets, whether abstaining is allowed (S1 and S2 state these as assumptions).
  - Separates the offline path (parse, chunk, embed, index, metadata) from the online path (rewrite, retrieve, rerank, assemble context, generate with citations).
  - Treats retrieval and generation as separately measurable stages (S1, S7).
  - Covers freshness, access control, evaluation, monitoring, cost and failure handling, not only the vector database.
  - Gives numbers: chunk counts, latency budget split per stage.
- **Follow-up:** "Where does it break first at 10x the corpus or traffic?" and "a user got a confidently cited wrong document: where do you look?" (S1).

### 2. "How do you make sure a user never retrieves a document they should not see?" (access control, tenant isolation, revocation)
- **Where:** [R] OpenAI (S1: per-user ACLs; S2: document-level permissions), Microsoft (S3: tenant isolation), Point72 PR review where the reviewer-visible bug may be a fallback that sends unfiltered docs (S6; the page leaves the expected issues unstated, that reading is mine); [A] S10 lists 4 titles on it (keeping access rights current, enforcing access in retrieval, pre- vs post-filtering, propagating revocations; tags Google, OpenAI, Glean, Cohere); [H] S15 (permissions as red flag); [L] S22, S13. Seen in 3 [R] + 1 [A] sources.
- **Strong answer:**
  - Enforce in the retrieval layer (metadata filter on principal/group IDs, or per-tenant index), never in the UI and never by instructing the model.
  - Pre-filter vs post-filter: post-filtering can return fewer than k results and leak counts; pre-filtering with a selective filter hurts ANN recall.
  - Permission sync: ACL changes and deletions must propagate within a stated SLA (event feed from the source system, not nightly rebuild); the cache and any derived summaries must respect it too.
  - Audit logging without storing raw sensitive text.
- **Follow-up:** "Someone's access was revoked a minute ago: what can still leak (cache, reranker input, logs, external model fallback)?" and "Why not just tell the model not to reveal confidential information?" (S22).

### 3. "How do you evaluate a RAG system?" (retrieval vs generation, golden set, metrics)
- **Where:** [R] OpenAI (S1: stage-by-stage evaluation, validating an LLM judge), Visa (S5: retrieval quality separately from answer quality when chunk size changes), Scale AI via S7 ("retrieval and generation fail independently"); [A] S10 lists 3 titles (recall and relevance labels at Harvey, measuring whether retrieval helped at Meta, evaluating an agentic PDF system at Apple); [L] S13, S16, S20, S21, S22. Seen in 3 [R] + 1 [A] sources; the most common topic across [L] pages.
- **Strong answer:**
  - Golden set from real queries (a few hundred, frozen), with gold passages and gold answers; synthetic questions only to bootstrap.
  - Retrieval metrics: recall@k (the one that matters most for the generator), MRR and nDCG when order matters, always stated with a k and segmented by query type.
  - Generation metrics: faithfulness/groundedness, answer relevance, citation validity; LLM-as-judge calibrated against human labels, different model family from the generator, order swapping.
  - Regression gating: every change (chunking, embedding, prompt) is compared against the frozen set before release.
  - Production: log retrieved contexts, sample for human review, track empty-result rate and user feedback.
- **Follow-up:** "Faithfulness is 0.9 but users complain: why?" (S13: faithful to a wrong or irrelevant passage); "how do you build the eval set without labelling thousands of examples?"; "how do you know your judge is reliable and when would you stop trusting it?" (S1).

### 4. "RAG vs fine-tuning vs long context vs prompting: how do you choose? When is RAG the wrong tool?"
- **Where:** [R] Sierra opener via S7 (why RAG beats fine-tuning for freshness), Visa (S5: RAG vs fine-tuning, long context, structured search; cost, latency, maintenance), Microsoft (S4: fine-tune vs prompt); [A] S10 (Amazon, NVIDIA tags); [H] S14 (asked as "when was RAG the wrong tool?"); [L] S15, S20 and others. Seen in 3 [R] + 1 [A] + 2 [H] sources.
- **Strong answer:**
  - RAG for changing, large, citable and permissioned knowledge; fine-tuning for behaviour, format and style; they combine.
  - Long context for a small corpus or a single document, with cost and latency scaling per call (prompt caching changes the maths) and attention degrading in the middle of long inputs.
  - Names the wrong-tool cases: tiny corpus, single uploaded document, aggregations (SQL), values that change constantly (live lookup).
  - Decides with a measured baseline on the golden set, not by taste.
- **Follow-up:** "When would you use both?" (S15); "at what corpus size does retrieval become mandatory?" (S20).

### 5. "How do you chunk, and how do you choose chunk size and overlap?"
- **Where:** [R] LinkedIn post (S11, summary only), OpenAI (S1: chunking is one of the 13 parts; a community comment says chunking deserves more coverage), Visa (S5: stable chunk IDs and metadata; measuring whether a chunk-size change helps); [H] S15, S16; [L] S13, S17, S19 (about 12 of 105 titles), S21, S22. Seen in 3 [R] + 2 [H] sources; near-universal in [L].
- **Strong answer:**
  - No single right size: depends on document structure and query type; structure-aware (headings, tables kept intact) usually beats fixed windows but costs code.
  - Overlap, parent-child / small-to-big retrieval, adding document and section context to each chunk.
  - Tables, code, contracts, reports get different treatment.
  - Validates with the golden set: chunk change shows up in recall@k (short factual questions vs ones needing a whole paragraph move in opposite directions).
  - Stable chunk IDs and metadata, so updates and deletes are possible.
- **Follow-up:** "How would you test 256 vs 512 tokens?"; "what do you do with a table that spans a page break?" (S21); "a 40-page PDF with a 512-token limit: what happens to tables?" (S13).

### 6. "A user reports a wrong or confidently cited answer. How do you debug it?" (retrieval vs ranking vs generation failure)
- **Where:** [R] OpenAI (S1: chunk never retrieved, retrieved but mis-ranked, or in the prompt but ignored), Visa (S5: model ignores retrieved context and answers from memory); [A] S10 (Databricks "a RAG failure that cost trust", NVIDIA "improving your existing RAG", Microsoft "prototype-to-production failures"); [H] S14, S15 ("what do you inspect first?"); [L] S13, S22. Seen in 2 [R] + 1 [A] + 2 [H] sources.
- **Strong answer:**
  - A fixed order: was the right chunk in the index (ingestion/parsing), was it retrieved (recall@k), was it ranked into the context, did the model use it?
  - Uses logged retrievals and traces, not eyeballing.
  - Does not reach for the prompt first.
  - Names the fix per layer (chunking, hybrid, reranker, query rewrite, prompt/grounding) and the regression test added afterwards.
- **Follow-up:** "How did you confirm the fix worked?" (S15); "what if the right passage was retrieved but the model ignored it?" (S22).

### 7. "How do you keep the index fresh? Handle edits, deletes, new documents." (freshness, re-indexing)
- **Where:** [R] OpenAI (S1: inserts, edits and deletes, freshness within minutes), Microsoft (S3: freshness); [A] S10 lists 3-4 titles (new documents searchable fast at Microsoft, last-hour events at Perplexity, preventing stale data); [L] S17 (a whole article), S15, S22. Seen in 2 [R] + 1 [A] sources.
- **Strong answer:**
  - Change-data-capture / event feed so only changed documents are re-parsed, re-chunked, re-embedded; content hashes per chunk.
  - Versioned documents (`doc_id`, `version_id`, `valid_from`) instead of overwriting vectors in place; tombstones for deletes.
  - Freshness-aware ranking and a staleness check before generation (re-retrieve, warn or block depending on risk); live-lookup fallback when the SLA breaches.
  - Metrics: indexing lag, stale-chunk rate, failed-ingestion count.
- **Follow-up:** "How quickly must a deletion propagate and how do you prove it?" (S22); "a cache with no invalidation serves stale answers faster: what is your invalidation rule?" (S17).

### 8. "How do you reduce hallucinations, ground answers and produce reliable citations? What when nothing relevant is retrieved?"
- **Where:** [R] OpenAI (S1: grounding and fallback; S2: citations, hallucination, conflicting documents), Microsoft (S3, S4: citation and hallucination mitigation, validation layer), Visa (S5: no useful results), FPT-style design brief (S12); [A] S10 (Microsoft hallucinations and reliable citations); [H] S15 (refusing when evidence is weak). Seen in 4 [R] + 1 [A] sources.
- **Strong answer:**
  - Retrieval score thresholds and an explicit abstain/escalate path; "answer only from the context or say you don't know".
  - Citations at claim level, verified post hoc that the cited passage supports the claim (a citation is not grounding, S22).
  - Verification pass for high-risk domains (cost vs risk); human routing above a threshold.
  - Contradictory sources: show both, prefer authority/recency, or abstain (S1).
- **Follow-up:** "How do you check that the cited passage supports the specific claim?" (S22); "what threshold do you set and how do you tune it?" (S15).

### 9. "Why hybrid search? How do you combine BM25 and dense retrieval?" (fusion, RRF)
- **Where:** [R] Visa follow-up on exact-match inputs such as product codes and error IDs (S5); [A] S10 (Glean "BM25 vs dense retrieval"); [H] S15, S16; [L] S13, S17, S19 (only 2 of 105 titles), S20, S22. Seen in 1 [R] + 1 [A] + 2 [H] sources; very common in [L].
- **Strong answer:**
  - Dense misses literal matches (SKUs, error codes, acronyms, rare terms); BM25 misses paraphrases; run both in parallel.
  - RRF merges ranks without needing comparable scores (k around 60 as a convention); weighted-sum needs normalisation.
  - Metadata filters sit alongside; evaluate hybrid against dense-only on the golden set instead of assuming it wins.
  - Mentions multilingual or domain-vocabulary cases where the sparse side matters.
- **Follow-up:** "Give a query where dense retrieval alone fails" (S22); "how do you tune the fusion weights or the RRF constant?" (S20).

### 10. "When do you add a reranker, and what does it cost?" (cross-encoders, token budget)
- **Where:** [R] OpenAI SWE (S2: retriever then evaluator/reranker then cited generator); [A] S10 (Amazon "rerankers"); [H] S15 (when does the latency cost outweigh the gain?); [L] S13, S17, S19 (13 of 105 titles), S20, S22. Seen in 1 [R] + 1 [A] + 1 [H] sources; common in [L].
- **Strong answer:**
  - Two-stage: first stage tuned for recall (top 50-200), a cross-encoder or LLM scorer tuned for precision (top 5-20).
  - A reranker cannot recover evidence retrieval never found (S22); it helps when the right chunks are present but poorly ordered.
  - Latency budget: candidates reranked vs milliseconds; batching, a smaller model, caching.
  - Fitting the context: choose k from the budget, dedupe near-duplicates, order for position bias, trim; more chunks raise recall but add cost and distractors (S13).
- **Follow-up:** "What is your k and what breaks when you raise it?" (S13); "what happens if the reranker drops a relevant chunk and how would you detect it?" (S20).

### 11. "Latency and cost: how do you meet a p95 / p99 budget and control token cost?"
- **Where:** [R] OpenAI (S1: p95 < 2 s to first token; the p99 <= 1.5 s support-assistant prompt is listed in S10), Scale AI via S7 (insurance-claims agent with per-claim token budgets, routing), Microsoft (S4: reduce latency without hurting quality); [A] S10 (Microsoft latency, OpenAI caching without wrong answers, Anthropic prompt caching, NVIDIA inference speed); [H] S12 (< 2 s, 100+ users). Seen in 3 [R] + 1 [A] + 1 [H] sources.
- **Strong answer:**
  - Latency budget split per stage; ask whether the target is end-to-end or time to first token.
  - Levers: streaming, parallel retrieval, smaller rerank set, exact and semantic caching, prompt caching, routing easy queries to cheaper paths.
  - Quantifies cost per query (embedding, rerank, input tokens, output tokens).
  - Every optimisation is checked against the golden set for quality loss.
- **Follow-up:** "How do you set a semantic-cache threshold without serving wrong answers?" (S10 / S20); "how would this work with a tenth of the budget?" (S22).

### 12. "How do you choose an embedding model, and how do you migrate to a new one?"
- **Where:** [R] OpenAI (S1: upgrade the embedding model, plan re-indexing, do not mix incomparable vectors), Visa (S5: what must be rebuilt when switching models); [A] S10 (Anthropic "upgrading embedding models", Amazon "embedding dimension trade-offs"); [H] S15, S16; [L] S22. Seen in 2 [R] + 1 [A] + 2 [H] sources.
- **Strong answer:**
  - Choose on your own corpus and queries with a fixed eval set, not the public leaderboard; weigh dimension (storage and speed), latency, multilingual, cost, context length.
  - Query and document vectors must come from the same model and version: migrate with a parallel index, dual-read or shadow evaluation, then cut over.
  - Detect regressions per segment (language, customer, query type).
  - Normalisation and distance metric consistent with training.
- **Follow-up:** "How do you detect a regression in one customer segment or language?" (S22); "why isn't a bigger model automatically better?" (S15).

### 13. "Which vector store, and how would you tune it?" (pgvector, HNSW vs IVFFlat, filtered search)
- **Where:** [R] Microsoft (S4: Azure AI Search vs self-run Milvus); [A] S10 ("HNSW and its parameters", tagged several companies; "pre- vs post-filtering", Glean); [L] S13 (a full article on HNSW, IVF, recall, filters; it does not mention pgvector), S20 (pgvector vs dedicated store, recall loss under selective filters), S21. **pgvector specifically: no candidate report found; seen only in [L] sources (S20, S21, and search-summary guides).** Seen in 1 [R] + 1 [A] sources for the generic question.
- **Strong answer:**
  - Pick from corpus size, memory budget, update pattern and filter needs; "already on Postgres and under roughly 10M vectors: pgvector first" is the common listicle position, justified by operational simplicity.
  - HNSW: higher recall at a given QPS, more memory, slower build; IVFFlat: faster build, smaller, needs training and `nprobe` tuning, drifts as data changes.
  - Query-time knobs (`ef_search`, `nprobe`) are tunable on a live index; `m` and `ef_construction` are build-time.
  - Filtered search: with a selective filter, an HNSW graph traversed first and filtered after can return fewer rows than asked; remedies are iterative scans, widening ef/nprobe, partial or partitioned indexes, or pre-filtering.
  - Recall is stated at a k and measured against an exact flat search on sampled real queries.
- **Follow-up:** "A strict metadata filter returns two results when the user wanted ten: why and how do you fix it?" (S13); "800M vectors, 200 GB RAM: which index?" (S13).

### 14. "How would you ingest heterogeneous documents: PDFs with tables, scans, slides?" (parsing and OCR)
- **Where:** [R] Databricks via S7 ("design a document processing pipeline that ingests and indexes large volumes of heterogeneous documents": the guide gives no model answer); OpenAI (S1: ingestion and parsing is one of the 13 parts); [A] S10 ("RAG over tables, images, and charts", tags several companies); [L] S15 (layout-aware parsing, OCR), S22 ("the right report was retrieved but the wrong chart was used"), S13. Seen in 2 [R] + 1 [A] sources; absent from the 105-title list S19.
- **Strong answer:**
  - Layout-aware parsing that keeps headings, reading order and tables; tables kept as units or lifted into structured stores; OCR only as a fallback for scans, with confidence and page-level evidence.
  - Preserve metadata (source, page, section, version) for citations and ACLs.
  - Evaluate the parser on your documents, with retrieval quality as the end metric.
  - Handle failures: quarantine unparsable files, monitor ingestion error rate.
- **Follow-up:** "How do you handle scanned files?" (S15); "how would you retrieve at page or region level?" (S22).

### 15. "How do you defend against prompt injection through retrieved documents?"
- **Where:** [R] LinkedIn post (S11, summary only); [A] S10 (a Google-tagged question with a listed follow-up); [L] S22, S13 and the Dataford/PracHub practice questions seen in search summaries (company tags such as Amplitude and NerdWallet could not be verified; Dataford returned HTTP 429); S13 has a full article. Seen in 1 [A] + 1 [R, unverified] sources; the rest is [L].
- **Strong answer:**
  - Treat all retrieved text as untrusted input; the model has no hard data/instruction boundary, so delimiters are a partial mitigation only.
  - Limit blast radius: least-privilege tools, remove one leg of the "lethal trifecta" (private data, untrusted content, outbound channel), human confirmation for high-impact actions.
  - Validate at ingestion, scope retrieval per user/tenant at the index, treat model output as hostile (do not render URLs or execute it).
  - Red-team with a rerunnable suite and track attack success rate; say plainly the risk is managed, not eliminated.
- **Follow-up:** "If the model is told to treat retrieved text as data, what stops it following embedded instructions anyway?" (S13); "why is a poisoned vector store a problem if the documents are ours?" (S13).

### 16. "Walk me through a RAG project you built that did not work at first." (failure story)
- **Where:** [H] S14 (the author's screening question, with a "tidy architecture tour" red flag), S15; [A] S10 lists 4 title-level items about "your RAG projects", "an agent system you built", "a RAG failure that cost trust" (Apple, Salesforce, Databricks) plus a "present in 15 minutes" item (OpenAI); [R] the Exponent experience (S8) opens with the candidate's own projects. Seen in 2 [H] + 1 [A] + 1 [R] sources.
- **Strong answer:**
  - Names a specific failure (chunks splitting tables, embeddings matching topic not intent, stale index, missing reranker) and how it was detected (labelled set, logged retrievals, user complaints).
  - Quantifies before and after on a stated metric; admits what is still broken.
  - Separates retrieval from generation in the story.
- **Follow-up:** "How did you confirm the fix worked?" (S15).

### 17. "Agentic RAG vs a fixed pipeline: when, and how do you bound it?"
- **Where:** [A] S10 lists 4 titles (agentic vs fixed RAG at Apple, Self-RAG vs corrective RAG, evaluating an agentic PDF system at Apple, agentic RAG with internal tools at NVIDIA); [R] Scale AI via S7 (RAG inside an agent with cost control); [L] S20 (Q29, Q37), S13, S22 ("when is an orchestration framework justified over one retrieval call?"). Seen in 1 [A] + 1 [R] sources; no first-person report of the follow-ups.
- **Strong answer:**
  - Retrieval becomes a tool inside a loop: the agent decides to re-query, pick another source, or stop.
  - Use only where single-shot retrieval measurably fails (multi-hop, multiple sources); otherwise it is slower, costlier and harder to evaluate, and failures compound across steps.
  - Bound it: max hops, token budget, stop conditions, tracing of tool choices.
- **Follow-up:** "How do you cap cost in the loop and debug a wrong tool selection?" (S20).

### 18. "Query rewriting and multi-turn: how do you handle follow-up questions and vague queries?"
- **Where:** [A] S10 ("problems with raw user queries", Anthropic tag); [L] S20 (query transformation: HyDE, multi-query, step-back; multi-turn not covered), S22, S19. Background articles surfaced only as search summaries (labuladong, a SemEval-2026 multi-turn RAG paper). Seen in 1 [A] source, no candidate report. Thinnest of the core topics.
- **Strong answer:**
  - Rewrite the last user turn into a standalone query with conversation history (resolve pronouns, ellipsis); keep the original query for the generator.
  - HyDE or multi-query to bridge vocabulary gaps, fused with RRF; HyDE can drift if the hypothetical answer is wrong.
  - Evaluate rewrite quality separately; watch added latency per LLM call.
  - Information the user never gave cannot be recovered by rewriting: ask a clarifying question.
- **Follow-up:** "How do you stop a rewrite drifting from intent?" (S20).

### 19. "Multi-hop and aggregate questions: when does plain vector RAG fail, and is GraphRAG the answer?"
- **Where:** [R] OpenAI (S1 follow-up: multi-hop vs "list all" or aggregate questions); [L] S20 (Q28, Q39), S19 (1 of 105 titles); GraphRAG explainers surfaced only as search summaries (Microsoft "From Local to Global" paper via labuladong; Neo4j). No company-tagged GraphRAG question found in S10. Seen in 1 [R] source for the failure mode, 0 candidate reports for GraphRAG/LightRAG by name.
- **Strong answer:**
  - Classify questions: single-passage lookup (vector), multi-hop (follow relationships), corpus-wide synthesis, aggregation (needs SQL or precomputed summaries).
  - GraphRAG costs entity/relation extraction, evaluation of that extraction and keeping the graph fresh; a stale graph fails less visibly than a stale index.
  - Cheaper alternatives first: query decomposition, agentic multi-step retrieval, hierarchical summaries.
  - Decide on measured gains for your question mix.
- **Follow-up:** "When would you choose it over vector search and how do you evaluate extraction quality?" (S20, inferred by that source).

### 20. "RAG over structured data: tables, metrics, databases. When SQL instead of vectors?"
- **Where:** [R] Visa (S5: RAG vs structured search/database queries as part 3); [H] S14 (structured data may suit SQL or a search index); [L] S13 (a `sql_query` tool next to retrieval), S22 (tables). Text-to-SQL material surfaced only as papers and a Microsoft Azure SQL blog in search summaries, no interview report. Seen in 1 [R] + 1 [H] sources; the link to text-to-SQL is my inference, not a reported question.
- **Strong answer:**
  - Aggregates and exact figures need generated SQL (or an API), not similarity over chunks.
  - Route: classify the question, send unstructured to retrieval and structured to SQL, combine if needed.
  - For SQL: retrieve relevant tables/columns (schema retrieval) before generating, validate and sandbox queries (read-only, limits), show the query as the citation.
  - Evaluate the router and the SQL separately.
- **Follow-up:** "How do you handle a large schema and validate generated SQL?" (derived from search material, not a reported follow-up).

### 21. "Review this RAG `answer()` function / assemble a pipeline from these interfaces." (live coding and code review)
- **Where:** [R] Point72 technical screen (S6, Oct 2026: review as a PR and write tests), Visa onsite (S5: write the indexing path and query path). Seen in 2 [R] sources, 1 each. Both are unusual formats worth practising.
- **Strong answer:**
  - Indexing path: chunking with stable IDs and metadata, batched embedding, idempotent upsert; query path: embed query, top-k, grounded prompt, handle no hits, respect permission filters.
  - Reviewer checklist: permission filtering applied on every path (including model fallbacks), logging of raw text, error handling, empty results, prompt grounding, tests for each.
  - Clarifying questions first: which components exist, cosine vs dot vs distance, normalisation, corpus size, citation requirement.
- **Follow-up:** "How do you detect that the model ignored the retrieved context and answered from memory?" (S5).

### 22. "How do you handle near-duplicates and conflicting documents?"
- **Where:** [R] OpenAI (S1 follow-ups: near-duplicate documents hurting retrieval; contradictory retrieved sources). Seen in 1 [R] source.
- **Strong answer:**
  - Dedupe at ingestion (hashing, near-dup detection) and at retrieval (MMR / diversification).
  - Version and authority metadata (final vs draft, source rank, date) feed ranking.
  - For genuine conflict: surface both with sources, prefer the authoritative or latest, or abstain.
- **Follow-up:** "What should the system do when two sources disagree?" (S1).

---

## 2. Trade-offs interviewers push on

| Trade-off | What is pushed | Source |
|---|---|---|
| Recall vs context budget, latency and distractors | Raising k lifts recall but adds cost, latency and dilutes attention; lowering k may drop the answer | S13 (applied-AI and GenAI posts), S4 (latency vs quality) |
| Reranker accuracy vs latency | Number of candidates reranked; when does the cost exceed the gain | S15, S20, S2 |
| Dense vs sparse vs hybrid | Hybrid is not free; prove it beats dense-only on your golden set | S5 (exact codes), S10 (Glean), S16 |
| Pre-filter vs post-filter | Pre-filter with a selective filter hurts ANN recall; post-filter can return fewer than k and wastes work | S10 (Glean tag), S13 (vector DB post), S20 |
| HNSW vs IVF (and pgvector vs a dedicated store) | Recall vs memory vs build time vs update pattern; "managed vector DB before the numbers justify it" is a red flag | S13, S20, S4 |
| Chunk size: small vs large | Short factual questions gain from small chunks; questions needing a paragraph lose; measure, do not assert | S13 (RAG eval post), S5 |
| RAG vs fine-tuning vs long context | Freshness and citations vs behaviour/format vs corpus size and per-call cost | S7, S5, S4, S14 |
| Single retrieval call vs agent loop | Agent loop costs more, is harder to evaluate, compounds failures | S13, S20 |
| Verification pass vs cost | Extra model call per answer reduces risk in medical, legal, financial use | S13 |
| LLM judge: cheap scaling vs bias | Position, length and self-preference bias; calibrate against humans | S1, S13, S20 |
| Freshness vs indexing cost | Re-embed everything on a timer vs change-feed incremental indexing; cache hit rate vs staleness | S17, S1 |
| Caching vs correctness | Semantic-cache threshold vs wrong answers; cache must respect ACLs and invalidation | S10 (OpenAI tag), S17 |
| Abstain/escalate vs answer | Threshold tuning: coverage vs risk of a confident wrong answer | S15, S1 |
| Security vs capability | Giving the agent broad credentials vs limiting blast radius | S13 (prompt-injection post) |

## 3. Red flags interviewers mention

All of these come from hiring-manager or prep-page sources ([H]/[L]); none is from a transcript of a real interview, so they are what such sources say interviewers dislike.

- "RAG = put documents in a vector database"; demo-only experience with no monitoring, updates or permissions (S15, S22).
- Blaming the model or tweaking the prompt before checking ingestion, chunking and retrieval (S15, S22, S13).
- No evaluation: "I tried a few questions and the answers look good"; no baseline or number (S14, S15; S14 calls it the most reliable predictor of a system that looks good and quietly fails).
- Quoting one overall score, or averaged metrics with no segmentation by query type or user group (S13, S22).
- Using a same-family LLM judge without questioning it, or trusting judge scores uncalibrated (S13).
- A single "ideal" chunk size with no reference to documents or queries (S15).
- Vector search for everything; no view on keyword, hybrid or metadata filtering (S15, S16).
- Believing a reranker can recover evidence retrieval never found; assuming a better public benchmark means better results on your corpus (S22).
- Enforcing permissions through the system prompt or the UI only; treating permissions as an afterthought (S22, S15, S13).
- Equating a citation with grounding; confident answers with no citations, abstention or escalation path (S22, S13).
- No plan for deletions, versioning or staleness; re-embedding everything on a timer; a cache with no invalidation (S22, S17).
- Treating retrieved text as trusted instructions; proposing one control (a classifier, a system-prompt rule) as the fix for prompt injection; claiming risk can be zero (S22, S13).
- Treating RAG as the answer to everything or having no opinion on when it is the wrong tool; fine-tuning as a first move (S14).
- A tidy architecture tour with no failure in it; "it worked great" (S14).
- Naming frameworks and diagrams but unable to say how the system is measured or what the framework does underneath (S13, S15).
- Reaching for a managed vector database, or for an agent, before the numbers justify it (S13).
- Assuming APIs never fail and tokens are free: no handling of rate limits or partial failures (S13).
- Reaching first for "switch the embedding model" or "more dimensions" when recall is low; quoting recall without its k; claiming `m` or `ef_construction` can be tuned on a live index (S13, vector DB post).

## 4. Sources (all read 2026-11-21)

Tier key: **R** candidate-reported (short, company-labelled); **A** aggregator of reported questions; **H** first-person hiring-manager or practitioner post (vendor-motivated); **L** listicle, unsigned explainer or vendor prep page; **S** only a search-engine summary was available (page not opened or blocked).

**Candidate reports and aggregators**
- S1 [R] PracHub, OpenAI MLE, "Design and optimize a RAG system": https://prachub.com/interview-questions/design-and-optimize-a-rag-system
- S2 [R] PracHub, OpenAI SWE, "Design an enterprise RAG assistant for internal docs": https://prachub.com/interview-questions/design-an-enterprise-rag-assistant-for-internal-docs
- S3 [R] PracHub, Microsoft MLE, "Design a RAG-based assistant service": https://prachub.com/interview-questions/design-a-rag-based-assistant-service (posted Jan 2026; no explicit follow-ups listed, only evaluation areas)
- S4 [R] PracHub, Microsoft MLE onsite: https://prachub.com/interview-experiences/microsoft-machine-learning-engineer-interview-experience-leetcode-rounds-then-a-rag-system-design
- S5 [R] PracHub, Visa onsite: https://prachub.com/interview-questions/assemble-a-rag-pipeline-from-provided-python-interfaces-and-explain-retrieval
- S6 [R] PracHub, Point72 technical screen: https://prachub.com/interview-experiences/point72-machine-learning-engineer-interview-experience-reviewing-a-rag-pull-request-instead-of-leetcode
- S7 [R-claimed] Exponent AI-engineer interview guide (moved to aced.io): https://www.aced.io/blog/ai-engineer-interview-questions (original URL https://www.tryexponent.com/blog/ai-engineer-interview-questions redirects here). It claims questions come from candidate reports; per-item verification is not shown.
- S8 [R] Exponent/aced experience, Google AI infrastructure engineer: https://www.aced.io/experiences/google-ai-engineer-interview-b0ca64
- S9 [R, S] LeetCode Discuss, Teradata senior AI engineer (page returned HTTP 403, content from search summary): https://leetcode.com/discuss/post/7704844/senior-ai-engineer-teradata-by-anonymous-a79y/
- S10 [A] aiengineeringinsider, "50 RAG Interview Questions Reported From Real Loops" (titles free, full answers and follow-up probes paywalled): https://aiengineeringinsider.substack.com/p/50-rag-interview-questions-reported
- S11 [R, S] LinkedIn post by a generative AI engineer about a RAG-heavy interview (page returned HTTP 999; summarised from search results): https://co.linkedin.com/in/jonathanberruecos
- Exponent single question page "Explain how RAG works" (no company attribution on the page itself): https://www.tryexponent.com/questions/5877 (seen in search results only)

**Hiring-manager / practitioner posts**
- S12 [H] dev.to, "How I aced my LLM interview building a RAG chatbot" (task brief only, no verbatim questions, company not named): https://dev.to/mrzaizai2k/how-i-aced-my-llm-interview-building-a-rag-chatbot-2p6f
- S14 [H] MindHunt recruiting agency, founder who runs technical screens: https://mindhunt.agency/en/blog/ai-engineer-interview-questions
- S15 [H/L] South staffing firm, hiring guide: https://www.hireinsouth.com/post/how-to-hire-rag-engineers
- S16 [L] Offline Pixel hiring platform: https://offline-pixel.github.io/blogs/how-to-evaluate-a-candidates-rag-implementation-skills/
- S17 [L] Dexity (career-training vendor; no methodology for its "interview loop" claims): https://dexity.com/intel/production-rag-interview-2026

**Listicles, repos, unsigned explainers**
- S13 [L] techinterview.org (unsigned, no cited interviews):
  - https://www.techinterview.org/post/3233476824/ai-engineer-interview-rag-agents-evals/?format=md
  - https://www.techinterview.org/post/3233477306/rag-evaluation-interview-questions/
  - https://www.techinterview.org/post/3233476396/what-genai-engineer-interviews-test/?format=md
  - https://www.techinterview.org/post/3233476175/vector-database-interview-hnsw-ivf-recall/?format=md
  - https://www.techinterview.org/post/3233477280/prompt-injection-llm-security-interview/?format=md
- S18 [L, vendor] landedjobs/awesome-ai-engineer-interview ("267 real questions", counts inconsistent, no frequency data): https://github.com/landedjobs/awesome-ai-engineer-interview
- S19 [L] KalyanKS-NLP RAG-Interview-Questions-and-Answers-Hub (105 titles, no sourcing stated): https://github.com/KalyanKS-NLP/RAG-Interview-Questions-and-Answers-Hub
- S20 [L] gitgood.dev, "RAG Interview Questions (2026)": https://gitgood.dev/blog/complete-guide-rag-interview-questions-2026
- S21 [L, vendor] dev.to / MockExperts: https://dev.to/aindrila_bhattacharjee_0f/2026-ai-engineer-interview-guide-rag-llms-and-vector-databases-5c8
- S22 [L] thecuriousmak substack: https://thecuriousmak.substack.com/p/the-aiml-engineer-interview-guide-0fb
- S23 [L] Educative, FDE RAG system chapter (questions behind "Show Answer"; sourcing not stated): https://www.educative.io/courses/forward-deployed-engineer/fde-interview-questions-the-rag-system
- Hacker News Algolia API queries (no relevant interview reports found): https://hn.algolia.com/api/v1/search?query=RAG%20interview&tags=story&hitsPerPage=30 and two comment-search queries on the same host.

**Seen only in search-engine summaries, not opened (background, not interview reports)**
- DataCamp "RAG interview questions" (listicle): https://www.datacamp.com/blog/rag-interview-questions
- PracHub concept and resource pages, Dataford prompt-injection questions (tagged Amplitude, NerdWallet, Applied Medical; unverified), Towards AI "Senior AI interviews..." (HTTP 403): https://pub.towardsai.net/senior-ai-interviews-dont-test-what-you-know-they-test-what-breaks-at-2am-2b949558fe6d
- Towards AI "how I'd answer design a RAG system" (not fetched): https://pub.towardsai.net/how-id-answer-design-a-rag-system-in-an-interview-and-the-boxes-i-d-refuse-to-draw-first-501e38ca5dc3
- GraphRAG, query-rewrite and text-to-SQL material: https://labuladong.online/en/interview/agent/rag-graphrag/ , https://labuladong.online/en/interview/agent/rag-query-rewrite/ , https://devblogs.microsoft.com/azure-sql/a-story-of-collaborating-agents-chatting-with-your-database-the-right-way/
- pgvector and filtered-search background: https://dev.to/franckpachot/vector-search-with-filters-pgvector-vs-diskann-on-horizondb-i2k , https://crunchydata.com/blog/hybrid-vector-search , https://arxiv.org/html/2602.11443v1

**Attempted and blocked or empty:** reddit.com (fetch and search both refuse), teamblind.com (402), linkedin.com (999), leetcode.com (403), dataford.io (429), 1point3acres.com (403), glassdoor (no RAG-relevant page surfaced).
