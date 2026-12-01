# adlc — Agentic Developer Lifecycle

A tool-neutral plugin implementing a structured agentic developer lifecycle (ADLC) for GitHub repositories: from a rough idea, through brainstorming, discovery, planning, and issue slicing, to isolated worktree implementation, two-axis PR review, and post-merge reconciliation.

```
idea ─▶ brainstorm ─▶ research / prototype / diagnose ─▶ pm ─▶ implement ─▶ pr-review
                                                          │
                                         plans · docs · issues · board
```

> **Full documentation lives on the [Wiki](https://github.com/NunoMotaRicardo/nmr-adlc/wiki).**

---

## Prerequisites

- **`git`** (with worktree support)
- **[GitHub CLI (`gh`)](https://cli.github.com/)**, authenticated (`gh auth status`)
- **`jq`** (used by `pr-review` to assemble GitHub review payloads)
- **Optional — GitHub Project v2 board**: requires the `read:project` and `write:project` token scopes:
  ```bash
  gh auth refresh -s read:project -s write:project
  ```

---

## Install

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

Add the [nmr-plugins](https://github.com/NunoMotaRicardo/nmr-plugins) marketplace in your tool and install `adlc`.

> The skills are plain [Agent Skills](https://agentskills.io/) (`skills/<name>/SKILL.md`), so any tool supporting that format can load them. Primary development targets Claude Code; the other tools are supported on a best-effort basis.

---

## Repository Setup

Everything repo-specific lives in the target repository's `.sdlc/` folder — never hardcoded in the skills. Configure each repository once before running the lifecycle skills:

1. **Run the `setup` skill** inside your target repository (e.g., ask your agent to *"Set up `.sdlc/` configuration for this repository"* or invoke `/setup`).
   `setup` runs interactively, one question at a time with recommended answers:
   - Detects your default branch, GitHub `owner`/`repository`/`slug`, sibling `repos.yml`, and existing documentation folders, and confirms the repo's `role` (`standalone`, `project`, or `target`).
   - Configures your four documentation folders (`plans`, `decisions`, `specs`, `user_docs`) directly in `sdlc-config.yml` and proposes how to migrate, keep, move, or split any existing folders.
   - Detects your stack and proposes `quality_gates` (`test`, `lint`, `format_check`, `type_check`) matching your CI, plus the worktree dependency-install command for `tooling.md`.
   - Configures worktree/branch templates, `max_changed_loc`, optional `review.bots`, optional GitHub Project v2 board, multi-repo wiring (`repos.yml` ↔ `project_repo`), role-appropriate `.github/ISSUE_TEMPLATE/` forms + PR template, and optional GitHub Wiki mirroring (`wiki-sync.yml` + `auto_sidebar`).
2. **Review and commit the generated files.** `setup` never commits or pushes automatically. Review `.sdlc/` (and any `.gitignore` or `.github/workflows/wiki-sync.yml` changes), fill any `<TODO>` markers, and commit them to your default branch.
3. **Complete optional one-time GitHub steps** (only if enabled during setup):
   - **GitHub Project board**: ensure `gh` has `read:project` and `write:project` scopes (`gh auth refresh -s read:project -s write:project`).
   - **GitHub Wiki mirroring**: enable **Wikis** in your repository's GitHub settings and create one initial page manually so `<repo>.wiki.git` exists before the `wiki-sync` workflow runs.
4. **Start working:** run `brainstorm` to shape a new idea into work items, or `pm` to open or resume a plan.

---

## Documentation

Read the full user documentation on the **[nmr-adlc Wiki](https://github.com/NunoMotaRicardo/nmr-adlc/wiki)**:

- **[Home](https://github.com/NunoMotaRicardo/nmr-adlc/wiki)** — Philosophy, principles, and documentation map
- **[Installation & Setup](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Installation-and-Setup)** — Detailed install steps, running `setup`, existing-repo migration, and GitHub board/wiki setup
- **[Workflow Overview](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Workflow-Overview)** — End-to-end ADLC lifecycle, human checkpoints, and ownership boundaries
- **[Discovery & Exploration](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Discovery-and-Exploration)** — `brainstorm`, `research`, `prototype`, and `diagnose`
- **[Planning & PM](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Planning-and-PM)** — Plans, synthesis, vertical issue slicing, and post-merge reconciliation
- **[Implementation Loop](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Implementation-Loop)** — Single-issue and batch modes, worktrees, TDD coder, and internal reviewer gate
- **[PR Review & Feedback](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/PR-Review-and-Feedback)** — Two-axis `pr-review` (Standards + Spec) and the PR comment triage loop
- **[Repository Configuration (`.sdlc/`)](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Repository-Configuration)** — File-by-file reference for `.sdlc/` and GitHub Issue/PR templates
- **[Documentation & Specs](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Documentation-and-Specs)** — How `plans`, `decisions`, `specs`, and `user_docs` separate hot context from cold records
- **[Multi-Repo Mode](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Multi-Repo-Mode)** — `project` + `target` repos (`repos.yml` ↔ `project_repo`) and cross-repo routing
- **[Skills Reference](https://github.com/NunoMotaRicardo/nmr-adlc/wiki/Skills-Reference)** — Quick lookup table for all 8 skills

Contributor contract reference: [`docs/sdlc-contract.md`](docs/sdlc-contract.md), [`templates/sdlc/`](templates/sdlc/), and [`templates/github/`](templates/github/).

---

## Contributing

Contributions are welcome — bug reports, ideas, and pull requests, especially for other AI tools and ecosystems. Please open an issue first for anything large.

See [`AGENTS.md`](AGENTS.md) for ground rules: keep skills tool-neutral, keep repo-specific values out of the skills, and keep `templates/sdlc/` and `docs/sdlc-contract.md` in sync with the config keys the skills read.

## License

[MIT](LICENSE)
