# Evaluation: keywords, hybrid search and reranking

What the [README](../README.md) summarises, in full: the question sets, every table and what each run taught.

## Evaluation

`evals/sample_questions.jsonl` holds 16 labelled questions over the sample corpus: 12 direct, 2
paraphrased, and 2 *security* questions that ask about the restricted document, which must never
come back. `evidence-mcp eval` reports hit@1, hit@k, mean reciprocal rank and leaks; CI fails on
any leak or if hit@3 drops below 0.8.

Current baseline (ceiling `internal`, k = 3):

| hit@1 | hit@3 | MRR | leaks |
|---|---|---|---|
| 0.93 | 0.93 | 0.93 | 0 |

The one miss is instructive. *"Can employees rely on a chatbot to pick which job applicants to
hire?"* shares no words with the policy, which says *"Staff must not use AI tools to make
decisions about individuals, such as recruitment"*. Keyword retrieval cannot bridge that
vocabulary gap.

`evals/paraphrase_questions.jsonl` makes the gap measurable: 40 questions worded the way people
ask rather than the way policies are written, about ten per document, plus three security
questions. Keyword search finds the right document in the top 3 for **0.68** of them (hit@1
0.53, MRR 0.62, no leaks). The first 14 (13 scored, one leak check) are frozen in
`evals/paraphrase_questions_v1.jsonl`; the other 29 were added in October 2026 and turned out
easier for keywords (hit@3 0.74 against 0.54).

## Hybrid search

Hybrid search adds meaning to keywords. At ingest, every chunk also gets an embedding vector; at
query time, the keyword ranking and the similarity ranking are merged by **reciprocal rank
fusion** (each chunk scores the sum of 1 / (60 + rank) over both lists). Any OpenAI-compatible
embeddings endpoint works: a **local model through Ollama** (nothing leaves the machine), an
internal **LLM gateway** (which applies the data policy and records the cost) or **Azure
OpenAI**.

```bash
ollama pull nomic-embed-text
export EVIDENCE_MCP_EMBEDDINGS_URL=http://localhost:11434/v1
export EVIDENCE_MCP_MAX_CLASSIFICATION=internal
evidence-mcp ingest --corpus sample_corpus --embeddings --embeddings-cache evals/embeddings.json
evidence-mcp eval --questions evals/paraphrase_questions.jsonl --mode compare \
  --embeddings-cache evals/embeddings.json
```

The comparison prints hit@1, hit@3, MRR and leaks for both modes. The cache file records every
vector, so the same comparison replays offline (`--offline`) in CI once it is committed.

### Results (live run, October 2026)

`nomic-embed-text` through Ollama on a laptop, ceiling `internal`, k = 3. CI replays these
vectors on every push.

| Question set | Mode | hit@1 | hit@3 | MRR | Leaks |
|---|---|---|---|---|---|
| Direct questions (16) | keywords | 0.93 | 0.93 | 0.93 | 0 |
| | **hybrid** | **1.00** | **1.00** | **1.00** | 0 |
| Paraphrases, first 14 | keywords | 0.46 | 0.54 | 0.52 | 0 |
| | **hybrid** | **0.69** | **0.77** | **0.77** | 0 |
| Paraphrases, all 43 | keywords | 0.53 | 0.68 | 0.62 | 0 |
| | **hybrid** | **0.70** | **0.90** | **0.80** | 0 |

Hybrid search closes the gap on the direct questions (it now finds *"Can employees rely on a
chatbot to pick which job applicants to hire?"*) and lifts the paraphrases from about half to
three quarters, with no leak in either mode. On all 40 paraphrases, four still miss the top 3,
for example *"Which committee signs off on AI projects that affect people?"*, where the answer
says "Digital Governance Board". That is the case for a reranker (0.4, below).

Rules that keep it safe:

- **Documents above the ceiling are never sent for embedding**, and the ceiling filters the
  meaning side of search exactly like the keyword side.
- **One model per index.** The index records the model that made its vectors. If the service
  answers with another model, or is down, search uses keywords only and says so in its result
  (`search_mode`), rather than mixing incomparable vectors or failing.
- Each result says whether it was found by keywords, by meaning, or both (`matched_by`).

In [governed-ai-platform](https://github.com/flam7791/governed-ai-platform), the server runs as
an internal container, re-indexes at start with a local embedding model through the LLM gateway
(whose `local_only` policy guarantees document text never leaves), and serves the agents over
MCP.

## Reranking

Hybrid search finds words and meaning; it does not read a passage as an answer. The optional
reranker does: one call to a chat model per search grades each of the top 20 passages from 0
(unrelated) to 3 (answers the question), and the passages are re-sorted by grade, ties kept in
search order.

It is a bounded judgment, not generation ([pattern P7](https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md)):

- **A closed answer set.** The reply must give every passage a grade from 0 to 3. A missing,
  extra or out-of-range grade is no decision: search keeps its own order and says so in
  `search_mode`. Grades reorder what search found; they cannot add a passage.
- **The ceiling first.** The reranking model sees only passages the caller may see, and none
  above `EVIDENCE_MCP_RERANK_MAX_CLASSIFICATION` when that is set; those keep their positions.
- **Passages are data.** Only a list of grades is read back, so an instruction planted in a
  passage can at most change its own grade.
- **Off by default.** It adds a model call to every search. Use a local model, or the gateway
  with a `local_only` team, when the documents are internal.

```bash
ollama pull qwen2.5:7b
export EVIDENCE_MCP_RERANK_URL=http://localhost:11434/v1
export EVIDENCE_MCP_RERANK_TIMEOUT=900          # a laptop CPU; a GPU server needs far less
export EVIDENCE_MCP_EMBEDDINGS_URL=http://localhost:11434/v1
export EVIDENCE_MCP_MAX_CLASSIFICATION=internal
CACHE="--embeddings-cache evals/embeddings.json"
evidence-mcp ingest --corpus sample_corpus --out build/hybrid.json --embeddings $CACHE --offline
# Record the grades once with the live model, then replay them offline (CI does)
evidence-mcp eval --questions evals/paraphrase_questions.jsonl --index build/hybrid.json \
  --mode compare --min-hit 0 $CACHE --rerank --rerank-cache evals/rerank-qwen2.5-7b.json
evidence-mcp eval --questions evals/paraphrase_questions.jsonl --index build/hybrid.json \
  --mode compare --min-hit 0 $CACHE --rerank --rerank-cache evals/rerank-qwen2.5-7b.json --offline
```

The table gains `keywords + rerank` and `hybrid + rerank` rows. If the reranking service does
not answer for a question (a timeout, an outage), the run says INCOMPLETE and exits with an
error: nothing is recorded for that question, so running the command again asks again. An
invalid answer from the model, by contrast, is recorded and counted: it is part of what is
measured.

### Results (live runs, October 2026)

Qwen 2.5 7B (8k context) through Ollama on a laptop CPU (Intel Core i7-13620H, 16 GB, integrated
graphics), grading the top 20 passages of each search, on the 43 paraphrase questions (40 scored,
three leak checks). The first 14 were graded in one run and the other 29 in a second; both are in
`evals/rerank-qwen2.5-7b-ctx8k.json`, which CI replays.

| Mode | hit@1 | hit@3 | MRR | Leaks | Searches with no decision |
|---|---|---|---|---|---|
| keywords | 0.53 | 0.68 | 0.62 | 0 | |
| keywords + rerank | 0.70 | 0.80 | 0.75 | 0 | 5 of 36 |
| hybrid | 0.70 | 0.90 | 0.80 | 0 | |
| **hybrid + rerank** | **0.78** | **0.95** | **0.86** | 0 | **29 of 43** |

The same runs on the first 13 scored questions and on the 27 added later (hit@1 / hit@3):

| Mode | First 13 | Added 27 |
|---|---|---|
| keywords | 0.46 / 0.54 | 0.56 / 0.74 |
| keywords + rerank | 0.62 / 0.69 | 0.74 / 0.85 |
| hybrid | 0.69 / 0.77 | 0.70 / 0.96 |
| hybrid + rerank | 0.85 / 0.85 | 0.74 / 1.00 |

- **Reranking still helps, on three times the questions.** Hybrid search goes from 28 to 31 of
  40 right at rank 1 and from 36 to 38 in the top 3; keyword search from 21 to 28 at rank 1. No
  leak in any mode. The gain is smaller than the first run suggested (hit@1 +0.08, not +0.16),
  which is what a set of 13 could not tell.
- **Most hybrid searches got no decision, and list length is why.** Qwen graded 1 passage of
  20 on most hybrid searches: across both runs, 15 of 44 replies for 20 passages were complete,
  against 30 of 35 for shorter lists (most keyword searches return fewer than 20). Each incomplete
  reply was no decision, as designed, so search kept its own order: the gains above come from
  the 14 hybrid searches that were graded, and the closed set kept the other 29 from doing harm.
  A next run grades the top 10 (`EVIDENCE_MCP_RERANK_DEPTH=10`), measured the same way.
- **It cannot find what search did not return.** Four keyword questions return no passage at
  all, so there is nothing to grade; only hybrid search reaches them. Reranking is a layer on top
  of hybrid search, not a replacement for it.
- **Two questions miss with hybrid search, reranked or not:** *"Which committee signs off on AI
  projects that affect people?"* and *"How long do we keep the paperwork for suppliers once a
  deal is over?"*. Reranked keyword search does find the first.
- **The added questions are easier,** for keywords and for hybrid search alike (hybrid hit@3
  0.96 against 0.77). They were written before any search ran on them, not chosen to be hard,
  so the larger set leaves less room for a reranker to show a gain at rank 3.
- **Too slow on a CPU for interactive use.** About a minute per graded search (the second run
  took about 65 minutes for 55 calls). On a laptop that suits batch evaluation, not a person waiting
  for an answer; a GPU server or a hosted model behind the gateway is the deployment option,
  measured the same way. Set `EVIDENCE_MCP_RERANK_TIMEOUT` to what the hardware needs (the first
  attempt, at a fixed 60 seconds, timed out on every question).

### The `list` answer format did worse (live run, October 2026)

Same model and hardware, on the first 14 questions only, with `EVIDENCE_MCP_RERANK_FORMAT=list`
(one number per passage, in order), compared with the `objects` format on the same 14.
`evals/rerank-qwen2.5-7b-ctx8k-list.json` holds the grades; CI replays them on
`evals/paraphrase_questions_v1.jsonl`. The list format was not run on the larger set.

| Mode | Format | hit@1 | hit@3 | MRR | Searches with no decision | Run time |
|---|---|---|---|---|---|---|
| keywords + rerank | objects | 0.62 | 0.69 | 0.65 | 0 | 25 min (both rows) |
| keywords + rerank | list | 0.54 | 0.54 | 0.56 | 3 | 54 min (both rows) |
| hybrid + rerank | objects | **0.85** | **0.85** | **0.87** | 6 of 14 | |
| hybrid + rerank | list | 0.77 | 0.85 | 0.83 | 7 of 14 | |

- **Worse on every measure but one,** and twice as slow. The `objects` format stays the default.
- **The failures changed shape, and the prompt explains it.** In 8 of the 10 failed replies Qwen
  returned exactly three grades, whatever the number of passages. The prompt's example was a
  list for three passages; a small model copied its length. One reply graded 19 of 20, one used
  a grade of 5. Each was no decision, as designed: the closed set held on both formats.
- **What this teaches beyond the reranker:** for a small model, an example in the prompt is
  part of the specification, length included. A next attempt would show no list at all, or one
  as long as the real one, and be measured the same way.
