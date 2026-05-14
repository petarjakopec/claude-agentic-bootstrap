# Source quality, ranking, and recency policy

Apply throughout phase 1. The Claude Code ecosystem moves fast and is noisy. Rank sources by trust, filter aggressively for freshness, surface ranking in catalog provenance.

## Three tiers of trust

- **Tier 1 — Authoritative:** all of `anthropic.com` / `claude.com` / `docs.anthropic.com` / `github.com/anthropics/*` / official Anthropic accounts (X / YouTube / LinkedIn). Always top priority. No recency filter — Anthropic keeps these current.
- **Tier 2 — Respected community:** sources that earn elevated trust through *any* of:
  - **Repository signals:** notably high stars for the topic, active recent commits, multiple maintainers, clear long-term maintenance
  - **Author signals:** known contributors to the Claude Code / AI-tooling space, cited by Anthropic, verified engineering credibility
  - **Publication signals:** engineering blogs from established companies, reputable conferences, peer-reviewed papers (when relevant)
- **Tier 3 — General community:** other discovery results that pass the hallucination guard. Included but ranked below Tier 1/2.

## Recency filter (Tier 2/3 only)

- **Drop content older than 12 months** for fast-moving topics (Claude Code skills/MCPs/plugins/hooks/agentic patterns) UNLESS it's clearly canonical (widely cited, still accurate). Flag those with `older-but-canonical`.
- **Prefer 3-6 months old or newer** within the surviving set; tag with `published-within-3-months` / `published-within-6-months`.
- **Language/framework best practices** (TypeScript style, Postgres patterns, etc.) move slower — 12-24 months is acceptable, but still prefer fresher.
- Tier 1 sources have no recency filter.
- If no fresh sources exist for a topic, surface stale results with `stale-source` flag rather than nothing — let the user decide.

## Provenance tags

Record per catalog entry (in addition to existing signals):

- Tier: `tier-1-anthropic`, `tier-2-respected`, `tier-3-community`
- Recency: `published-within-3-months`, `published-within-6-months`, `older-but-canonical`, `stale-source`
- Quality signals: `respected-contributor`, `respected-publication`, `active-maintenance`
- Existing signals still apply: `official-anthropic`, `marketplace:<name>`, `high-stars:N`, `community-favorite`, `recent-activity`, `mentioned-by:<source>`, `user-suggested`, `synthesized-from:<sources>`

## How ranking affects output

- Order entries in `catalog.yaml > items_by_mechanism > <type>` by tier first, then by recency within a tier.
- Rank phase 3 confirmation prompts and recommendation lists the same way.
- When sources conflict (different best-practice guidance), prefer Tier 1 > Tier 2 > Tier 3 and recent > older within each tier.
