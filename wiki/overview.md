---
type: overview
status: seed
created: 2026-07-06
updated: 2026-07-06
tags: [knowledge-base, overview]
sources: [../llm-kiwi.md]
---

# Knowledge Base Overview

This wiki is the persistent compiled layer for a general-purpose personal knowledge base.

It is maintained by the LLM according to the rules in `schema/`, while raw source material remains preserved under `raw/`.

## Current Shape

- Raw source layer: `raw/`
- Wiki layer: `wiki/`
- Schema layer: `schema/`
- Founding idea: [LLM Wiki](../llm-kiwi.md)

## Active Domains

No specific topic domains have been initialized yet.

Use this section to list active long-running areas as sources accumulate, such as reading notes, research topics, project knowledge, health, strategy, or personal reflection.

## Key Hubs

- [[index]]: content-oriented catalog
- [[log]]: chronological operation log
- [[contradictions]]: contradictions, stale claims, and evidence gaps
- [[sources/README]]: source summary filing rules
- [[concepts/README]]: concept page filing rules
- [[entities/README]]: entity page filing rules
- [[questions/README]]: durable question filing rules
- [[synthesis/README]]: synthesis filing rules

## Open Directions

- Add the first source to `raw/` and run the ingest workflow.
- Establish the first active domain after several related sources arrive.
- Use lint passes to identify missing concepts, orphan pages, and weak citations.
- Promote durable answers from chat into `wiki/questions/` or `wiki/synthesis/`.

## Maintenance Notes

Read `schema/workflows/ingest.md`, `schema/workflows/query.md`, or `schema/workflows/lint.md` before performing the corresponding operation.
