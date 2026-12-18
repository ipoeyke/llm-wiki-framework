# Connect

File a link or observation the user thought of. The user states a connection between ideas already in the wiki, or an observation about one. Connect saves it verbatim in `raw/`, attaches it to the few articles it concerns, and links those articles to each other. It edits nothing else.

## Triggers

- `/wiki:connect <observation>`
- "add this link to the wiki", "note that X relates to Y", "file this observation", "connect X and Y"

## Inputs

The observation, in the user's words. It may name pages or only describe ideas.

## Behavior

1. **Read first:** `wiki.config.md` (style, frontmatter and YAML quoting rules, how personal notes render) and the universal rule on `personal-note` content.
2. **Find the pages it concerns, grep first.** Grep the observation's key terms (names, methods, synonyms) across the `title:`, `aliases:`, `catalog:` and `summary:` lines of `wiki/**/*.md`, then bodies if that finds too little. Use active pages only: for a superseded or merged page, use its `superseded_by` target. Read each candidate in full.
   - Keep only pages the observation names or is directly about, usually two to four. A page that only mentions a term does not qualify.
   - If a named idea has no page, do not create one. Attach the note to the pages that exist and name the missing page in the report.
   - If you cannot tell which pages the observation means, ask the user once, listing the likely candidates, before writing anything.
3. **Check it against the wiki.** For each page, note what its sourced content says about the link: supports it, contradicts it, or is silent. Use only wiki content and its `raw/` sources, never training knowledge. Do not bend the observation to fit the evidence, and do not drop it because the evidence is thin.
4. **Save the observation as a raw source.** Write `raw/<topic>/YYYY-MM-DD-note-<slug>.md` from `references/raw-template.md` with `content_type: personal-note`, `collected` and `published` set to today, `topics` set to the topic of the main page it concerns, and `compiled_by: connect`, so that Sync skips it. The body is the user's text verbatim. Raw files are immutable: a revised observation gets a new note with `supersedes:`.
5. **Edit each page it concerns, and nothing else.**
   - Add one callout in the section the link bears on (usually Insights): `> [!question] Observation (YYYY-MM-DD): <the link in one line>`. Its body states the observation as the user's hypothesis and cites the note as `[[raw/<topic>/<note>]]`, then gives one bullet per piece of wiki evidence, `Supports:` or `Against:`, with the claim and a wikilink to the page or raw source it comes from. Never state the observation in the article's own voice as fact.
   - Link the pages to each other: wikilink the other pages inside the callout, and add a reciprocal `## See also` entry on each page where one is missing.
   - Set `open_questions: true` and bump `updated`. If `summary:` is over the length cap, trim it. Leave every other section untouched: no reformatting, no rewrites, no cascade to other pages, no backlinking sweep.
   - If a page already carries the same link, add only new evidence, or change nothing.
6. **Regenerate and verify.** Run `python3 prompts/tools/wiki_maint.py lifecycle`, `index` and `check`. Every new wikilink resolves and every touched frontmatter block parses.
7. **Log** `## [YYYY-MM-DD] connect | <the link in one line>`, listing the note file and each page edited.
8. **Report** in a few lines: the pages edited, what the wiki evidence says (supports, contradicts or silent), and any named idea that has no page.

## Execution

Connect edits a handful of pages and the user reads the result now, so it runs on the main thread like Query.

## File-write contract

- **Writes:** one new `raw/<topic>/YYYY-MM-DD-note-<slug>.md`; the articles the observation concerns (the callout, a `## See also` entry, `open_questions`, `updated`, a trimmed `summary`); `wiki/index.md` and `wiki/<topic>/_index.md` (script only); `wiki/log.md`.
- **Never touches:** other articles; other raw files; new article pages; lifecycle `status`, `supersedes` and `superseded_by`; superseded or merged pages; `wiki.config.md`; per-vault `prompts/`.
