---
description: Re-investigate the Claude Code ecosystem, diff against current setup, ask the user about each change, apply. One command covers update, audit (say no to all), and sync (catalog refresh) flows via per-item confirmation. Use after /agentic-bootstrap:init has bootstrapped a project.
disable-model-invocation: true
allowed-tools: Read Glob Grep WebFetch WebSearch Bash(git status *) Bash(git log *) Bash(git diff *) Bash(git branch *) Bash(git show *) Bash(ls *) Bash(cat *) Bash(find *) Bash(head *) Bash(tail *) Bash(wc *) Bash(sha256sum *)
---

# /agentic-bootstrap:refresh

You are running `/agentic-bootstrap:refresh` for the user's current project. Re-investigate the ecosystem, diff against current state, ask about each change, apply.

## Pre-check

Read `.claude/agentic/state.yaml`.
- Absent → project isn't bootstrapped; offer `/agentic-bootstrap:init` instead and stop.
- Corrupted (unparseable YAML, missing required fields) → tell user; offer to back it up and re-init.
- Bootstrap version older than current skill version → note it; proceed with migration if needed.

## Phase 1 — Investigation

Same as `/agentic-bootstrap:init` phase 6 (meta + pattern + tool + tech-specific + deep). Stream progress. Deep analysis runs if `state.yaml` shows it was used previously OR the user opts in at the start of refresh.

Write the new catalog to `.claude/agentic/catalog.yaml.new` (temporary). Do NOT overwrite the existing one yet.

### Exploration depth (mandatory)

**Read [`exploration-depth-policy.md`](./exploration-depth-policy.md) in this skill directory** and apply throughout phase 1. It specifies walking Anthropic docs sub-pages, GitHub repo subdirectories (`claude-plugins-official/plugins/*`, `skills/skills/*`, `knowledge-work-plugins/plugins/*`), blog/news posts, and search results in full. Shallow exploration is the most common bug here.

### Dependency smoke-tests (run early in phase 1, before exhaustive investigation)

Before deep investigation, verify each declared dependency from our `plugin.json` is callable. Fail-soft per dep — continue refresh with a degraded fallback rather than aborting:

- **`claude-md-management` plugin** — check that it appears in the available skills list (its `claude-md-improver` skill should be invokable). If absent: log warning, flag `claude-md-management-unavailable` in `state.yaml > dependency_warnings`, and skip its usage during refresh.
- **`claude-code-setup` plugin** (`claude-automation-recommender` skill) — same check. If absent: flag `claude-automation-recommender-unavailable` and skip the cross-reference step during tool-finding.
- **`skill-creator` plugin** — check that its skills are listed and invokable. Needed for deep-mode custom generation (init phase 7d) and for refresh-time skill improvement/eval surfacing. If absent: flag `skill-creator-unavailable` and fall back to writing custom skills directly per Anthropic docs.

Surface any warnings in phase 5 summary so the user can resolve.

### Known integrations (mandatory each refresh)

- **`claude-automation-recommender`** (from `anthropics/claude-plugins-official/plugins/claude-code-setup`): invoke as one source input; dedupe with own findings (`cross-referenced-from:claude-automation-recommender`).
- **`claude-md-management`** and **`claude-code-setup`** are Tier 1 always-on plugin recommendations — verify on each refresh that they're still in our state and still endorsed by upstream.
- **`skill-creator`** (from `anthropics/skills/skills/skill-creator`): use when drafting any custom skill during deep-mode generation.

### Source quality, ranking, and recency (apply throughout phase 1)

**Read [`source-quality-policy.md`](./source-quality-policy.md) in this skill directory** and apply throughout phase 1. It defines the three-tier trust model, the recency filter, provenance tags, and ranking — same policy as `/agentic-bootstrap:init`.

## Phase 2 — Diff

Compare against:
- `state.yaml` — what's currently installed
- previous `catalog.yaml` — last run's findings

Categorize each diff:

- **New** — in new catalog, not in old, not in state
- **Updated** — same item, new version / info / capabilities
- **Outdated** — was recommended, now marked deprecated / superseded in catalog
- **Orphaned** — installed in state, but source no longer in catalog (404, removed, etc.)
- **Edit-conflict** — installed file's current SHA-256 hash doesn't match the hash in state → user edited it

For **edit-conflict** items: pause, show the diff, ask: `keep yours` / `take upstream` / `merge by hand`.

Also surface changes in `mechanisms_discovered` since the last run — e.g., a mechanism now deprecated, or a new one appeared. Adjust recommendations accordingly. If a previously-stable mechanism is now deprecated and you have installed items of that type, flag for user review.

## Phase 3 — Per-item confirmation

For each diff item, ask: `install` / `update` / `remove` / `skip` / `blacklist`. Saying "no" to everything is fine — that's the audit flow.

For each new MCP being installed: per-MCP permission confirmation as in init phase 9. **No Enter-through allowed for MCPs.**

## Phase 4 — Apply

Make the changes. Stream progress. Update file hashes in `state.yaml` for every touched file.

Replace `.claude/agentic/catalog.yaml` with `catalog.yaml.new`. Update `state.yaml`: new install set, current timestamps, current deep_mode value.

## Phase 5 — Summary + final check

Report: N installed, M updated, K removed, E edit-conflicts kept as user's, F install failures.

Pointers:
- `.claude/agentic/catalog.yaml` — latest investigation results
- `.claude/agentic/state.yaml` — what's installed now
- `.claude/agentic/sources.yaml` — customize future runs

**Then ask one last question before ending:**

> "One last check — anything you'd like to add, mention, change, or fix before we wrap up? You could:
> - Add or tweak a rule in `.claude/rules/`
> - Install or remove something I missed
> - Add a source to `sources.yaml` for the next refresh
> - Note something specific to revisit on the next refresh
>
> Or just say no — we're done."

If the user responds with a request, act on it:
- **Rule edit / add** → Edit the relevant `.claude/rules/<topic>.md`; recompute and update its hash in `state.yaml`
- **Install/remove** → execute the change (with per-MCP confirmation rule when applicable) and update `state.yaml`
- **Add source** → update `.claude/agentic/sources.yaml` (sources_extra / forced_install / blacklist / pinned / notes)
- **Note for future refresh** → add to `sources.yaml > notes` with a date and short description

After the request is handled (or the user declines), confirm and end.

## Behavior modes — emerge from how you answer

- **Refresh** — say yes to changes you want; no to others
- **Audit** — say no to everything; the diff itself is your report
- **Sync (catalog only)** — same as audit; the catalog gets refreshed regardless during phase 1

No separate commands needed.

## Error handling

- **No network during phase 1** → tell user; offer to retry; do NOT overwrite the existing catalog
- **State file corruption** → handled in pre-check
- **Install/update fails mid-apply** → continue with other items; record failures in state with error messages; surface in summary
- **Edit-conflict on every file** → user probably did a manual restructure; offer to "force overwrite all" or "skip all updates" as bulk actions
