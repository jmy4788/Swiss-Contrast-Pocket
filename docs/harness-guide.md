# AI Coding Agent Context & Harness Specification (`AGENTS.md` & `opencode.jsonc`)

Empirical guidelines and actionable refactoring specifications for configuring repository-level agent instructions (`AGENTS.md`) and deterministic execution harnesses (`opencode.jsonc`).

---

## 1. Empirical Findings: Why Over-Constraining Degrades Performance

Recent large-scale benchmarks—most notably the ETH Zurich & LogicStar.ai study (*Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?*, Gloaguen et al.) and subsequent rule-polarity evaluations—demonstrate that bulky rulebooks actively harm coding agents:

1. **Auto-Generated Context Files Hurt Success Rates (`-3%` Avg):**
   * Context files generated via `/init` or LLM summarization reduce task resolution rates by ~3% compared to having **no context file at all**, while human-written files yield only ~4% average improvement.
   * Regardless of outcome, static context files increase reasoning token expenditure and inference costs by **20%+** on every session.
2. **Codebase Maps Do Not Speed Up Navigation:**
   * Trajectory analysis confirms that static directory trees and architectural overviews in `AGENTS.md` do **not** help agents locate target files faster than native `glob`/`grep` exploration. Instead, duplicating existing `README.md` or code structure triggers over-exploration and stale-context hallucination loops.
3. **Rule Polarity Paradox (Guardrails Beat Guidance):**
   * **Open-ended positive directives** (*"Write clean code, extract typed helpers, apply design patterns"*) inflate thinking loops and provoke unrequested refactoring across untouched files ("boondoggles").
   * **Negative boundary constraints** (*"Do not modify files outside `src/billing/`"*, *"Do not add new abstraction layers"*) bound the blast radius without impairing problem-solving reasoning.
4. **The ~300-Line Attention Cliff & Catastrophic Remembering:**
   * Appending a new rule after every mistake bloats `AGENTS.md` over time. Past **~300–500 lines**, attention dilution causes **rule loss**—critical build or safety constraints begin competing with minor stylistic preferences and get silently dropped.
5. **The Hidden MCP Token Tax (`30–50%` Context Loss):**
   * Every enabled MCP server injects its full tool JSON schemas into the prompt on **every turn**, even when unused. Enabling multiple global MCP servers can consume 30–50% of the active context window before the first user prompt.

---

## 2. Core Design Philosophy: Persuasion vs. Enforcement

> **Principle:** Build **deterministic guardrails** in the harness (`opencode.jsonc`), keep only **non-discoverable tribal knowledge** in context (`AGENTS.md`), and delegate syntax/style entirely to automated tooling.

### The 3-Step Rule Triage Filter
Before adding any rule to a repository, pass it through these three gates in order:

1. **Can a Linter, Formatter, Typechecker, or CI test enforce this?**
   * *Examples:* Quotes, indentation, import sorting, naming conventions, strict types.
   * **Action:** Put it in ESLint / Biome / Prettier / Ruff / `tsconfig.json`. **Delete from both `AGENTS.md` and `opencode.jsonc`.**
2. **Is it a hard security boundary, destructive command limit, or model routing policy?**
   * *Examples:* Blocking `.env` edits, preventing `git push`, making a reviewer read-only, routing utility tasks to a fast model.
   * **Action:** Enforce deterministically in **`opencode.jsonc`** (`permissions`, `agents`, `small_model`). Prompt text fails probabilistically on edge cases; harness rules do not.
3. **Can the agent infer this within 5 seconds of scanning the repository?**
   * *Examples:* Standard framework idioms, folder layout, `package.json` dependencies, content already in `README.md`.
   * **Action:** **Delete it.** Only what survives all three gates belongs in **`AGENTS.md`**.

| Layer | File | Responsibility | Target Budget |
| :--- | :--- | :--- | :--- |
| **Infrastructure & Physics** | `opencode.jsonc` | Hard permissions (`allow`/`ask`/`deny`), model tiering, subagent isolation, local MCP scoping, context compaction | Global minimal; project-scoped overrides |
| **Ambient Tribal Knowledge** | `AGENTS.md` | Non-standard build/test commands, hidden repo gotchas, conditional pointers to deep docs | **60–150 lines** (Hard cap: `< 250` lines) |
| **On-Demand Procedures** | `skills/` or `docs/*.md` | Domain-specific workflows (DB migrations, release checklists, UI specs) loaded **only when relevant** | Loaded lazily on demand (`0` idle tokens) |

---

## 3. `AGENTS.md` Specification (Lean Context Layer)

### What to Strip Out Immediately
* Directory trees and module-by-module summaries.
* Generic engineering advice (*"Write maintainable code"*, *"Handle edge cases"*, *"Follow SOLID"*).
* Code style rules already covered (or coverable) by linters/formatters.
* Copy-pasted API docs or long checklists (move to `docs/` or `.opencode/skills/` and link conditionally).
* Obsolete paths, deprecated scripts, or historical migration notes.

### What to Keep
1. **Exact Non-Standard Toolchain Commands:** Specific package managers, test runners, or flags that deviate from defaults (e.g., `uv run pytest -q` instead of `pytest`, single-test execution flags).
2. **Non-Obvious Gotchas & Off-Limits Generated Code:** Files generated by codegen/ORM/protobuf that must never be hand-edited, required env flags for local tests, or subtle architectural invariants.
3. **Conditional Lazy-Loading Pointers:** One-line `When X -> Read Y` triggers instead of inline walls of text.

### Reference Template (`AGENTS.md`, ~45 Lines)
```markdown
# Project Agent Guidelines

## Toolchain & Verification Commands
- Install / Sync: `pnpm install --frozen-lockfile`
- Typecheck (run before finishing): `pnpm typecheck`
- Single Test (prefer over full suite): `pnpm vitest run <path/to/file.test.ts>`
- DB Schema Regen: `pnpm db:generate` (required after editing `prisma/schema.prisma`)

## Hard Boundaries & Gotchas
- NEVER hand-edit files under `src/generated/` or `openapi/client/`; modify the source schema and run codegen.
- Do not introduce new runtime dependencies without explicit user approval.
- Keep diffs scoped strictly to the requested task; do not opportunistically refactor adjacent files.
- All external HTTP calls in `src/services/` must pass through `src/lib/httpClient.ts` for retry/timeout telemetry.

## Conditional Context (Read ONLY When Applicable)
- Database migrations or schema changes -> Read `docs/db-migrations.md` first.
- Authentication / RBAC changes -> Read `docs/auth-model.md` first.
- UI / Dashboard HTML reports -> Follow `Design.md` and tokens in `design-tokens.css`.
```

---

## 4. `opencode.jsonc` Specification (Deterministic Harness Layer)

### Critical Schema Trap Warning (Preventing Silent Ignores)
OpenCode has **two configuration schema generations** in active circulation, plus common copy-paste traps from other tools:

1. **NEVER use `"mcpServers"`:** That key belongs to Claude Desktop / Cursor. OpenCode silently ignores it without throwing an error, leaving the agent with zero MCP tools. Always use `"mcp"`.
2. **Match Schema Keys to the Installed OpenCode Version:** Mixing V1 (legacy) and V2 (current `https://opencode.ai/config.json`) keys—such as plural vs. singular `permissions`/`permission` or `agents`/`agent`—can cause rules to be silently ignored. Always verify the installed binary (`opencode --version` or editor `$schema` validation) before writing config.

| Feature | Current Schema (V2 · `opencode.ai/config.json`) | Legacy Schema (V1 · Older Releases) |
| :--- | :--- | :--- |
| **Root / Agent Permissions** | `"permissions": [ { "action", "resource", "effect" } ]` *(ordered array, last-match-wins)* | `"permission": { "edit": "ask", "bash": { ... } }` *(object map)* |
| **Agent Overrides** | `"agents": { "<name>": { "system": "...", "permissions": [...] } }` | `"agent": { "<name>": { "prompt": "...", "permission": {...} } }` |
| **MCP Declaration** | `"mcp": { "servers": { "<name>": { "type": "local", "command": [...], "disabled": false } } }` | `"mcp": { "<name>": { "type": "local", "command": [...], "enabled": true } }` |
| **Context Hygiene** | `"compaction": { "auto": true, "keep": { "tokens": 20000 }, "buffer": 20000 }` + `"tool_output"` | `"compaction": { "auto": true, "prune": true }` |

### Four Core Harness Practices
1. **Tiered Model Routing (`model` + `small_model`):** Pair a high-reasoning frontier `model` for planning/coding with a fast, low-cost `small_model` for titles, summaries, and lightweight background steps.
2. **Ordered Firewall Permissions (Last-Match-Wins):** Set safe defaults first (`allow` read-only diagnostics, `ask` general shell/edits), then place explicit `deny` rules last for secrets (`.env*`), destructive commands (`rm -rf *`), or unapproved remote mutations (`git push *`).
3. **Role-Isolated Subagents:** Define read-only `reviewer` or `explorer` subagents with `edit`/`write` set to `deny` at the harness level instead of begging them in prompts not to edit files.
4. **Zero-Bloat MCP & Output Truncation:** Keep `~/.config/opencode/opencode.jsonc` free of heavy MCP servers. Declare MCP servers only in repositories that need them, keep optional servers `disabled: true` (`enabled: false` in V1) by default, and cap `tool_output` so huge log dumps are saved to disk rather than flooding context.

### Reference Template A — Current Schema (V2)
```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // 1. Dual-Model Routing: Frontier reasoner + fast utility worker
  "model": "<provider>/<frontier-reasoning-model>",
  "small_model": "<provider>/<fast-lightweight-model>",

  // 2. Context Hygiene: Automatic compaction & oversized tool output truncation
  "compaction": {
    "auto": true,
    "background": true,
    "keep": { "tokens": 20000 },
    "buffer": 20000
  },
  "tool_output": {
    "max_lines": 1500,
    "max_bytes": 40960
  },

  // 3. Ambient Instructions & On-Demand Skills (avoid stuffing long docs into instructions)
  "instructions": ["AGENTS.md"],
  "skills": [".opencode/skills"],

  // 4. Deterministic Firewall (Ordered rules: last matching rule wins)
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status*", "effect": "allow" },
    { "action": "shell", "resource": "git diff*", "effect": "allow" },
    { "action": "shell", "resource": "git log*", "effect": "allow" },
    { "action": "shell", "resource": "git push*", "effect": "deny" },
    { "action": "shell", "resource": "rm -rf *", "effect": "deny" },
    { "action": "edit", "resource": ".env*", "effect": "deny" },
    { "action": "edit", "resource": "src/generated/*", "effect": "deny" }
  ],

  // 5. Role-Based Subagent Isolation (Enforced read-only reviewer)
  "agents": {
    "reviewer": {
      "description": "Read-only code reviewer focusing on regressions, security, and edge cases",
      "mode": "subagent",
      "steps": 25,
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "write", "resource": "*", "effect": "deny" },
        { "action": "shell", "resource": "*", "effect": "deny" },
        { "action": "shell", "resource": "git diff*", "effect": "allow" }
      ]
    }
  },

  // 6. Project-Scoped MCP Only (Keep unused servers disabled to avoid the 30-50% schema token tax)
  "mcp": {
    "servers": {
      // Enable ONLY servers actively required by this repository
      // "project-db": {
      //   "type": "local",
      //   "command": ["npx", "-y", "@modelcontextprotocol/server-postgres"],
      //   "disabled": true
      // }
    }
  }
}
```

### Reference Template B — Legacy Schema Fallback (V1)
Use this structure **only** if the target environment runs an older OpenCode release whose schema uses singular `permission` / `agent` and `compaction.prune`:
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "<provider>/<frontier-reasoning-model>",
  "small_model": "<provider>/<fast-lightweight-model>",
  "instructions": ["AGENTS.md"],
  "compaction": {
    "auto": true,
    "prune": true
  },
  "permission": {
    "edit": "ask",
    "write": "ask",
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "git diff*": "allow",
      "git push*": "deny",
      "rm -rf *": "deny"
    }
  },
  "agent": {
    "reviewer": {
      "description": "Read-only code reviewer focusing on regressions and edge cases",
      "mode": "subagent",
      "permission": {
        "edit": "deny",
        "write": "deny",
        "bash": "deny"
      }
    }
  },
  "mcp": {}
}
```

---

## 5. AI Agent Execution Playbook (Drop-In Refactoring Prompt)

When asked to apply this document to a target repository or workstation, the AI coding agent **MUST execute the following 5-step protocol in order**:

1. **Step 1 — Environment & Schema Audit:**
   * Inspect existing global (`~/.config/opencode/opencode.json*`) and project-local (`opencode.json*`, `.opencode/`, `AGENTS.md`, `CLAUDE.md`, linter configs) files.
   * Detect the installed OpenCode version/schema (check existing valid keys, `opencode --version`, or local schema validation) to select **V2** vs. **V1** syntax accurately. Flag any silently ignored keys (such as `mcpServers` or mismatched singular/plural `permission`/`permissions`).
2. **Step 2 — Triage Existing `AGENTS.md` Line-by-Line:**
   * Classify every section in the current `AGENTS.md` into four buckets:
     * `[DELETE]`: Directory trees, codebase overviews, `README.md` duplicates, generic "write clean code" fluff, or stale instructions.
     * `[TOOLING]`: Formatting/syntax rules already handled (or better handled) by the repo's linter/formatter.
     * `[HARNESS -> opencode.jsonc]`: Hard file/command prohibitions, read-only role restrictions, model routing.
     * `[LAZY-LOAD -> docs/ or .opencode/skills/]`: Detailed domain workflows (> 20 lines) needed only for specific subtasks.
     * `[KEEP -> AGENTS.md]`: Non-standard build/test commands, hidden gotchas, blast-radius guardrails, and 1-line conditional pointers.
3. **Step 3 — Harden `opencode.jsonc` & Cut MCP Bloat:**
   * Preserve existing provider/endpoint/auth settings (`provider`/`providers`, internal model IDs, custom headers) untouched!
   * Configure `model` + `small_model` (using only models available in the current provider config), enable `compaction` (and `tool_output` if V2), migrate hard prohibitions into `permissions`/`permission`, isolate read-only subagents, and disable or local-scope non-essential MCP servers.
4. **Step 4 — Rewrite Lean `AGENTS.md` (`<= 150` Lines):**
   * Rewrite `AGENTS.md` to contain **only** verified commands, non-obvious gotchas, negative scope guardrails, and conditional pointers to extracted `docs/` or `skills/` files. Verify every command and file path mentioned actually exists in the repository.
5. **Step 5 — Output Audit Summary:**
   * Report: (a) before/after line count and estimated per-turn token savings, (b) rules migrated from prompt text to `opencode.jsonc` permissions, (c) MCP servers pruned/disabled, and (d) any extracted on-demand docs/skills.
