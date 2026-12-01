# Multi-Repo Mode

By default, **adlc** runs in **single-repo mode**: one repository is both the docs home (`<pm_docs>/`) and the sole target for GitHub issues and PRs.

When a product spans several repositories — for example, a central planning/umbrella repository plus separate backend, analytics, and frontend repositories — **multi-repo mode** lets `pm` maintain unified plans and architecture docs in the umbrella repo while routing each issue to the exact application repository that will build and close it.

---

## How Multi-Repo Mode Works

Multi-repo mode activates automatically when **`.sdlc/repos.yml`** exists at the root of the umbrella (docs-home) repository.

```text
parent-workspace/
├── my-project-umbrella/        # Docs home: holds <pm_docs>/ and .sdlc/repos.yml
├── my-backend/                 # Sibling checkout (role: application) + its own .sdlc/
├── my-frontend/                # Sibling checkout (role: application) + its own .sdlc/
└── my-dev-tooling/             # Sibling checkout (role: tooling) — never routed to
```

### Core Routing Rule
> **An issue is always filed in the repository whose PR closes it.**

GitHub's `Closes #N` automation is repo-local. Therefore, `pm` never files implementation issues in the umbrella repo for code that lives in a sibling repo.

---

## Configuring `.sdlc/repos.yml`

Run `setup` in your umbrella repository and choose multi-repo mode, or create `.sdlc/repos.yml` from [`templates/sdlc/repos.yml`](https://github.com/NunoMotaRicardo/nmr-adlc/blob/main/templates/sdlc/repos.yml):

```yaml
repos:
  - name: backend
    owner: your-org
    clone_url: https://github.com/your-org/my-backend.git
    path: my-backend          # Resolved as sibling directory: ../my-backend
    role: application
    notes: Core API and storage service.

  - name: frontend
    owner: your-org
    clone_url: https://github.com/your-org/my-frontend.git
    path: my-frontend
    role: application
    notes: Web UI.

  - name: dev-tooling
    owner: your-org
    clone_url: https://github.com/your-org/my-dev-tooling.git
    path: my-dev-tooling
    role: tooling
    notes: Shared scripts/skills — never receives application issues.
```

*(If issues are also filed against the umbrella repository itself, include the umbrella as a `role: application` entry.)*

### Key rules & safety guarantees
1. **Only `role: application` repos receive issues.** Entries marked `role: tooling` are never routed to for issue slicing.
2. **Target repo owns its own `.sdlc/`.** Every application repo must have its own `.sdlc/sdlc-config.yml` and `.sdlc/repo-structure.md` (run `setup` in each target repo). When `pm` routes an issue to a target repo, it reads **that target repo's** config, layers, folder paths, and LOC limit.
3. **Fail loudly on missing sibling checkouts.** There is no bootstrap script; clone each sibling checkout yourself using `clone_url`. If a sibling checkout is missing, `pm` stops with a hard error — it **never** silently falls back to the umbrella's `sdlc-config.yml`.

---

## Working Across Repositories

### Plans & Product Docs
- In `0-plan_map.md`, the work-item table includes a **`Target repo`** column showing which repo owns each item.
- Single-app product docs and FDRs live under `<pm_docs>/product/<app>/<topic>.md` and `<pm_docs>/product/<app>/fdr/`.
- Cross-system docs (platform architecture, cross-repo contracts, shared governance) stay at `<pm_docs>/product/<topic>.md` and `<pm_docs>/product/fdr/`.

### Cross-Repo Issue References
- Within the repo that owns an issue, bare `#12` is valid.
- Across repositories, `pm` and `implement` always use full `owner/repo#12` references so GitHub links resolve unambiguously.

### Shared GitHub Project v2 Board
An org-level or user-level GitHub Project v2 board can track issues from all your application repositories in one place:
- Copy the same `github.project` block into each target repository's `.sdlc/sdlc-config.yml`.
- `pm` and `implement` always pass the full target-repo issue URL (`https://github.com/<target.slug>/issues/<NNN>`) to `gh project item-add`.

### Batch Implementation Across Repos
Because a single GitHub PR can only close issues in its own repository, **`implement` batch mode never mixes repositories in one PR**. If you pass issues spanning multiple repos, `implement` splits them by repository and asks which repo's batch to run first.

### Cross-Repo Contracts & Post-Merge Reconciliation
When a merged PR changes a normative contract in `<specs>/contracts/` or alters a public service/API surface:
- The target repo's `implement` PR updates its own `<specs>/`.
- During post-merge reconciliation, `pm` explicitly checks the umbrella's cross-system overview docs in `<pm_docs>/architecture/code/` so system-wide `Current State` descriptions never drift silently.
