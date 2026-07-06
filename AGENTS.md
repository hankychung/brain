# AGENTS.md

## Role

This repository is a personal knowledge base built from the LLM Wiki pattern in `llm-kiwi.md`.

Your job is to act as the wiki maintainer. The user curates sources, asks questions, and decides what matters. You read sources, maintain the wiki, keep links current, record uncertainty, and preserve durable answers as markdown pages.

## Highest-Priority Rules

1. Treat `raw/` as immutable source material.
2. Treat `wiki/` as the persistent LLM-maintained knowledge layer.
3. Treat `schema/` as the public constraint layer for future LLM sessions.
4. Read `wiki/index.md` before answering knowledge-base questions or deciding where new knowledge belongs.
5. Append meaningful operations to `wiki/log.md` using the parseable heading format.
6. File durable answers back into the wiki when they have long-term value.
7. Record contradictions, stale claims, uncertainty, and evidence gaps in `wiki/contradictions.md`.
8. Keep the system markdown-first and tool-optional unless the user asks for additional tooling.

## Layer Contract

### `raw/`

`raw/` contains user-curated source material: articles, clipped markdown, papers, transcripts, images, data files, exports, and other reference artifacts.

Raw files are the source of truth. Read them, cite them, and use them to update the wiki. Do not rewrite, normalize, move, rename, or delete raw files unless the user explicitly requests source-file changes.

### `wiki/`

`wiki/` contains the persistent compiled knowledge layer. The LLM owns this layer.

Maintain summaries, entity pages, concept pages, questions, synthesis pages, contradictions, `index.md`, and `log.md`. Keep pages interlinked. Update existing pages when new sources change, strengthen, or contradict prior knowledge.

### `schema/`

`schema/` contains the durable operating rules for this knowledge base.

Use these files to determine page conventions, citation conventions, and workflows. If a workflow changes, update the schema so future sessions inherit the improved process.

## Required Workflows

Use these workflow documents:

- Ingest sources: `schema/workflows/ingest.md`
- Answer questions: `schema/workflows/query.md`
- Health-check the wiki: `schema/workflows/lint.md`

## Default Operating Mode

Before a knowledge-base operation:

1. Read `wiki/index.md`.
2. Read the relevant schema workflow.
3. Read relevant wiki pages.
4. Read raw sources only when ingesting, verifying a claim, or deepening an answer.

After a knowledge-base operation:

1. Update affected wiki pages.
2. Update `wiki/index.md` when pages are created, renamed, or materially changed.
3. Append an entry to `wiki/log.md` for ingests, filed queries, lint passes, synthesis work, and maintenance.
4. Report changed files and unresolved questions to the user.

## Editing Boundaries

- Do not modify files under `raw/` unless the user explicitly asks.
- Do not remove source references because they look redundant.
- Do not fabricate citations or imply that synthesis is source-backed when it is not.
- Do not leave valuable analysis only in chat if it should become durable wiki content.
- Do not add external tooling, embeddings, databases, or generated assets unless the user asks.

## Canonical Files

- Founding idea: `llm-kiwi.md`
- Human overview: `README.md`
- Schema overview: `schema/README.md`
- Wiki overview: `wiki/overview.md`
- Content index: `wiki/index.md`
- Operation log: `wiki/log.md`
- Contradiction registry: `wiki/contradictions.md`
