# Eval Notes

The retrieval gate uses a bundled 100-row T2-RAGBench financial-document subset in `examples/t2ragbench_subset.jsonl`.
The subset is a deterministic sample of the 23,088-row Hugging Face dataset with seed `20260514`.
Regenerate it with `make download-t2ragbench-subset`.

The gate follows the RAGAS artifact-evaluation shape without importing RAGAS or DeepEval, because they pull in LangChain, which this project avoids:

- `recall_at_8 >= 0.80`
- `faithfulness >= 0.85`
- `citation_valid >= 0.95`
- `hybrid_lift_over_bm25 >= 0.15`
- `hybrid_lift_over_bm25_at_8 >= 0`

`hybrid_lift_over_bm25` is the relative lift of hybrid recall@8 over BM25-only recall@1. `hybrid_lift_over_bm25_at_8` is reported separately to keep the BM25@8 comparison visible.

BGE-M3 is a prototype-stage embedding option. Making it the production default first needs MLEB verification.

## Performance gate

Run `bash scripts/performance.sh`. It compares 100 retrieval
rounds with `origin/main` using that revision's locked dependencies and rejects a mean
slowdown above 10%. It then runs ten concurrent users for sixty seconds, requires
successful cited chat responses, and checks retrieval P95 below 500 ms and chat P95
below 2 seconds. Reports are saved under `coverage/performance/`.

These checks use the memory store, hash embeddings, lexical reranker, and fake LLM.
They measure the default local pipeline; production model latency and quality need
separate measurements with the selected model weights and deployment hardware.

## Choice of benchmarks

Keep local gates deterministic and small.

- T2-RAGBench is the bundled retrieval gate because it tests RAG over real financial
  text-and-table contexts, not oracle-context QA only.
  Source: https://arxiv.org/abs/2506.12071
- RAGTruth is the best fit for hallucination-detector calibration because it labels
  retrieved-context hallucinations at response and word level across QA, summarization, and
  data-to-text tasks.
  Source: https://aclanthology.org/2024.acl-long.585
- GaRAGe is the best fit for grounding and deflection evaluation because it includes human
  grounding annotations over mixed relevant and irrelevant passages, including cases where the
  right behavior is to decline.
  Source: https://arxiv.org/abs/2506.07671
- Keep verifier unit tests domain-generic: examples must span unrelated domains, not one local
  PDF or one product demo file.
- Add an offline GaRAGe/RAGTruth adapter only when we can pin a small, licensed fixture in
  `examples/` or download a deterministic subset in CI without secrets.
