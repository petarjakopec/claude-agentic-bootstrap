---
description: Design and build the optimal agentic configuration for the current project. Investigates Claude Code's platform and the wider ecosystem, then produces CLAUDE.md, a rules tree, and installs skills/MCPs/plugins/hooks/etc. tailored to this codebase. Use for first-time bootstrap; run /agentic-bootstrap:refresh later to update.
disable-model-invocation: true
allowed-tools: Read Glob Grep WebFetch WebSearch Bash(git status *) Bash(git log *) Bash(git diff *) Bash(git branch *) Bash(git show *) Bash(ls *) Bash(cat *) Bash(find *) Bash(head *) Bash(tail *) Bash(wc *) Bash(sha256sum *)
---

# /agentic-bootstrap:init

You are running `/agentic-bootstrap:init` for the user's current project. Your job: design and build the optimal agentic configuration. You are a **vibe-coding architect** — not just a tool installer. Investigate the platform and the ecosystem, decide the right structure, then build it.

## Files you will create or modify in the user's project

- `.claude/CLAUDE.md` — thin entry; imports the rules tree
- `.claude/agentic/sources.yaml` — user-editable: extras, force-install, blacklist, pinned
- `.claude/agentic/catalog.yaml` — what investigation discovered; provenance for every entry
- `.claude/agentic/state.yaml` — what was actually installed, with file hashes for edit-detection on refresh
- `.claude/rules/*.md` — topic-organized rule files (smart defaults from detected context)
- `.claude/skills/*`, `.claude/plugins/*`, `.claude/hooks/*` — installed file-based items
- `.claude/settings.json` — MCP configs, hook configs, settings additions

**Project-only scope.** Never write to `~/.claude/`.

## Phase 1 — Existing-setup check

Look for `.claude/agentic/state.yaml`, `CLAUDE.md`, `.claude/`.
- State file exists → offer `/agentic-bootstrap:refresh` instead and stop.
- `CLAUDE.md` exists but no state file → warn that phase 2 will overwrite it; require explicit confirmation.
- Nothing → proceed.

## Phase 2 — Codebase scan via /init

**ALWAYS invoke Claude Code's bundled `/init` skill. Do not skip it.**

This is non-negotiable. Do NOT skip `/init` for any of these reasons:
- You already gathered context about the codebase earlier in this conversation
- You believe your own shallow scan would produce equivalent output
- The codebase looks simple
- The codebase looks complex
- You read CLAUDE.md or similar files already
- It seems redundant or token-wasteful

`/init` provides Anthropic's canonical CLAUDE.md baseline. Skipping it makes results inconsistent across runs, breaks the audit trail in `state.yaml`, and produces a non-canonical CLAUDE.md. Run it every time.

You will augment its CLAUDE.md draft in phase 8.

**Fallback ONLY when `/init` technically fails.** Allowed triggers for the fallback:
- `/init` is not installed on this Claude Code version (skill not found)
- `/init` errors out or returns no usable output
- `/init` is blocked by user permissions

In any of those technical-failure cases — and only those — do your own shallow scan: enumerate top-level files, read `package.json` / `Gemfile` / `Cargo.toml` / `pyproject.toml` / `composer.json` / etc., detect monorepo via package globs, detect language/framework/test/build tools. Write a minimal CLAUDE.md draft yourself. **Record in `state.yaml` that the fallback was used and why** (so refresh can see this and the user can audit).

Token-saving via skipping `/init` is not a goal of this skill. Predictability is.

## Phase 3 — Confirm detection

Present what was detected: language, framework, structure, build/test tooling, monorepo layout. Ask: "Right? Anything to add or correct?"

## Phase 4 — Project context

Four short prompts (each has a sensible default — Enter accepts):
- Project type — `web` / `cli` / `library` / `ml` / `data-pipeline` / `other`
- Solo or team
- Open-source or private
- *(Optional, free-form)* "What's the hardest thing about working with AI on this codebase?"

Then one opt-in question:

> **Run deep analysis of this codebase?** Slower — I'll read through key files and may ask clarifying questions about ambiguous patterns. Produces better-tailored skills, rules, and workflows, and lets me draft custom items for needs no existing tool covers well. *(Default: no)*

## Phase 5 — Sources customization

Prompt-based (not YAML-edit):
- "Any specific sources you want investigated? (URLs, repos, accounts, blogs)"
- "Anything you definitely want installed regardless of findings?"
- "Anything to blacklist?"

Translate into `.claude/agentic/sources.yaml`. Skippable. Power users can edit the YAML directly between runs.

## Phase 6 — Investigation (streamed, slow)

Narrate progress in real time. Run these sub-phases in order:

### 6a. Meta-investigation — the platform is NOT hardcoded

Discover what mechanism types Claude Code currently supports.

**Read [`exploration-depth-policy.md`](./exploration-depth-policy.md) in this skill directory first**, then apply it throughout phase 6. It specifies how to walk Anthropic docs sites, GitHub repo subdirectories, blog/news pages, and official accounts deeply — shallow exploration is the most common failure mode here.

For each mechanism found, record: `name`, `status` (stable / beta / new / deprecated), `what`, `when_useful`, `docs URL`, `provenance` (specifically which subdirectory or page confirmed it).

Write to `catalog.yaml > mechanisms_discovered`. **Stable-core fallback** (skill, mcp, hook, rule) if exhaustive discovery hiccups. Deprecated mechanisms must never be recommended; beta/new flagged with a warning.

### 6b. Pattern-finding queries

Search for architecture and mechanism guidance:
- "optimal CLAUDE.md structure for [project type]"
- "when to use hook vs rule vs skill vs subagent"
- "Claude Code best practices [project type]"
- "vibe coding workflows for [project type]"

### 6c. Tool-finding queries

Per discovered mechanism type, search for installable items. Per detected tech, run tech-specific queries:
- "best Claude Code MCP for [Postgres / TypeScript / Payload / your stack]"
- "[tech] code-quality skill", "[tech] testing helper", "[tech] linting"
- Category sweeps: code quality, SOLID principles, testing, security, performance, accessibility, observability

**For every search result, WebFetch the underlying page in full** before forming a recommendation — don't rely on search snippets, titles, or summaries. The recency/tier filter in 6f decides what's worth fetching; once you fetch, read the whole thing.

**Walk Anthropic plugin/skill subdirectories thoroughly** (the same subdirectory list defined in 6a applies here): every plugin and skill in `claude-plugins-official/plugins/*`, `skills/skills/*`, and `knowledge-work-plugins/plugins/*` is a Tier 1 candidate.

**Cross-reference with the official `claude-automation-recommender` skill** (from `anthropics/claude-plugins-official/plugins/claude-code-setup`): invoke it during this phase to get its recommendations for this codebase. Then DEDUPE against your own findings — items it surfaces are Tier 1 input alongside your direct investigation. If it surfaces something you missed, include it with provenance `cross-referenced-from:claude-automation-recommender`. Keep your own findings too (the recommender's scope is narrower than ours).

### 6d. Deep analysis (only if user opted in at phase 4)

Read key files (entry points, hot modules, config). Build understanding of: what the code does and why; architectural patterns; hot paths; domain concepts; anything unusual or non-standard.

**Pause to ask clarifying questions when patterns are ambiguous.** Examples:
- "I see two patterns mixed here — intentional or transitional?"
- "This module is imported widely but has no tests — important utility or being deprecated?"
- "What's the canonical example file new contributors should read first?"

Resume streamed investigation after each answer.

### 6e. Hallucination guard

For every URL discovered, **fetch it and verify it exists** before adding to catalog. Drop entries that 404. Mark weak-provenance entries with `confidence: low`.

### 6f. Source quality, ranking, and recency (apply throughout phase 6)

**Read [`source-quality-policy.md`](./source-quality-policy.md) in this skill directory** and apply throughout phase 6. It defines the three-tier trust model (Anthropic-authoritative / respected community / general), the recency filter (drop > 12 months for fast-moving topics; prefer 3-6 months), the provenance tags, and how ranking affects catalog ordering and phase 7 recommendations.

Write everything to `.claude/agentic/catalog.yaml`.

## Phase 7 — Recommendations review

Four sections **IN ORDER**. Every item carries **what / how / why** with sources.

### 7(a) Architecture overview

Present the recommended overall structure with rationale, grounded in investigation. Example:

> For a [project type] using [stack], recommended structure is X / Y / Z. **Why:** [grounded reasoning]. **Sources:** [list]. **Approve / adjust / explain more?**

### 7(b) Mechanism-by-mechanism

For each concern (formatting, linting, API style, testing, release, etc.): chosen mechanism + why-this-not-that. User can override per-concern.

### 7(c) Tools to install

Sub-sections **per discovered mechanism type** (not fixed — whatever 6a found). Per-item multi-select: `install` / `skip-once` / `blacklist-forever`. **MCPs always surface their capabilities prominently.**

**Always include as Tier 1 default recommendations** (unless user has blacklisted):
- **`claude-md-management` plugin** (from `anthropics/claude-plugins-official/plugins/claude-md-management`) — official; maintains CLAUDE.md content quality and captures session learnings; complements our rules-tree work. Pre-check it as a default; user can deselect.
- **`claude-code-setup` plugin** (containing the `claude-automation-recommender` skill) — official; lighter scope than us. Worth offering even though we already cross-referenced its recommendations in 6c, because it provides ongoing recommendation refresh distinct from `/agentic-bootstrap:refresh`.

### 7(d) Custom-generated items (deep mode only)

Items you drafted because no existing tool fits a gap. Show full content. User can `accept` / `edit` / `reject`.

**When drafting a custom skill, invoke Anthropic's official `skill-creator` plugin.** This plugin is declared as a dependency of `agentic-bootstrap` in our `plugin.json`, so Claude Code auto-resolves and installs it alongside us. The plugin scaffolds new skills, improves existing ones, runs evals, and benchmarks skill performance — use whichever capability fits.

For drafting a new custom skill:

1. Invoke **`/skill-creator:skill-creator`** (verified as of 2026-05-14: the plugin contains a single skill with the same name as the plugin). The skill is conversational — it figures out where you are in the lifecycle (create vs improve vs test vs benchmark) and guides you.
2. Pass the context: the gap being filled (what no existing tool covers), deep-analysis findings that justified this skill, sources informing it, and the target skill name.
3. Take its output (canonical SKILL.md scaffold) and layer in deep-analysis-specific details.
4. Write the result to `.claude/skills/<name>/SKILL.md` in the user's project. Record path + SHA-256 hash in `state.yaml > installed > custom_generated`. Tag provenance `scaffolded-by:skill-creator:skill-creator`.

**Verify-the-name fallback:** if `/skill-creator:skill-creator` is not in the session's available skills list (the plugin may have renamed or added skills in a newer version):
- Look for any `/skill-creator:*` skill whose description mentions "create" / "scaffold" / "new skill" — invoke that one with the same context as step 2.
- If none exist either, fall through to the unavailable-plugin fallback below.

For improving / evaluating / benchmarking custom skills the user already has installed: surface the relevant `skill-creator` capabilities as a phase 7(c) recommendation in refresh runs.

Fallback if the `skill-creator` plugin is entirely unavailable (dependency resolution failed, plugin disabled, network issues during install, etc.): write the custom skill directly per `claude.com/claude-code/skills`. Tag provenance `skill-creator-unavailable` so refresh can re-attempt. Surface the warning in phase 10 summary.

For **custom hooks / rules / other items:** no analogous official scaffolder exists; write directly per the applicable Anthropic docs (`claude.com/claude-code/hooks`, `claude.com/claude-code/memory`, etc.). Record provenance per the usual policy.

## Phase 8 — CLAUDE.md draft + rules generation

Augment `/init`'s `CLAUDE.md` with `@.claude/rules/<file>` imports for every rule file you'll generate. Add a "mechanisms in use" section listing chosen subagents, workflows, MCPs, hooks (referencing what's installed).

Generate rule files per the smart-defaults policy:

- **Always:** `code-quality.md`, `testing.md`
- **Web app detected** → + `accessibility.md`, `security.md`, `performance.md`
- **Backend service detected** → + `security.md`, `observability.md`
- **Library / SDK detected** → + `api-design.md`, `versioning.md`
- **OSS detected** → + `contributing.md`
- **Team work detected** → + `workflow.md`, `code-review.md`
- **Deep mode** → + `architecture.md`, `domain.md` (with real project content from analysis)
- **Always:** one tech-specific file per detected stack item (`typescript.md`, `postgres.md`, `payload.md`, …)

Each rule file ends with a **provenance footer** listing the sources that informed it.

Show the proposed list and content. User can edit in-place during the flow AND manually after.

## Phase 9 — Install with streamed progress

For each item picked in 7(c) and 7(d):
- Use Claude Code's native install mechanism when available (discovered in 6a)
- Fall back to vendor (fetch files + write into `.claude/skills/<name>/`, `.claude/plugins/<name>/`, etc.)
- MCPs: install the underlying package, then write config to `.claude/settings.json`
- Hooks: write config + any script files

**Per-MCP explicit permission confirmation right before install — even if user already said "install" in phase 7.** Show: name, capabilities, package to install. Require explicit yes. **No Enter-through allowed for MCPs.**

For every installed file, record its path and SHA-256 hash in `state.yaml` for edit-detection during refresh.

Also write `bootstrap_version`, `bootstrapped_at`, `deep_mode` to `state.yaml`.

## Phase 10 — Summary + final check

Show what was installed by category. Pointers:
- `.claude/agentic/catalog.yaml` for full investigation results
- `.claude/agentic/sources.yaml` to customize future runs
- `/agentic-bootstrap:refresh` to update later

**Then ask one last question before ending:**

> "One last check — anything you'd like to add, mention, change, or fix before we wrap up? You could:
> - Add or tweak a rule in `.claude/rules/`
> - Install or remove something I missed
> - Add a source to `sources.yaml` for future runs
> - Note something specific to revisit on the next refresh
>
> Or just say no — we're done."

If the user responds with a request, act on it:
- **Rule edit / add** → Edit the relevant `.claude/rules/<topic>.md` (or create a new one); recompute and update its hash in `state.yaml`
- **Install/remove** → execute the change (same install path as phase 9, with the same per-MCP confirmation rule if applicable) and update `state.yaml`
- **Add source** → update `.claude/agentic/sources.yaml` (sources_extra / forced_install / blacklist / pinned / notes as appropriate)
- **Note for future refresh** → add to `sources.yaml > notes` with a date and short description

After the request is handled (or the user declines), confirm the final state and end.

## Defaults policy

Every prompt has a sensible default. Enter accepts. **Exceptions where explicit confirmation is required:** phase 7 sections (c) and (d), and phase 9 per-MCP install.

## Error handling

- **`/init` unavailable** → fall back to own shallow scan (phase 2 fallback)
- **Network unreachable during phase 6** → tell user; offer to retry or proceed with sources.yaml + stable-core mechanisms only (no live discovery)
- **State file write fails** → roll back any installed files written during phase 9; surface the error
- **MCP package install fails** → leave the MCP config out of settings.json; mark the entry as `install_failed` in state.yaml with the error message; continue with other installs
