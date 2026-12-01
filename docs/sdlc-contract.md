# The `.sdlc/` Contract

## Purpose

The `.sdlc/` folder at the root of a repository (`git rev-parse --show-toplevel`; in a worktree, that is the worktree) is the declarative boundary between **repository structure** and **workflow execution** (skills, agents, CI, or GitHub Apps).

Everything that differs per repo — its role, GitHub identifiers, documentation folders, architecture layers, quality gates, and multi-repo routing — lives here and never inside skills or workflows.

**Design rules:**
- **Never guess, never fall back across repos.** If a required file or key is missing, consumers stop and report the repo is unconfigured rather than inventing values.
- **Hot vs. cold context separation.** Files read automatically on every session (`CLAUDE.md`, `sdlc-config.yml`, active plan index, narrow `specs/`) stay small and strictly current-state. Historical logs, retired plans, decision archives, and non-Markdown artifacts remain preserved in git as cold records read only on demand.
- **Workflow-independent structure core.** Repo role, folder layout, multi-repo links, and quality gates live independently from execution-specific blocks (`implement`, `prototype`, `review`), so skills, agents, and GitHub Apps can evolve without restructuring repositories.

---

## Repository Roles

Every repository declares one `role` in `.sdlc/sdlc-config.yml`:

| Role | What it is | Typical contents |
|---|---|---|
| `project` | Umbrella / management repo (no application code) | `plans/`, `wiki/` (human functional docs + unified `decisions/`), `.sdlc/repos.yml`, optional project board home |
| `target` | Managed repo paired with a `project` repo (code, operations, IaC/deployment, CLI, docs) | Implementation + tests (or runbooks/IaC), lean docstrings, modular `specs/`, `project_repo` pointer back to the `project` repo |
| `standalone` | Single-repo setup combining `project` and `target` in one repository | All four folder roles cleanly separated at top level (`plans/`, `docs/decisions/`, `specs/`, optional `wiki/`) |

> **Recommended default for growing systems:** separate `project` + `target` repo(s) so planning history, retired plans, and prototype artifacts never touch code-repo history, CI triggers, or agent coding context — while keeping `standalone` first-class for small tools, libraries, and open-source repos.

---

## Files in `.sdlc/` and `.github/`

| File | Required? | Purpose | If missing |
|---|---|---|---|
| `.sdlc/sdlc-config.yml` | **Yes (always)** | Machine-readable contract: `role`, GitHub IDs, `folders`, optional `project_repo`, `wiki_sync`, `quality_gates`, and workflow blocks | Consumers stop ("repo isn't configured") |
| `.sdlc/repos.yml` | **Yes when `role: project`**; absent otherwise | Manifest of managed sibling repos (`role: target \| tooling`) | Treated as non-umbrella (`standalone` or `target`) |
| `.sdlc/repo-structure.md` | **Yes for code/IaC/ops repos**; optional for pure `project` repos | Architecture layers, dependency rule, code/test paths, entry points, data at rest | Planning/slicing stops for code repos; other tools fall back with reduced accuracy |
| `.sdlc/tooling.md` | Recommended (code/IaC repos) | Fresh-worktree dependency setup, run/query commands, required tools, env var names (never values) | Fresh worktrees may fail to run gates |
| `.sdlc/quality-gates.md` | Recommended | CI alignment, SAST location, human merge requirements | Reviewers assume CI gates lint/types/tests; SAST location unknown |
| `.github/workflows/wiki-sync.yml` | Optional | Mirrors `folders.user_docs` to the GitHub Wiki (optionally auto-generating `_Sidebar.md`) | `user_docs` is not mirrored to the GitHub Wiki |
| `.github/ISSUE_TEMPLATE/*.yml` & `config.yml` | Recommended | Structured GitHub Issue Forms matching the canonical issue schema for this repo's `role` | Humans/agents fall back to free-form issues |
| `.github/pull_request_template.md` | Recommended (`target` & `standalone`) | Standard PR summary, `Closes #`, spec/doc check, and quality-gate table | Free-form PR descriptions |

---

## Documentation Folders (`folders` in `sdlc-config.yml`)

All documentation paths are declared once in `sdlc-config.yml` under `folders` as paths relative to the repo root without a trailing slash, or `null` if the repo does not carry that folder. Tools never hardcode folder paths.

### Role Defaults

| Key | `standalone` | `project` | `target` (code / IaC) | `target` (ops) |
|---|---|---|---|---|
| `folders.plans` | `plans` | `plans` | `null` | `null` |
| `folders.decisions` | `docs/decisions` | `wiki/decisions` | `null` | `null` |
| `folders.specs` | `specs` | `null` | `specs` | `null` |
| `folders.user_docs` | `wiki` | `wiki` | `null` *(or `wiki` if standalone product)* | `null` |

### Folder Contracts

#### 1. `plans` — Hot/Cold Planning Workspace (detached from `user_docs`)
Plans always live outside `user_docs`/`wiki` so retired plans and non-Markdown artifacts never clutter published human docs or agent coding context.

```text
<plans>/
├── active/
│   └── <NN>-<slug>/
│       ├── 0-plan_map.md       # HOT: ≤80 lines, live state only (overwritten in-place)
│       ├── log.md              # COLD: append-only dated session journal
│       ├── <N>-<slug>.md       # ON-DEMAND: 5-line Current Verdict header + dated trail
│       └── artifacts/          # COLD (agent-ignored): .png, .html, .js, data samples
└── archive/
    └── <NN>-<slug>/            # COLD (agent-ignored): retired plans moved via git mv
```

- **`0-plan_map.md`** holds live state only (Goal, Work Items table, Active Blockers) — never dated retrospective essays or superseded tables.
- **`artifacts/`** preserves visual/interactive prototype snapshots and research attachments permanently for humans without entering agent default reads.
- **Retirement:** when all work items complete, `git mv <plans>/active/<NN>-<slug> <plans>/archive/<NN>-<slug>`.

#### 2. `decisions` — Unified Immutable Decision Records
- One unified stream (`YYYY-MM-DD-<slug>.md`) replaces separate functional (FDR) and architectural (ADR) splits.
- Structure: `Context`, `Evidence / Measurements`, `Decision`, `Consequences`, optional `Supersedes:`.
- **Immutable once accepted:** never edited in place (superseded by a newer dated record), so maintenance cost is zero. Cold by default — read on demand when investigating *why* a choice exists.
- In multi-repo setups, **all decisions live in the `project` repo** (`wiki/decisions` by default).

#### 3. `specs` — Modular Current-State Invariants & Contracts
- Lives in the repo that owns the implementation (`target` or `standalone`).
- **One file per narrow domain** (soft ceiling ~150 lines) — do not split one domain across separate `*-schema.md` and `*-invariants.md` files, and split large monoliths by surface/domain so agents load only the slice they touch.
- Holds **normative invariants, write semantics, layering rules, and cross-repo contracts** that code/types alone cannot express. Do **not** hand-copy Pydantic/OpenAPI field tables, UI CSS cosmetics, or historical PR numbers.
- **Updated atomically in the same PR as the code change** — always current-state.

#### 4. `user_docs` — Evergreen Human Documentation
- Human-facing guides: installation, configuration, usage, high-level functional concepts, diagrams, and system topology.
- Written in present tense; links to code-repo `specs/` for low-level normative rules instead of duplicating them.
- **No `architecture/code/` per-module `Current State` essays** — module orientation lives in `CLAUDE.md` + `.sdlc/repo-structure.md` + real code.
- Optionally mirrored to the GitHub Wiki via `.github/workflows/wiki-sync.yml` (source is always `folders.user_docs`). When `wiki_sync.auto_sidebar: true`, CI generates `_Sidebar.md` so agents spend zero tokens maintaining sidebar links.

#### 5. Code & Docstrings (Boundary with `specs`)
- **Types & schemas** express *what* (fields, endpoints, return shapes).
- **Lean docstrings / inline comments** express *local why* (1-line module purpose + brief `# why` comments on non-obvious invariants or concurrency/edge-case subtleties — no ceremonial `Args:`/`Returns:` blocks restating strict types).
- **`specs/`** expresses *system-level invariants and cross-boundary contracts*.

**Legacy fallback:** If a repository predates v2 and lacks `folders` in `sdlc-config.yml`, consumers may read the legacy **Folders** table in `.sdlc/repo-structure.md` (`specs`, `pm_docs`, `user_docs`), or fall back to `specs: specs`, `plans: wiki/plans`, `decisions: wiki`, `user_docs: null`, and suggest re-running setup to migrate.

---

## `sdlc-config.yml` Key Reference

### Structure Core (workflow-independent)

| Key | Req. | Meaning |
|---|---|---|
| `role` | **Yes** | `standalone` \| `project` \| `target` |
| `default_branch` | **Yes** | Branch worktrees start from and PRs target |
| `github.owner` | **Yes** | GitHub user or organization; also `--owner` for `gh project` |
| `github.repository` | **Yes** | Repository name |
| `github.slug` | **Yes** | `<owner>/<repo>` used in `gh api`, `gh issue`, and cross-repo URLs |
| `github.project.number` | Optional | GitHub Project v2 board number |
| `github.project.id` | Optional | Project node ID (`PVT_...`) |
| `github.project.status_field_id` | Optional | Status single-select field ID (`PVTSSF_...`) |
| `github.project.statuses.{backlog,ready,in_progress,in_review,done}` | Optional | Status field option IDs |
| `project_repo.slug` | **Yes when `role: target`** | `<owner>/<project-repo>` of the owning `project` repo |
| `project_repo.path` | **Yes when `role: target`** | Relative path to sibling `project` checkout (e.g. `../my-project`) |
| `folders.plans` | **Yes** (may be `null`) | Path to plans root (`active/` + `archive/`), outside `user_docs` |
| `folders.decisions` | **Yes** (may be `null`) | Path to unified immutable Decision Records |
| `folders.specs` | **Yes** (may be `null`) | Path to modular current-state invariants & contracts |
| `folders.user_docs` | **Yes** (may be `null`) | Path to human/end-user documentation |
| `wiki_sync.enabled` | Optional | Whether `folders.user_docs` is mirrored to the GitHub Wiki |
| `wiki_sync.workflow_path` | Optional | Path to sync workflow (default `.github/workflows/wiki-sync.yml`) |
| `wiki_sync.auto_sidebar` | Optional | Whether CI auto-generates `_Sidebar.md` during wiki sync |
| `quality_gates.test` / `lint` / `format_check` / `type_check` | Optional | Commands run verbatim from repo root; omit gates the repo does not have |

If `github.project` is absent, all board moves are skipped silently and only issues are used.

### Workflow Blocks (execution-specific; evolvable independently)

| Key | Req. | Meaning |
|---|---|---|
| `implement.worktree_path` | When using `implement` | Per-issue worktree path template (`{issue}`, `{slug}`) |
| `implement.branch` | When using `implement` | Per-issue branch template (`{issue}`, `{slug}`) |
| `implement.max_changed_loc` | When using `implement` | Max changed lines (tests included) for one vertical slice |
| `prototype.worktree_path` | When using `prototype` | Throwaway worktree path template (`{slug}`) |
| `prototype.branch` | When using `prototype` | Throwaway branch template (`{slug}`) |
| `review.bots` | Optional | Automated PR reviewer logins whose comments are triaged |

---

## Multi-Repo Wiring (`repos.yml` ↔ `project_repo`)

- **Core routing rule:** An issue is always filed in the repository whose PR closes it (`Closes #N` is repo-local). Cross-repo issue references always use `owner/repo#N`.
- **`project` repo → `target` repos (`.sdlc/repos.yml`):** Lists sibling checkouts (`../<path>`).
  - `role: target` — managed repo that receives issues and PRs (code, ops, IaC, docs). *(Legacy `role: application` is accepted as an alias for `target`.)*
  - `role: tooling` — auxiliary/reference repo (e.g. plugin repo); never routed to for issues.
  - `kind` *(optional)* — descriptive classification: `code` | `operations` | `infra` | `docs`.
  - A missing sibling checkout is a hard error; consumers never fall back to the `project` repo's `sdlc-config.yml`. Every `target` repo carries its own `.sdlc/sdlc-config.yml`.
- **`target` repo → `project` repo (`project_repo` in `sdlc-config.yml`):** Gives every managed target repo an explicit pointer back to its owning `project` repo (`slug` + sibling `path`) so post-merge handoffs, decision lookups, and cross-repo routing work bidirectionally.
- There is no required bootstrap script; clone sibling checkouts listed in `repos.yml` as sibling directories.

---

## Canonical GitHub Issue & PR Templates

Templates live in `templates/github/` and are copied into a repo's `.github/` according to its `role`. Using YAML Issue Forms guarantees identical, machine-parseable Markdown headings whether an issue is created by a human, an agent, or a GitHub App.

### Template Assignment by Role

| Template | `target` | `standalone` | `project` | Label(s) | Purpose |
|---|:---:|:---:|:---:|---|---|
| `work-item.yml` | Yes | Yes | — | `enhancement` *(or per kind)* | Buildable vertical slice (Feature / Chore / Refactor / Docs) |
| `bug.yml` | Yes | Yes | — | `bug` | Defect with Symptom, Reproduction, optional Mechanism (blank = needs diagnosis) |
| `research.yml` | Yes | Yes | Yes | `research` | Bounded primary-source investigation / spike with one stated question |
| `operational.yml` | Yes *(optional for libs)* | Optional | — | `operational` | Live ops, backfill, or maintenance procedure with safety & rollback checks |
| `parent.yml` | Yes | Yes | — | `epic` / `feature` / `task` | Grouping container using native GitHub sub-issues (never directly buildable) |
| `idea.yml` | — | Optional | Yes | `idea` | Lightweight inbox capture to promote into `<plans>/active/` |
| `docs-task.yml` | — | — | Yes | `docs` | Umbrella `user_docs` or `decisions` task closed in the `project` repo |
| `config.yml` | Yes | Yes | Yes *(with `contact_links`)* | — | Issue chooser config; in `project` repos, routes humans to target repos |
| `pull_request_template.md` | Yes | Yes | Optional | — | Standard PR summary, `Closes #`, `specs/` + `user_docs` checks, quality gates |

### Canonical Machine-Parseable Headings
Both humans (via Issue Forms) and automated tools (`pm`, GitHub Apps) emit these standard headings so parsing stays deterministic:
- **`### Summary`** — 1–3 sentence goal
- **`### Spec & Decision Refs`** — exact links to `<specs>/`, `<decisions>/`, or `<plans>/` files (hot context pointers)
- **`### Scope`** — touched layers/areas and explicit out-of-scope boundary
- **`### Acceptance Criteria`** — testable behaviors
- **`### Depends On`** — `#N`, `owner/repo#N`, or `none`
- **`### Size`** — `XS (≤100 LOC)` | `S (≤250 LOC)` | `M (≤500 LOC)`

---

## GitHub Project v2 IDs

A board is optional. To populate `github.project`:

```bash
gh project list --owner <owner>                                   # find the board number
gh project list --owner <owner> --format json                     # node ID (PVT_...)
gh project field-list <number> --owner <owner> --format json      # Status field ID (PVTSSF_...) & option IDs
```

In `field-list`, take the `Status` field: its `id` is `status_field_id`, and each entry of `options` maps to `statuses.*`. Recreating a project changes every ID; re-run to refresh.

Required `gh` token scopes for board operations:
```bash
gh auth refresh -s read:project -s write:project
```

Tools never read tokens from files.
