---
name: llm-wiki-principles
description: "Explain the design and architecture of the LLM Wiki pattern."
version: 0.1.0
author: Hermes
metadata:
  hermes:
    tags: [Wiki, Knowledge-Base, Architecture, RAG-Alternative, LLM]
    category: research
---

# LLM Wiki Working Principles

Explains how Karpathy's LLM Wiki pattern works end-to-end: the core problem it
solves, its three-layer architecture, three operations (ingest/query/lint), and
the maintenance economics that make it viable. Complements the `llm-wiki`
operational skill by focusing on the conceptual model and design decisions.

## When to Use

- User asks "how does the llm-wiki work?" or wants the design rationale
- User is choosing between RAG and the wiki pattern for a knowledge project
- User wants to understand why there are three layers (raw / wiki / schema)
- User asks about the ingest → query → lint lifecycle and how pages compound
- User wants to know why LLMs make wikis viable where human-maintained ones fail

## Prerequisites

- Load the `llm-wiki` skill for step-by-step operational procedures (init, ingest, lint)
- Optional: an existing wiki at `$WIKI_PATH` (default `~/wiki`) to inspect live

## How to Run

This is a reference skill — load it to understand the system, then switch to
`llm-wiki` for execution. To see the principles in action on an existing wiki:

1. Orient by reading the three backbone files (see Procedure §4 below)
2. Pick any raw source in `raw/articles/` and trace which wiki pages reference it
3. Run a lint pass to see the health checks operate on real pages

## Quick Reference

```
Three layers:  raw/ (immutable sources) → wiki/ (agent-owned pages) → SCHEMA.md (config)
Three ops:     ingest (add source, update 5-15 pages) → query (read+synthesize+file) → lint (health-check)
Two nav files: index.md (content catalog) + log.md (chronological append-only log)
Key bet:       knowledge compiled once & kept current, not re-derived per query
Key enabler:   LLMs do the bookkeeping humans abandon → maintenance cost ≈ 0
```

| Design Decision | Rationale |
|---|---|
| Markdown files, not a database | Portable, git-friendly, any editor, zero infrastructure |
| `[[wikilinks]]` not URLs | Lazy resolution — dangling link = "write this later" marker |
| index.md not vector search | Sufficient at ~100s of pages without embedding infra |
| sha256 on raw files | Cheap drift detection on re-ingest |
| Tag taxonomy in SCHEMA.md | Prevents tag sprawl — declare before use |
| confidence / contested frontmatter | Surfaces weak claims; prevents opinion hardening into "fact" |
| Append-only log.md | Timeline of evolution; parseable with `grep "^## \["` |
| Page threshold (2+ sources) | Prevents page-per-mention noise |

## Procedure

### §1 The Core Problem: RAG vs. Wiki

Traditional RAG (NotebookLM, ChatGPT uploads, vector DB + retrieval):
- LLM **rediscovers knowledge from scratch** on every query — no accumulation
- A synthesis question spanning 5 docs requires re-piecing fragments every time
- Cross-references don't exist; contradictions aren't flagged; synthesis is ephemeral

The wiki inverts this:
- LLM **incrementally builds and maintains a persistent wiki** of markdown files
- Knowledge is **compiled once, kept current** — not re-derived per query
- The wiki **compounds** — every source and every filed query makes it richer

> "The wiki is a persistent, compounding artifact." — Karpathy

### §2 Three-Layer Architecture

**Layer 1 — Raw Sources (`raw/`): Immutable.** Articles, papers, transcripts,
assets. Agent reads but never modifies. Each file has frontmatter (`source_url`,
`ingested`, `sha256` of body). sha256 enables drift detection: re-ingest same
URL → compare hashes → skip if unchanged, flag if different. Wiki pages cite raw
files via `^[raw/articles/source.md]` provenance markers.

**Layer 2 — The Wiki (`entities/`, `concepts/`, `comparisons/`, `queries/`):
Agent-owned.** Agent creates, updates, cross-references, maintains consistency.
Every page has YAML frontmatter (title, created, updated, type, tags, sources).
Quality signals: `confidence` (high/medium/low), `contested: true`,
`contradictions: [page-slug]`. Pages link via `[[wikilinks]]` (min 2 outbound).
Page thresholds: create when entity appears in 2+ sources; split at ~200 lines.

**Layer 3 — Schema (`SCHEMA.md`): Configuration.** Defines domain, conventions,
tag taxonomy, page thresholds, update policy. Co-evolved by human and agent.
This is what makes the agent a disciplined maintainer rather than a chatbot.
Tags must be declared in the taxonomy before use — prevents sprawl.

### §3 Three Core Operations

**Ingest** — add a source, cascade updates:
```
Source → web_extract → save to raw/ (frontmatter + sha256)
  → discuss takeaways (skip in cron)
  → check existing pages (search_files + index.md)
  → write/update 5-15 wiki pages (this is the compounding effect)
  → add [[wikilinks]] cross-references (min 2 per page)
  → update index.md + append log.md → report changes
```
One article about a new model might update: the model's entity page, the
company's page, a comparison page, an architecture concept page, and the index —
all in one pass. This cascading update is the whole point.

**Query** — ask, synthesize, file back:
```
Question → read index.md → (100+ pages: search_files too)
  → read relevant pages → synthesize with citations
  → file valuable answers to queries/ or comparisons/ (skip trivial lookups)
  → append log.md
```
Key: good answers get filed back as new pages. Explorations compound, just like
ingested sources. A comparison you asked for, a connection you discovered —
these shouldn't disappear into chat history.

**Lint** — health-check (run via `execute_code` for programmatic scans):
1. Orphan pages (no inbound `[[wikilinks]]`)
2. Broken wikilinks (point to nonexistent pages)
3. Index completeness (filesystem vs. index entries)
4. Frontmatter validation (required fields, tags in taxonomy)
5. Stale content (`updated` >90 days behind most recent source)
6. Contradictions (same topic, conflicting claims; surface `contested: true`)
7. Quality signals (`confidence: low`, single-source pages without confidence)
8. Source drift (recompute sha256 in raw/, flag mismatches)
9. Page size (flag >200 lines for splitting)
10. Tag audit (tags not in SCHEMA.md taxonomy)
11. Log rotation (>500 entries → rename to `log-YYYY.md`)

Report grouped by severity: broken links > orphans > drift > contested > stale > style.

### §4 Navigation Files & Orientation Protocol

**`index.md`** — content catalog. Every wiki page listed with wikilink + one-line
summary, organized by type. Agent reads this first for queries. Scaling: section
>50 entries → split by letter; index >200 → create `_meta/topic-map.md`.

**`log.md`** — chronological append-only log. Format: `## [YYYY-MM-DD] action |
subject`. Parseable: `grep "^## \[" log.md | tail -5`. Rotate at >500 entries.

**Orientation (critical, every session):**
1. `read_file` `SCHEMA.md` — domain, conventions, tag taxonomy
2. `read_file` `index.md` — what pages exist, their summaries
3. `read_file` `log.md` (last 20-30 lines) — recent activity
4. For 100+ page wikis: `search_files` for the current topic before creating anything

Skipping orientation causes: duplicate pages, missed cross-references, schema
violations, repeated work already logged.

### §5 Why It Works: Maintenance Economics

> "Humans abandon wikis because the maintenance burden grows faster than the value."

The hard part of a knowledge base isn't reading or thinking — it's bookkeeping:
updating cross-references, keeping summaries current, noting contradictions,
maintaining consistency across dozens of pages. LLMs solve this:
- Don't get bored · Don't forget cross-references · Touch 15 files in one pass
- **Maintenance cost ≈ 0 → the wiki stays alive**

**Division of labor:** Human curates sources, directs analysis, asks questions.
LLM summarizes, cross-references, files, maintains consistency, lints.

> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

### §6 Ecosystem

- **Obsidian** — graph view, wikilinks, Dataview queries, Marp slides
- **qmd** — local BM25+vector search for markdown when index.md isn't enough
- **llm-wiki (pip)** — CLI + MCP server: `wiki init`, `wiki search`, `wiki lint`
- **llm-wiki-compiler (Node.js)** — batch compile source directory into pages
- **Obsidian Web Clipper** — browser extension, articles → markdown for `raw/`
- **obsidian-headless** — sync vault on servers without a display

## Pitfalls

- **Never modify `raw/` files** — immutable. Corrections go in wiki pages.
- **Never delete update logs** — append-only is a hard rule.
- **Always orient first** — skipping SCHEMA + index + log causes duplicates.
- **Don't create pages for passing mentions** — follow the 2+ source threshold.
- **Don't create pages without cross-references** — isolated pages are invisible.
- **Don't silently overwrite contradictions** — note both claims with dates, mark in frontmatter.
- **Tags must come from the taxonomy** — add to SCHEMA.md before using.
- **index.md and log.md must be updated every operation** — they're the backbone.

## Verification

Confirm the principles are correctly instantiated by checking the wiki structure:

```bash
# Invoke through the `terminal` tool:
WIKI="${WIKI_PATH:-$HOME/wiki}"
ls "$WIKI/SCHEMA.md" "$WIKI/index.md" "$WIKI/log.md" "$WIKI/raw/"
grep "^## \[" "$WIKI/log.md" | tail -5   # log is parseable
```

A healthy wiki has: SCHEMA.md with a tag taxonomy, index.md listing all pages,
log.md with parseable dated entries, `raw/` with immutable sourced files, and
zero orphan/broken-link issues from the last lint pass.
