# Repository Configuration (`.sdlc/`)

Every repository configured for **adlc** carries a `.sdlc/` folder at its git root (`git rev-parse --show-toplevel`). It is the declarative boundary between **repository structure** and **workflow execution** (skills, agents, CI, or GitHub Apps). Consumers read all repo-specific settings from here and **never guess or fall back across repositories**.

Run **`setup`** to generate or migrate these files interactively. For the normative contract and raw templates, see [`docs/sdlc-contract.md`](https://github.com/NunoMotaRicardo/nmr-adlc/blob/main/docs/sdlc-contract.md), [`templates/sdlc/`](https://github.com/NunoMotaRicardo/nmr-adlc/tree/main/templates/sdlc), and [`templates/github/`](https://github.com/NunoMotaRicardo/nmr-adlc/tree/main/templates/github).

---

## Files in `.sdlc/` and `.github/`

| File | Required? | Purpose | Behavior if missing |
|---|---|---|---|
| `.sdlc/sdlc-config.yml` | **Yes (always)** | Machine-readable contract: `role`, GitHub IDs, `folders`, optional `project_repo`, `wiki_sync`, `quality_gates`, and workflow blocks | Consumers stop and tell you to run `setup`. |
| `.sdlc/repos.yml` | **Yes when `role: project`**; absent otherwise | Manifest of managed sibling repos (`role: target \| tooling`) | Treated as non-umbrella (`standalone` or `target`). |
| `.sdlc/repo-structure.md` | **Yes** (code/IaC/ops repos); optional for pure `project` repos | Architecture layers, dependency rule, source/test/data paths, entry points *(no Folders table — moved to `sdlc-config.yml`)* | Slicing stops for code repos; other tools fall back with reduced accuracy. |
| `.sdlc/tooling.md` | Recommended (code/IaC repos) | Fresh-worktree dependency setup, run/query commands, env var names (never values) | Fresh worktrees may fail to run gates. |
| `.sdlc/quality-gates.md` | Recommended | CI workflow alignment, SAST location, human merge policy | Reviewers assume CI gates lint/types/tests; SAST location unknown. |
| `.github/workflows/wiki-sync.yml` | Optional | Mirrors `folders.user_docs` to the GitHub Wiki | `user_docs` is not mirrored to the GitHub Wiki. |
| `.github/ISSUE_TEMPLATE/*.yml` & `config.yml` | Recommended | Structured YAML Issue Forms matching canonical headings for this repo's `role` | Free-form issues. |
| `.github/pull_request_template.md` | Recommended (`target` & `standalone`) | Standard PR summary, `Closes #`, `specs/` + `user_docs` checks, quality gates | Free-form PR descriptions. |

---

## `sdlc-config.yml`

Split cleanly into a **workflow-independent Structure Core** and separated **Workflow Blocks** so execution workflows (skills, agents, GitHub Apps) can evolve without restructuring repositories:

```yaml
# ==============================================================================
# STRUCTURE CORE (workflow-independent)
# ==============================================================================
role: standalone            # standalone | project | target
default_branch: main

github:
  owner: "your-owner"
  repository: "your-repo"
  slug: "your-owner/your-repo"

  # Optional: omit the `project` block to skip all GitHub Project board moves silently.
  project:
    number: 1
    id: "PVT_..."
    status_field_id: "PVTSSF_..."
    statuses:
      backlog: "<option-id>"
      ready: "<option-id>"
      in_progress: "<option-id>"
      in_review: "<option-id>"
      done: "<option-id>"

# Required when `role: target`; omit for `project` and `standalone`.
# project_repo:
#   slug: "your-owner/your-project"
#   path: "../your-project"

# Relative paths without trailing slash, or `null` if absent.
folders:
  plans: "plans"                # Hot/Cold plans (outside user_docs/wiki)
  decisions: "docs/decisions"   # Unified immutable Decision Records
  specs: "specs"                # Modular current-state invariants & contracts
  user_docs: "wiki"             # Evergreen human docs; optionally mirrored to GitHub Wiki

# Mirrors `folders.user_docs` when enabled (never duplicates the source path).
wiki_sync:
  enabled: false
  workflow_path: ".github/workflows/wiki-sync.yml"
  auto_sidebar: true            # CI builds _Sidebar.md; agents never edit it

# Commands run verbatim from repo root (match CI exactly). Omit unused gates.
quality_gates:
  test: "uv run pytest -q"
  lint: "uv run ruff check ."
  format_check: "uv run ruff format --check ."
  type_check: "uv run mypy ."

# ==============================================================================
# WORKFLOW BLOCKS (execution-specific; evolvable independently)
# ==============================================================================
implement:
  worktree_path: ".worktrees/issue-{issue}"
  branch: "issue-{issue}-{slug}"
  max_changed_loc: 500

prototype:
  worktree_path: ".worktrees/prototype-{slug}"
  branch: "prototype-{slug}"

review:
  bots: []                      # e.g. ["Copilot", "coderabbitai[bot]"]
```

### Quality gate examples by ecosystem

Match the exact commands your CI runs so local gates and CI never disagree:

| Ecosystem | `test` | `lint` | `format_check` | `type_check` |
|---|---|---|---|---|
| **Python (`uv`)** | `uv run pytest -q` | `uv run ruff check .` | `uv run ruff format --check .` | `uv run mypy .` |
| **Node (`npm`)** | `npm test --silent` | `npm run lint` | `npx prettier --check .` | `npx tsc --noEmit` |
| **Go** | `go test ./...` | `golangci-lint run` | `test -z "$(gofmt -l .)"` | `go vet ./...` |
| **Rust** | `cargo test` | `cargo clippy -- -D warnings` | `cargo fmt --check` | `cargo check` |
| **IaC / Ops** | `docker compose config -q` | `ansible-lint` | *(omit if unused)* | *(omit if unused)* |

---

## Companion `.sdlc/` Files

- **`repo-structure.md`** — Documents the repository's actual architectural layers (or functional areas for ops/infra repos), import dependency rule, source/test paths, local data-at-rest query mechanism, and entry points. *(Documentation folder paths live in `sdlc-config.yml` under `folders`.)*
- **`tooling.md`** — Documents the **Setup** command run first in every fresh git worktree (e.g., `uv sync --extra dev`, `npm ci`, `go mod download`), run/query commands for local diagnosis, required tool versions, and required environment variable names (never values).
- **`quality-gates.md`** — Prose companion to `quality_gates.*`: points to CI workflows, states where SAST runs so reviewers defer security scanning there, and records human merge requirements.
- **`repos.yml`** — Created only in `role: project` repos to list managed sibling repos. See **[Multi-Repo Mode](Multi-Repo-Mode)**.

---

## Canonical GitHub Issue Forms & PR Template (`.github/`)

Using GitHub YAML Issue Forms ensures humans, agents, and future GitHub Apps all produce identical, machine-parseable headings (`### Summary`, `### Spec & Decision Refs`, `### Scope`, `### Acceptance Criteria`, `### Depends On`, `### Size`).

| Template | `target` | `standalone` | `project` | Label | Purpose |
|---|:---:|:---:|:---:|---|---|
| `work-item.yml` | Yes | Yes | — | `enhancement` | Buildable vertical slice (Feature / Chore / Refactor / Docs) |
| `bug.yml` | Yes | Yes | — | `bug` | Defect with Symptom, Repro, optional Mechanism (blank = needs diagnosis) |
| `research.yml` | Yes | Yes | Yes | `research` | Bounded primary-source investigation for one stated question |
| `operational.yml` | Optional | Optional | — | `operational` | Live ops, backfill, or maintenance procedure with safety & rollback checks |
| `parent.yml` | Yes | Yes | — | `epic` / `feature` / `task` | Grouping container using native GitHub sub-issues (never directly buildable) |
| `idea.yml` | — | Optional | Yes | `idea` | Lightweight inbox capture to promote into `<plans>/active/` |
| `docs-task.yml` | — | — | Yes | `docs` | Umbrella `user_docs` or `decisions` PR task |
| `config.yml` | Yes | Yes | Yes *(with `contact_links`)* | — | Issue chooser config; in `project` repos, routes humans to target repos |
| `pull_request_template.md` | Yes | Yes | Optional | — | Summary, `Closes #`, `specs/` + `user_docs` checks, quality gates |
