# Repository Configuration (`.sdlc/`)

Every repository configured for **adlc** carries a `.sdlc/` directory at its git root (`git rev-parse --show-toplevel`). The lifecycle skills read all repo-specific settings from here and **never guess or fall back to another repository's values**.

Run **`setup`** to generate these files interactively, or edit them directly using the reference below. For the normative schema maintained alongside the plugin, see [`docs/sdlc-contract.md`](https://github.com/NunoMotaRicardo/nmr-adlc/blob/main/docs/sdlc-contract.md) and [`templates/sdlc/`](https://github.com/NunoMotaRicardo/nmr-adlc/tree/main/templates/sdlc).

---

## Files in `.sdlc/`

| File | Required? | Read by | Behavior if missing |
|---|---|---|---|
| `sdlc-config.yml` | **Yes** | `pm`, `implement` (all briefs), `pr-review`, `prototype` | Skills stop and tell you to run `setup`. |
| `repo-structure.md` | **Yes** (code repos) | Every skill (`Folders` table); `pm`, `implement`, `diagnose`, `pr-review` (layout) | `pm` issue slicing stops; other skills fall back with reduced accuracy. |
| `tooling.md` | Recommended | `implement` (coder, reviewer), `prototype`, `diagnose` | Fresh worktrees may fail to run gates without a dependency-install step. |
| `quality-gates.md` | Recommended | `pr-review`, `implement` (reviewer) | `pr-review` assumes CI gates lint/types/tests; SAST location unknown. |
| `repos.yml` | Optional | `pm` | Single-repo mode: current repo is both docs home and sole issue target. |
| `.github/workflows/wiki-sync.yml` | Optional | GitHub Actions | `user_docs` folder is not mirrored to the GitHub wiki. |

---

## `sdlc-config.yml`

The machine-readable configuration file driving git, GitHub, worktrees, and quality gates.

```yaml
# Default branch that worktrees branch from and PRs target
default_branch: main

github:
  owner: "your-owner"
  repository: "your-repo"
  slug: "your-owner/your-repo"

  # Optional: omit the entire `project` block to skip all GitHub Project board moves silently.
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

implement:
  worktree_path: ".worktrees/issue-{issue}"
  branch: "issue-{issue}-{slug}"
  max_changed_loc: 500

prototype:
  worktree_path: ".worktrees/prototype-{slug}"
  branch: "prototype-{slug}"

review:
  # Optional list of automated PR reviewer logins to triage in `implement` step 8
  bots: []   # e.g. ["Copilot", "coderabbitai[bot]"]

# Commands run verbatim from the repo root by coder & reviewer subagents.
# Omit any gate your repo doesn't have (or use `quality_gates: {}` for docs-only repos).
quality_gates:
  test: "uv run pytest -q"
  lint: "uv run ruff check ."
  format_check: "uv run ruff format --check ."
  type_check: "uv run mypy ."

# Optional documentation metadata for humans and wiki-sync.yml
wiki_sync:
  enabled: false
  source_path: "wiki"
  workflow_path: ".github/workflows/wiki-sync.yml"
```

### Quality gate examples by ecosystem

Match the exact commands your CI runs so local gates and CI never disagree:

| Ecosystem | `test` | `lint` | `format_check` | `type_check` |
|---|---|---|---|---|
| **Python (`uv`)** | `uv run pytest -q` | `uv run ruff check .` | `uv run ruff format --check .` | `uv run mypy .` |
| **Node (`npm`)** | `npm test --silent` | `npm run lint` | `npx prettier --check .` | `npx tsc --noEmit` |
| **Go** | `go test ./...` | `golangci-lint run` | `test -z "$(gofmt -l .)"` | `go vet ./...` |
| **Rust** | `cargo test` | `cargo clippy -- -D warnings` | `cargo fmt --check` | `cargo check` |
| **Java (Maven)** | `mvn -q test` | `mvn -q checkstyle:check` | `mvn -q spotless:check` | `mvn -q compile` |
| **.NET** | `dotnet test` | *(omit if unused)* | `dotnet format --verify-no-changes` | `dotnet build --no-restore` |

---

## `repo-structure.md`

Tells every skill where documentation, layers, source code, tests, data at rest, and entry points live:

1. **Folders table** — Maps the three exact keys `specs`, `pm_docs`, and `user_docs` to paths relative to the repo root (or `none`). See **[Documentation & Specs](Documentation-and-Specs)**.
2. **Layers table & dependency rule** — Documents your application's actual architectural layers (e.g., `API -> Service -> Domain -> Infrastructure`, or whatever your repo uses) and import rules. `pm` slices vertical issues across these layers, and `pr-review` / `diagnose` verify boundaries against them.
3. **Where things live** — Paths to application code, test suite conventions, and any local data store + query mechanism.
4. **Entry points** — Main modules, CLIs, services, and request/data flow.

---

## `tooling.md`

Documents how to bootstrap and run the repository — especially inside **fresh git worktrees**, which start without installed dependencies:

- **Setup (run in every fresh worktree)** — e.g., `uv sync --extra dev`, `npm ci`, `go mod download`, `cargo fetch`. Run first by `implement` (coder & reviewer) and `prototype`.
- **Running things** — Commands to run the app/services and query local data directly (used by `diagnose` to reproduce symptoms), plus required tool versions.
- **GitHub** — Notes on board setup and `gh auth` checks.
- **Secrets & environment** — Names of required environment variables and where they come from (never actual secret values).

---

## `quality-gates.md`

Prose companion to `quality_gates.*` in `sdlc-config.yml` (the runnable commands live *only* in `sdlc-config.yml`):

- Points to the CI workflow file confirming local gates match CI.
- Names where SAST / dependency security scanning runs so `implement` reviewer and `pr-review` defer SAST to that gate.
- Documents human merge requirements (required checks, review counts, branch protection, coverage rules).
- For docs-only repos (`quality_gates: {}`), explains what stands in for code gates (e.g., link checks).

---

## `repos.yml` (Optional — Multi-Repo Mode)

Created only in an umbrella/docs-home repository that files issues into sibling application repositories. Omit this file for standard single-repo setups. See **[Multi-Repo Mode](Multi-Repo-Mode)** for full details.
