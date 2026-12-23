# policy-evidence-mcp

[![CI](https://github.com/flam7791/policy-evidence-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/flam7791/policy-evidence-mcp/actions/workflows/ci.yml) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE) ![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

**Gives AI assistants official statistics and policy documents, with the source every time.**

**The problem.** An assistant without sources guesses. An assistant connected to everything shows documents people are not cleared to see.

![Search by keywords and meaning finds the right passage in the top three 90% of the time, with no leaks](docs/img/result.png)

**The result.** One server offers both kinds of evidence through the open MCP standard. Documents above the allowed classification are never indexed. On 43 reworded questions the right passage was in the top three 90% of the time, and nothing restricted appeared.

The server does retrieval and citation. The client model (Claude, Copilot, ChatGPT or any
MCP-capable assistant) does the reasoning and writing. No language model runs inside the server;
hybrid search only calls an embedding model, which can be local.

> Unofficial project. Not affiliated with or endorsed by the OECD or any other data provider. The document collection is fictional.

> **Part of a portfolio.** Implements patterns [P1][aief-p1] and [P2][aief-p2] (with [P7][aief-p7]
> for reranking) of the [AI engineering framework][aief], at its *Build* stage. [All
> repositories][aief-all].

[aief]: https://github.com/flam7791/ai-engineering-framework
[aief-all]: https://github.com/flam7791
[aief-p1]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p1-governed-retrieval-rag-with-a-sensitivity-ceiling
[aief-p2]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p2-read-only-mcp-tool-server
[aief-p7]: https://github.com/flam7791/ai-engineering-framework/blob/main/docs/patterns.md#p7-bounded-judgment-a-typed-decision-from-a-closed-answer-set

## Architecture

```mermaid
flowchart LR
    A["AI assistant<br/>(MCP client)"] -- "MCP over stdio or HTTP" --> V
    subgraph S [policy-evidence-mcp]
      V["Input validation"] --> T["Tools"]
      T --> H["HTTP layer<br/>host allowlist, cache,<br/>rate limit, size cap"]
      T --> R["Retriever: BM25, or hybrid<br/>with embeddings (rank fusion)<br/>sensitivity ceiling"]
    end
    H -- "HTTPS, read-only" --> API[("SDMX API<br/>e.g. OECD")]
    R --> I[("index.json<br/>chunks + citations")]
    C[("Corpus folder<br/>public / internal / restricted")] -- "evidence-mcp ingest<br/>(ceiling applied)" --> I
    R -. "query vectors (optional)" .-> E[("Embedding service<br/>Ollama, LLM gateway,<br/>Azure OpenAI")]
```

## Tools

| Tool | What it does | Output bounded by |
|---|---|---|
| `search_datasets` | Keyword search over the API's dataset catalogue | `limit` (max 50) |
| `describe_dataset` | Dimensions in key order, code lists, how to write a series key | `max_codes` per dimension |
| `find_codes` | Look up codes in one dimension ("germany" → `DEU`) | `limit` |
| `get_data` | Observations as a compact table, with source URL and citation | `max_rows` (max 1,000) and a 25 MB response cap |
| `search_documents` | Top passages for a question, each with a citation | `top_k` (max 10) × 1,200 characters |
| `list_documents` | Documents the server is cleared to show | clearance level |

Plus one prompt, `evidence_brief`, that tells the assistant how to answer from cited evidence.
All tools are declared read-only to clients (`readOnlyHint`).

A typical exchange: *"How does R&D spending as a share of GDP compare between France and
Germany, and are staff allowed to use restricted budget data with a chatbot?"* The assistant calls
`search_datasets` → `describe_dataset` → `get_data` for the figures and `search_documents` for the
rule, then answers with a source URL for each figure and a citation for each quotation.

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1      macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"

pytest                                                   # 93 offline tests, about 2 seconds

# The default ceiling is "public"; allow the sample's internal documents too.
export EVIDENCE_MCP_MAX_CLASSIFICATION=internal   # PowerShell: $env:EVIDENCE_MCP_MAX_CLASSIFICATION="internal"
evidence-mcp ingest --corpus sample_corpus
evidence-mcp search "who approves a high-risk AI use case"
evidence-mcp eval --questions evals/sample_questions.jsonl
python scripts/smoke_live.py                             # 3 live requests to the OECD API
```

To index your own documents, put `.md`, `.txt` or `.pdf` files in a folder (sub-folders named
`public`, `internal` or `restricted` set the classification) and run
`evidence-mcp ingest --corpus <folder>`. The `corpus/` and `index/` folders are git-ignored.

### Connect an assistant

Claude Desktop (`claude_desktop_config.json`), Windows example:

```json
{
  "mcpServers": {
    "policy-evidence": {
      "command": "C:\\path\\to\\policy-evidence-mcp\\.venv\\Scripts\\evidence-mcp.exe",
      "args": ["serve"],
      "env": {
        "EVIDENCE_MCP_INDEX_PATH": "C:\\path\\to\\policy-evidence-mcp\\index\\index.json",
        "EVIDENCE_MCP_MAX_CLASSIFICATION": "internal"
      }
    }
  }
}
```

To inspect the tools interactively: `npx @modelcontextprotocol/inspector evidence-mcp serve`.

A skill tells the assistant how to use the tools well: the three statistics calls in order,
narrow keys, a citation on every figure and passage, and passages treated as data. Copy
[`skills/policy-evidence`](skills/policy-evidence/SKILL.md) into your assistant's skills folder
(for Claude Code, `~/.claude/skills/`).

Over HTTP (for clients that connect by URL):

```bash
evidence-mcp serve --transport streamable-http --port 8000     # http://127.0.0.1:8000/mcp
docker build -t policy-evidence-mcp . && docker run --rm -p 127.0.0.1:8000:8000 policy-evidence-mcp
```

## Configuration

All settings are environment variables with safe defaults.

| Variable | Default | Purpose |
|---|---|---|
| `EVIDENCE_MCP_SDMX_BASE_URL` | `https://sdmx.oecd.org/public/rest` | Any SDMX 2.1 REST endpoint (HTTPS only) |
| `EVIDENCE_MCP_INDEX_PATH` | `index/index.json` | Document index to serve |
| `EVIDENCE_MCP_MAX_CLASSIFICATION` | `public` | Highest level indexed and returned: `public`, `internal`, `restricted` |
| `EVIDENCE_MCP_CACHE_DIR` | `~/.cache/evidence-mcp` | HTTP cache and rate-limit state |
| `EVIDENCE_MCP_RATE_LIMIT_PER_HOUR` | `50` | Upstream requests per hour (the OECD allows about 60) |
| `EVIDENCE_MCP_HTTP_TIMEOUT` | `30` | Seconds per upstream request |
| `EVIDENCE_MCP_EMBEDDINGS_URL` | none | OpenAI-compatible embeddings endpoint; unset = keywords only |
| `EVIDENCE_MCP_EMBEDDINGS_MODEL` | `nomic-embed-text` | Embedding model (`auto` through a gateway) |
| `EVIDENCE_MCP_EMBEDDINGS_API_KEY` | none | Key for that endpoint, if it needs one |
| `EVIDENCE_MCP_RERANK_URL` | none | OpenAI-compatible chat endpoint that grades the top passages; unset = no reranking |
| `EVIDENCE_MCP_RERANK_MODEL` | `qwen2.5:7b` | Reranking model (`auto` through a gateway) |
| `EVIDENCE_MCP_RERANK_API_KEY` | none | Key for that endpoint, if it needs one |
| `EVIDENCE_MCP_RERANK_DEPTH` | `20` | Passages graded per search (2 to 50) |
| `EVIDENCE_MCP_RERANK_FORMAT` | `objects` | How the model answers: `objects` (passage number and grade for each) or `list` (one grade per passage, in order, shorter for small models) |
| `EVIDENCE_MCP_RERANK_TIMEOUT` | `60` | Seconds per grading call; after that, search keeps its own order. A 7B model on a laptop CPU needs several minutes for 20 passages |
| `EVIDENCE_MCP_RERANK_MAX_CLASSIFICATION` | the caller's ceiling | Highest level whose passages the reranking model may see |
| `EVIDENCE_MCP_TOKENS_FILE` | `tokens.json` | Hashed tokens for `--auth tokens` |
| `EVIDENCE_MCP_ENTRA_TENANT_ID` / `_AUDIENCE` | none | Entra ID tenant and the API's Application ID URI, for `--auth entra` |
| `EVIDENCE_MCP_ENTRA_SCOPE` | `Evidence.Read` | Delegated scope a token must carry |
| `EVIDENCE_MCP_ENTRA_ROLES` | `Evidence.Public=public,...` | App role to clearance mapping |

## Security model

Tool arguments come from a language model, and document text may contain anything, so both are
treated as untrusted.

- **Read-only by construction.** No tool writes, sends or deletes. The only network destination
  is the configured API base URL; the model cannot supply a URL (no SSRF).
- **Strict input validation.** Every identifier, key and period is matched against a narrow
  pattern before it reaches a URL, which rules out path and query injection.
- **Sensitivity ceiling, applied twice.** Documents above the ceiling are skipped at ingestion,
  and results are filtered again at query time in case an index was built with a higher
  clearance than the server runs with. The index records only the *number* of excluded
  documents, not their file names. Unknown labels are treated as most sensitive.
- **Untrusted content marked as such.** Control and zero-width characters are stripped at
  ingestion, and every search result tells the client that passages are data, not instructions
  (a mitigation for indirect prompt injection, not a guarantee).
- **Bounded responses and resource use.** Row, code, passage and byte caps; timeouts; brief
  retries with backoff; a persisted hourly rate limit so restarts cannot exceed the provider's
  quota.
- **Transport.** stdio for local use (logs go to stderr so they never corrupt the protocol
  stream). The HTTP transport binds to 127.0.0.1 by default and rejects requests whose `Host`
  header is not allowed (DNS-rebinding protection).
- **Authenticated callers, each with their own clearance (0.3).** Over HTTP the server requires
  a bearer token (its own hashed tokens, or Entra ID access tokens) and refuses to start on a
  network address without one unless told the network itself is the boundary. Each caller sees
  documents up to the lower of the server's ceiling and their own clearance. See
  [Access and integrations](#access-and-integrations).

## Access and integrations

- **Who sees what.** Over HTTP every request needs a token, and each caller sees documents up to the
  lower of the server's ceiling and their own clearance, from tokens the server issues or from
  **Microsoft Entra ID** app roles.
- **SharePoint.** A library is copied through Microsoft Graph and classified by its **Purview
  sensitivity label**; an unlabelled file counts as restricted.
- **Microsoft 365 Copilot.** A Copilot Studio connector passes on the signed-in user's own identity.
  It is configuration for a tenant, not a tested deployment.
- **Tracing.** Each tool call joins the caller's OpenTelemetry trace, without the query or the
  passages.

Set-up and commands: [docs/access-and-integrations.md](docs/access-and-integrations.md).

## Cost and sustainability

- **Server side:** no model calls, so no token cost; statistics are cached (catalogue 24 h,
  structures 7 days, data 1 h), which also keeps load on the public API low.
- **Client side:** tokens are driven by what tools return, so outputs are compact. `get_data`
  lifts columns that are identical on every row into `constant_columns` (typically halving the
  table), and every tool has a size cap with a hint on how to narrow the query.

## Evaluation

Forty questions worded the way people ask, not the way policies are written, plus three that ask for
a restricted document that must never come back. CI replays the recorded runs on every push.

| Search | Right document first | In the top 3 | Leaks |
|---|---|---|---|
| keywords | 0.53 | 0.68 | 0 |
| hybrid (keywords and meaning) | 0.70 | 0.90 | 0 |
| **hybrid, reranked by a local model** | **0.78** | **0.95** | 0 |

- **Hybrid search is the step that matters**: it finds the policy when the question shares no words
  with it.
- **Reranking helps, but not cheaply.** It takes about a minute per search on a laptop, and the
  small model returned a usable answer for only 14 of 43 hybrid searches. When it does not, search
  keeps its own order and says so.
- **Nothing above the caller's ceiling came back, in any mode.**

Method, commands and full tables: [docs/evaluation.md](docs/evaluation.md).

## Limitations and roadmap

- [x] **Hybrid retrieval**: embeddings alongside BM25 with rank fusion, compared on the same
      evaluation (0.2)
- [x] **Reranking**: a model-based reranker over the fused top 20, graded from a closed set,
      off by default (0.4). On 40 paraphrases: hit@1 0.70 to 0.78 and hit@3 0.90 to 0.95 on
      hybrid search, about a minute per search on a laptop CPU, with most 20-passage searches
      getting no decision. A list-of-grades answer format (0.5) measured worse on the first 14;
      `objects` stays the default. Next: grading the top 10, then a GPU or hosted run for
      latency.
- [ ] **Codes with data only**: use SDMX `availableconstraint` so `describe_dataset` lists only
      codes that actually have observations.
- [ ] **Structured tool output**: typed results with output schemas.
- [x] **Identity-aware access**: bearer tokens or Entra ID, documents filtered per caller (0.3)
- [x] **Tracing**: OpenTelemetry spans per tool call with the access decision, joined with the
      agent's trace (0.3)
- [ ] **Metrics**: cache hit rate and upstream latency.
- [ ] **More providers**: the SDMX client is provider-neutral; test against ECB and Eurostat.

## Project layout

```
src/evidence_mcp/
  server.py       MCP tools and prompt
  sdmx.py         SDMX client and parsers (catalogue, structure, CSV data)
  http_cache.py   host allowlist, disk cache, rate limit, retries, size cap
  documents.py    loading (md/txt/pdf), metadata, heading-aware chunking
  retrieval.py    BM25 and hybrid search, sensitivity ceiling, index files
  rerank.py       optional reranking: grades 0-3 from a chat model, recorded for replay
  embeddings.py   OpenAI-compatible embeddings client, recorded vectors for replay
  evaluation.py   hit@k, MRR, leak detection
  validation.py   input patterns
  config.py       settings and classification levels
  cli.py          serve | ingest | search | eval
skills/           a SKILL.md for assistants that call the MCP tools
tests/            offline unit, protocol and end-to-end tests with recorded fixtures
evals/            labelled question sets
sample_corpus/    fictional documents for tests and demos
docs/             design decisions
AGENTS.md         commands and invariants for coding agents (CLAUDE.md imports it)
```

## Development

```bash
pytest              # all tests, offline
ruff check . && ruff format --check .
```

CI (GitHub Actions) runs lint, tests and the retrieval evaluation on Python 3.10 to 3.13, then
builds the Docker image. See [docs/design-decisions.md](docs/design-decisions.md) for the
reasoning behind the main choices.

## License

MIT. See [LICENSE](LICENSE).
