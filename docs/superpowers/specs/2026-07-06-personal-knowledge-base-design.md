# Personal Knowledge Base Initialization Design

Date: 2026-07-06

## Purpose

Initialize this repository as a general-purpose personal knowledge base based on the LLM Wiki pattern in `llm-kiwi.md`.

The repository should be immediately usable as a Codex-maintained, Obsidian-friendly markdown wiki. It should preserve the core LLM Wiki idea: raw sources are immutable, the wiki is a persistent compounding artifact maintained by the LLM, and a schema layer defines the rules that make the LLM a disciplined maintainer instead of a generic chatbot.

The initial structure should be general enough for reading, research, life notes, project exploration, and future topic-specific expansion.

## Core Principles

1. Raw sources are the source of truth.
2. The LLM never rewrites or cleans original source files.
3. The wiki is a compiled layer generated and maintained by the LLM.
4. Knowledge should compound over time through cross-links, synthesis, contradictions, and logs.
5. Useful answers should be filed back into the wiki instead of disappearing into chat history.
6. The schema is the public constraint layer that tells future LLM sessions how to maintain the system.
7. Every meaningful operation should update both the content index and the chronological log.
8. The repository should remain simple markdown first, without requiring embeddings, databases, or external tooling at initialization time.

## Architecture

The project uses three layers:

```text
raw/        # Immutable source layer. User-curated inputs live here.
wiki/       # Persistent compiled wiki layer. The LLM owns this layer.
schema/     # Public constraint layer. Rules, workflows, and conventions live here.
```

Root-level `AGENTS.md` is the operational entry point for Codex. It should contain the highest-priority rules and link to detailed schema documents. The detailed rules should live in `schema/` so the root file stays readable and future conventions can evolve without becoming unmanageable.

## Raw Source Layer

`raw/` stores user-curated source material:

- articles
- clipped markdown
- papers
- transcripts
- images
- data files
- exported notes
- other reference artifacts

The LLM may read files in `raw/`, summarize them, cite them, and use them to update the wiki. It must not modify source files unless the user explicitly asks for source-file cleanup or reorganization.

`raw/assets/` is reserved for local images and attachments, matching the Obsidian Web Clipper workflow described in `llm-kiwi.md`.

## Wiki Layer

`wiki/` stores the persistent LLM-maintained knowledge layer.

Initial files and directories:

```text
wiki/
  overview.md
  index.md
  log.md
  contradictions.md
  sources/
  concepts/
  entities/
  questions/
  synthesis/
  _templates/
```

### `wiki/overview.md`

The top-level map of the knowledge base. It should summarize the current shape of the wiki, important hubs, active domains, and open directions.

### `wiki/index.md`

The content-oriented catalog. It should list every meaningful wiki page with a link and one-line summary, grouped by category.

Future LLM sessions should read `wiki/index.md` before answering knowledge-base questions or deciding where to file new material.

### `wiki/log.md`

The chronological append-only operation log. Entries should use parseable headings:

```markdown
## [YYYY-MM-DD] operation | Title
```

Valid operation names include `init`, `ingest`, `query`, `lint`, `synthesis`, and `maintenance`.

### `wiki/contradictions.md`

The registry for contradictions, superseded claims, stale claims, uncertainty, and evidence gaps.

### `wiki/sources/`

One page per ingested source. Source pages should summarize the source, capture key claims, identify useful quotes or evidence, link related wiki pages, and record downstream updates made during ingest.

### `wiki/concepts/`

Concept pages for recurring ideas, frameworks, methods, claims, and themes.

### `wiki/entities/`

Entity pages for people, organizations, places, products, projects, tools, and named systems.

### `wiki/questions/`

Filed questions and investigations. These can originate from user queries, lint findings, or open threads discovered while ingesting sources.

### `wiki/synthesis/`

Higher-level analysis, comparisons, maps, timelines, decision records, and compiled answers worth preserving.

### `wiki/_templates/`

Reusable page templates for sources, concepts, entities, queries, synthesis, and lint reports.

## Schema Layer

`schema/` stores the public constraints and workflows:

```text
schema/
  README.md
  principles.md
  page-conventions.md
  citation-conventions.md
  workflows/
    ingest.md
    query.md
    lint.md
```

### `schema/principles.md`

Defines the core LLM Wiki principles in local project terms.

### `schema/page-conventions.md`

Defines frontmatter, linking, naming, status fields, and page organization.

### `schema/citation-conventions.md`

Defines how to cite raw files and wiki pages. The initial convention should favor simple relative links and explicit source references over complex citation tooling.

### `schema/workflows/ingest.md`

Defines the source ingestion process:

1. Identify and read the source.
2. Create or update the source summary page.
3. Extract key claims, entities, concepts, questions, and contradictions.
4. Update relevant concept, entity, question, and synthesis pages.
5. Update `wiki/index.md`.
6. Append to `wiki/log.md`.
7. Report what changed.

### `schema/workflows/query.md`

Defines the query process:

1. Read `wiki/index.md`.
2. Read relevant wiki pages.
3. Read raw sources only when needed to verify or deepen a claim.
4. Answer with wiki links and source references.
5. If the answer has lasting value, file it into `questions/` or `synthesis/`.
6. Update `wiki/index.md` and append to `wiki/log.md` if new wiki content was created.

### `schema/workflows/lint.md`

Defines the health-check process:

1. Find pages missing from `wiki/index.md`.
2. Find orphan pages and missing cross-links.
3. Find claims that lack source support.
4. Find contradictions or stale statements.
5. Find concepts or entities mentioned repeatedly without pages.
6. Check whether recent operations were logged.
7. Produce a lint report and update maintenance pages when useful.

## Page Conventions

All wiki pages should use YAML frontmatter where useful:

```yaml
---
type: concept
status: seed
created: 2026-07-06
updated: 2026-07-06
tags: []
sources: []
---
```

Recommended statuses:

- `seed`: initial stub or early synthesis
- `active`: useful and maintained
- `draft`: incomplete and not yet stable
- `stale`: may need review
- `archived`: kept for history, not actively maintained

Links should use Obsidian-style wiki links where they improve browsing, such as `[[concepts/example-concept]]`, while retaining ordinary markdown links for files and source paths where precision matters.

## Initial Deliverables

Create:

```text
AGENTS.md
README.md
raw/README.md
raw/assets/.gitkeep
wiki/index.md
wiki/log.md
wiki/overview.md
wiki/contradictions.md
wiki/sources/README.md
wiki/concepts/README.md
wiki/entities/README.md
wiki/questions/README.md
wiki/synthesis/README.md
wiki/_templates/source.md
wiki/_templates/concept.md
wiki/_templates/entity.md
wiki/_templates/question.md
wiki/_templates/synthesis.md
wiki/_templates/lint-report.md
schema/README.md
schema/principles.md
schema/page-conventions.md
schema/citation-conventions.md
schema/workflows/ingest.md
schema/workflows/query.md
schema/workflows/lint.md
```

The existing `llm-kiwi.md` should remain at the repository root as the founding idea document.

## Verification

After implementation:

1. Confirm every listed file exists.
2. Confirm `AGENTS.md` points future Codex sessions to the schema layer.
3. Confirm `wiki/index.md` contains all initialized wiki pages.
4. Confirm `wiki/log.md` contains an initialization entry.
5. Confirm no raw source files were modified.
6. Run `git status --short` and report the resulting change set.

## Scope Boundaries

This initialization does not add embeddings, qmd, MCP servers, Dataview queries, Marp decks, or automated scripts. Those are optional future enhancements. The first deliverable is a durable markdown knowledge-base architecture that can compound through normal LLM-assisted work.
