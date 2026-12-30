# Chapter 14 (RAG) freshness check, 2026-11-21

Scope: what changed between about 2026-09-15 and 2026-11-21 (plus a few items that predate the window but the chapter missed).
The chapter was written in September 2026 and last revised on 2026-09-30. Chapter: `book/14-rag/index.html`.
Method: GitHub releases through `gh api`, PyPI JSON, Hugging Face API, the MTEB leaderboard backend API, vendor docs and changelogs
via WebFetch, arXiv API. "Chapter claim" quotes the Russian sentence or names the section id.

Severity: `wrong` = must fix, `outdated` = version or date moved (add a line), `fyi` = new, no chapter claim affected.

Counts: wrong 1, outdated 14, fyi 15.

---

## wrong

### W1. RAGAS has a new release; the "no releases since January" claim is false
- Chapter claim (section `eval`, "RAGAS: что внутри метрик"): «последний релиз — v0.4.3 от 13 января 2026 года, последний коммит — 24 февраля».
  Source list entry repeats it: «Последний релиз v0.4.3 от 13 января 2026, проверено 30 сентября 2026». The checklist item
  «если библиотека заглохнет, их можно переписать за вечер» rests on the same picture.
- What changed: `v0.4.4rc1` on 2026-11-13 and `v0.4.4` on 2026-11-14, the first release in 10 months. The last push is 2026-11-14.
  Contents: `import ragas` works again (a fresh install broke on `langchain-community` 0.4 and VertexAI imports), a security fix
  CVE-2026-6587 / GHSA-95ww-475f-pr4f (SSRF and local file read in `MultiModalFaithfulness` and `MultiModalRelevance`), Anthropic
  support on current Claude models (no more forced sampling defaults, JSON mode by default), OpenAI `gpt-5.2`-style model ids,
  Bedrock reasoning model ids, sync clients inside async metrics, deprecation warnings now point to real `ragas.metrics.collections` names.
  The repo is still `vibrantlabsai/ragas` and the docs still say the legacy API "will be deprecated in version 0.4 and removed in version 1.0".
  The docs now also show a synchronous `scorer.score(...)` next to `await scorer.ascore(...)`, so the "top-level await" caveat
  paragraph (use `asyncio.run`) is incomplete.
- Fix: replace the status sentence with "v0.4.4, 14 ноября 2026; в промежутке с января релизов не было"; keep the "formulas are simple" advice;
  mention CVE-2026-6587 if the chapter keeps recommending the multimodal metrics.
- URLs: https://github.com/vibrantlabsai/ragas/releases/tag/v0.4.4 ,
  https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/faithfulness/

---

## outdated

### O1. Docling: heading hierarchy now has an opt-in fix (stage exists since June, improved during the window)
- Chapter claim (section `parsing`, "Docling как вариант по умолчанию"): «В трекере Docling лежат вполне приземлённые жалобы: при выгрузке в Markdown
  теряется иерархия заголовков, непонятно, как склеивать слишком мелкие куски, неочевидно настраиваются шаг и перекрытие чанков» and
  «структурный чанкер ниже по течению уже получает плоский текст». Sources `#287, #1174, #1568, #1686`.
- What changed:
  - Docling's own docs now state the cause and the remedy: the PDF layout model finds section headers but not their depth, so "Every heading
    therefore arrives at level 1". A heading-hierarchy stage rewrites `SectionHeaderItem.level` from PDF bookmarks, numbering markers and
    font style. It is **disabled by default** (`HeadingHierarchyOptions(enabled=True)`).
  - The stage landed on 2026-06-23 (v2.106.0, PR #3633), bookmarks 2026-07-01, style signal 2026-08-14. In the window: numbering markers
    with colon/dash/bracket (v2.129.0, 2026-09-18), Division/Subdivision markers (v2.136.0, 2026-10-09), CLI flag `--heading-hierarchy` and
    no need for `generate_parsed_pages=True` (v2.144.0, 2026-10-28, PR #5071), part/chapter/article words no longer misread (v2.148.0, 2026-11-05),
    VLM heading depth kept in exports (v2.142.0, 2026-10-22), DOCX headings from `w:outlineLvl` (v2.150.1, 2026-11-14).
  - Issue states on 2026-11-21: #287 (TOC hierarchy) open, #1174 (merge short chunks) open, #1686 (stride/overlap) open,
    **#1568 ("Markdown information lost when chunked (header text lost)") closed as completed on 2025-05-21**, so it is not a live complaint.
- Fix: add one sentence: default output is still flat (the chapter's warning stands), but `HeadingHierarchyOptions(enabled=True)` (or
  `docling convert --heading-hierarchy`) restores levels from bookmarks/numbering/style; check on the ten worst documents. Drop #1568
  from the list of open complaints.
- URLs: https://github.com/docling-project/docling/blob/main/docs/usage/heading_levels.md ,
  https://github.com/docling-project/docling/releases/tag/v2.144.0 , https://github.com/docling-project/docling/pull/5071 ,
  https://github.com/docling-project/docling/issues/1568

### O2. Docling version
- Chapter claim (`parsing`): «на 29 сентября 2026 года последняя версия — 2.131.0» (cadence "почти каждую неделю").
- What changed: 2.151.1 on 2026-11-19 (2.151.0 same day). 20 releases from 2.132.0 (2026-10-01) to 2.151.1; cadence is now two to three a week.
  docling-core 2.108.0 (2026-11-20). New VLM presets in the pipeline: Chandra, dots, MiniCPM-OCR, Nemotron 3.5, Unlimited-OCR 2.
- Fix: update the number and date, or drop the number and keep "почти каждую неделю" (it is understated).
- URL: https://github.com/docling-project/docling/releases/tag/v2.151.1

### O3. GraphRAG version
- Chapter claim (chronology and `graphs-pages`): «Версия 3.2.0 вышла 24 сентября 2026 года, но это релиз поддержки»; source line "версия 3.2.0 от 24 сентября 2026".
- What changed: v3.3.0 on 2026-10-08 (SQLite performance fix). Last commit 2026-11-02 (CI pinning). README text "largely in maintenance mode" unchanged,
  so the maintenance reading is confirmed.
- Fix: "3.3.0 от 8 октября 2026" in the source line; the chronology entry for 24 September can stay.
- URL: https://github.com/microsoft/graphrag/releases/tag/v3.3.0

### O4. pgvector version
- Chapter claim (`stores`): «На сентябрь 2026 года актуальна версия 0.8.6. Релизы с 0.8.3 по 0.8.6 ... чинили очистку HNSW-индекса»; source "последний релиз 0.8.6 от 29 июля".
- What changed: v0.8.7 on 2026-10-01 (fixes an IVFFlat index build buffer overflow, issue #1036, and an `avg` aggregate error). `CHANGELOG.md`
  has an unreleased 0.9.0 (async I/O for indexes, faster IVFFlat scans, drops PG 13/14); the README still lists the same limits.
- Fix: "0.8.7 от 1 октября 2026".
- URL: https://github.com/pgvector/pgvector/blob/master/CHANGELOG.md

### O5. pg_textsearch version and PG support
- Chapter claim (`hybrid`, source src-30): «на сентябрь 2026 года версия 1.4.0 для PG 17 и 18».
- What changed: v1.5.0 (2026-10-01) and v1.5.1 (2026-10-02). 1.5.0 adds Boolean `tsquery` filtering, PostgreSQL 19 beta support, Windows,
  controls for BM25 indexes on row-level-security tables, much less blocking during compaction and VACUUM. README now says PG 17, 18 and 19.
  The README query form quoted in the chapter (`ORDER BY content <@> 'database system'`) is unchanged.
- URL: https://github.com/timescale/pg_textsearch/releases/tag/v1.5.0

### O6. Rerankers: Cohere Rerank 5 supersedes the "current" Cohere model and the "freshest" claim
- Chapter claim (`rerank`): «Самый свежий из современных вышел в день, когда пишется эта глава. 30 сентября 2026 года Voyage выпустила rerank-3 ...»
  and «У Cohere актуальные модели — rerank-v4.0-pro и rerank-v4.0-fast от 11 декабря 2025 года». The Voyage comparison names Cohere v4.0 Pro as the rival.
- What changed: Cohere Rerank 5 (`rerank-v5.0-pro`, about 2B parameters; `rerank-v5.0-fast`, about 500M) announced 2026-10-21. 32,768 tokens
  (query + document), 100+ languages (Russian listed), calibrated 0..1 scores, optional "Context Focus" (`relevant_spans`, returns scored character spans),
  text only, no relevance instructions. Vendor list prices $0.05 / $0.02 per 1M tokens (blog, per search snippet). v4.0 models are still listed.
  Cohere says Rerank 5 Fast outperforms Rerank 4 Pro (vendor claim). The chapter's statement that Voyage's rerank-3 beats Cohere v4.0 Pro by 2.72% is
  a vendor benchmark against a model that is no longer Cohere's flagship. Also turbopuffer made native reranking GA in October (see F5).
- Fix: replace "самый свежий" with a dated pair (Voyage rerank-3 on 30 September, Cohere Rerank 5 on 21 October); update the Cohere line; keep the
  "scores calibrated" paragraph and note that Cohere now also advertises calibrated scores.
- URLs: https://cohere.com/blog/rerank-5 , https://docs.cohere.com/v2/changelog/rerank-v5 , https://docs.cohere.com/docs/rerank

### O7. Contextual-retrieval cookbook: model name changed
- Chapter claim (`chunking`, figure note `fig-cookbook`, source src-14): «Официальный cookbook с тех пор переписан на claude-haiku-4-5, и его прогон на 737 чанках ... стоит около $9,20 без кеша и около $2,85 с кешем»;
  figure note "voyage-2, claude-haiku-4-5, Cohere rerank-english-v3.0".
- What changed: `guide.ipynb` now sets `MODEL_NAME = "claude-haiku-5-5"` (commits 2026-10-29 "Make Claude Haiku 5.5 the default Haiku" and
  2026-11-02 "Bring cookbooks up to Haiku 5.5 and the 2.0 SDK"). The recorded outputs were not re-run: Pass@k numbers (80.92/87.15/90.06 ... 95.26/97.45),
  cost ($9.20 / $2.85) and 61.83% cached tokens are unchanged, and the notebook now labels the cost as "the recorded run (an earlier Haiku model)".
- Fix: say "в записанном прогоне (более ранняя модель Haiku); сейчас ноутбук настроен на claude-haiku-5-5" or drop the model name from the figure note.
  The numbers themselves still match the notebook.
- URL: https://github.com/anthropics/claude-cookbooks/blob/main/capabilities/contextual-embeddings/guide.ipynb

### O8. Qdrant: native BM25 on the full-text index; version
- Chapter claim (`hybrid`): the verbatim Qdrant request uses a sparse vector (`"using": "sparse"`, `indices`/`values`) as the BM25 side; the warn box cites
  1.19 "Per-query IDF corpus for sparse vector search" as the BM25/IDF mechanism.
- What changed: Qdrant v1.20.0 (2026-10-22) adds "BM25 scoring directly on the full-text payload index"; the hybrid-queries doc's first RRF example is now
  a BM25 query on a full-text payload field fused with a dense query, and the sparse+dense case is the second example. Also in 1.20.0: TurboQuant `turbo8`/`turbo16`
  datatypes, `code` tokenizer, per-element nested payload indexes. Latest is v1.20.2 (2026-11-16); v1.19.2 (2026-10-05) fixed zero results when the HNSW entry point does not satisfy a filter.
  RRF default k=2, weights quote, DBSF quote, per-shard note and the 1.16.0 note are unchanged.
- Fix: add a sentence that Qdrant now offers BM25 over a text payload index as an alternative to sparse vectors; the sparse example stays valid.
- URLs: https://github.com/qdrant/qdrant/releases/tag/v1.20.0 ,
  https://github.com/qdrant/landing_page/blob/master/qdrant-landing/content/documentation/search/hybrid-queries.md

### O9. OWASP Top 10 for LLM Applications has a 2026 edition
- Chapter claim (`production`): «В OWASP Top 10 для LLM-приложений редакции 2025 года у векторов отдельная строка, LLM08:2025 Vector and Embedding Weaknesses».
- What changed: OWASP GenAI Security Project published the 2026 Top 10 (resource page dated 2026-08-03, announcement 2026-09-01), i.e. before the chapter was
  finished but after the 2025 sources were fetched. Secondary coverage says Vector and Embedding Weaknesses is still a category in 2026; the id is not
  confirmed (CSA says LLM09:2026, a workstream table on the OWASP project page suggests LLM08). I could not read the 2026 PDF; the `genai.owasp.org/llm-top-10/` page I fetched
  still showed the 2025 list. The quoted mitigation is from the 2025 text.
- Fix: say "редакция 2025 года; в 2026 вышла новая, категория осталась" and re-check the id and the mitigation wording in the 2026 PDF before changing the quote.
- URLs: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/ ,
  https://genai.owasp.org/2026/09/01/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/

### O10. Contextual chunk embeddings now have an open-weights option
- Chapter claim (`chunking`, comparison table, "Контекстные эмбеддинги вендора"): "привязка к одному API"; late chunking row: "нужна открытая модель с длинным контекстом и доступом к векторам токенов".
- What changed: Perplexity released `pplx-embed-v2-context` (0.6B on 2026-10-21, 9B on 2026-10-28, 9B under MIT; 0.6B has no license tag on the Hub), contextual chunk embeddings
  trained by distilling graded chunk relevance, with new benchmarks Context-bench and Q2D-Chunk (arXiv 2610.38854, 2026-10-28). Related: `pplx-embed-v2-late-9b` (multi-vector, MIT) is #4 on ViDoRe v3.
  So the "vendor lock-in" cell is no longer always true; the performance claims are the authors' own.
- URLs: https://arxiv.org/abs/2610.38854 , https://huggingface.co/perplexity-ai/pplx-embed-v2-context-9b

### O11. BrowseComp-Plus: newer evidence that a BM25/grep harness reaches very high scores
- Chapter claim (`agentic`): «С другой стороны стоит BrowseComp-Plus ... хороший плотный поиск решает» (GPT-5: BM25 55,9 -> Qwen3-Embedding-8B 70,1, "+14 пунктов"); the
  recommendation «Для документации, регламентов и тикетов индекс нужен сразу ... grep по прозе — это угадывание формулировок».
- What changed: arXiv 2610.41172 (2026-10-30, "Context as Infrastructure") reports a harness with only BM25/grep and MiniMax M3 answering 85% of BrowseComp-Plus and 91% of FRAMES
  in the authors' runs, with no vector or compiled index, and structural artifacts gave no detectable accuracy gain under a competent harness. Single preprint, own runs, different model
  from the 2025 numbers. Not a refutation of the chapter's conclusion (agent loop is orthogonal to the index), but the 55.9 -> 70.1 pair is a 2025 GPT-5 result and the "dense solves it" phrasing is now dated.
  Counter-evidence in the same window: arXiv 2610.05750 (agentic retrieval +8.7 nDCG@10 over standard retrieval with the same embedding model, but 107 s vs 0.67 s per query and 764K input tokens).
- Fix: add one sentence with 2610.41172 and the dating "GPT-5, 2025"; keep the hedged conclusion.
- URLs: https://arxiv.org/abs/2610.41172 , https://arxiv.org/abs/2610.05750

### O12. gemini-embedding-2: "several texts in one call give one aggregated vector" is too broad
- Chapter claim (`embeddings`): «Несколько текстов в одном вызове дают не список векторов, а один агрегированный вектор»; quiz «сто чанков одним вызовом».
- Current docs (page last updated April 2026, so the nuance predates the window): passing several inputs directly in `contents` gives one aggregated embedding, but wrapping
  each input in its own `Content` object ("`types.Content(parts=[...])`") returns separate embeddings. The Batch API (50% price) is still the recommended path for volume.
  The rest of the claim list (no `task_type`, prefixes, 768/1536/3072, 001 vectors incompatible) is unchanged.
- Fix: add the `Content`-per-input form so the trap is described precisely.
- URL: https://aistudio.google.com/docs/embeddings

### O13. MTEB ranks quoted by position moved by one or two places
- Chapter claim (`embeddings`): «bge-m3, тридцатая в общем зачёте, в поиске обходит BERTA с одиннадцатого места и embeddinggemma с шестнадцатого»;
  «text-embedding-3-large ... стоит в многоязычном рейтинге на 44-м месте».
- What changed (live API on 2026-11-21): MTEB(rus, v1.1) rank of BAAI/bge-m3 is 32, embeddinggemma-300m is 17, BERTA is 11 (unchanged). MTEB(Multilingual, v2) rank of
  text-embedding-3-large is 45. Retrieval values are unchanged (bge-m3 0.752, BERTA 0.7379, embeddinggemma 0.715), so the argument holds; only the ordinals drifted because new models were added.
  The top of both lists did not change (see "Checked, unchanged").
- Fix: date the ranks ("на 30 сентября") or update them.
- URL: https://mteb-leaderboard-backend.hf.space/v1/benchmarks/MTEB(rus,%20v1.1)/scores

### O14. Open VLM-OCR list is incomplete
- Chapter claim (`parsing`): «в 2026 году к ним добавились DeepSeek-OCR-2 и новые версии PaddleOCR-VL»; «лицензии у них разные, так что проверяй лицензию конкретного чекпойнта».
- What changed: new open OCR checkpoints in the window: `baidu/Unlimited-OCR-2` (2026-10-26, MIT, already a Docling preset), `openbmb/MiniCPM-OCR-1.0` (2026-10-21, Apache-2.0),
  `xiaomi-research/Xiaomi-OCR-0` (2026-09-29, Apache-2.0), `datalab-to/surya-ocr-2.5` (2026-10-25, OpenRAIL, restrictive). Earlier, missed: `opendatalab/MinerU2.5-Pro-2604-1.2B`
  (2026-04-02) and `MinerU2.5-Pro-2605-1.2B` (2026-05-20) are Apache-2.0, while the older `MinerU2.5-2509-1.2B` weights stay AGPL-3.0. The MinerU code repo uses its own "MinerU Open Source License"
  (Apache-2.0 plus extra terms: a commercial license above 100M MAU or USD 20M monthly revenue). The "license varies by checkpoint" advice is confirmed by this.
  The chapter text does not name MinerU or AGPL, but `gaps.md` and `outline.md` do ("MinerU AGPL"), and that is stale.
- Fix: add one or two names to the list; if MinerU is ever named, state the checkpoint-level licenses above.
- URLs: https://huggingface.co/baidu/Unlimited-OCR-2 , https://huggingface.co/openbmb/MiniCPM-OCR-1.0 , https://huggingface.co/opendatalab/MinerU2.5-Pro-2604-1.2B ,
  https://github.com/opendatalab/MinerU/blob/master/LICENSE.md

---

## fyi

- F1. Managed Postgres lags the extensions the `stores` table recommends. The AWS RDS extension-versions page shows pgvector at 0.8.2 at best (PG 15 to 19) and does not list pg_textsearch,
  pgvectorscale or VectorChord. The chapter caveats pgvectorscale/VectorChord for hosting but not the row "pgvector ... BM25 через pg_textsearch", and RDS's 0.8.2 lacks the 0.8.3 HNSW vacuum
  corruption fix the chapter tells readers to take. Page fetched 2026-11-21, no date shown. https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html
- F2. Anthropic API version `2026-10-21` (opt-in; SDK major versions pick it up). A user-message `text` block with a non-empty `citations` array, including inside a `search_result` block, returns 400
  (citations on assistant messages you send back are still accepted); `temperature`, `top_p`, `top_k` are removed (400). The chapter's `search_result` schema uses `"citations": {"enabled": true}`, which is a config object, so it is unaffected.
  https://platform.claude.com/docs/en/api/versioning , https://platform.claude.com/docs/en/api/migration-2026-10-21
- F3. `search_result` doc updates: `source` may be any stable string (`kb://article-1234`), `cache_control` is allowed, Managed Agents accept `search_result` only in tool results (not `user.message`), and the doc
  now lists supported model ids explicitly (Haiku 4.5 and all 5.x listed; Haiku 3 not listed) instead of "all active models except Haiku 3". No beta header, text-only content, citations off by default, same setting for all results: unchanged.
  https://platform.claude.com/docs/en/build-with-claude/search-results
- F4. Pinecone: full-text search and the Documents API became GA on 2026-09-02 (API `2026-07`, `POST /indexes` schema-only); Python SDK v10.0.0 (2026-09-03) and later v10.3.0; pod index creation removed from new SDKs;
  egress metering on reads from 2026-09-01; document indexes got hosted `gemini-embedding-2`, `text-embedding-3-small/large` on 2026-11-04. https://docs.pinecone.io/release-notes/2026
- F5. turbopuffer: native reranking GA in October 2026 (Voyage Rerank 3 in private beta in September), sharded namespaces up to 256 TB GA, `nvidia/nemotron-3.5-embed` in native embedding; Python client 3.1.0 (major bump from 2.10.2).
  https://turbopuffer.com/docs/roadmap
- F6. Weaviate 1.40.0 GA on 2026-10-07 (namespaces GA and license-gated, drop vector index GA); 1.41.0-rc.1 on 2026-11-20; Milvus 3.0.3 to 3.0.6 (3.0.3: Function Chain in hybrid search, 2026-10-14; 3.0.6 on 2026-11-11), 2.6.27 still maintained;
  LanceDB 0.41.0 (PyPI 2026-10-29); Chroma 1.5.9, still no release since 2026-05-05. https://github.com/weaviate/weaviate/releases , https://github.com/milvus-io/milvus/releases
- F7. Sentence Transformers v6.1.0 (2026-09-18), v6.2.0 (2026-10-21, model merging for all four model types, flexible multi-vector compression), v6.3.0 (2026-11-11, token-pooling-aware and Matryoshka training for multi-vector models, MaxSim kernels).
  colpali-engine still 0.3.18 and still deprecated. https://github.com/UKPLab/sentence-transformers/releases/tag/v6.3.0
- F8. LlamaParse SDK: `llama-cloud` is at 2.20.0 (2.0.0 on 2026-03-31, so "1.0 и новее" is still true); `run-llama/llama_cloud_services` is now archived. With `version="latest"` the parse tiers move: Agentic and Cost Effective
  `2026-11-09` lead with OCRIA 1.5, new `remove_watermark` option, Index v2 out of beta (2026-10-09). https://github.com/run-llama/llama-cloud-py/releases
- F9. Unstructured: 0.27.37 (2026-11-06), Apache-2.0, changelog moved to GitHub Releases; README now points to a paid "Transform v2 API" for better quality and says the OSS library stays free. https://github.com/Unstructured-IO/unstructured
- F10. LightRAG v1.5.8rc1 (2026-11-15) stores the embedding model and dimension per workspace and refuses a mismatch (new `lightrag-rebuild-vdb`): this implements the chapter's "храни id модели рядом с вектором" advice.
  Still actively developed (1.5.7 on 2026-09-02). https://github.com/HKUDS/LightRAG/releases/tag/v1.5.8rc1
- F11. Google moved the Gemini API docs from `ai.google.dev/gemini-api/docs/...` to `aistudio.google.com/docs/...` (301); chapter source src-21 still resolves through the redirect. `gemini-embedding-2-preview` is deprecated and routes to
  `gemini-embedding-2` from 2026-11-06 (Google says no re-indexing needed). https://aistudio.google.com/docs/changelog
- F12. `gaps.md`/`outline.md` stale items (not in the chapter text): "MinerU2.5 AGPL-3.0" (see O14); "Elastic acquisition of Jina AI: not verified" is confirmed (completed 2025-10-09, Elastic press release; before the window).
  https://www.businesswire.com/news/home/20251009619654/en/Elastic-Completes-Acquisition-of-Jina-AI
- F13. New arXiv work that nuances, but does not contradict, chapter claims: "The Fusion Tax" (2610.30612, 2026-10-22: hybrid ranks relevant documents below the better of its two components on 13-48% of queries even when it wins on average);
  weighted RRF study (2610.24341, 2026-10-17: 74 of 128 dynamic-weight methods beat plain RRF; the chapter's quote is Qdrant's advice for the no-eval-set case);
  "System One models are not better rerankers" (2610.32318) and "Can System-1 models replace dedicated rerankers" (2610.34816): a tuned reranker stays faster and lighter;
  "Length is cheap, competition is not" (2611.04169, 2026-11-03: context rot in retrieval driven by competing evidence, not length alone, on 0.5B-3B models);
  "The Bottleneck Is Retrieval, Not Reading" (2610.26951, 2026-10-18: similarity retrieval surfaces one relevant chunk more reliably than all required chunks).
- F14. New embedding checkpoints: `google/embeddinggemma-2` (2026-10-06, Gemma license; #40 on MTEB multilingual, #169 on rus), `nvidia/Nemotron-3.5-Embed-8B` (2026-10-20, ViDoRe v3 #19), `perplexity-ai/pplx-embed-v2-late-9b` (2026-10-05, MIT, ViDoRe v3 #4).
  `Cohere-embed-v5.0-pro/fast` and Voyage 4 models are on the leaderboard with incomplete task coverage (rank ~470-480, mean 0), as the chapter already warns. No new OpenAI embedding model (still text-embedding-3-*), no Voyage 4.5/5.
- F15. Voyage blog posts in the window: 2026-10-27 (build-your-own guide), 2026-11-18 "Wayfinder: Frontier-level Code Search at a Fraction of the Cost". No new Voyage embedding or reranker model after rerank-3. https://blog.voyageai.com/

---

## Checked, unchanged

- Docling README claims: formats (PDF, DOCX, PPTX, XLSX, HTML, EPUB, e-mail, audio), "lossless JSON" only, Markdown/HTML as exports, GraniteDocling 258M (Apache-2.0, last updated 2025-09), LF AI & Data, MIT. https://github.com/docling-project/docling
- LlamaParse migration: deprecation notice "maintained until May 1, 2026" and `pip install llama-cloud>=1.0`; `client.parsing.create(tier="agentic", version="latest", file_id=...)` is still the README call. https://github.com/run-llama/llama-cloud-py , https://github.com/run-llama/llama_cloud_services
- pgvector README limits: `vector` 2,000, `halfvec` 4,000, `bit` 64,000 dims; the "only 4 rows" filter quote; `hnsw.ef_search` 40; iterative scan from 0.8.0 with `hnsw.max_scan_tuples` 20,000. https://github.com/pgvector/pgvector
- pg_textsearch README query form (`CREATE INDEX ... USING bm25 ... WITH (text_config='english')`, `<@>` negative scores). https://github.com/timescale/pg_textsearch
- Qdrant RRF: k default 2, zero-based ranks, k configurable since 1.16.0, weights advice, DBSF "Neither dominates" sentence, "unreliable without first normalizing", per-shard fusion; 1.19.0 "Per-query IDF corpus" (2026-08-05). https://github.com/qdrant/landing_page/blob/master/qdrant-landing/content/documentation/search/hybrid-queries.md , https://github.com/qdrant/qdrant/releases/tag/v1.19.0
- OpenAI file_search / vector stores: chunking default 800/400, range 100-4096, overlap at most half, 10 results by default and 50 max, `ranker` `auto`/`default-2024-08-21`, `score_threshold`, hybrid RRF weights, attribute operators, 1 GB free then $0.10/GB/day.
  No relevant changelog entries from 2026-09-15 to 2026-11-21; the Assistants API shut down on 2026-08-26; no embedding deprecations. https://developers.openai.com/api/docs/guides/retrieval , https://developers.openai.com/api/docs/changelog , https://developers.openai.com/api/docs/deprecations
- Gemini File Search: storage and query-time embeddings free, indexing embeddings and retrieved tokens billed, 100 MB per file, 1 GB / 10 GB / 100 GB / 1 TB store tiers, keep stores under 20 GB, no combination with Google Search grounding, audio/video unsupported.
  gemini-embedding-2: no `task_type`, prefixes `task: search result | query:` and `title: ... | text: ...`, 768/1536/3072 recommended, vectors incompatible with 001. https://aistudio.google.com/docs/file-search , https://aistudio.google.com/docs/embeddings
- Anthropic `search_result` schema and `search_result_location`, citations off by default and one setting per request, text-only content, `cited_text` not counted in output (or input when passed back) tokens, no beta header; "Anthropic does not offer its own embedding model".
  Voyage in Anthropic's docs: `voyage-context-4` 120,000 tokens with auto chunking, `rerank-3`/`rerank-3-lite` 32,000, Voyage 4 family, `voyage-code-4`, `voyage-multimodal-3.5`.
  1M-token window from the 4.6 generation (Opus 4.6, Sonnet 4.6, all 5.x); Haiku 4.5 and Sonnet 4.5 are 200K. https://platform.claude.com/docs/en/build-with-claude/citations , https://platform.claude.com/docs/en/build-with-claude/embeddings , https://platform.claude.com/docs/en/models/overview
- MTEB tops (live API, 2026-11-21): Multilingual v2 #1 harrier-oss-v1-27b 0.7427, #2 KaLM-Gemma3-12B, #3 llama-embed-nemotron-8b, #4 Qwen3-Embedding-8B 0.7058; rus v1.1 #1 Giga-Embeddings-instruct-10B-A1.8B-0826 (MIT, released 2026-08-19; mean 0.7499, retrieval 0.8159), #4 Qwen3-Embedding-8B,
  FRIDA #7, BERTA #11; ViDoRe v3 #1 tencent/EVIE-8B 0.6624 (2026-09-04); Jina v5 stays CC-BY-NC-4.0; text-embedding-3-large, voyage and Cohere rows have incomplete coverage. https://mteb-leaderboard-backend.hf.space/v1/benchmarks
- Cohere: Embed 5 (`embed-v5.0-pro/fast`, 128K, MRL 256-2048, float/int8/binary, shared space) and `rerank-v4.0-*` (32K) as described; `rerank-v3.5` and v3.0 are still 4K. https://docs.cohere.com/docs/rerank , https://docs.cohere.com/changelog
- Sentence Transformers v6 `MultiVectorEncoder` (6.0.0 on 2026-08-18) and the colpali-engine deprecation notice with the migration table (README unchanged since 2026-08-24). https://github.com/illuin-tech/colpali , https://github.com/UKPLab/sentence-transformers/releases/tag/v6.0.0
- GraphRAG README "largely in maintenance mode"; LazyGraphRAG has no release note in the OSS library (code search finds only a blog-post doc and an NLP noun-graph extractor); HippoRAG still only PyPI 2.0.0a4 (2025-06-24) and the v1.0.0 GitHub release. https://github.com/microsoft/graphrag
- Cursor docs: "Instant Grep builds and queries its index on your machine ... does not store embeddings of your codebase for search"; no changelog entry from 2026-09-15 to 2026-11-21 about search or indexing; the switch date remains unverified.
  (A search-engine summary claimed the docs still describe an embedding index with "80% completion"; I could not find that text on the live pages `cursor.com/docs/agent/tools/search` and `.../context/codebase-indexing`.) https://cursor.com/docs/agent/tools/search
- Claude Code: no semantic index added; release notes since 2026-09-15 mention only Grep/Glob fixes, the Explore subagent and similar. https://github.com/anthropics/claude-code/releases
- arXiv 2605.15184 ("Is Grep All You Need?") abstract still describes 116 LongMemEval questions and the Chronos/Claude Code/Codex/Gemini CLI harnesses; no revision. https://arxiv.org/abs/2605.15184
- Unstructured license and scope (Apache-2.0, open-source partitioning plus connectors). https://github.com/Unstructured-IO/unstructured
- LlamaIndex/other: not part of the chapter claims; not checked.
- All 61 external links in `index.html` still resolve (200 after redirects; the Microsoft Research LazyGraphRAG post returns 403 to a scripted client only). The Gemini embeddings link redirects (F11).
