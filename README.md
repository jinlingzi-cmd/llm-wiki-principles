# llm-wiki-principles
A reference guide to Karpathy's LLM Wiki pattern — three-layer architecture, ingest/query/lint lifecycle, and the maintenance economics that make it viable.
# llm-wiki-principles

> Explain the design and architecture of the LLM Wiki pattern.

A Hermes Agent skill that explains how Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern works end-to-end: the core problem it solves, its three-layer architecture, three operations (ingest / query / lint), and the maintenance economics that make it viable.

This is a **reference skill** — load it to understand the system, then switch to the [`llm-wiki`](https://github.com/atomicmemory/llm-wiki-compiler) operational skill for execution. Think of it as the "why" companion to the "how".

---

## 🧠 What Problem Does It Solve?

Traditional RAG (NotebookLM, ChatGPT file uploads, vector DB + retrieval) has a fundamental flaw: the LLM **rediscovers knowledge from scratch** on every query. There's no accumulation. Ask a synthesis question spanning five documents, and the LLM re-pieces the fragments every time. Cross-references don't exist. Contradictions aren't flagged. Synthesis is ephemeral.

The LLM Wiki inverts this:

- The LLM **incrementally builds and maintains a persistent wiki** of interlinked markdown files
- Knowledge is **compiled once, kept current** — not re-derived per query
- The wiki **compounds** — every source ingested and every query filed makes it richer

> *"The wiki is a persistent, compounding artifact."* — Karpathy

---

## 🏗️ Three-Layer Architecture

```
wiki/
├── SCHEMA.md           # Layer 3: Conventions, structure rules, tag taxonomy
├── index.md            # Content catalog with one-line summaries
├── log.md              # Chronological action log (append-only)
├── raw/                # Layer 1: Immutable source material
│   ├── articles/       # Web articles, clippings
│   ├── papers/         # PDFs, arxiv papers
│   ├── transcripts/    # Meeting notes, interviews
│   └── assets/         # Images, diagrams
├── entities/           # Layer 2: Entity pages (people, orgs, products, models)
├── concepts/           # Layer 2: Concept/topic pages
├── comparisons/        # Layer 2: Side-by-side analyses
└── queries/            # Layer 2: Filed query results worth keeping
```

| Layer | Owner | Mutability | Purpose |
|-------|-------|------------|---------|
| **Raw Sources** (`raw/`) | Human curates | **Immutable** — agent never modifies | Source of truth |
| **The Wiki** (`entities/`, `concepts/`, etc.) | **Agent-owned** | Agent creates, updates, cross-references | Compiled, maintained synthesis |
| **Schema** (`SCHEMA.md`) | Co-evolved | Human + agent | Configuration & constraints |

### Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Markdown files, not a database | Portable, git-friendly, any editor, zero infrastructure |
| `[[wikilinks]]` not URLs | Lazy resolution — dangling link = "write this later" marker |
| `index.md` not vector search | Sufficient at ~100s of pages without embedding infra |
| sha256 on raw files | Cheap drift detection on re-ingest |
| Tag taxonomy in `SCHEMA.md` | Prevents tag sprawl — declare before use |
| `confidence` / `contested` frontmatter | Surfaces weak claims; prevents opinion hardening into "fact" |
| Append-only `log.md` | Timeline of evolution; parseable with `grep "^## ["` |
| Page threshold (2+ sources) | Prevents page-per-mention noise |

---

## ⚙️ Three Core Operations

### 1. Ingest — Add a Source, Cascade Updates

```
Source → web_extract → save to raw/ (frontmatter + sha256)
  → discuss takeaways with user
  → check existing pages (search_files + index.md)
  → write/update 5-15 wiki pages (this is the compounding effect)
  → add [[wikilinks]] cross-references (min 2 per page)
  → update index.md + append log.md → report changes
```

One article about a new AI model might update: the model's entity page, the company's page, a comparison page, an architecture concept page, and the index — all in one pass. **This cascading update is the whole point.**

### 2. Query — Ask, Synthesize, File Back

```
Question → read index.md → (100+ pages: search_files too)
  → read relevant pages → synthesize with citations
  → file valuable answers to queries/ or comparisons/ (skip trivial lookups)
  → append log.md
```

Key insight: **good answers get filed back as new pages.** A comparison you asked for, a connection you discovered — these shouldn't disappear into chat history.

### 3. Lint — Health-Check

| Check | What It Catches |
|-------|-----------------|
| Orphan pages | Pages with no inbound `[[wikilinks]]` |
| Broken wikilinks | Links pointing to nonexistent pages |
| Index completeness | Pages missing from `index.md` |
| Frontmatter validation | Missing required fields, tags outside taxonomy |
| Stale content | `updated` date >90 days behind most recent source |
| Contradictions | Same topic, conflicting claims |
| Quality signals | `confidence: low`, single-source pages |
| Source drift | sha256 mismatch in `raw/` (URL content changed) |
| Page size | Pages >200 lines (candidates for splitting) |
| Tag audit | Tags not in `SCHEMA.md` taxonomy |
| Log rotation | `log.md` >500 entries (rotate to `log-YYYY.md`) |

---

## 📑 Navigation & Orientation Protocol

### `index.md` — Content Catalog
Every wiki page listed with a wikilink + one-line summary, organized by type. Agent reads this first for queries.

### `log.md` — Chronological Log
Append-only record. Format: `## [YYYY-MM-DD] action | subject`. Parseable: `grep "^## [" log.md | tail -5`.

### Orientation (Critical — Every Session)

1. `read_file` **`SCHEMA.md`** — domain, conventions, tag taxonomy
2. `read_file` **`index.md`** — what pages exist, their summaries
3. `read_file` **`log.md`** (last 20-30 lines) — recent activity
4. For 100+ page wikis: `search_files` for the current topic before creating anything

**Skipping orientation causes:** duplicate pages, missed cross-references, schema violations, repeated work already logged.

---

## 💡 Why It Works: Maintenance Economics

> *"Humans abandon wikis because the maintenance burden grows faster than the value."*

The hard part of maintaining a knowledge base isn't reading or thinking — it's **bookkeeping**: updating cross-references, keeping summaries current, noting contradictions, maintaining consistency across dozens of pages.

**LLMs solve this:**
- 🚫 Don't get bored
- 🚫 Don't forget to update a cross-reference
- ✅ Can touch 15 files in one pass
- ✅ **Maintenance cost ≈ 0 → the wiki stays alive**

**Division of labor:**
- **Human:** curates sources, directs analysis, asks good questions
- **LLM:** summarizes, cross-references, files, maintains consistency, lints

> *"Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."*

---

## 🔗 Ecosystem

| Tool | Role |
|------|------|
| [Obsidian](https://obsidian.md) | Graph view, wikilinks, Dataview queries, Marp slides |
| [qmd](https://github.com/tobi/qmd) | Local BM25+vector search for markdown |
| [llm-wiki (pip)](https://github.com/cobusgreyling/llm-wiki) | CLI + MCP server: `wiki init`, `wiki search`, `wiki lint` |
| [llm-wiki-compiler](https://github.com/atomicmemory/llm-wiki-compiler) | Batch compile source directory into pages |
| Obsidian Web Clipper | Browser extension: articles → markdown for `raw/` |
| obsidian-headless | Sync vault on servers without a display |

---

## 📦 Installation

### For Hermes Agent Users

Copy the `SKILL.md` file to your skills directory:

```bash
cp SKILL.md ~/AppData/Local/hermes/skills/research/llm-wiki-principles/SKILL.md
# Or on Linux/macOS:
cp SKILL.md ~/.hermes/skills/research/llm-wiki-principles/SKILL.md
```

### For Other AI Coding Agents

The skill content is agent-agnostic. Copy the markdown body into your agent's instruction file:
- **Claude Code:** → `CLAUDE.md`
- **OpenAI Codex:** → `AGENTS.md`
- **OpenCode / others:** → `.cursorrules` or equivalent

---

## 🚫 Pitfalls

- **Never modify `raw/` files** — immutable. Corrections go in wiki pages.
- **Never delete update logs** — append-only is a hard rule.
- **Always orient first** — skipping SCHEMA + index + log causes duplicates.
- **Don't create pages for passing mentions** — follow the 2+ source threshold.
- **Don't create pages without cross-references** — isolated pages are invisible.
- **Don't silently overwrite contradictions** — note both claims with dates, mark in frontmatter.
- **Tags must come from the taxonomy** — add to `SCHEMA.md` before using.
- **`index.md` and `log.md` must be updated every operation** — they're the backbone.

---

## ✅ Verification

Confirm the principles are correctly instantiated:

```bash
WIKI="${WIKI_PATH:-$HOME/wiki}"
ls "$WIKI/SCHEMA.md" "$WIKI/index.md" "$WIKI/log.md" "$WIKI/raw/"
grep "^## \[" "$WIKI/log.md" | tail -5   # log is parseable
```

A healthy wiki has: `SCHEMA.md` with a tag taxonomy, `index.md` listing all pages, `log.md` with parseable dated entries, `raw/` with immutable sourced files, and zero orphan/broken-link issues from the last lint pass.

---

## 📜 License

MIT

## 🙏 Acknowledgments

- [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original LLM Wiki pattern
- [Hermes Agent](https://hermes-agent.nousresearch.com) — the agent framework this skill was built for
