# knowledge-engine-ai-kit

## What it is

A toolkit for a personal Markdown knowledge base that Claude can add to, tag and search: the `kb` CLI, JSON Schemas, a Claude plugin with three skills, and a **fictional** sample dataset. Your own items live in a separate private repo that installs this kit at a pinned tag.

## How it works

1. **Capture.** `kb add-batch` checks each link against existing items, classifies it and saves the text: page text via Readability, YouTube captions or podcast transcripts via yt-dlp (and whisper.cpp when there are no captions), or a bookmark for whole sites and channels. Slack threads and LinkedIn posts are captured in your own browser through Claude in Chrome.
2. **Tag.** One headless Sonnet call per item returns a patch, never a whole file: facets from the controlled vocabularies, a summary, key takeaways, tools mentioned and sample questions. Low-confidence results go to a review queue.
3. **Validate.** `kb validate` checks every item against the OKF, manni and kit schemas plus the generated vocabulary enums. One commit per batch.
4. **Index.** `kb index` builds a local qmd index (BM25 plus EmbeddingGemma vectors) over items, terms and entities, and a `catalog.jsonl` of facets for filtering.
5. **Research.** `kb research` (or the `kb-research` skill, or `kb mcp` in Claude desktop) expands the question with thesaurus terms, fuses keyword, vector and facet results, and returns ranked items with links to the original sources and the matching segment.

## Data model

- **Items** (`items/`): one Markdown file per source, with frontmatter facets and a body of summary, takeaways and captured text split into `###` segments. IDs are stable (`web:`, `yt:`, `slack:`, `li:`).
- **Terms** (`concepts/`): SKOS terms in schemes such as `topics`, `frameworks`, `genres`, `knowledge-types` and `lifecycle-stages`.
- **Entities**: `tools/`, `people/`, `organizations/`, `events/`, `series/`. Items refer to them by slug.
- **Provenance**: which fields a model wrote, and with what confidence, lives in `items.metadata.yaml`, outside the page.

The field table is in [`docs/schema.md`](docs/schema.md).

## Vocabularies

Controlled fields only accept `approved` or `candidate` terms. Each term has a label, alt-labels the search expands to, and `broader` and `related` links. A term from the fictional samples:

```yaml
type: term
id: content-drift
in-scheme: topics
status: approved
label: Content drift
alt-labels:
  - docs drift
  - stale docs
broader:
  - Content accuracy
scope-note: Use for detecting or preventing drift.
```

A question about "stale docs" therefore also matches items tagged `Content drift`. `kb gen-vocab` derives `narrower` from `broader`; `kb rename-term` and `kb term-usage` keep the vocabulary tidy.

## Standards and credits

- [SKOS](https://www.w3.org/TR/skos-reference/) for the thesaurus, and [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) for `published` and `part-of`.
- OKF (Open Knowledge Format) for the base item fields.
- [manni](https://github.com/hawkeyexl/manni) by Manny Silva for the metadata schemas, external metadata and validation.
- [qmd](https://github.com/tobi/qmd) by Tobi Lütke for local hybrid search.
- [EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma) for embeddings, run locally through qmd.
- [Readability](https://github.com/mozilla/readability) for page text, and [yt-dlp](https://github.com/yt-dlp/yt-dlp) for YouTube and podcasts.

## Evals

`kb eval` runs a set of golden questions written before tagging, each with the items an answer must include. It reports recall@10 of those items, macro-averaged across questions, plus time per query.

Results on my knowledge base (202 items, 23 questions, fast mode):

| recall@10 | mean time per query | first query (model load) |
|---|---|---|
| 59% | 0.3 s | 10.0 s |

Per question, recall ranged from 0 of 2 to 5 of 5. Linting tools and release-notes examples were found in full. Frontmatter knowledge structures, llms.txt and agent-readable docs, and support-ticket analysis were weakest. Four questions are marked as gaps, where the knowledge base holds few items on the topic.

## Getting started

Requires Node 24 or later, Git and Claude Code. YouTube and podcasts also need yt-dlp, and whisper.cpp for audio without captions.

1. Make a private repo for your items and install the kit at a tag:

   ```sh
   npm install --save-dev "github:cedar-ave/knowledge-engine-ai-kit#vX.Y.Z"
   ```

2. Add a `kb.config.yaml` (owner, time zone, Slack workspaces) and your vocabularies. `samples/` shows the layout.
3. Enable the plugin in the repo's `.claude/settings.json`.
4. Paste links into Claude Code and say "add". For Slack and LinkedIn, start Claude Code with `--chrome`.
5. Ask questions in Claude Code, or connect Claude desktop with `kb mcp` (below).

## Cost

Tagging is the only paid step. Over 214 tag calls the mean was about US$0.10 per item (median US$0.08) at API list price; with a Claude subscription it counts against your plan. Capture, validation, indexing and search run locally at no cost.

## Privacy

Items stay in your own repo. The text of each item goes to Anthropic once, through Claude Code, for tagging. Embeddings and search run on your machine. Slack and LinkedIn are read in your own signed-in browser; the agent never types credentials. This repo holds only fictional samples, and `scripts/leak-check.mjs` fails on real Slack workspaces or LinkedIn IDs.

## Limits

- Recall is 59%: about two in five must-have items are missed in the top 10.
- Pages behind sign-in walls or blocked downloads keep only a summary or bookmark.
- Slack and LinkedIn capture needs Claude in Chrome.
- Built for one owner and English-language sources; there is no multi-user editing.

## Commands

- Add: `find`, `add-batch` (web and YouTube; one headless tag call per link, then validate, commit, index), `ingest-browser` (Slack and LinkedIn downloads), `classify`, `fetch`, `fetch-bookmark`, `tag`.
- Research: `research` (fast retrieval with facet filters, JSON out), `mcp` (stdio MCP server for Claude desktop with `kb_research` and `kb_get`), `index`, `build-catalog`, `eval`.
- Upkeep: `validate`, `regen`, `gen-vocab`, `check-vocab`, `term-usage`, `rename-term`, `check-refs`, `check-ids`, `check-segments`, `check-captured-text`, `find-entity`, `entity-duplicates`, `check-links`, `cursor-skills`.

Pass `--root <dir>` to run against another folder.

## Skills

The Claude plugin in `skills/`: `kb-add`, `kb-research`, `kb-maintain`. Enable it in the knowledge-base repo's `.claude/settings.json`. For Cursor, `npx kb cursor-skills` copies them to `.cursor/skills/`.

## Claude desktop

`kb mcp` serves the knowledge base to Claude desktop over stdio: `kb_research` (a question and the same facet flags as `kb research`, as arguments) and `kb_get` (an item ID, optionally one segment slug). Register it in `claude_desktop_config.json` with absolute paths, since Claude desktop does not set a working directory:

```json
{
  "mcpServers": {
    "kb": {
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/to/kb-repo/node_modules/knowledge-engine-ai-kit/bin/kb.mjs", "mcp", "--root", "/absolute/path/to/kb-repo"]
    }
  }
}
```

Upload `skills/kb-research` as a zip in Claude desktop (Settings → Capabilities → Skills) so answers follow the same grouping. Adding items stays in Claude Code.

## Development

```sh
npm test               # unit tests
npm run validate       # validate samples/
node scripts/leak-check.mjs
node scripts/gen-samples.mjs   # regenerate samples/
node scripts/gen-schemas.mjs   # regenerate schema/
```

No real item, transcript, Slack or LinkedIn text belongs in this repo. See `docs/schema.md` for the field table.

MIT licensed.
