# agentic-bootstrap — Design

A Claude Code plugin that designs and builds **optimal agentic configuration per project**, then keeps it current as the ecosystem evolves.

## Why this exists

Setting up Claude Code (and AI tooling more broadly) per project is manual, slow, and goes stale fast:

- New skills, MCPs, plugins, and patterns emerge weekly
- Best practices for *how* to organize agentic config (hooks vs rules vs skills vs subagents vs workflows) shift just as fast
- Multiple projects mean repeated setup
- It's easy to miss valuable tools or use the wrong mechanism for a given job

`agentic-bootstrap` is a **vibe-coding architect**: it doesn't just install good tools. It investigates the current state of Claude Code's platform *and* the ecosystem, decides the optimal architecture for *this* project, generates rules and (optionally in deep mode) custom skills/hooks, then builds the whole setup. Run it once to bootstrap; run again to refresh as the ecosystem evolves.

## Requirements

**Claude Code v2.1.110+** — needed for plugin dependency resolution. This plugin declares three dependencies (see [Dependencies](#dependencies)).

## Commands

| Command | Purpose |
|---|---|
| `/agentic-bootstrap:init` | First-time bootstrap of a project's agentic config |
| `/agentic-bootstrap:refresh` | Re-investigate, diff, ask, update — covers audit and sync via per-item confirmation |

## Distribution & install location of the skill itself

The plugin lives at user-level under Claude Code's plugin cache (`~/.claude/plugins/...`). Distribution is via:

- **Plugin marketplace** (when published): `/plugin install agentic-bootstrap`
- **Local testing**: `claude --plugin-dir ./agentic-bootstrap`
- **Hosted zip**: `claude --plugin-url <url>`

Manifest follows the Claude Code plugin spec: `.claude-plugin/plugin.json` with `$schema`, `keywords`, and `dependencies` populated. Skills live at `skills/init/SKILL.md` and `skills/refresh/SKILL.md`, with topic-specific policy files alongside each (`source-quality-policy.md`, `exploration-depth-policy.md`).

## Dependencies

Declared in `plugin.json > dependencies` so Claude Code auto-installs them when this plugin is installed:

- **`claude-md-management`** (from `anthropics/claude-plugins-official`) — maintains CLAUDE.md content quality and captures session learnings. Always recommended in phase 7(c) and complements our rules-tree work.
- **`claude-code-setup`** (from `anthropics/claude-plugins-official`) — contains the `claude-automation-recommender` skill. Invoked during phase 6c as one Tier 1 source input and cross-referenced against our own findings. The plugin itself is also always-on recommended in phase 7(c).
- **`skill-creator`** (from `anthropics/claude-plugins-official`) — scaffolds new skills, improves existing ones, runs evals, benchmarks. Used during deep-mode custom skill generation in phase 7(d) via `/skill-creator:skill-creator`.

Untagged deps (v0.1.0) track marketplace latest. Will pin to semver ranges once upstream releases stabilize and tags exist. Refresh's phase 1 runs a smoke-test on each dep — fail-soft per dep (degraded fallback rather than abort) with warnings surfaced in phase 5 summary.

**`/init`** (Claude Code's bundled scan/CLAUDE.md skill) is not formally declarable — it ships with Claude Code. Phase 2 invokes it always; falls back to our own shallow scan only on technical failure (not on "I already have context" grounds — this was explicitly hardened after an early test run).

**Intentionally NOT integrated:** `code-modernization` (legacy-codebase scope, niche audience).

## What gets created in a project

```
.claude/
  CLAUDE.md                          ← thin entry; imports rules tree
  agentic/
    sources.yaml                     ← user-editable: extras, force-install, blacklist, pinned, notes
    catalog.yaml                     ← skill-generated: discovered items + meta + provenance
    state.yaml                       ← skill-generated: what's installed, hashes, dependency_warnings
  rules/                             ← smart defaults based on detected context
    code-quality.md
    testing.md
    [project-type files: accessibility / observability / api-design / ...]
    [tech-specific files: typescript / postgres / payload / ...]
    [architecture.md, domain.md      ← deep mode only]
  skills/<installed>/...
  plugins/<installed>/...
  hooks/                             (any custom hook scripts)
  settings.json                      ← MCP configs, hook configs, settings additions
  [other directories per discovered mechanism types]
```

Scope is **project-only** by design — installed outputs go into the project, never into `~/.claude/`.

## How the skill thinks: meta-investigation first

Before doing anything else, the skill investigates the platform itself:

> **Meta-investigation:** "What mechanism types does Claude Code currently support for organizing agentic work? What is each one for? When is each best used? Which are stable, beta/new, or deprecated?"

The list of mechanism types is **never hardcoded**. It is discovered at runtime from Anthropic docs, blog, changelog, and `github.com/anthropics`. Stable-core fallback (skills, MCPs, hooks, rules) if meta-investigation hiccups. Deprecated mechanisms are never recommended; beta/new are flagged.

## Then four kinds of insight from investigation

| Output | What it answers |
|---|---|
| **Architectural patterns** | How should agentic config be structured for *this* kind of project? (Split CLAUDE.md? Rules tree layout? Subagent topology?) |
| **Mechanism guidance** | For each concern, which *discovered* mechanism is right? (formatting → hook; API style → rule; release process → workflow) |
| **Tools to install** | Which existing skills / MCPs / plugins / hooks / etc. to install — organized per discovered mechanism type |
| **Custom items** *(deep mode only)* | What to draft when no existing tool fits a gap (scaffolded via `skill-creator`) |

Each recommendation carries **what / how / why** with sources.

## Source layers for investigation

All four outputs draw from the same layers:

1. **Authoritative (always-checked):** all of `anthropic.com` / `claude.com` / `github.com/anthropics` / official Anthropic accounts (X/Twitter, YouTube, LinkedIn)
2. **Ecosystem (always-checked):** plugin/MCP/skill marketplaces, awesome-claude-code-style aggregators, canonical community projects (e.g., `safishamsi/graphify`), high-signal blogs
3. **Discovery (search-based, per run):** GitHub topic/tag search (`claude-plugin`, `claude-skill`, `claude-mcp`, `mcp-server`), trending, high-star repos, web search, Reddit, Hacker News
4. **User extensions (editable):** `.claude/agentic/sources.yaml`

**Tech-specific investigation** is dynamic: detected stack → tailored queries ("best MCP for Postgres + TypeScript + Payload in a monorepo," not generic "best Claude Code MCP"). Plus category sweeps: code quality, SOLID principles, testing, security, performance, accessibility, observability.

## Exploration depth policy

Walking each source deeply is mandatory and codified in `skills/<init|refresh>/exploration-depth-policy.md`. Highlights:

- **Anthropic docs sites:** walk every linked sub-page from entry pages; prioritize "What's new" / Changelog / Release notes. Read pages in full.
- **Anthropic GitHub repos:** walk specific subdirectories — `claude-plugins-official/plugins/*`, `skills/skills/*`, `knowledge-work-plugins/plugins/*`, `cookbook`. Read every plugin's README + `.claude-plugin/plugin.json` + each skill's `SKILL.md`.
- **Search results:** WebFetch every page that passes recency/tier filters in full — don't rely on snippets.

This was hardened after early test runs revealed shallow exploration was the most common failure mode.

## Source quality, ranking, and recency policy

Codified in `skills/<init|refresh>/source-quality-policy.md`. Three-tier trust model:

- **Tier 1 — Authoritative:** Anthropic everything. Always top priority. No recency filter.
- **Tier 2 — Respected community:** earned via *any* of high stars + active maintenance + multi-maintainer (repos), known/cited contributors (authors), reputable engineering blogs / conferences / papers (publications).
- **Tier 3 — General community:** other results passing the hallucination guard. Included but ranked below.

**Recency filter (Tier 2/3 only):**

- Drop > 12 months old for fast-moving topics unless canonical (flag `older-but-canonical`)
- Prefer ≤ 3-6 months old within the surviving set
- Language/framework best practices may stretch to 12-24 months
- If nothing fresh exists, surface stale results with `stale-source` flag rather than dropping silently

Catalog entries sorted by tier first, then recency. Phase 7 recommendations follow the same order. Conflicting guidance resolved Tier 1 > Tier 2 > Tier 3.

## Init flow (10 phases)

1. **Greeting + existing-setup check.** If `CLAUDE.md` already exists, require explicit overwrite confirmation.
2. **Codebase scan via `/init`.** **Always invoked, no skip-on-judgment allowed.** Fallback only on technical failure (skill missing, error, permission-blocked).
3. **Confirm detection.**
4. **Project context.** Type, solo/team, OSS/private, free-form "hardest thing", **opt-in: deep analysis?**
5. **Sources customization.** Prompt-based; YAML direct edit as escape hatch.
6. **Investigation** — streamed real-time progress; six sub-phases:
   - 6a meta-investigation (the platform itself)
   - 6b pattern-finding queries
   - 6c tool-finding queries — including invoking `claude-automation-recommender` for cross-reference
   - 6d deep analysis (only if opted in; pauses for clarifying questions when uncertain)
   - 6e hallucination guard (verify every URL exists)
   - 6f source quality + recency policy (per `source-quality-policy.md`)
7. **Recommendations review** — four sections:
   - (a) Architecture overview with rationale (approve/adjust/explain-more)
   - (b) Mechanism-by-mechanism breakdown with why-this-not-that
   - (c) Tools to install — sub-sections per discovered mechanism; always-on Tier 1 recommendations include `claude-md-management` and `claude-code-setup`
   - (d) Custom-generated items (deep mode only) — drafted via `/skill-creator:skill-creator`
   - Every item: what / how / why + provenance
8. **CLAUDE.md draft review + rules-tree generation.** In-place edit + post-flow manual edit both supported.
9. **Install with streamed progress.** Native install where available; vendor fallback. **Per-MCP explicit permission confirmation** right before each install — no Enter-through.
10. **Summary + final check.** Pointers to catalog/sources/refresh. One last prompt: "Anything to add, mention, change, or fix before we wrap up?"

## Refresh flow (5 phases)

1. **Investigation.** Same as init phase 6, with a **dependency smoke-test** run first to verify each declared plugin dep is callable (fail-soft per dep with warnings in state).
2. **Diff** against `state.yaml` + previous `catalog.yaml`: new / updated / outdated / orphaned / edit-conflict items.
3. **Per-item confirmation:** install / update / remove / skip / blacklist. No-to-all = audit flow.
4. **Apply** with streamed progress; update file hashes in state.
5. **Summary + final check.** Surface dependency warnings. Final adjust prompt.

**Edit detection:** SHA-256 hash compare on every installed file. If user edited, pause, show diff, ask: keep yours / take upstream / merge by hand.

## Rules-tree generation policy

Smart defaults from detected context:

- **Always:** `code-quality.md`, `testing.md`
- **Web app** → + `accessibility.md`, `security.md`, `performance.md`
- **Backend service** → + `security.md`, `observability.md`
- **Library / SDK** → + `api-design.md`, `versioning.md`
- **OSS** → + `contributing.md`
- **Team** → + `workflow.md`, `code-review.md`
- **Deep mode** → + `architecture.md`, `domain.md` (project-specific content)
- **Always:** one tech-specific file per detected stack item

User sees the proposed list at phase 7(a) and can deselect any. Each rule file includes a provenance footer.

`CLAUDE.md` is a thin entry that imports each rule via `@.claude/rules/<file>` plus a brief project description and a "mechanisms in use" section.

## Deep analysis (opt-in)

Phase 4 asks: "Run deep analysis of this codebase? Slower — LLM reads through key files and asks clarifying questions about ambiguous patterns. Produces better-tailored skills, rules, and workflows, and lets the skill draft custom items for needs no existing tool covers well."

- **No** → quick path. `/init`'s shallow scan only.
- **Yes** → deep mode. LLM-driven code reading; pauses for clarifying questions; output feeds investigation queries and CLAUDE.md content; enables custom skill/hook/rule generation in phase 7(d) via `skill-creator`.

**Deep-analysis tools** (`graphify` and alternatives — discovered, not hardcoded) appear as a separate category in phase 7(c) regardless of mode. If installed *and* deep mode is on, the tool's output supersedes LLM-only analysis on future refreshes.

## Key principles & guards

- **Currency by investigation, not by curation.** Every run uses fresh discovery. No hosted index repo to maintain.
- **Existing maintained tools first.** Custom generation only fills gaps after investigation finds no good existing option.
- **Hallucination guards.** Every discovered URL is fetched + verified. Provenance per entry includes tier (`tier-1-anthropic` / `tier-2-respected` / `tier-3-community`), recency (`published-within-3-months` / `older-but-canonical` / `stale-source`), and quality signals (`respected-contributor` / `respected-publication` / `active-maintenance` / `official-anthropic` / `marketplace:X` / `high-stars:N` / etc.).
- **Blacklist persists** across refreshes.
- **MCP permissions are a security boundary.** Never silent-install. Final per-MCP confirmation always required, no Enter-through.
- **User edits respected.** Hash-based detection; user picks keep / upstream / merge.
- **Stable-core fallback for meta-investigation.** Skills/MCPs/hooks/rules if discovery hiccups.
- **Conservative `allowed-tools`.** Read-only operations auto-approved (`Read`, `Glob`, `Grep`, `WebFetch`, `WebSearch`, read-only Bash). Writes and state-changing Bash always prompt.
- **`disable-model-invocation: true`** on both skills — only the user can invoke them; never auto-triggered by Claude.

## What's deferred to implementation

These don't need user input upfront — they emerge during build:

- Schema details for `catalog.yaml` / `sources.yaml` / `state.yaml` (loose YAML; can tighten later)
- Default hook + `settings.json` patterns (lift from investigation findings + Anthropic-official examples)
- `/init` invocation specifics — write-immediately vs analysis-only — depends on `/init`'s actual interface
- Audience-specific distribution polish (just-user / team / OSS)
- Semver-pinned dependency versions (untagged for v0.1.0 — will pin once upstream tags stabilize)

## References / inspirations

- **Seed sources for the catalog's authoritative layer:**
  - `github.com/anthropics/claude-plugins-official`
  - `github.com/anthropics/skills`
  - `github.com/anthropics/knowledge-work-plugins`
- **Canonical community project worth always checking:** `github.com/safishamsi/graphify`
- **Existing baseline:** Claude Code's bundled `/init` skill — this plugin orchestrates around it rather than reinventing.
