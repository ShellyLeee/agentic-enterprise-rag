# Agentic RAG for Enterprise Document QA

An evidence-seeking agent for answering questions over long enterprise PDFs, including financial reports and filings. When the first search misses an entity, a metric, or a second page of evidence, the agent rewrites the query and searches again. It answers when the evidence supports the requested claim and abstains when the available documents are insufficient.

On a 100-question enterprise PDF benchmark, iterative RAG improved **exact match from 6% to 26%** and **F1 from 0.274 to 0.377** over single-pass RAG.

## See the agent in action

| Question | Observed behavior |
| --- | --- |
| How many vacation days do new employees accrue? | Answers **15 days per calendar year**, prorated from the start date, and cites the relevant policy chunk. [Answer trace](results/agent_trace_answer.json) |
| What is the company's policy on pet insurance? | Abstains because the policy handbook provides insufficient support. The trace records the retrieved scores and refusal reason. [Abstention trace](results/agent_trace_ood.json) |

These saved traces use the sample handbook and can be inspected without running a model. The answer trace uses the extractive mock backend. In the enterprise PDF benchmark, a multi-hop case required linking a 2022 acquisition with adjusted EPS and ROE. The first retrieval pass missed part of the evidence, so the agent issued follow-up queries and combined the results before answering.

## Architecture

![Iterative evidence-seeking RAG workflow](imgs/workflow_eng.png)

| Stage | Implementation |
| --- | --- |
| Ingest and index | [Docling PDF parsing](src/ingest/docling_parser.py) preserves page metadata for chunk provenance. BGE embeddings support similarity search over a persisted [FAISS index](src/indexing/faiss_index.py). |
| Plan and rank | The [planner](src/agent/planner.py) classifies the question and outlines a tool sequence. The [reranker](src/retrieval/reranker.py) scores candidate passages with a BGE cross-encoder and supports a lexical fallback. |
| Assess and retrieve again | The [executor](src/agent/executor.py) applies an evidence policy, checks for [missing evidence](src/agent/evidence_gap.py), rewrites targeted queries, and merges newly retrieved chunks within a bounded retry budget. |
| Answer or abstain | The agent returns a grounded answer with chunk citations or records why it abstained. [Trace logging](src/agent/trace_logger.py) captures tool calls, evidence, and the final decision. The benchmark uses a dedicated [iterative runner](src/eval/benchmark_agentic_runner.py) and a Qwen3-8B endpoint via vLLM. |

## Evaluation

### Enterprise PDFs

The [100-question dataset](data/eval/rag_challenge_test_set.jsonl) covers factual, numerical, multi-hop, boolean, and out-of-distribution (OOD) questions. The [benchmark review](data/eval/rag_challenge_test_set_review.md) documents the dataset. Cases include entity aliases, evidence spread across pages, and plausible distractors for unsupported questions.

| setting | n | EM | F1 | numeric_match | boolean_acc | retrieval_hit_rate | evidence_recall@5 | MRR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| no_rag | 100 | 0.000 | 0.074 | 0.020 | 0.000 | 0.000 | 0.000 | 0.000 |
| basic_rag | 100 | 0.060 | 0.274 | 0.180 | 0.000 | 0.800 | 0.800 | 0.788 |
| reranker_rag | 100 | 0.050 | 0.307 | 0.240 | 0.000 | 0.800 | 0.800 | 0.775 |
| iterative_agentic_rag | 100 | 0.260 | 0.377 | 0.170 | 0.000 | 0.800 | 0.800 | 0.788 |

| setting | abstention_rate | refusal_accuracy | avg_retry_count | rewrite_rate | evidence_gap_rate | final_evidence_count_avg | avg_latency_sec |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| no_rag | 0.800 | 0.550 | 0.000 | 0.000 | 0.000 | 0.000 | 0.194 |
| basic_rag | 0.510 | 0.900 | 0.000 | 0.000 | 0.000 | 0.000 | 0.689 |
| reranker_rag | 0.450 | 0.850 | 0.000 | 0.000 | 0.000 | 0.000 | 0.670 |
| iterative_agentic_rag | 0.520 | 1.000 | 0.800 | 0.600 | 0.600 | 5.000 | 0.664 |

At the reported cutoff, basic and iterative RAG both reached 0.800 evidence recall. The iterative run improved overall answer quality and refused all examples scored for refusal, while numeric match fell from 0.180 to 0.170. Refusal accuracy is computed only on OOD examples or examples with a gold abstention.

### HotpotQA and FinanceBench

These runs use question-associated context from HotpotQA and dataset-provided evidence from FinanceBench as the retrieval corpus. On these 50-example runs, basic RAG scored higher on F1 for both datasets. On FinanceBench, iterative RAG abstained more often (42% versus 14% with basic RAG). These results show where stricter evidence checks can reduce answer coverage even when relevant passages are available.

<details>
<summary>Full public benchmark results</summary>

| dataset | setting | n | EM | F1 | numeric_match | boolean_acc | retrieval_hit_rate | evidence_recall@5 | MRR |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| financebench | no_rag | 50 | 0.000 | 0.061 | 0.100 | 0.000 | 0.000 | 0.000 | 0.000 |
| financebench | basic_rag | 50 | 0.000 | 0.207 | 0.440 | 0.300 | 1.000 | 1.000 | 1.000 |
| financebench | reranker_rag | 50 | 0.000 | 0.208 | 0.440 | 0.300 | 1.000 | 1.000 | 1.000 |
| financebench | iterative_agentic_rag | 50 | 0.000 | 0.119 | 0.260 | 0.000 | 1.000 | 1.000 | 1.000 |
| hotpotqa | no_rag | 50 | 0.180 | 0.232 | 0.080 | 0.778 | 0.000 | 0.000 | 0.000 |
| hotpotqa | basic_rag | 50 | 0.500 | 0.559 | 0.140 | 0.889 | 1.000 | 0.848 | 0.886 |
| hotpotqa | reranker_rag | 50 | 0.480 | 0.565 | 0.140 | 0.889 | 1.000 | 0.809 | 0.857 |
| hotpotqa | iterative_agentic_rag | 50 | 0.480 | 0.539 | 0.140 | 0.778 | 1.000 | 0.848 | 0.886 |

| dataset | setting | abstention_rate | avg_retry_count | rewrite_rate | evidence_gap_rate | final_evidence_count_avg | avg_latency_sec |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| financebench | no_rag | 0.700 | 0.000 | 0.000 | 0.000 | 0.000 | 0.420 |
| financebench | basic_rag | 0.140 | 0.000 | 0.000 | 0.000 | 0.000 | 0.786 |
| financebench | reranker_rag | 0.160 | 0.000 | 0.000 | 0.000 | 0.000 | 0.752 |
| financebench | iterative_agentic_rag | 0.420 | 0.840 | 0.420 | 0.420 | 1.240 | 0.368 |
| hotpotqa | no_rag | 0.360 | 0.000 | 0.000 | 0.000 | 0.000 | 0.133 |
| hotpotqa | basic_rag | 0.220 | 0.000 | 0.000 | 0.000 | 0.000 | 0.194 |
| hotpotqa | reranker_rag | 0.160 | 0.000 | 0.000 | 0.000 | 0.000 | 0.192 |
| hotpotqa | iterative_agentic_rag | 0.240 | 0.420 | 0.340 | 0.340 | 4.940 | 0.194 |

</details>

## Run the benchmark

Install dependencies with Python 3.11+. Rebuild the index from the checked-in PDFs. The checked-in enterprise index lacks the chunk manifest required by the retriever. Indexing may download Docling and BGE model weights on the first run.

```bash
python -m pip install -r requirements.txt docling

python scripts/parse_docs.py \
  --input_dir data/raw_docs/rag_challenge_test_set \
  --output outputs/enterprise_chunks.jsonl
python scripts/build_index.py \
  --chunks outputs/enterprise_chunks.jsonl \
  --index_dir data/processed/rag_challenge_test_index
```

Start a Qwen3-8B OpenAI-compatible vLLM endpoint. [The provided launcher](scripts/serve_qwen3_8b_vllm.sh) uses a local model path. Update that path for your environment and match the server settings in [the YAML config](configs/default.yaml). The default endpoint is `http://localhost:8000/v1` with the model name `qwen3-8b`.

```bash
for setting in no_rag basic_rag reranker_rag iterative_agentic_rag; do
  python scripts/run_eval.py --dataset rag_challenge_test_set \
    --setting "$setting" --max_examples 100 \
    --output_dir outputs/enterprise_eval
done

python scripts/summarize_results.py --input_dir outputs/enterprise_eval
```

Use `--mock` to exercise the workflow without a running LLM endpoint after building the retrieval index. [The subset runner](scripts/run_subset_eval.py) supports `multi_hop`, `ood`, and `requires_rewrite`. The same evaluation CLI accepts `hotpotqa` and `financebench` as dataset names.

## Related work sample

[Qwen3 Post-Training and QA Reliability](https://github.com/ShellyLeee/llm-finetune-rag) covers parameter-efficient adaptation and token-confidence evaluation for open-domain QA.
