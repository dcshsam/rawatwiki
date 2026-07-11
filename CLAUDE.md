# RawatWiki — Personal Knowledge Base

This vault is a persistent, LLM-maintained wiki (see the "LLM Wiki" pattern). It is **not** a RAG-over-raw-files setup — the goal is a compounding, cross-referenced synthesis that gets richer with every source and question, not fragments re-derived on every query.

Scope: professional/topical knowledge — AI/LLM, RAG, SAP, and related tech topics the user is learning. Not personal life/health tracking.

## Layers

- **`raw/`** — curated source documents (articles, papers, notes, transcripts). Immutable. Never edit files here — only read from them. Images/attachments go in `raw/assets/`.
- **`wiki/`** — everything you write and maintain. Organized into:
  - `wiki/concepts/` — topic/idea pages (e.g. `RAG.md`, `LLM Context Windows.md`). One concept per page.
  - `wiki/entities/` — people, companies, products, tools, specific models (e.g. `SAP AI Core.md`, `Anthropic.md`).
  - `wiki/sources/` — one summary page per ingested raw source, named after the source.
  - `wiki/notes/` — filed-back answers: comparisons, analyses, synthesis you produced in conversation that's worth keeping permanently rather than left in chat history.
  - `wiki/index.md` — content catalog. Every page gets one line here, grouped by the folders above.
  - `wiki/log.md` — append-only chronological record. Every entry: `## [YYYY-MM-DD] <ingest|query|lint> | <title>`.

## Page conventions

- Every wiki page starts with frontmatter:
  ```yaml
  ---
  type: concept | entity | source | note
  tags: []
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  ---
  ```
- Use `[[Wikilinks]]` liberally to cross-reference related pages — concepts to entities, sources to the concepts/entities they touch, notes to their sources.
- Source pages link back to nothing external — they cite the raw file by name in prose (e.g. "From `raw/articles/foo.pdf`").
- Keep pages focused: a concept page is the synthesized, current understanding of that topic — not a log of every source that mentioned it. When a new source updates or contradicts a concept page, edit the page in place and note the contradiction/update rather than just appending.

## Workflows

### Ingest (adding a new source)

1. User drops a file into `raw/` (or a subfolder) and asks to ingest it.
2. Read the source. Discuss key takeaways with the user before writing anything — this is a personal KB, stay in the loop rather than batch-processing silently unless the user asks to batch-ingest.
3. Write/update `wiki/sources/<Source Name>.md` — a summary of the source.
4. Create or update relevant `wiki/concepts/` and `wiki/entities/` pages — integrate the new information, don't just append; note contradictions with prior claims explicitly.
5. Update `wiki/index.md` with any new/changed pages.
6. Append an entry to `wiki/log.md`.

### Query (answering a question)

1. Read `wiki/index.md` first to find candidate pages.
2. Read the relevant concept/entity/source pages (not raw sources, unless the wiki doesn't yet cover the answer).
3. Synthesize an answer with citations to the wiki pages (and raw sources where relevant).
4. If the answer is substantial (a comparison, a synthesis, a non-trivial analysis), offer to file it back as a `wiki/notes/` page rather than letting it disappear into chat history.
5. Log non-trivial queries in `wiki/log.md` if they produced a new note.

### Lint (periodic health check)

When asked to lint the wiki, check for:
- Contradictions between pages
- Stale claims superseded by newer sources
- Orphan pages with no inbound links (check via wikilinks, or Obsidian graph view)
- Concepts mentioned across multiple pages but lacking their own page
- Missing cross-references between clearly related pages
- Log the lint pass in `wiki/log.md`

## Notes

- `Welcome.md` and `Blog - AI.md` at the vault root are pre-existing stub notes — `Blog - AI.md` (RAG, LLM, SAP AI) is a candidate seed for the first ingest/concept pages whenever the user wants to start.
- This is a personal Obsidian vault, not a git repo (as of setup). No CI, no build step — just markdown files.
