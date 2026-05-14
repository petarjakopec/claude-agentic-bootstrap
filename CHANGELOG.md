# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] — 2026-05-14

Initial release. Designed and drafted; not yet battle-tested.

### Added
- `/agentic-bootstrap:init` command — 10-phase first-time bootstrap
- `/agentic-bootstrap:refresh` command — 5-phase update / audit / sync flow
- Claude Code plugin format with manifest at `.claude-plugin/plugin.json`; skills under `skills/<name>/SKILL.md`
- Conservative `allowed-tools`: read-only operations auto-approved (Read, Glob, Grep, WebFetch, WebSearch, read-only Bash); write operations and state-changing Bash always prompt
- `disable-model-invocation: true` on both skills — only the user can invoke them, never auto-triggered by Claude
- Live investigation across four source layers (Anthropic authoritative, ecosystem, discovery, user extensions)
- Meta-investigation: mechanism types are discovered, not hardcoded
- Smart-defaults rules-tree generation based on detected project context
- Edit detection via SHA-256 file hashes
- Per-MCP permission confirmation gates
- Optional deep-mode LLM-driven codebase analysis with clarifying questions
- Custom skill/hook/rule generation in deep mode for gaps no existing tool fills
- Hallucination guards: URL verification, provenance signals, low-confidence flag
- Blacklist persistence across refreshes
- Phase 2 hardened: `/init` is invoked unconditionally; the shallow-scan fallback fires only on technical failure (skill missing / errors / permission-blocked), never on judgment grounds like "I already have context"
- Final-check prompt at the end of both `/agentic-bootstrap:init` and `/agentic-bootstrap:refresh`: after the summary, the skill asks if you want to add/edit a rule, install/remove anything, add a source, or note something for the next refresh, before wrapping up
- Source quality, ranking, and recency policy: three-tier trust model (Tier 1 Anthropic-authoritative · Tier 2 respected community · Tier 3 general), with aggressive recency filtering for Tier 2/3 on fast-moving topics (drop > 12 months unless canonical, prefer < 6 months). New provenance tags: `tier-1-anthropic`, `tier-2-respected`, `tier-3-community`, `published-within-3-months`, `published-within-6-months`, `older-but-canonical`, `stale-source`, `respected-contributor`, `respected-publication`, `active-maintenance`. Catalog and phase-7 recommendations sorted by tier-then-recency.
- Exploration depth hardened: phase 6 (init) and phase 1 (refresh) now mandate walking Anthropic docs sub-pages and GitHub repo subdirectories (`claude-plugins-official/plugins/*`, `skills/skills/*`, `knowledge-work-plugins/plugins/*`) rather than stopping at homepages. Every search-result URL must be fully WebFetched, not summarized from snippets.
- Specific official integrations baked in: `claude-md-management` and `claude-code-setup` plugins are always-on Tier 1 recommendations in phase 7(c). `claude-automation-recommender` is invoked during phase 6c as one source input and cross-referenced against our own findings. `skill-creator` plugin is invoked during phase 7(d) deep-mode custom skill generation (scaffold + evals + benchmarking). `code-modernization` is intentionally NOT integrated (out of scope for general bootstrap).
- Plugin manifest compliance with full schema: `$schema` field for editor validation, `keywords` array for marketplace discoverability, `dependencies` array declaring the three plugins we depend on (`claude-md-management`, `claude-code-setup`, `skill-creator`) so Claude Code auto-installs them via dependency resolution. Untagged dependencies for v0.1.0 — will pin to semver ranges once upstream tags stabilize.
- `/agentic-bootstrap:refresh` runs a dependency smoke-test early in phase 1 — verifies each declared dependency is callable; fails-soft per dep (degraded fallback rather than abort). Warnings surfaced in phase 5 summary.
- SKILL.md content split for cleaner organization: source-quality + recency policy and exploration-depth policy moved to supporting files (`source-quality-policy.md`, `exploration-depth-policy.md`) referenced from each SKILL.md.
- Requires Claude Code v2.1.110+ for plugin dependency resolution.

### Known limitations
- Plugin marketplace integration depends on Claude Code spec
- `/init` invocation specifics depend on its actual interface
- Schemas for `catalog.yaml` / `sources.yaml` / `state.yaml` are loose YAML — may tighten in future versions
- No mid-flow undo; "undo" means running refresh later
