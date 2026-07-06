# Personal Knowledge Base Initialization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Initialize this repository as a general-purpose LLM-maintained personal knowledge base with raw, wiki, and schema layers.

**Architecture:** The repository uses a three-layer markdown architecture: immutable source files in `raw/`, persistent LLM-maintained knowledge pages in `wiki/`, and public operating constraints in `schema/`. Root `AGENTS.md` acts as the Codex entry point and delegates detailed rules to the schema layer.

**Tech Stack:** Markdown, YAML frontmatter, Obsidian-style wiki links, Git.

---

## File Structure

Create or preserve these files:

- Preserve: `llm-kiwi.md` as the founding idea document.
- Create: `AGENTS.md` as the operational entry point for future Codex sessions.
- Create: `README.md` as the human-facing project overview.
- Create: `raw/README.md` and `raw/assets/.gitkeep` for immutable sources and local attachments.
- Create: `schema/README.md`, `schema/principles.md`, `schema/page-conventions.md`, `schema/citation-conventions.md`, and workflow docs under `schema/workflows/`.
- Create: `wiki/overview.md`, `wiki/index.md`, `wiki/log.md`, `wiki/contradictions.md`.
- Create: section READMEs under `wiki/sources/`, `wiki/concepts/`, `wiki/entities/`, `wiki/questions/`, and `wiki/synthesis/`.
- Create: templates under `wiki/_templates/`.

## Task 1: Root Entry And Raw Layer

**Files:**
- Create: `AGENTS.md`
- Create: `README.md`
- Create: `raw/README.md`
- Create: `raw/assets/.gitkeep`
- Preserve: `llm-kiwi.md`

- [ ] **Step 1: Create raw directories**

Run:

```bash
mkdir -p raw/assets
```

Expected: command exits with status 0.

- [ ] **Step 2: Write `AGENTS.md`**

Create a concise root operating contract with these required sections:

```markdown
# AGENTS.md

## Role

This repository is a personal knowledge base built from the LLM Wiki pattern in `llm-kiwi.md`.

## Highest-Priority Rules

1. Treat `raw/` as immutable source material.
2. Treat `wiki/` as the persistent LLM-maintained knowledge layer.
3. Treat `schema/` as the public constraint layer for future LLM sessions.
4. Read `wiki/index.md` before answering knowledge-base questions.
5. Append meaningful operations to `wiki/log.md`.
6. File durable answers back into the wiki when they have long-term value.

## Layer Contract

Document the `raw/`, `wiki/`, and `schema/` responsibilities.

## Required Workflows

Link to:
- `schema/workflows/ingest.md`
- `schema/workflows/query.md`
- `schema/workflows/lint.md`

## Editing Boundaries

State that raw sources are read-only unless the user explicitly requests source-file changes.
```

Expected: the file points future Codex sessions to the schema layer and forbids accidental raw source rewrites.

- [ ] **Step 3: Write `README.md`**

Create a human-facing overview that explains:

- this is a general-purpose personal knowledge base
- `llm-kiwi.md` is the source idea
- the three layers are `raw/`, `wiki/`, and `schema/`
- common commands are conversational, such as asking Codex to ingest a source, answer from the wiki, or lint the wiki

Expected: a new user can understand how to start using the repository in under two minutes.

- [ ] **Step 4: Write `raw/README.md` and `.gitkeep`**

`raw/README.md` must state:

- files in this directory are source material
- the LLM can read but not rewrite them by default
- `raw/assets/` is for local images and attachments
- source organization can evolve by topic later

Create an empty `raw/assets/.gitkeep`.

Expected: `raw/assets/` is tracked by Git.

## Task 2: Schema Layer

**Files:**
- Create: `schema/README.md`
- Create: `schema/principles.md`
- Create: `schema/page-conventions.md`
- Create: `schema/citation-conventions.md`
- Create: `schema/workflows/ingest.md`
- Create: `schema/workflows/query.md`
- Create: `schema/workflows/lint.md`

- [ ] **Step 1: Create schema directories**

Run:

```bash
mkdir -p schema/workflows
```

Expected: command exits with status 0.

- [ ] **Step 2: Write schema overview**

`schema/README.md` must list each schema document and explain that schema files are the durable public rules for future LLM maintenance.

Expected: future sessions can locate ingest, query, lint, page, and citation rules from one file.

- [ ] **Step 3: Write principles**

`schema/principles.md` must include these principles:

1. persistent compounding wiki
2. raw sources as source of truth
3. LLM-owned wiki maintenance
4. cross-linking as knowledge infrastructure
5. contradictions and uncertainty are first-class
6. index and log are mandatory navigation infrastructure
7. durable answers should be filed
8. markdown-first and tool-optional

Expected: all core concepts from `llm-kiwi.md` are represented in local rules.

- [ ] **Step 4: Write page conventions**

`schema/page-conventions.md` must define:

- file naming with lowercase kebab-case
- YAML frontmatter fields: `type`, `status`, `created`, `updated`, `tags`, `sources`
- statuses: `seed`, `draft`, `active`, `stale`, `archived`
- Obsidian-style links for wiki navigation
- markdown links for exact file paths
- requirement to update `wiki/index.md` when pages are created or renamed

Expected: wiki pages have consistent metadata and links.

- [ ] **Step 5: Write citation conventions**

`schema/citation-conventions.md` must define:

- cite raw sources with relative links
- cite wiki pages with wiki links or markdown links
- distinguish source-backed claims from synthesis
- mark uncertainty explicitly
- avoid fabricating citations

Expected: answers can show where claims came from.

- [ ] **Step 6: Write workflow docs**

Create:

- `schema/workflows/ingest.md`: single-source ingest process from read source through source summary, page updates, index update, log entry, and final report.
- `schema/workflows/query.md`: answer process from index lookup through relevant page reads, optional raw verification, answer generation, and filing durable output.
- `schema/workflows/lint.md`: health-check process for missing index entries, orphan pages, weak citations, contradictions, stale claims, missing entity or concept pages, and missing log entries.

Expected: each operation is explicit enough for a future LLM session to follow without asking for the rules again.

## Task 3: Wiki Core

**Files:**
- Create: `wiki/overview.md`
- Create: `wiki/index.md`
- Create: `wiki/log.md`
- Create: `wiki/contradictions.md`

- [ ] **Step 1: Create wiki directory**

Run:

```bash
mkdir -p wiki
```

Expected: command exits with status 0.

- [ ] **Step 2: Write `wiki/overview.md`**

The page must include:

- frontmatter with `type: overview`, `status: seed`, dates, tags, and sources
- a short description of the repository
- a section for active domains
- a section for key hubs
- a section for open directions
- links to `[[index]]`, `[[log]]`, and `[[contradictions]]`

Expected: the page acts as the starting map for the wiki.

- [ ] **Step 3: Write `wiki/index.md`**

The index must include:

- frontmatter with `type: index`
- sections for core pages, sources, concepts, entities, questions, synthesis, and templates
- links to every initialized wiki page and directory README
- one-line summaries for each entry

Expected: every initialized wiki page is discoverable from the index.

- [ ] **Step 4: Write `wiki/log.md`**

The log must include:

```markdown
## [2026-07-06] init | Initialize personal knowledge base
```

The entry must mention the three-layer architecture, schema setup, and wiki skeleton.

Expected: the initial operation is parseable with `rg "^## \\[" wiki/log.md`.

- [ ] **Step 5: Write `wiki/contradictions.md`**

The page must include:

- frontmatter with `type: registry`
- sections for active contradictions, superseded claims, stale claims, and evidence gaps
- initial text stating that no contradictions are registered yet

Expected: future ingests have a known place to file conflicts and uncertainty.

## Task 4: Wiki Sections And Templates

**Files:**
- Create: `wiki/sources/README.md`
- Create: `wiki/concepts/README.md`
- Create: `wiki/entities/README.md`
- Create: `wiki/questions/README.md`
- Create: `wiki/synthesis/README.md`
- Create: `wiki/_templates/source.md`
- Create: `wiki/_templates/concept.md`
- Create: `wiki/_templates/entity.md`
- Create: `wiki/_templates/question.md`
- Create: `wiki/_templates/synthesis.md`
- Create: `wiki/_templates/lint-report.md`

- [ ] **Step 1: Create wiki subdirectories**

Run:

```bash
mkdir -p wiki/sources wiki/concepts wiki/entities wiki/questions wiki/synthesis wiki/_templates
```

Expected: command exits with status 0.

- [ ] **Step 2: Write section READMEs**

Each section README must include frontmatter and a short description:

- `wiki/sources/README.md`: one page per ingested source
- `wiki/concepts/README.md`: recurring ideas, frameworks, themes
- `wiki/entities/README.md`: people, organizations, places, products, tools, systems
- `wiki/questions/README.md`: durable questions and investigations
- `wiki/synthesis/README.md`: comparisons, analyses, maps, timelines, decision records

Expected: each section has a clear filing rule.

- [ ] **Step 3: Write templates**

Templates must include these exact page purposes:

- source template: summary, key claims, evidence, related pages, contradictions, downstream updates
- concept template: definition, why it matters, related concepts, supporting sources, open questions
- entity template: identity, context, relationships, related sources, timeline
- question template: question, current answer, evidence, related pages, next steps
- synthesis template: thesis, context, evidence map, analysis, implications, source trail
- lint report template: summary, index issues, link issues, citation issues, contradictions, recommended maintenance

Expected: future LLM sessions can create consistent pages without inventing format from scratch.

## Task 5: Verification And Commit

**Files:**
- Modify: Git index only

- [ ] **Step 1: Verify required files exist**

Run:

```bash
for path in AGENTS.md README.md raw/README.md raw/assets/.gitkeep wiki/index.md wiki/log.md wiki/overview.md wiki/contradictions.md wiki/sources/README.md wiki/concepts/README.md wiki/entities/README.md wiki/questions/README.md wiki/synthesis/README.md wiki/_templates/source.md wiki/_templates/concept.md wiki/_templates/entity.md wiki/_templates/question.md wiki/_templates/synthesis.md wiki/_templates/lint-report.md schema/README.md schema/principles.md schema/page-conventions.md schema/citation-conventions.md schema/workflows/ingest.md schema/workflows/query.md schema/workflows/lint.md; do test -e "$path" || echo "missing $path"; done
```

Expected: no output.

- [ ] **Step 2: Verify key references**

Run:

```bash
rg -n "schema/workflows/ingest.md|schema/workflows/query.md|schema/workflows/lint.md" AGENTS.md
rg -n "\\[\\[overview\\]\\]|\\[\\[log\\]\\]|\\[\\[contradictions\\]\\]|sources/README.md|concepts/README.md|entities/README.md|questions/README.md|synthesis/README.md" wiki/index.md
rg -n "^## \\[2026-07-06\\] init \\| Initialize personal knowledge base" wiki/log.md
```

Expected: each command prints at least one matching line.

- [ ] **Step 3: Verify raw source preservation**

Run:

```bash
git diff -- llm-kiwi.md raw
```

Expected: no diff for `llm-kiwi.md`; new raw README and `.gitkeep` may appear in uncommitted status before commit.

- [ ] **Step 4: Review status**

Run:

```bash
git status --short
```

Expected: new files are listed; no unexpected modifications to existing tracked files except this plan if it has not yet been committed.

- [ ] **Step 5: Commit initialization**

Run:

```bash
git add AGENTS.md README.md raw wiki schema llm-kiwi.md docs/superpowers/plans/2026-07-06-personal-knowledge-base-initialization.md
git commit -m "Initialize personal knowledge base structure"
```

Expected: commit succeeds and includes the initialized knowledge-base structure plus the implementation plan.

## Self-Review

Spec coverage:

- Three-layer architecture is covered by Tasks 1, 2, and 3.
- Public constraint layer is covered by Task 2 and `AGENTS.md` in Task 1.
- Wiki core pages, index, log, contradictions, section READMEs, and templates are covered by Tasks 3 and 4.
- Raw immutability and assets directory are covered by Task 1.
- Verification requirements are covered by Task 5.

Placeholder scan:

- No deferred markers, incomplete sections, or delayed implementation notes are intentionally present.

Type and naming consistency:

- Paths match the approved design spec.
- Operation log heading matches the required parseable format.
