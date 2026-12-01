# Installation & Setup

This guide covers installing the **adlc** plugin in your AI coding tool and running the interactive `setup` skill to configure (or migrate) a repository under the v2 `.sdlc/` contract.

---

## Prerequisites

Before installing and running `adlc`, make sure you have:

1. **`git`** installed and a repository checked out locally (skills rely on `git worktree` and `git rev-parse --show-toplevel`).
2. **[GitHub CLI (`gh`)](https://cli.github.com/)** installed and authenticated:
   ```bash
   gh auth status
   ```
   Skills never read tokens from files or ask you to paste tokens — they rely on `gh` as already authenticated.
3. **`jq`** installed (used by `pr-review` to safely build JSON payloads for GitHub review comments).
4. **Optional — Project board scopes:** If you want `pm` and `implement` to move issues across a GitHub Project v2 board, grant `gh` the project scopes:
   ```bash
   gh auth refresh -s read:project -s write:project
   ```

---

## Installing the Plugin

### Claude Code

```bash
claude plugin marketplace add NunoMotaRicardo/nmr-plugins
claude plugin install adlc@nmr-plugins
```

### Antigravity

```bash
agy plugin install https://github.com/NunoMotaRicardo/nmr-adlc
```

### Gemini CLI

```bash
gemini extensions install https://github.com/NunoMotaRicardo/nmr-adlc
```

### Codex, Copilot CLI, and Cursor

Add the [nmr-plugins](https://github.com/NunoMotaRicardo/nmr-plugins) marketplace in your tool and install the `adlc` plugin.

> **Tool neutrality:** All eight skills are standard Agent Skills (`skills/<name>/SKILL.md`). Primary development targets Claude Code, and the manifests for Antigravity, Gemini CLI, Codex, Copilot CLI, and Cursor are validated on every CI run.

---

## Configuring a Repository with `setup`

Every repository carries its own `.sdlc/` folder at its git root — no project names, paths, or commands are hardcoded in the skills. Run **`setup`** once inside each repository (or whenever migrating from an older v1 layout).

Trigger it with `/setup` or ask your agent:
> *"Set up `.sdlc/` configuration for this repository."*

### How `setup` works

`setup` runs interactively in the main thread and follows strict safety rules:
- **One question at a time**, always stating its recommended answer first (you can reply *"yes"* to accept).
- **Never invents values** — every setting comes from inspecting your repo or from your confirmation, with `<TODO: ...>` placeholders where something can't be detected.
- **Never overwrites or deletes an existing file without asking** — for every existing target, it offers to skip, show a diff, or overwrite.
- **Never commits or pushes** — everything is left in your working tree so you can review and commit it yourself.

### What `setup` walks you through

1. **Repo detection & `role` (`standalone` | `project` | `target`)**
   - Detects `default_branch`, GitHub `owner`/`repository`/`slug`, existing `.sdlc/`, `CLAUDE.md`/`AGENTS.md`, `.github/` templates/workflows, candidate doc folders, and any sibling repo carrying `.sdlc/repos.yml`.
   - Helps you pick the repository's **role**:
     - **`project`** — umbrella/management repo (no app code): creates `.sdlc/repos.yml` listing sibling `target` and `tooling` repos.
     - **`target`** — managed repo (code, operations, IaC/deployment, docs): sets `project_repo.{slug,path}` pointing back to its owning `project` repo.
     - **`standalone`** — single self-contained repo combining both roles.
2. **Documentation folders (`folders` in `sdlc-config.yml`)**
   - Configures the four orthogonal folders (`plans`, `decisions`, `specs`, `user_docs`) directly in `sdlc-config.yml` (each a relative path or `null`).
   - **New repo:** recommends role defaults (see **[Documentation & Specs](Documentation-and-Specs)**).
   - **Migrating from v1** (older `pm_docs` / `repo-structure.md` Folders table): proposes detaching `plans/` into `active/` + `archive/`, consolidating `fdr/` and `adr/` into unified `decisions/`, flagging legacy `architecture/code/` `Current State` essays for keep/archive/remove, and removing the redundant Folders table from `repo-structure.md`.
   - **Existing non-adlc repo:** classifies folders by *content* rather than name and offers to **keep in place**, **move to defaults** (`git mv` + link fixes), or **split a mixed folder**.
3. **Ecosystem, quality gates & tooling**
   - Inspects manifests (`package.json`, `pyproject.toml`, `uv.lock`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `*.csproj`/`*.sln`, `Gemfile`, `composer.json`, plus IaC/ops files like `Dockerfile`, `docker-compose*.yml`, `*.tf`, `ansible.cfg`) and `.github/workflows/`.
   - Proposes `quality_gates.test`, `lint`, `format_check`, and `type_check` matching CI verbatim, plus the fresh-worktree dependency-install step for `tooling.md`.
4. **Workflow defaults**
   - Confirms `implement.{worktree_path,branch,max_changed_loc}`, `prototype.{worktree_path,branch}`, `review.bots`, and offers to add `.worktrees/` to `.gitignore`.
5. **GitHub Project board (optional)**
   - In `target` repos whose `project_repo` already defines `github.project`, offers to copy that shared board block directly.
   - Otherwise queries `gh project list` and `gh project field-list` to map `Status` options to `backlog`, `ready`, `in_progress`, `in_review`, and `done`.
6. **Companion `.sdlc/` prose docs**
   - Populates `.sdlc/repo-structure.md` (layers, dependency rule, source/test/data layout, entry points — no Folders table), `.sdlc/quality-gates.md`, and `.sdlc/tooling.md`.
7. **GitHub Issue Forms & PR template (`.github/`)**
   - Installs role-appropriate YAML Issue Forms from `templates/github/ISSUE_TEMPLATE/`:
     - `project` repos: `idea.yml`, `research.yml`, `docs-task.yml`, and `config.yml` with `contact_links` auto-populated from `.sdlc/repos.yml`.
     - `target` & `standalone` repos: `work-item.yml`, `bug.yml`, `research.yml`, optional `operational.yml`, `parent.yml`, `config.yml` (plus optional `idea.yml` for `standalone`), and `.github/pull_request_template.md`.
8. **GitHub Wiki mirroring & folder scaffolding (optional)**
   - If `folders.user_docs` is set, offers to install (or update) `.github/workflows/wiki-sync.yml` and set `wiki_sync.auto_sidebar` (default `true`).
   - Scaffolds missing `<plans>/{active,archive}/`, `<decisions>/README.md`, and `<user_docs>/Home.md` (never pre-creating `<specs>/`).
9. **Write, migrate & report**
   - Writes confirmed files, runs any confirmed `git mv` migrations and inbound link fixes, re-checks with `git grep`, and lists every file touched plus remaining `<TODO>` items.

---

## Optional One-Time GitHub Setup

### Connecting a GitHub Project v2 Board Manually

If you add or recreate a GitHub Project later, fetch its IDs with:

```bash
gh project list --owner <owner> --format json
gh project field-list <number> --owner <owner> --format json
```

From the `field-list` output, locate the `Status` field:
- Its `id` goes into `github.project.status_field_id` (`PVTSSF_...`).
- Each entry in `options` maps to `github.project.statuses.{backlog,ready,in_progress,in_review,done}`.

> Recreating a GitHub Project changes every ID. If a board move returns 404, re-run the commands above and update `.sdlc/sdlc-config.yml`.

### Enabling GitHub Wiki Mirroring

If you enabled `wiki-sync.yml`, GitHub requires one manual initialization step before the workflow can push:
1. Open your repository's **Settings → General → Features** and check **Wikis**.
2. Open the **Wiki** tab and create one initial page manually (any placeholder text is fine). This initializes `<repo>.wiki.git`.
3. Push a change under your `folders.user_docs` directory (or trigger **Sync wiki** via `workflow_dispatch`). From then on, `wiki-sync.yml` mirrors `folders.user_docs` automatically (including deletions).

---

## Next Steps

- Inspect **[Repository Configuration (`.sdlc/`)](Repository-Configuration)** for the complete YAML schema and GitHub templates reference.
- Read **[Documentation & Specs](Documentation-and-Specs)** to see how `plans`, `decisions`, `specs`, and `user_docs` keep agent session context lean.
- Read **[Multi-Repo Mode](Multi-Repo-Mode)** if you split work across a `project` repo and one or more `target` repos.
