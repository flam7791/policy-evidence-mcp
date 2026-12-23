# System card: policy-evidence-mcp

| | |
|---|---|
| Pattern | P1 governed retrieval and P2 read-only MCP tool server ([ai-engineering-framework](https://github.com/flam7791/ai-engineering-framework)) |
| Models | None for keyword search; an embedding model for hybrid search (local `nomic-embed-text` through Ollama by default, or any OpenAI-compatible endpoint); optionally a chat model that grades the top passages (reranking, off by default) |
| Classification ceiling | Set per server (`EVIDENCE_MCP_MAX_CLASSIFICATION`) |

## Intended use

Give AI assistants and agents cited, read-only access to official statistics (any SDMX 2.1 API)
and to an organisation's policy documents, so their answers can point to a source.

## Out of scope

Writing, sending or deleting anything; per-user permissions (one ceiling per server instance);
interpreting statistics (the server returns data with provenance, the client interprets).

## Data

Statistics come from the configured public API with their query URL. Documents are indexed
locally; documents above the ceiling are skipped at ingestion and filtered again at query time.
The index records the number of excluded documents, not their names. With local embeddings, no
document text leaves the machine. With reranking on, the top passages of each search, and the
question, are sent to the reranking model; it sees only passages the caller may see, and none
above `EVIDENCE_MCP_RERANK_MAX_CLASSIFICATION` when that is set.

## How it can fail

- A relevant passage is missed (keyword search is weak on paraphrases; hybrid search narrows the
  gap but does not close it, see [docs/evaluation.md](docs/evaluation.md)).
- The reranking model grades a passage wrongly and pushes the answer below the top results; the
  grades only reorder what search found, and the evaluation with and without `--rerank` measures
  the net effect. A reply that is not a valid grade for every passage keeps the search order.
- Indirect prompt injection in a document reaches the client as data; results are marked as data,
  a mitigation and not a guarantee. The client must still treat them as untrusted.
- Served on a network without authentication, anyone who can reach it can search up to its ceiling. The
  server refuses to start that way unless `--allow-unauthenticated` is given.

## Evaluation

Retrieval quality gate in CI (hit@3 at or above 0.8) and a leak count that must be zero, for
keyword and hybrid modes, on direct and paraphrased questions. Results and their limits are in
[docs/evaluation.md](docs/evaluation.md).

## Human oversight

The server answers tool calls; the people reading the assistant's answer see the citations and
the query URLs and can check them.
