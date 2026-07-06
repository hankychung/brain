# Schema

This directory is the public constraint layer for the knowledge base.

Future LLM sessions should use these files to understand how the repository is structured, how pages should be written, and how operations should be performed.

## Documents

- `principles.md`: core LLM Wiki principles adapted to this repository
- `page-conventions.md`: page metadata, naming, linking, and status rules
- `citation-conventions.md`: source citation and uncertainty rules
- `workflows/ingest.md`: how to process a new source into the wiki
- `workflows/query.md`: how to answer questions from the wiki and preserve durable answers
- `workflows/lint.md`: how to health-check and maintain the wiki

## Operating Contract

The schema layer exists so the LLM does not rediscover the maintenance process every session.

When a workflow improves, update the relevant schema file. When a new page type becomes common, add or revise a template under `wiki/_templates/` and document the convention here.

The schema should stay practical. Prefer simple markdown conventions that can be followed by a human and an LLM without external infrastructure.
