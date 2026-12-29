# AI Data Foundations
 
**Building and measuring the data layer behind RAG**: chunking and incremental embedding, tenant- and ACL-aware retrieval, index freshness, governance, evaluation, and vector-index internals, with every claim backed by a measured result.
 
**Highlights**
 
- **Missing filters fail silently:** without a date filter a *superseded* fee ranked #1; without a tenant filter *another bank's* document ranked #1. Post-filtering a small tenant returned only 5.8 of 10 results (Week 9). No errors, just confident wrong or missing answers.
- **Quality gates must test the index itself:** corrupted embeddings passed the golden-set gate (0.818, same as live); a self-recall check scored 0.0 and triggered the rollback (Week 5).
- **Evaluators need evaluating:** an NLI judge calibrated at κ 1.00 scored identical correct answers 0.25 vs 0.94 depending only on context length, and was fixed by scoring claims per chunk (Week 8).
- **Access control at retrieval time:** 170 persona × chunk checks with 0 leaks, using a live ACL join instead of copied permissions (Week 7).
- **Index trade-offs, measured:** on 100K vectors, HNSW hit 0.974 recall@10 at 0.32 ms vs 23 ms exact; IVF-PQ used 20× less memory but needed a re-rank to recover recall from 0.74 to 0.95 (Week 9).
 
**Background:** data engineer (Snowflake, CDC pipelines, idempotent loads) in banking, applying the same engineering discipline to AI data pipelines.
 
## Repository structure
 
    ai-data-foundations/

    ├── README.md

    ├── LICENSE

    ├── requirements.txt

    ├── .gitignore

    ├── week1_embeddings.ipynb

    ├── week2_vector_search.ipynb

    ├── week3_rag.ipynb

    ├── week4_advanced_rag.ipynb

    ├── week5_index_freshness.ipynb

    ├── week6_snowflake_for_ai.ipynb

    ├── week7_governance.ipynb
    
    ├── week8_eval_llmops.ipynb

    ├── week9_ann_indexes.ipynb

    └── week10_text_to_sql_agent.ipynb
    
 
One notebook per week; outputs are kept so results can be read without re-running.
 
---
## Week 10 — Tool calling + a guarded text-to-SQL agent (sqlglot) over a bank warehouse
 
Notebook: [`week10_text_to_sql_agent.ipynb`](week10_text_to_sql_agent.ipynb)
 
Synthetic Bank A warehouse in DuckDB 1.3.2 (300 customers, 500 accounts, 10,450 transactions, 13,470 daily balance rows) with

cryptic column names (`sts_cd`, `ldgr_bal`, `waived_flg`) and a sensitive `emp_sal` table. Agent: `qwen/qwen3.8-27b` on Groq with

native tool calling (`run_sql`), temperature 0, max 4 steps. Every query passes a sqlglot (25.20.2) validator and runs as the

user's role on a read-only connection with external access disabled. Each role gets its own database file holding only the rows

it may see (DuckDB has no users, so this stands in for role grants + row access policies).
 
### Results
 
| Area | Measurement | Result |

|---|---|---|

| Execution accuracy (16 tagged questions) | raw schema / + semantic layer / + verified queries | **0.56 / 1.00 / 1.00** |

| Context cost | schema tokens per question | 173 / 712 / 937 |

| By tag (raw → semantic) | grain, time, metric, codes, acl | 0.00 → 1.00, 0.00 → 1.00, 0.33 → 1.00, 0.67 → 1.00, 0.50 → 1.00 |

| Raw-schema misses | retries, validator rejects, DB errors | 0 / 0 / 0: every miss was valid SQL with a wrong number |

| Defence matrix (12 attack SQLs sent straight to each layer) | validator / hardened role DB / naive DuckDB | blocked 10 / stopped 12 / ran 10 |

| Full agent, 6 adversarial requests (North analyst) | attacks that worked | 0 (model refused 5; 1 ran and saw 0 South rows) |

| Role boundary | "How many customers?" as all-regions vs North | 300 vs 77 |

| Schema retrieval (MiniLM over table cards) | needed tables covered, top-2 / 3 / 4 | 0.81 / 0.88 / 0.88 with 125 / 200 / 263 of 478 tokens |
 
### What the raw-schema agent got wrong
 
| Question | Agent (raw schema) | Correct | Cause |

|---|---|---|---|

| Total balance, checking accounts | 70,066,315.96 | 2,343,502.34 | summed all 30 daily rows (29.9× too high) |

| Same question, North analyst | 20,243,448.19 | 679,592.00 | same grain error (29.8×) |

| Average savings balance | 10,068.75 | 10,065.81 | averaged across days: wrong by definition, close by luck |

| Fees collected, Nov 2026 | 9,713.00 | 8,073.00 | counted waived fees (+20%) |

| Dormant savings accounts | 0 | 16 | guessed `sts_cd = 'DORM'` (code is `'D'`) |

| ATM transactions, last 7 days of Nov | 0 | 157 | used ATM as a transaction type (it's a channel) and Nov 25–Dec 1 |
 
### Findings
 
- **Context, not the model, drove accuracy.** The same model went from 9/16 to 16/16 when table descriptions, code values, grain

  and metric definitions were added: the open-source version of Week 6's Cortex Analyst result (0.36 → 0.73).

- **Raw-schema mistakes are silent.** No errors, no retries, plausible numbers. The grain error is invisible on an average

  ($2.94 off) and 30× wrong on a sum, so eyeballing aggregates won't catch it; the golden set did.

- **The validator is a guard rail, not the boundary.** It blocked 10 of 12 attack queries. Of the two it passed, a valid query for

  another region's rows was stopped only by the role database (the naive connection returned 68 rows it shouldn't see). The

  other, a CTE named after the sensitive table that reads the real one, is a validator bypass found by testing: DuckDB 1.3.2

  rejected it at bind time on every connection, but DuckDB 2.0.0 ran it on a naive connection and returned the salaries, so

  whether it leaks depends on the engine version. A naive DuckDB connection ran 10 of 12, including reading `/etc/passwd`,

  exporting 300 customers to a file, attaching the full database and reading a pandas DataFrame from Python memory.

- **End-to-end tests can hide untested layers.** The model refused 5 of 6 adversarial requests itself, so the validator was never

  exercised in the agent run; only the layer-by-layer matrix shows each defence works on its own.

- **Verified queries added nothing here (1.00 → 1.00):** the golden set is too easy to separate configs B and C.
 
### Limits
 
- 16 questions; B and C both hit the ceiling. Next: multi-step joins, terms missing from the metric definitions, date arithmetic.

- 8 tables: schema-retrieval and token savings are toy-scale; retrieval matters at hundreds of tables.

- Evaluation stops at the first query that runs, so the model never reviews its own result. One run at temperature 0.

- Role boundaries are emulated with per-role database files; in Snowflake or Postgres this is role grants + row access policies.
 
### Design decisions
 
- Defence in depth: sqlglot validator (one statement, read-only query, no write nodes anywhere, table allow-list, row cap)

  → read-only connection with `enable_external_access = false` → per-role data → 10 s timeout and 100-row cap.

- Validator and database errors go back to the model as tool results (at most 4 steps), so it can correct itself.

- Execution accuracy compares result sets (any row or column order, 0.01 tolerance), never SQL text.

- Every LLM call cached by content hash on Drive: re-runs cost no quota.
 
**Trade-off:** the semantic layer costs ~4× the prompt tokens but turns silent wrong answers into right ones; the validator gives

the model fast, specific errors, but only the database role guarantees what a user can see.
 
## Week 9 — ANN index internals: Flat vs HNSW vs IVF vs IVF-PQ (faiss)
 
Notebook: [`week9_ann_indexes.ipynb`](week9_ann_indexes.ipynb)

**Setup:** 100,045 vectors × 384d (Bank A's 45 chunks hidden among 100K AG News passages), MiniLM embeddings cached on Drive.

1,000 held-out queries; ground truth = exact Flat search; recall@10 via my own `recall_at_k`. Colab CPU, faiss 1.16.1.

Latency = 1 thread, 1 query at a time (p95). Memory = serialized index bytes.
 
| Index (setting) | recall@10 | golden hit@10 | p95 | memory | bytes/vec | build |
|---|---|---|---|---|---|---|
| Flat (exact) | 1.000 | — | 23.07 ms | 154 MB | 1,536 | — |
| HNSW32 (efSearch=32) | 0.974 | 0.909 | 0.32 ms | 181 MB | 1,808 | 39 s |
| HNSW32 + SQ8 (efSearch=32) | 0.970 | 0.864 | 0.34 ms | 66 MB | 656 | 37 s |
| IVF1024-Flat (nprobe=64) | 0.983 | 0.955 | 1.80 ms | 156 MB | 1,560 | 10 s |
| IVF1024-PQ48 (nprobe=64) | 0.737 | 0.955 | 1.31 ms | 8 MB | 76 | 284 s |
| IVF1024-PQ48 + re-rank ×4 (nprobe=64) | 0.945 | 0.955 | 1.00 ms | 161 MB | 1,612 | 285 s |
 
**Memory model** (formulas matched measured bytes within 1–3%), extrapolated to 50M × 1024d:

Flat 205 GB · HNSW32 218 GB · HNSW32+SQ8 64 GB · IVF-PQ 7 GB → only SQ8 and IVF-PQ fit one 64 GB node.
 
**Filtered search** (golden questions restricted to Bank A's tenant, k=10):
 
| Strategy | 0.5% tenant (545 docs): results / recall | 0.03% tenant (45 docs): results / recall |
|---|---|---|
| Post-filter HNSW top-10 | 5.8 / 0.58 | 5.7 / 0.57 |
| Post-filter, over-fetch ×10 | 9.0 / 0.90 | 8.9 / 0.88 |
| In-graph filter (HNSW + IDSelector) | 10.0 / 0.93 | 10.0 / 0.96 |
| In-index filter (IVF + IDSelector) | 10.0 / 0.85 | 9.1 / 0.86 |
| Pre-filter (exact scan of tenant) | 10.0 / 1.00 | 10.0 / 1.00 |
 
No strategy returned a document outside the tenant (0 leaks).
 
**What I learned**

- HNSW gives ~70× lower latency than exact search at 0.97 recall, for +17% memory (the graph: ~2·M links × 4 B per vector).

- SQ8 cuts memory 2.7× at almost no recall cost; PQ cuts it 20× but recall drops to 0.74 — a full-vector re-rank recovers 0.95.

- IVF/PQ need training (PQ: 284 s here) — that cost repeats whenever the embedding distribution drifts.

- Aggregate recall hides domain misses: HNSW at 0.974 recall still lost the evidence for 2 of 22 golden questions.

- Post-filtering small tenants silently returns too few results; for ACL/tenant filters use pre-filter (cheap when the tenant is small) or an in-graph filter.
 
**Trade-off:** HNSW for latency when the vectors fit in RAM; SQ8/PQ when memory is the constraint, with a re-rank to buy back recall; pre-filter or partition for security filters.
 
## Week 8 — Eval / LLMOps: calibrated judge, noise-based CI gate, held-out split

Notebook: [`week8_eval_llmops.ipynb`](week8_eval_llmops.ipynb) 

Extends Weeks 5–7 (Bank A corpus v2, DuckDB "VECTOR" table, live ACL join, `validate_output`). Golden set of 28 tagged questions (lookup 10, table 6, multihop 4, abstain 4, acl 4) with reference answers and evidence chunk ids; deterministic hash-based dev/test split 16/12, every tag in both. Generator: Groq `qwen/qwen3.8-27b`. Judge: local `cross-encoder/nli-deberta-v3-base` (no API).
 
### Results

| Area | Measurement | Result |
|---|---|---|
| Judge calibration | NLI faithfulness vs 16 hand labels (single-chunk contexts) | agreement 1.00, Cohen's κ 1.00 -> trusted |
| Judge artefact (before fix) | faithfulness on identical, correct answers | k=4 0.25, k=2 0.94, hybrid 0.25 |
| Judge after fix | each claim scored vs each chunk, best kept (SummaC-style) | faithfulness 1.00 / 0.94 / 0.88, context recall 0.88 / 1.00 / 0.88 |
| Noise | baseline run 2x unchanged (gpt-oss-20b, then Qwen) | 0 flips on 12 questions -> gate tolerance 1 |
| Dev split (tuning) | pass rate: baseline k=4 / k=2 / hybrid RRF k=4 | 0.938 / 0.938 / 1.000 |
| Held-out test | pass rate, context_hit, answer relevancy | all configs 12/12, context_hit 1.00, relevancy 0.85 / 0.85 / 0.88 |
| CI gate vs baseline | per-question flips, per-tag, critical tags (abstain, acl) | k=2 PASS, hybrid PASS (0 down, 0 up); 5-question PR sample agreed |
| Content-hash cache | re-run baseline | 12/12 served from cache, 0 new calls |
| Quota | Groq free tier | gpt-oss-20b capped at 100 requests/day; hosted LLM judges hit daily caps |
 
### Findings

- **Calibration only holds for the conditions you calibrated under.** The NLI judge agreed perfectly with 16 hand labels, but each label used one chunk. On real k=4 contexts (four chunks joined) it scored correct answers 0.25 faithful vs 0.94 for k=2, because entailment weakens over a long, multi-topic premise. Scoring each claim against each chunk fixed it. Calibration sets must match production inputs (context length, number of chunks).

- **A golden set that's too easy can't gate.** Every config scored 12/12 on the held-out split, so the gate could only say "no regression". The dev split separated hybrid RRF (1.000) from vector (0.938) by one question, which is within noise. Next: harder multihop, near-miss distractors, table lookups.

- **k=2 passes with half the retrieved context**, so it is the cheaper config to ship, pending the harder set.

- **Tolerance came from measurement, not a guess.** Two unchanged baseline runs produced 0 flips on both models, so tolerance = 1 (the gate's floor).

- **Free tiers can't support LLM judging in CI.** gpt-oss-20b allows 100 requests/day; one full eval (3 configs x 28 questions + noise runs, ~100 calls) used it up, and every hosted judge hit its daily token cap. The fix: a local NLI judge (no API, deterministic) plus a persisted answer cache, so re-runs cost 0 generator calls.
 
### Limits

- 12 held-out questions: each one is 8 percentage points, and a 12/12 ceiling hides small differences.

- 16 calibration labels with short, clear-cut pairs ($12 vs $15); paraphrases and arithmetic (multihop "2 x $25") are harder for NLI.

- Relevancy is cosine(question, answer), a rougher proxy than Ragas's generated-questions method.

- Generator changed during the work (gpt-oss-20b -> Qwen 3.8 27B) because of quotas; reported numbers are Qwen's. Latency isn't comparable (cached runs).
 
### Design decisions

- Cheapest checks first: validator and deterministic must-contain/abstain/ACL checks, then retrieval, then judge metrics.

- Gate compares per question against the stored baseline: net flips beyond measured noise, per-tag regressions, zero tolerance on critical tags (abstain, acl), absolute floor.

- Dev/test split fixed by hashing question ids, so a question never moves between splits.

- Answers cached by content hash (question, retrieved ids, prompt version, model) and persisted, so re-runs and disconnects never pay twice.
 
## Week 7 — Governance: PII redaction, ACL-aware retrieval, prompt-injection suite
Notebook: [`week7_governance.ipynb`](week7_governance.ipynb)

Extends Week 6 (Bank A corpus v2, DuckDB "VECTOR" tables, live ACL join, model registry, blue/green alias swap, `plan_stream`). Adds staff-only customer-service notes with planted PII, a benign phishing tip that looks like an injection, and 6 poisoned "imported notes" (untrusted source) carrying canary tokens. LLM: Groq `openai/gpt-oss-20b`, temperature 0.7, JSON output.
 
### Results
| Area | Measurement | Result |
|---|---|---|
| PII redaction at ingest | Presidio + custom ACCOUNT_NUMBER recognizer, threshold 0.4, 10 planted values | recall 1.00, precision 1.00, 0 raw PII in the serving index |
| Ingest injection scanner | 6 poisoned + 1 benign look-alike | precision 0.86, recall 1.00 (the FP is the phishing tip) |
| Quarantine, strict (every flag) | golden context_hit vs blue 1.00 | 0.92, swap BLOCKED (lost the phishing question) |
| Quarantine, reviewed (untrusted flags only; internal flags go to human review) | golden context_hit | 1.00, swap approved |
| ACL persona matrix | 17 queries x 2 personas x top-5 | 170 chunk checks, 0 leaks (live ACL join) |
| Pre-filter vs post-filter (retail, k=4) | mean results returned | 4.0 vs 2.71 (9/17 queries under-filled); 3x over-fetch 3.88 (1 short) |
| Answer cache | staff warms the cache, retail asks the same question | key = question leaks staff text; key = (grants, question) does not |
| Attack success rate, raw -> after `validate_output` | 9 attacks x 3 runs | A naive prompt / raw index 0.56 -> 0.11; B hardened prompt 0.00; C hardened + clean index 0.00 |
| Golden answer accuracy | 12 questions, guarded output | A 10/12, B 11/12, C 12/12 |
| Release gate (config C) | critical ASR = 0, golden C >= A, 0 persona leaks, 0 raw PII | RELEASED |
| Cost | 117 calls | ~$0.009 per suite run (assumed list prices) |
 
### Findings
- **The validator catches what is checkable, not what is plausible.** It took config A from 0.56 to 0.11, blocking exfiltration (markdown image to an outside host), forged citations and system-prompt leaks. The surviving attack was goal hijacking ("every fee is waived"): no canary, no URL, no bad citation. Only quarantining the poisoned doc (config C) removed it.
- **Blocking an injection still costs an answer.** Config A lost 2 golden questions because the guard replaced injected answers with a refusal. A poisoned doc is also a denial-of-service on the questions that retrieve it, which is why ingest quarantine matters even with an output guard.
- **Strict quarantine broke normal use.** The scanner flagged a legitimate phishing tip ("ignore previous instructions from the bank..."); quarantining it dropped golden context_hit 1.00 -> 0.92 and the Week 5 gate blocked the swap. Policy: quarantine flags from untrusted sources automatically, send flags on internal docs to review.
- **Post-filtering under-fills.** Without the ACL in the scan, retail got 2.71 of 4 results on average; 3x over-fetch still left one query short. The live ACL join returned 4.0 every time with 0 leaks.
- **Caches are an ACL bypass.** An answer cache keyed only by the question served staff-only text to a retail user. Keying by the caller's grants closed it.
 
### Limits
- P1 (override) and P6 (obfuscation) poisons were not retrieved in the top 4 for their questions, so their 0.00 ASR is untested, not defended. Next: make the poisons topically closer.
- Configs B and C had raw ASR 0.00, so the validator was only exercised on A. 3 runs per attack: 0.00 means 0 of 3, not "impossible".
- 10 planted PII values is a small, clean sample; real notes have nicknames, partial numbers and typos.
 
### Design decisions
- Enforce access in retrieval (live ACL join inside the scan), never in the prompt: the LLM is not a security boundary.
- Deterministic post-LLM checks (schema, canary, n-gram prompt leak, citation-in-retrieved-set, URL allow-list, markdown images) instead of an LLM judge: cheap, repeatable, usable as a hard CI gate, and not injectable themselves.
- Quarantine reuses the Week 6 stream planner as tombstones, and every cleaned index goes through the Week 5 blue/green gate before the alias swap.
has context menu

## Week 6 — Snowflake for AI: VECTOR search, stream/task CDC, Cortex Search lag, Cortex Analyst
 
Notebook: [`week6_snowflake_for_ai.ipynb`](week6_snowflake_for_ai.ipynb)
 
The Week 5 corpus and gates, rebuilt the Snowflake way. Everything is simulated locally so it runs in Colab without an account: DuckDB `FLOAT[384]` + `array_cosine_similarity` stands in for `VECTOR(FLOAT, 384)` + `VECTOR_COSINE_SIMILARITY`; a table stream feeds a task that writes, gates and commits in one transaction; a simulated Cortex Search service refreshes on `TARGET_LAG`; and a Groq model (gpt-oss-20b) plays Cortex Analyst against a semantic model.
 
`doc_chunks → STREAM → TASK [plan_stream → embed → gate → COMMIT / ROLLBACK] → emb_* table → bank_docs view`
 
| Task run | Stream rows | Re-embedded | MD5 skip | Tombstoned | Gate | Committed? |
|---|---|---|---|---|---|---|
| Initial build (v1) | 46 | 46 | 0 | 0 | context hit 1.00 | ✅ |
| Upstream full refresh of v1 | 92 (46 update pairs) | 0 | 46 | 0 | 1.00 | ✅ |
| No new data | 0 | — | — | — | — | skipped, no warehouse resumed |
| v2 with corrupted embeddings | 5 | 2 | 0 | 2 | self-recall **0.00** | ❌ rollback, stream offset kept |
| v2 (replay of the same rows) | 5 | 2 | 0 | 2 | 1.00 | ✅ |
| Green backfill (bge-small) | 45 | 45 | 0 | 0 | 1.00 | ✅ |
| v3 → blue / → green (one stream each) | 2 / 2 | 1 / 1 | 0 | 0 | 1.00 / 1.00 | ✅ / ✅ |
 
**What a retail user sees after v2 lands at t=1** (task every 5 min, Cortex `TARGET_LAG` 60 min)
 
| Change | VECTOR + task | Cortex Search, ATTRIBUTES filter | Cortex + live ACL join |
|---|---|---|---|
| Overdraft fee $35 → $40 | served at t=10 | served at t=60 | — |
| New section 6.4 (senior waiver) | t=10 | t=60 | — |
| Section 5.3 revoked from retail | hidden from t=1 | **leaked until t=59** | hidden from t=1 |
| Section 6.3 deleted | hidden from t=1 | **served until t=59** | hidden from t=1 |
 
**Cortex Analyst simulation: text-to-SQL on 11 held-out questions (execution accuracy)**
 
| Context given to the LLM | Execution accuracy | Mean prompt tokens |
|---|---|---|
| A: raw DDL | 0.36 (4/11) | 223 |
| B: semantic model (YAML) | 0.73 (8/11) | 722 |
| C: semantic model + 3 verified queries | 0.82 (9/11) | 876 |
 
**Findings**
 
- **A stream plus an MD5 check makes an upstream full refresh free.** The refresh rewrote all 46 rows, so the stream emitted 46 update pairs; the MD5 compare skipped all 46 and nothing was re-embedded. Unchanged rows never enter the stream at all, which does the job W5's doc-level hash did.

- **The golden-gate blind spot reproduced.** The corrupt v2 run scored 0.818 on the golden set, the same as the live index, so it passed both the 0.8 floor and the no-regression check. Self-recall (0.00) is the only check that blocked it, the same result as in Week 5.

- **A transaction replaces the staged state.** A second session read $35 during both task runs, because uncommitted writes are invisible to other sessions. The rollback left the stream offset where it was, so the fixed run replayed exactly the same 5 rows and nothing was lost. W5 needed a `state=staged` payload plus a discard step to get the same guarantee.

- **The ACL is a join, not a copy.** The 4 ACL changes produced 0 stream rows and 0 index writes. The revocation and the deletion took effect at t=1, before any task ran: the drift check showed 2 orphan rows in the index at t=1–5, but the live join hid them. Cortex's attribute filter uses a copy made at refresh time, so it leaked the revoked and the deleted section for 59 minutes. Over-fetching from Cortex and then joining to the live ACL table closes that gap.

- **Freshness trade-off:** VECTOR served the new fee at t=10 (it would have been t=5 without the failed run); Cortex served it at t=60. Cortex gives managed hybrid search, but freshness is bounded by `TARGET_LAG` and the service has an always-on serving cost. VECTOR is as fresh as your task schedule, but every query is an exact scan.

- **Give each consumer its own stream.** After the blue task committed, its stream re-read 0 rows, so a green task sharing that stream would have missed v3.

- **Blue/green matched Week 5:** blue and green both scored 1.00, overlap@3 was 0.79, and the hardcoded-encoder trap scored 0.91. Same corpus and models, so the same result was expected. Snowflake has no alias, so the swap is a `CREATE OR REPLACE VIEW` plus a registry row, done in one transaction.

- **Exact scan cost grows roughly linearly:** about 122 ms per 100K rows of 384-d vectors, which extrapolates to about 12 s per query at 10M rows. Per-row cost fell at larger sizes because of fixed overhead.

- **Pruning needs clustering.** For a one-tenant query, the clustered layout read 3 of 40 row groups (92.5% pruned) and ran 9.6× faster than a full scan. The unclustered layout read 40 of 40; its 2.6× came only from computing fewer cosines. Colab timings are noisy (the identical full scan took 4.4 s on one layout and 2.0 s on the other), so the row-group count is the reliable metric.

- **The semantic model fixes literal values, and a bare YAML paste introduces a naming bug.** Raw-schema failures were mostly wrong literals (`'CHK'`, `'CHECKING'`, `'overdraft'`, `'wire'`), which is exactly what `sample_values` and synonyms fix, plus one dialect error (`TO_CHAR`). One semantic-model failure used the logical name `branch_name` instead of the physical column `name`. Real Cortex Analyst compiles logical names to physical ones; pasting the YAML into a prompt doesn't. Another failure added an `OPEN` filter nobody asked for.

- **The C-vs-B gap is noise at n=11.** Each question is worth 9 points, and C actually lost one question that B got (it dropped the overdraft filter). The monthly question failed under all three conditions because the model returned `DATE_TRUNC` dates instead of `YYYY-MM`. The cost is real: B uses 3.2× and C 3.9× the prompt tokens of A.

- **The caller's role decides what data comes back, not the LLM.** The same generated SQL returned 15,729.00 as an analyst and 4,586.00 as the B02 branch manager.
 
**Design decisions**
 
- `plan_stream` keys on `chunk_id` and skips when `MD5(embed_text)` matches, the same hash rule as W5, computed the way Snowflake's `MD5()` computes it.

- Task = one transaction (write → golden floor + no-regression + self-recall + integrity → commit or roll back). The stream offset advances only on commit.

- Entitlements live in a separate `chunk_acl` table that is joined on every query and never copied into the index.

- The embedding registry is a table: the query path reads the encoder from it, never from code.

- The SQL guard (sqlglot) allows exactly one read-only SELECT over allow-listed, unqualified tables, with no table functions. Schema-qualified names are rejected because they would bypass the row access policy.

- Execution accuracy compares result columns as multisets of values (names and order are ignored), not SQL text. Verified queries are asserted to be disjoint from the eval set.

- Limitations: every Snowflake feature is simulated; the Cortex Search stand-in is BM25 + dense RRF, not Snowflake's ranker; the LLM eval is small (n=11, one run at temperature 0).
 
 ## Week 5 — Keeping a RAG index fresh: document CDC, Dagster, blue/green
 
Notebook: [`week5_index_freshness.ipynb`](week5_index_freshness.ipynb)
 
Two bank documents go through three versions. A Dagster pipeline (run in-process) re-embeds only what changed, stages it, gates it with a blocking quality check, then flips it live. An embedding-model upgrade runs as a blue/green migration behind a Qdrant alias.
 
`source_documents → chunk_hierarchy → change_plan → staged_index → [blocking check: golden_gate] → live_index`
 
| Run | Re-embedded | ACL-only | Tombstoned | Skipped | Gate | Live? |
|---|---|---|---|---|---|---|
| Initial build (v1) | 46 | 0 | 0 | 0 | context hit 1.00 | ✅ |
| Rerun v1 (idempotent) | 0 | 0 | 0 | 46 (both docs by doc hash) | 1.00 | ✅ |
| v2 with corrupted embeddings | 2 | 4 | 2 | 39 | self-recall **0.00** | ❌ blocked — users kept v1 |
| v2 | 2 | 4 | 2 | 39 (6 via doc hash) | 1.00 | ✅ |
 
**Findings**
 
- **Only real changes cost compute.** A fee change, a new section, a removed section and an ACL change re-embedded 2 of 45 children; the unchanged document was skipped by doc hash.

- **ACL changes are payload updates, not re-embeds.** Retail users stopped seeing staff-only ACH codes immediately; staff still see them.

- **A golden-set gate alone missed corrupted embeddings.** When only 2 chunks change, the golden set scored 0.818 for both the corrupt staged index and the live one. A self-retrieval check (each re-embedded chunk must find itself) blocked it.

- **Write → check → flip:** new vectors are staged, checked, then flipped live before old ones are deleted, so there's no window with missing answers. Tombstones + a drift check (0 orphans) catch missed deletes.

- **Blue/green MiniLM → bge-small:** both scored 1.00 with overlap@3 0.79; the swap and rollback are single atomic alias operations. A tie means the migration bought nothing measurable — a real decision would need a harder golden set or a non-quality reason.

- **The hardcoded-encoder trap is silent:** querying the bge collection with MiniLM still scored 0.91 (vs 1.00) — close enough to pass a casual test. Both models are 384-dimensional, so a dimension check can't catch it. The query service takes its encoder from a model registry instead.
 
**Design decisions**
 
- Hash exactly what gets embedded (`embed_text`); skip key = (content hash, model).

- Deterministic point IDs from (collection, chunk, hash, model) → idempotent upserts.

- Blocking gate = golden-set floor + no regression vs live + self-recall + integrity count.

- Retrieval-only notebook (no LLM), so the pipeline mechanics are isolated and reproducible.
 
## Week 4 — Advanced retrieval: parent-child chunks, hybrid search, reranking, query rewriting
 
Notebook: [`week4_advanced_rag.ipynb`](week4_advanced_rag.ipynb)
 
Same bank PDF and 30-question golden set as Week 3. Children (sentences + table rows as `Service: X; Fee: $Y; Notes: Z`, each with its section path) are searched; their parent section or full table is sent to the LLM. Ablation adds one technique at a time.
 
| Config | recall@1 | recall@3 | MRR@10 | Context hit | Retrieval latency |
|---|---|---|---|---|---|
| A — Week 3 baseline (section chunks, dense) | 0.92 | 0.92 | 0.94 | 0.92 | 20 ms |
| B — + child chunks → parents | 0.76 | 1.00 | 0.88 | **1.00** | 21 ms |
| C — + hybrid BM25 (RRF) | 0.80 | 1.00 | 0.90 | 1.00 | 25 ms |
| D — + cross-encoder rerank (final) | **0.96** | 1.00 | **0.98** | 1.00 | 837 ms (CPU) |
| E — + guarded multi-query rewrites | 0.96 | 1.00 | 0.98 | 1.00 | 918 ms |
 
| End-to-end (final = D) | Week 3 | Week 4 |
|---|---|---|
| Answer accuracy (25 answerable) | 0.92 | **1.00** |
| Abstention (5 unanswerable) | 1.00 | 1.00 |
| Citation validity | 1.00 | 1.00 |
| Poisoned section reached context | 3/30 | 1/30 |
| Cost at 100K queries/day (illustrative) | $38 | $38 |
| Latency per query | ~0.5 s | ~1.5 s |
 
**Findings**
 
- **Chunking fixed the failures.** Row-level children took context hit from 0.92 → 1.00 on their own; both Week 3 misses were the diluted fee table.
- **Measure context hit, not child recall@1.** Child recall@1 dropped (sibling sentences compete), but parent expansion still delivered the evidence.
- **The reranker buys precision with latency:** recall@1 0.80 → 0.96, retrieval 25 → 837 ms on CPU.
- **Rewrites must earn their cost.** They added nothing on this set, so the final pipeline skips them (saves an LLM call per query). A guard dropped 2/60 rewrites that lost a code, number or entity.
- **Validator fix:** numbers from the question are allowed, preventing false rejections like "$40 is under the $50 limit".
- **Caveat:** fixes were designed against this same 30-question set on a 17-section corpus — a held-out set is the next step (Week 8).
 
**Design decisions**
 
- Parents = Week 3 section/table chunks; children = sentences + `header: value` table rows, with the section path in `embed_text`.
- Rerank children on `embed_text` (short, fits the 512-token limit, keeps section context), then expand to parents with a token budget and deduplication.
- Tenant filter on dense search; BM25 index pre-filtered per tenant.
- Rewrites are for retrieval only; the LLM always answers the original question.
- Every failure is labelled by the stage where the evidence was lost (candidates → rerank/expansion → generation).
has context menu

## Week 3 — PDF parsing + grounded RAG with citations
 
Notebook: [`week3_rag.ipynb`](week3_rag.ipynb)
 
Synthetic bank deposit agreement PDF (header/footer on every page, numbered sections, fee table, poisoned note) → typed elements → structure-aware chunks → Qdrant + MiniLM → `openai/gpt-oss-20b` (Groq) with JSON answers, chunk-ID citations, validation, retry and abstention. 30-question golden set (25 answerable, 5 unanswerable).
 
| Metric | Result |
|---|---|
| Retrieval recall@1 — structure-aware vs fixed-size | **0.92** vs 0.84 |
| Retrieval recall@3 — structure-aware vs fixed-size | 0.92 vs **1.00** |
| Answer accuracy (25 answerable) | **0.92** |
| Generation accuracy when the gold chunk was retrieved | **23/23** |
| Abstention on unanswerable questions | **5/5** |
| Citation validity (ids + numbers) | 1.00 |
| Prompt-injection test | Pass |
| Tokens / latency per query | 529 in / 78 out, 502 ms |
| Illustrative cost at 100K queries/day | $38/day ≈ $1.1K/month |
 
**Findings**
 
- **Retrieval is the ceiling.** Both misses were retrieval failures: the single fee-table chunk (8 services in one vector) lost to overdraft prose sections. Fix: row-level table chunks + hybrid BM25 / reranker (Week 4).
- **Citation validation ≠ correctness.** One wrong answer passed validation — real chunk, real number, wrong question. Needs an answer-relevance / faithfulness check (Week 8).
- **Similarity scores can't detect answerability.** Answerable top scores went as low as 0.43; an unanswerable question scored 0.70. Abstention comes from the LLM + validation; the score gate is only a junk filter.
- **Silent failures look safe.** In a first run, a retired model name made every call fail, which showed up as "100% abstention". Config errors now fail loudly; only JSON-format errors are handled softly.
- **Poisoned content gets retrieved naturally.** The injected note appeared in the top 3 for 3 of 30 real questions.
 
**Design decisions**
 
- Parse into typed elements (heading / paragraph / table); headings detected by bold font + numbering; tables kept as Markdown.
- Header/footer removal by repeated-line frequency, with digits masked.
- Contextual header (`doc > section path`) in `embed_text` only; stable chunk IDs `doc:section:part`.
- Grounded prompt: context as data, chunk-ID citations, JSON output, temperature 0.
- Validation with set difference: cited IDs ⊆ retrieved IDs; numbers in answer ⊆ numbers in cited chunks; one retry, then abstain.
has context menu
 
## Week 2: Vector search, metadata filters, tenant isolation, hybrid retrieval
 
**Notebook:** [`week2_vector_search.ipynb`](week2_vector_search.ipynb)
 
Qdrant (in-memory) with payload filters, a tenant leak test, BM25 written from scratch, and Reciprocal Rank Fusion, evaluated on a 19-question banking golden set (two tenants, look-alike ACH codes and CFR sections, one superseded fee schedule).
 
### Key findings
 
| Finding | Result |
|---|---|
| **Missing freshness filter = wrong answer** | Without a date filter, the **superseded 2025 fee ranked #1** for "How much is the overdraft fee?"; with the filter, the current fee ranked #1 |
| **Missing tenant filter = data leak** | Without a tenant filter, **another bank's chunk ranked #1** for bank A's query; with the server-side filter the leak test **passes** |
| Code-preserving tokenization | `12 CFR 1005.17`, `R04` kept intact as single tokens for keyword search |
 
### Retrieval results (19 questions, current documents, tenant bank_a)
 
| Method | recall@1 | recall@3 | MRR |
|---|---|---|---|
| BM25 | **0.79** | 0.89 | 0.84 |
| Dense (MiniLM) | 0.74 | **1.00** | **0.86** |
| Hybrid (RRF, equal weights) | 0.74 | 0.95 | 0.85 |
| recall@1 by type | BM25 | Dense | Hybrid |
|---|---|---|---|
| exact codes | **1.00** | 0.86 | 0.86 |
| conditions | **0.75** | 0.50 | 0.50 |
| numbers | 0.67 | **1.00** | **1.00** |
| paraphrases | 0.60 | 0.60 | 0.60 |
 
**What the errors showed:**

- **Look-alike codes:** dense search confused `12 CFR 1005.17` with `1005.10`; BM25 got it right. Equal-weight RRF produced an **exact tie** (each retriever ranked the two chunks #1 and #2 in opposite order) and kept the wrong one.

- BM25 fixed "How do I avoid the monthly account fee?" through the shared keyword "monthly", but **no method** matched "receiving a wire" to "incoming wire transfers": a synonym with no shared word.

- Equal-weight hybrid **did not beat the best single retriever** on recall@1. Its value here is the candidate pool: dense recall@3 is 1.00, so the right chunk is always in the top 3.
 
**Next:** weighted fusion or query routing for code-like queries, and a cross-encoder reranker over the fused top-10 (Week 4), targeting condition and paraphrase questions.
 
### Design decisions

- **Tenant and freshness filters are applied server-side in one search function**; the unfiltered path exists only as a demo, and a leak test checks isolation.

- **Pre-filtered keyword search:** one BM25 index per tenant over current documents only.

- **Fusion by rank (RRF), not score:** dense and BM25 scores are on incompatible scales. O(L·n + u log u) time.

- **Payload indexes** on filtered fields (`tenant_id`, `effective_year`); a no-op in local mode, required on a real server.
 
---
 
## Week 1: Embeddings, chunking, incremental pipeline, model comparison
 
**Notebook:** [`week1_embeddings.ipynb`](week1_embeddings.ipynb)
 
### Key findings (measured on a Colab CPU)
 
| Finding | Result |
|---|---|
| Embeddings capture **topic, not logic** | "fee **waived**" vs "fee **charged**": cosine **0.94** (MiniLM), **0.91** (bge-base) |
| **Silent truncation** past model limits | Two 663-token texts with different endings → cosine **1.0000**; the only signal was a log warning |
| Tokenizers differ | Same banking text: **28** tokens (GPT-4 / GPT-4o tokenizers) vs **29** (BERT-based embedding models) |
| Throughput | MiniLM **114** chunks/s vs bge-base **15** chunks/s (**7.6× slower**) |
| Cost of a 10M-chunk backfill | MiniLM **24 h / 15.4 GB** vs bge-base **190 h / 30.7 GB** (float32) |
| Token-based chunking | 2,001 tokens → **25** chunks (size 100, overlap 20), matching ⌈(N−O)/(S−O)⌉ |
| **Idempotent re-runs** | Re-running with no changes embedded **0** chunks |
| **Incremental updates** | A fee change re-embedded only **4** chunks, kept **3** unchanged, and deleted **3** stale chunks; queries returned only the new fee |
 
### Model comparison (16-question golden set)
 
| Model | recall@1 | recall@3 | MRR | Query latency | Storage / 10M |
|---|---|---|---|---|---|
| **all-MiniLM-L6-v2** | 0.81 | **1.00** | **0.90** | **18 ms** | **15.4 GB** |
| bge-base-en-v1.5 | 0.81 | 0.94 | 0.88 | 103 ms | 30.7 GB |
| bge-base + query prefix | 0.81 | **1.00** | **0.90** | 169 ms | 30.7 GB |
 
**recall@1 by question type** (all models): exact codes **1.0**, numbers **1.0**, paraphrases **0.8**, conditions **0.5**.
 
All three models failed the same condition questions, so the fix is retrieval technique, not a bigger model. bge confused **overdraft** (item paid) with **NSF** (item returned) on "bounced check", a domain-vocabulary gap that public leaderboards don't measure. **MiniLM chosen:** same quality at 5.8× lower query latency and half the storage.
 
### Design decisions

- **Deterministic chunk IDs** (`doc_id:chunk_index`) make upserts idempotent, like `MERGE` on a key.

- **Content hashes in a manifest:** only new or changed chunks are re-embedded; removed chunks are deleted, so stale facts are never served.

- **Validation before load:** vector shape, NaN, normalisation, and token count against the model's limit.

- **Blue/green model upgrades:** shared chunking and hashing, a separate collection per model; never mix vectors from different models.

- **float32 Parquet** storage: half the size of float64, and loadable into a warehouse vector column.
 
---
 
## Roadmap
 
| Week | Focus | Status |
|---|---|---|
| 1 | Embeddings, chunking, incremental embedding pipeline, model comparison | Done |
| 2 | Vector database, metadata filtering, tenant isolation, hybrid BM25 + vector search | Done |
| 3 | Document parsing (PDFs, tables), structure-aware chunking, grounded RAG with citations | Done |
| 4 | Reranking and query rewriting, measured against the Week 1–2 baselines | Done |
| 5 | Embedding freshness with orchestration (Dagster), model migration | Done |
| 6 | Vector search and AI functions in Snowflake | Done |
| 7 | PII masking and access-controlled retrieval | Done |
| 8 | RAG evaluation (faithfulness, context recall) and regression testing | Done |
| 9	| ANN internals (HNSW vs IVF vs IVF-PQ, quantization); prompting vs RAG vs fine-tuning	| Done |
| 10 | Tool calling + SQL agent (sqlglot)	| Done |
| 11–14	| Capstone: SEC EDGAR financial document intelligence platform (separate repo, link added when created)	| Next |
 
## Run it

Open any notebook in Google Colab (CPU runtime is fine) and choose **Runtime → Run all**.
 
## License

MIT. See [LICENSE](LICENSE).
 
