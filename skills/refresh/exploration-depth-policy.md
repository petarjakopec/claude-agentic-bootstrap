# Exploration depth policy

Apply throughout phase 1. **Walk each source deeply — do NOT stop at homepages or top-level listings. Shallow exploration is the most common failure mode in this skill.**

## Anthropic docs sites

Sites: `docs.anthropic.com`, `claude.com/claude-code`, `claude.ai/docs`, any other reachable Anthropic docs.

- Fetch the entry page, then identify and fetch every linked sub-page within the docs section.
- Prioritize "What's new" / "Changelog" / "Release notes" / "Recent updates" pages — these surface deprecations and new mechanisms since the last refresh.
- For each concept page (Skills, Plugins, Hooks, Subagents, MCPs, Memory, Settings, etc.), follow ALL internal links (examples, references, related concepts).
- Read pages in full. Do not summarize from first paragraphs.

## Anthropic GitHub repos

Walk these specific subdirectories every time, not just the repo homepage:

- `github.com/anthropics/claude-plugins-official/plugins/*` — every plugin subdirectory; read `README.md`, `.claude-plugin/plugin.json`, and `skills/*/SKILL.md` files for each
- `github.com/anthropics/skills/skills/*` — every skill subdirectory; read each `SKILL.md`
- `github.com/anthropics/knowledge-work-plugins/plugins/*` — every plugin subdirectory
- `github.com/anthropics/cookbook` — AI-tooling-related entries

Read READMEs and SKILL.md files in full.

## Anthropic blog / news / research

- `anthropic.com/blog`, `/news`, `/research`: fetch each post within the recency window (≤ 6 months by default for Tier 2/3; Tier 1 Anthropic content has no recency filter — read all of it within reasonable scope).
- Read full post contents.

## Official Anthropic accounts

- X / Twitter, YouTube, LinkedIn: fetch recent posts within recency window; follow linked articles.

## Search results

For every search result that passes recency/tier filters: WebFetch the underlying page in full before forming a recommendation. Don't rely on search snippets, titles, or summaries.
