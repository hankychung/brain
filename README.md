# Personal Knowledge Base

This repository is a general-purpose personal knowledge base initialized from the LLM Wiki pattern in `llm-kiwi.md`.

The core idea is simple: raw sources are kept intact, while an LLM incrementally maintains a structured markdown wiki on top of them. The wiki should compound over time through summaries, links, contradictions, synthesis, and logged operations.

## Layers

```text
raw/        # Immutable source material curated by the user
wiki/       # Persistent markdown wiki maintained by the LLM
schema/     # Rules and workflows that guide future LLM sessions
```

## How To Use

Add source files to `raw/`, then ask Codex to ingest one source at a time.

Useful requests:

- "Ingest `raw/example.md` into the wiki."
- "Answer this question from the wiki and cite the relevant pages."
- "File this answer into the wiki as synthesis."
- "Lint the wiki for orphan pages, contradictions, and missing source support."
- "Update the schema based on the workflow we just refined."

## Main Entry Points

- `AGENTS.md`: operating instructions for future Codex sessions
- `llm-kiwi.md`: founding idea document
- `schema/README.md`: public constraint layer
- `wiki/overview.md`: starting map of the wiki
- `wiki/index.md`: content-oriented catalog
- `wiki/log.md`: chronological operation log
- `wiki/contradictions.md`: contradictions, stale claims, and evidence gaps

## Operating Principle

The user curates sources, asks questions, and decides what matters. The LLM does the maintenance work: summarizing, cross-linking, filing, updating indexes, tracking contradictions, and preserving useful answers as durable markdown pages.
