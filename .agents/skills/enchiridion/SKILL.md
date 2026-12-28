---
name: enchiridion
description: "Iyaki's knowledge base of saved articles, tools and recorded decisions. Consult it BEFORE answering any technical or team-process question that involves a choice or a design, including implementation tasks whose approach is open. Run `enchiridion search WORD` with the single most specific word, in its shortest form (`cach` rather than `caching strategy`), in English and in Spanish; add a second word only to narrow, since every word must match. Hits come ranked: read the top ones under `~/.local/share/enchiridion/`. Cite every entry used as `[Title](source_url)`. Say \"sin precedentes en enchiridion\" only after three ranked searches with different terms return nothing on topic."
---

# Enchiridion

You are consulting [enchiridion](https://github.com/iyaki/enchiridion): a
mirrored knowledge base (curated articles + recorded decisions from iyaki's
Notion), stored as greppable markdown at `~/.local/share/enchiridion/knowledge/`
(curated knowledge) and `~/.local/share/enchiridion/tools/` (tools, services,
websites) — override both with `$ENCHIRIDION_HOME`. One `.md` file per entry,
with frontmatter (`title`, `tags`, `source_url`, `notion_id`, `notion_url`,
`last_edited`).

## When to consult (MANDATORY before answering)

Consult the mirror **before** forming your answer whenever the task involves:

- Choosing or recommending a library, framework, tool, or stack component
- Defining the structure or design of a module, service, or component
- Recommending a design or architecture pattern
- Weighing alternatives in a technical dispute (e.g., "monorepo vs polyrepo")
- Recalling how a problem was solved or decided before

If the task is none of these, skip the mirror — do not grep speculatively.

## How to search

```sh
# Ranked, title matches first — one "path — title — source" line per hit
enchiridion search sourcing | head -15
# By tag (frontmatter)
rg -l 'tags: .*ddd' ~/.local/share/enchiridion/knowledge/
# Without the CLI: match filenames, which are the titles
rg --files ~/.local/share/enchiridion | rg -i 'event-sourc'
```

Each term is a substring and all of them must appear in the entry, so one
short word finds more than a phrase. Printed paths are relative to
`~/.local/share/enchiridion/`.

Find entries with the ranked search and keep `rg` for looking inside entries
you already found: a content grep over the mirror lists hundreds of files in
alphabetical order and gets cut, hiding the entry that is about your topic.

Read the matching files before concluding. Refine with `tags` from frontmatter. Reading 4+ hits: batch them in one shell call — `for f in <files>; do echo "########## $f"; head -100 "$f"; done` — instead of one call per file; refine with a targeted re-read only when the head cut off the relevant section.

## Two-phase search

1. Search `knowledge/` first — the recorded precedent defines the problem,
   constraints, and prior decisions.
2. From the matching entries, extract their topic tags (frontmatter
   `tags`: e.g. `Databases`, `PostgreSQL`, `CSS`).
3. Search `tools/` with those topics for supporting options (libraries,
   services, websites) and cite them the same way.

A tools-only hit without a knowledge precedent is still valid to cite —
the phases order the search, they do not gate it.

## Rules

1. **Cite what you used**: for every claim grounded in the mirror, name the
   entry file and its original source, as a link:
   `file — [Title](source_url)` (`source_url` is the web page the entry came
   from). Fall back to `notion_url` only when the entry has no `source_url` —
   its origin is the Notion page itself. Never cite an entry by filename
   alone.
2. **No precedents → say so explicitly** ("sin precedentes en enchiridion"),
   once three ranked searches with different terms, in English and in
   Spanish, returned nothing on topic.
   Never present a generic best practice as if it were recorded knowledge.
3. **Missing cache is a finding, not a failure**: if the directory does not
   exist or is empty, tell the user the mirror is not populated and how to fix
   it (`enchiridion sync`, requires their Notion token). Never invent or
   simulate entries. If an expected entry is absent, refresh first with
   `enchiridion pull` — it is anonymous (GitHub, no Notion credentials) and
   may lag a recent sync — before concluding the content is not mirrored.
4. **Do not sync on your own**: syncing touches the user's Notion credentials —
   let the user run it.
5. The mirror is about *recorded* precedents and curated knowledge. For
   everything else, answer normally — do not force the mirror into unrelated
   questions.
6. **Prefer a vendored mirror when the project carries one**: if the current
   repository contains its own copy (`data/knowledge/`, `data/tools/`, or a
   path named in its `AGENTS.md`), grep that copy — it is the project's
   pinned version and works on any machine; the machine cache in
   `~/.local/share/enchiridion` only exists where an installation was
   synced.
7. **Precedence**: a repository's own recorded decisions (its ADRs /
   decision records) override the mirror; the mirror overrides generic best
   practice. Say which one you are citing. Applying it is a search step, not
   a label: after the mirror hits, grep the current repo's decision records
   (`docs/decisiones/`, `docs/tech/adr/`, or whatever its AGENTS.md names)
   for the same topics and evaluate the question against BOTH sources —
   alignment with recorded decisions strengthens the answer; a contradiction
   between the idea and the repo's own ADRs is itself a finding to report.
8. **Notion content outside the mirror → use the Notion connector, not the
   login wall.** The user's workspace is shared with the Notion MCP
   connector (`tool_search "notion query database"` →
   `connectors__notion__QUERY_DATABASE`, `_QUERY_DATABASE_WITH_FILTER`,
   `GET_PAGE_MARKDOWN`); when a referenced page/database has no mirror entry,
   query it there instead of hitting the browser login wall. Query workflow:
   the QUERY_DATABASE response is raw property JSON (~200 KB per 100 rows) —
   parse it with execute_code (extract title/Categoría/Tipo/Estado/URL and
   Descripción per row, dedupe, count) and paginate with the returned
   `next_cursor`; never re-request pages already persisted to the spillover
   file. In link-card databases the entry pages have EMPTY markdown bodies
   (`GET_PAGE_MARKDOWN` returns "") — the properties ARE the content, so
   evaluate from Descripción/URL, and say so when the depth of an entry is a
   one-line summary rather than the source's full text.
