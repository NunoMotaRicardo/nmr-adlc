# Installation & Setup

This guide covers installing the **adlc** plugin in your AI coding tool and running the interactive `setup` skill to configure a repository.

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

The lifecycle skills contain zero repo-specific assumptions. Before using `pm`, `implement`, `pr-review`, `prototype`, or `diagnose` in a repository, run the **`setup`** skill once inside that repo.

Trigger it with `/setup` or ask your agent:
> *"Set up `.sdlc/` configuration for this repository."*

### How `setup` works

`setup` runs interactively in the main thread and follows strict safety rules:
- **One question at a time**, always stating its recommended answer first (you can reply *"yes"* to accept).
- **Never invents values** — every setting comes from inspecting your repo or from your confirmation, with `<TODO: ...>` placeholders where something can't be detected.
- **Never overwrites an existing file without asking** — for every existing target, it offers to skip, show a diff, or overwrite.
- **Never commits or pushes** — everything is left in your working tree so you can review and commit it yourself.

### What `setup` walks you through

1. **Repo detection** — Inspects `git rev-parse --show-toplevel`, default branch (`main`, `master`, etc.), GitHub `owner`/`repository`/`slug`, existing `.sdlc/`, `CLAUDE.md`/`AGENTS.md`, `.github/workflows/`, and candidate documentation folders (`specs/`, `docs/`, `wiki/`, `doc/`, `documentation/`, etc.).
2. **Documentation folders (`specs`, `pm_docs`, `user_docs`)** — Confirms where technical specs, planning docs, and user docs live (defaults: `specs`, `docs`, `wiki`).
   - **New repo:** recommends the defaults.
   - **Existing repo:** classifies existing folders by *content* rather than name (e.g., a folder containing `plans/`, `product/`, or ADRs is planning docs; a folder with `mkdocs.yml` or how-to pages is user docs; a mixed folder is flagged file-by-file). For each non-default folder, it offers:
     - **Keep in place** (recommended when a site generator or published URLs pin the path),
     - **Move to the default** (`git mv` plus fixing inbound links in `README.md`, `AGENTS.md`/`CLAUDE.md`, CI, and workflows), or
     - **Split a mixed folder** (separating planning docs from user docs with a link check).
   - **Reconfiguring:** recommends your existing Folders table values and only inspects changes.
3. **Ecosystem & quality gates** — Inspects root (and monorepo) manifests (`package.json`, `pyproject.toml`, `uv.lock`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle*`, `*.csproj`/`*.sln`, `Gemfile`, `composer.json`) and `.github/workflows/` to propose `quality_gates.test`, `lint`, `format_check`, and `type_check` matching CI verbatim, plus the worktree dependency-install command for `tooling.md`.
4. **Worktrees, branches, LOC ceiling & review bots** — Confirms defaults:
   - `implement.worktree_path`: `.worktrees/issue-{issue}`
   - `implement.branch`: `issue-{issue}-{slug}`
   - `implement.max_changed_loc`: `500`
   - `prototype.worktree_path`: `.worktrees/prototype-{slug}`
   - `prototype.branch`: `prototype-{slug}`
   - `review.bots`: list of automated PR reviewers (can be empty)
   - Offers to add `.worktrees/` to `.gitignore`.
5. **GitHub Project board (optional)** — Queries `gh project list` and `gh project field-list` to populate `github.project` and map your board's `Status` options to `backlog`, `ready`, `in_progress`, `in_review`, and `done`. If you skip this, `github.project` is omitted and board moves are skipped silently.
6. **Multi-repo routing (optional)** — If this repository is an umbrella docs-home that files issues in sibling application repos, builds `.sdlc/repos.yml`. Otherwise omits it (single-repo mode).
7. **Structure & companion docs** — Populates `.sdlc/repo-structure.md`, `.sdlc/quality-gates.md`, and `.sdlc/tooling.md` from templates.
8. **GitHub Wiki mirroring (optional)** — If `user_docs` is not `none`, offers to install (or update) `.github/workflows/wiki-sync.yml` to mirror your `user_docs` folder to the GitHub wiki on pushes to your default branch, and creates placeholder `Home.md` / `_Sidebar.md` files where needed.
9. **Write & report** — Writes the chosen files, applies any confirmed folder moves and link fixes, and lists every file created, moved, modified, or skipped along with any remaining `<TODO>` items.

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
3. Push a change under your `user_docs` folder (or trigger the **Sync wiki** workflow manually via `workflow_dispatch`). From then on, `wiki-sync.yml` mirrors the folder automatically (including deletions).

---

## Next Steps

- Read the **[Workflow Overview](Workflow-Overview)** to see how all 8 skills fit together from idea to merged PR.
- Inspect **[Repository Configuration (`.sdlc/`)](Repository-Configuration)** to customize your `.sdlc/` files in detail.
