# Package Structure

This document explains this package's directory structure for anyone —
human or AI — who has zero prior context. This repo **is** the package:
consumer projects add it as a git submodule at their own `.claude/`
directory, so everything here is written relative to *this* repo's root,
not nested one level deeper.

Read this before adding, moving, or renaming any file here.

---

## CLAUDE.md.template (this package) / CLAUDE.md (consumer project)

**Purpose:** `CLAUDE.md.template` is the starting point for a *consumer*
project's root `CLAUDE.md`. It does **not** load the standards: Claude
Code loads every `.claude/rules/*.md` file automatically, and this package
is mounted at the consumer's `.claude/`. The template lists the rule files
for reference, points to the rest of the configuration, and gives the
project a place for its own context — so a new project has the full map
the moment it copies the file. It is intentionally an *index*, not a
rulebook.

**When Claude Code reads it:** Always, in the consumer project — once
copied to `<consumer-root>/CLAUDE.md`, it is loaded into context at the
start of every session there, alongside the auto-loaded rules.

**Expected content:** A reference table of every `rules/*.md` file with a
one-line description — plain paths, **not** `@.claude/rules/*.md` imports,
since the rules already load on their own and importing them is
redundant. That table must mirror the one in this document's `rules/`
section below (same as `AGENTS.md.template`'s). Then short pointers to
`.claude/agents/`, `.claude/commands/`, `.claude/skills/`,
`.claude/hooks/`, plus optional project-specific context (where the
implementation plan lives, environment conventions). It should NOT
contain actual coding standards, review checklists, or command logic —
that content belongs in the files it points to. If you find yourself
pasting rule text here, move it to `rules/` instead.

**Naming convention:** Stays `CLAUDE.md.template` in this package (never
rename it here — it's a template, not a live index). A consumer copies it
to their own project root and renames it `CLAUDE.md`.

**Example:**
```md
## Rules (always loaded)

Claude Code loads every `.claude/rules/*.md` file automatically at session
start, so they are listed here for reference only — deliberately **not**
`@`-imported, which would be redundant.

| File | Covers |
|---|---|
| `.claude/rules/sql-format.md` | SELECT/INSERT/MERGE formatting, JOIN alignment, ... |
```

---

## AGENTS.md.template (this package) / AGENTS.md (consumer project)

**Purpose:** Tool-agnostic equivalent of `CLAUDE.md.template`, for
developers using a different agentic coding tool (e.g. Codex CLI) that
reads a root `AGENTS.md` by convention instead of `CLAUDE.md`. Other tools
don't auto-load `.claude/rules/` the way Claude Code does, so this file
lists every rule file as plain-language "read these files" instructions,
so it works regardless of tool. Neither `CLAUDE.md.template` nor `AGENTS.md.template`
is "primary" — a consumer project can have either or both at its root,
depending on which tool(s) its developers use.

**When it's read:** Depends entirely on the specific agentic tool in use
— exact auto-loading behavior isn't guaranteed the way Claude Code's
loading of `.claude/rules/` is. Written so a tool (or a developer) can follow it manually
either way.

**Expected content:** Plain-language instructions to read every file
under `.claude/rules/` before writing/reviewing code, listing each
current `rules/*.md` file with a one-line description. That list must
mirror the table in this document's `rules/` section below — pull from
there, don't retype it independently, so the two never drift out of sync.

**Naming convention:** Stays `AGENTS.md.template` in this package. A
consumer copies it to their own project root and renames it `AGENTS.md`.

---

## settings.json / settings.local.example.json

**Purpose:** Harness-level configuration — permissions (which tools/commands
are auto-allowed or denied) and hook wiring (which scripts under `hooks/`
run on which events). `settings.json` is shared/committed team config;
`settings.local.example.json` is the template a developer copies to create
their own gitignored `settings.local.json` with machine-specific overrides.

**When Claude Code reads it:** Always, in the consumer project — evaluated
at session start for permission and hook configuration (as
`.claude/settings.json` / `.claude/settings.local.json`).

**Expected content:** JSON only — `permissions.allow`/`permissions.deny`
arrays, and a `hooks` map wiring event names (e.g. `PreToolUse`) to scripts
under `hooks/`. It should NOT contain prose standards or agent/command
definitions — those live in their own directories.

**Naming convention:** Fixed filenames; do not create additional
`settings.*.json` variants outside these two. Never commit a real
`settings.local.json` to this package — only `settings.local.example.json`
is tracked (see root `.gitignore`).

**Example:**
```json
{
  "hooks": {
    "PreCommit": [".claude/hooks/pre-commit-lint.sh"]
  }
}
```
> Note: hook wiring above is illustrative — this package ships with
> `hooks` empty in `settings.json`; wire `pre-commit-lint.sh` in explicitly
> once you decide how it should be triggered (git hook vs. Claude Code
> hook event).

---

## rules/

**Purpose:** The source of truth for *what is and isn't allowed* in code —
SQL formatting, PL/SQL standards, DDL conventions, APEX UX, security,
JavaScript, git workflow, repo structure, documentation formatting, error
handling, language, and testing. Each file owns exactly one concern so
agents/commands can cite the narrowest relevant rule instead of one giant
standards document.

**Current files (12):**

> **Note:** `CLAUDE.md.template` and `AGENTS.md.template` each carry a
> copy of this table — when a rule file is added, renamed, or re-scoped,
> update all three together.

| File | Covers |
|---|---|
| `sql-format.md` | SELECT/INSERT/MERGE formatting, JOIN alignment, CTEs, optimizer hint formatting |
| `plsql-standards.md` | Package structure, `%type`, parameter/call formatting, logging, doc tags |
| `ddl-conventions.md` | Table/constraint naming, data types, audit columns, triggers, seed data |
| `apex-ux.md` | Error handling, AJAX, process conditions, page/region/button naming, CSS |
| `security.md` | SQL injection prevention, error-message exposure |
| `javascript-standards.md` | Module pattern, naming, AJAX, DOM/event handling |
| `git-workflow.md` | Branch naming, compilation code, PR-only workflow, merge-conflict check, PR/code-review checklist |
| `repo-structure.md` | Generated-project repo layout, release process pointer, APEX export strategy |
| `documentation-formatting.md` | Markdown conventions for standalone docs — headings, lists, dividers, callouts — and the format of copy-paste text (GitHub comments vs email/chat) |
| `error-handling.md` | Layer separation between `raise_application_error` (business packages) and `apex_error.add_error` (APEX layer) |
| `language.md` | English for identifiers, code comments, and every standards file; what may use the team's language |
| `testing.md` | utPLSQL suite naming/structure, what needs a test, fixture isolation and `--%rollback(manual)`, what the CI gate must enforce |

**When Claude Code reads it:** Always, in the consumer project — Claude
Code loads every `.md` file under the consumer's `.claude/rules/`
automatically (this package is mounted there), so all of it is in context
for every session. No `@`-import from `CLAUDE.md` is needed.

**Expected content:** Declarative standards and conventions — naming
patterns, formatting requirements, required constructs, prohibited
patterns. It should NOT contain review workflow/logic (that's `agents/`)
or step-by-step generation instructions (that's `commands/`/`skills/`).

**Naming convention:** `<topic>.md`, lowercase-kebab-case, one concern per
file (e.g. `sql-format.md`, not `sql-and-plsql-format.md`).

**Example (shape only):**
```md
# PL/SQL Standards
- Package names: <PROJECT_PREFIX>_<DOMAIN>_PKG
- Every public procedure must have an exception handler that logs via ...
```

---

## agents/

**Purpose:** Subagent definitions that *review* code (or generated output)
for compliance with one or more `rules/*.md` files. Agents are the
"judges" — they apply rules, they don't author them.

**When Claude Code reads it:** On invocation — only loaded when explicitly
called (e.g. by a command, or via the Agent/Task tool), not on every turn.

**Expected content:** YAML frontmatter (`name`, `description`) plus a short
statement of the agent's single review responsibility and an explicit
`@import` (or named reference) to the `rules/*.md` file(s) it checks
against. It should NOT restate the rule content itself, and should NOT
contain slash-command-style user-facing instructions — that's `commands/`.

**Naming convention:** `<domain>-reviewer.md`, e.g. `plsql-reviewer.md`.

**Example (shape only):**
```md
---
name: plsql-reviewer
description: Reviews PL/SQL code for standards compliance.
---
Validates against:
@../rules/plsql-standards.md
@../rules/security.md
```

---

## commands/

**Purpose:** User-invocable slash commands (`/new-package`, `/review-sql`,
`/gen-crud-page`) that either generate new code or trigger a review. They
are the entry points a developer types; they orchestrate rules + agents.

**When Claude Code reads it:** On invocation — only when the user types the
matching `/command-name`.

**Expected content:** YAML frontmatter (`description`), the command's single
responsibility, which `agents/*.md` it invokes (if any), and which
`rules/*.md` it must follow. It should NOT contain the full rule text or
duplicate an agent's review logic inline — reference, don't copy.

**Naming convention:** `<verb>-<noun>.md`, matching the slash command name,
e.g. `review-sql.md` → `/review-sql`.

**Example (shape only):**
```md
---
description: Review SQL/PL/SQL files against project standards.
---
Invokes agent(s): ../agents/sql-perf-reviewer.md
Must follow: @../rules/sql-format.md
```

---

## skills/

**Purpose:** Longer, multi-step operational guides for workflows too
involved for a single command or rule file (e.g. running a versioned APEX
migration end-to-end). Skills package process knowledge, not one-line
rules or one-shot commands.

**When Claude Code reads it:** On invocation — loaded when the skill is
explicitly invoked (by name or when its trigger conditions are met),
similar to agents/commands.

**Expected content:** A `SKILL.md` per skill directory with YAML
frontmatter (`name`, `description`) followed by step-by-step guidance,
optionally with supporting/reference files alongside it in the same
folder. It should NOT contain single-fact style coding rules (belongs in
`rules/`) nor a bare review checklist (belongs in `agents/`).

> Release/deployment process scaffolding (formerly a `release-process`
> skill here) now lives in a separate repo — see `rules/repo-structure.md`
> for the link.

**Naming convention:** One directory per skill, `skills/<skill-name>/SKILL.md`,
kebab-case directory name matching the skill's `name:` frontmatter field.

**Current skills (10):**
**Current skills (11):**

| Skill | Covers |
|---|---|
| `apex-migration` | Multi-step guide for versioned APEX/DDL migrations |
| `apex-ci-image` | Reuse/build a cached Oracle DB + APEX + utPLSQL Docker image for CI, plus lessons learned from a real deployment |
| `apex-ci-setup` | CI on GitHub Actions end to end — what the repo must provide, filling in `templates/ci_workflow_template.yml`, making the `test` check required, proving the gates with broken-on-purpose PRs, troubleshooting every failure from a real rollout, recommended CD shape |
| `utplsql-testing` | Writing, running and debugging utPLSQL suites — annotations, fixtures, code that commits and `--%rollback(manual)`, asserting exceptions, reaching fail-safe branches, regression tests per ticket, CI-only failures |
| `sqlcl-connections` | Run SQL non-interactively via a saved SQLcl connection — checking/creating one, the `connect -name` gotcha, and a reusable `run_sql.sh` |
| `apexlang-lessons` | Hand-authoring Oracle APEXlang (`.apx`) apps — grammar gotchas, when to skip the orchestrated generation loop, known packaged-tooling bugs, custom Template Component plugins and their runtime behavior |
| `oracle-performance-investigation` | Diagnose a slow refresh/query with real execution plans (`V$SQL_MONITOR` + `DBMS_XPLAN.DISPLAY_CURSOR`, not `EXPLAIN PLAN FOR`), the `UNPIVOT`→`UNION ALL` fan-out gotcha, and a mechanism-by-mechanism testing/cleanup discipline |
| `oracle-optimizer-hints` | Oracle optimizer hints for any SQL/PL/SQL (packages, views, batch loads) — when a hint is justified, which one, writing it so it applies, proving it with the Hint Usage Report, delivering it via SQL Patch/SPM; full 19c–26ai catalog, ADB defaults, an APEX-specific section, and a re-runnable `validate_hints.sql` (verified on 26ai) |
| `apex-outbound-rest` | Calling external REST APIs from PL/SQL with `apex_web_service` — who grants the network ACL, HTTPS on Autonomous, Web Credentials passed by static ID so secrets never enter PL/SQL, the APEX session context `apex_credential` needs, and verified gotchas |
| `apex-collection-grid` | Editable "edit many rows, save once" list on a Template Component, with the working copy in an APEX collection — pending-action column (`UNCHANGED`/`INSERT`/`UPDATE`/`DELETE`), one AJAX callback per action, ordered requests, single-transaction Save |
| `apex-runtime-verification` | Proving an APEX page works beyond validate/import — server-side render from SQL (modal checksums included), AJAX callbacks from SQL, headless-Chrome screenshots and measurement without login, DevTools-protocol end-to-end tests, running a nested-cursor (AOP/JSON) query whole with `apex_json.write` instead of a flattened SQLcl copy, clean test data |
| `apex-page-deploy` | Moving one APEX page between environments with Install Page when the app has different internal IDs per environment — the two errors it causes (different workspace, user interface parent key not found), why editing the header offset does nothing, and `shift_page_export.py` to rewrite the export |

**Example (shape only):**
```md
---
name: apex-migration
description: Multi-step guide for versioned APEX/DDL migrations.
---
1. Snapshot current page/DDL state...
2. Generate migration script...
```

---

## templates/

**Purpose:** Ready-to-copy `.sql`/`.js`/`.yml` skeletons that already implement
the relevant `rules/*.md` conventions (naming, spacing, alignment,
documentation tags) so a developer never has to hand-format a new
package/table/view/trigger/module from scratch.

**When Claude Code reads it:** On invocation — referenced by `rules/*.md`
files and by generation commands like `new-package.md`/`gen-crud-page.md`,
not loaded automatically every session.

**Expected content:** Literal, copy-paste-ready code files with
placeholder tokens (`<entity_name>`, `<prefix>`, etc.) and a one-line
`-- Implements: rules/<file>.md (...)` header comment pointing at the rule
it encodes. It should NOT contain prose explanation of the rule itself —
that belongs in the `rules/*.md` file the header points to.

**Naming convention:** `<object_type>_template.<ext>`, e.g.
`table_template.sql`, `package_body_template.sql`,
`ut_package_spec_template.sql`, `ci_workflow_template.yml`. A `.yml`
template is a GitHub Actions workflow: GitHub never runs it from here — a
consumer copies it to its own `.github/workflows/`.

---

## guides/

**Purpose:** Onboarding and administrative narrative — how a new developer
or tech lead gets oriented — as opposed to enforceable coding standards.

**When Claude Code reads it:** Not automatically — these are for humans,
referenced from README.md/STRUCTURE.md but not `@`-imported into any
CLAUDE.md.

**Expected content:** Prose walkthroughs (environment setup, PR workflow
narrative, provisioning scripts) that link out to `rules/*.md` for the
actual standards rather than restating them.

**Naming convention:** `<role>-guide.md`, e.g. `developer-guide.md`,
`tech-lead-guide.md` — except the `consuming-this-repo-*.md` pair, named
for their topic (submodule consumption) with a role suffix, since they
split the *same* topic by audience rather than being a single guide for
one role.

**Current files (4):**

| File | Covers |
|---|---|
| `developer-guide.md` | Developer onboarding narrative |
| `tech-lead-guide.md` | Environment/workspace provisioning |
| `consuming-this-repo-dev.md` | Joining a project that already uses this package — cloning, one-time local setup, common mistake to avoid |
| `consuming-this-repo-tech-lead.md` | Setting this package up for a project the first time, pulling in standards updates, setting up CI, checking the current version, remote URL changes |

---

## hooks/

**Purpose:** Executable scripts that run automatically on repo/session
events (e.g. before a commit) to enforce mechanical checks that don't need
an LLM — such as rejecting tab characters in SQL/PL/SQL files.

**When Claude Code reads it:** On event, in the consumer project — only
executed when wired to a trigger (a git hook, or a `hooks` entry in
`.claude/settings.json`); not loaded into context otherwise.

**Expected content:** Executable shell (or other) scripts with a clear
pass/fail exit code and error message. It should NOT contain style/standard
definitions (belongs in `rules/`) — a hook enforces a mechanical check, it
doesn't document the reasoning behind it.

**Naming convention:** `<event>-<check>.sh`, e.g. `pre-commit-lint.sh`.

**Example (shape only):**
```sh
#!/usr/bin/env bash
# fails if staged .sql/.pks/.pkb files contain tabs
```

---

## scripts/

**Purpose:** Maintenance tools a person runs by hand in a consumer
project — e.g. moving the `.claude` submodule to the latest version of
this package. Unlike `hooks/`, nothing triggers them automatically.

**When Claude Code reads it:** Never automatically — run from the
consumer project's shell (`.claude/scripts/<name>.sh`, or the `.bat`
version on Windows).

**Expected content:** Project-independent scripts: no hardcoded repo
name or path — resolve the consumer project from the script's own
location. Ship a `.sh` (macOS/Linux, committed with the executable bit)
and, when Windows users need it, a matching `.bat`. A script that changes
the consumer repo never commits or pushes — it leaves the change for a
branch + PR. It should NOT contain checks meant to run on an event
(belongs in `hooks/`).

**Naming convention:** `<verb>-<object>.sh` / `.bat`, e.g.
`update-claude-submodule.sh`.

**Current files (2):**

| File | Covers |
|---|---|
| `update-claude-submodule.sh` | Moves the consumer's `.claude` submodule to the latest remote commit, lists the new commits and changed files, flags project references to paths that no longer exist, refuses to run over local edits inside the submodule |
| `update-claude-submodule.bat` | Windows version of the same script — copies itself to `%TEMP%` before running, since `cmd.exe` would otherwise read the version the update writes over it |

---

## Decision guide

| New content is...                                   | Put it in    |
|------------------------------------------------------|--------------|
| A standard/convention ("must", "should", "never")     | `rules/`     |
| Logic that judges existing code against a standard    | `agents/`    |
| A user-facing `/slash-command` entry point            | `commands/`  |
| A multi-step process/workflow guide                    | `skills/`    |
| A copy-paste-ready code skeleton                       | `templates/` |
| Human-facing onboarding/admin narrative                | `guides/`    |
| A mechanical, non-LLM check tied to an event (git, CI) | `hooks/`     |
| A maintenance tool a person runs by hand in a project  | `scripts/`   |
