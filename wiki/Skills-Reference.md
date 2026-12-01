# Skills Reference

Quick lookup table for all eight skills shipped in **adlc**.

---

## All Skills at a Glance

| Skill | Purpose | Runs in | Reads | Writes | Hard Stops / Guardrails |
|---|---|---|---|---|---|
| **`setup`** | Configure or migrate a repo's v2 `.sdlc/` contract: `role` (`standalone`/`project`/`target`), `folders` (`plans`, `decisions`, `specs`, `user_docs`), quality gates, optional board, `repos.yml` / `project_repo`, GitHub Issue/PR templates, and wiki sync | Main thread (interactive) | Git/GitHub metadata, sibling `repos.yml`, manifests, CI workflows, existing doc folders | `.sdlc/*`, `.github/ISSUE_TEMPLATE/*`, `.github/pull_request_template.md`, optional `wiki-sync.yml`, optional `.gitignore`, folder moves | Asks 1 question at a time; never overwrites without asking; **never commits or pushes**. |
| **`brainstorm`** | Relentless 1-question-at-a-time interview taking a vague idea (or work item) to resolved work items | Main thread (interactive) | Codebase, `<pm_docs>/`, `<specs>/`, plan detail files | None (returns findings to `pm`) | Must give a recommended answer per question; continues until every open branch is settled or explicitly deferred. |
| **`research`** | Investigate one concrete external or codebase question from primary sources | Background agent (where supported) | Official docs/source at pinned version, real endpoints/stores, code, `<specs>/`, git history | None (returns cited findings to `pm`) | One question per pass; every claim requires a primary citation; secondary sources explicitly flagged. |
| **`prototype`** | Build throwaway interactive logic (terminal) or UI (`?variant=` switcher) code to answer one design question | Isolated throwaway git worktree | `.sdlc/sdlc-config.yml`, `tooling.md`, repo code/styles | Throwaway code in `prototype.worktree_path` (never merges) | **Never merges** to `default_branch`; never writes to real data stores; only the verdict / ADR survives. |
| **`diagnose`** | Local, reproducible, read-only root-cause analysis for bugs or data drift | Main thread / local | `.sdlc/repo-structure.md`, `tooling.md`, code, tests, `<specs>/`, data at rest | None (returns report to `pm`) | Strictly read-only; must reproduce locally and prove causality; live production ops are out of scope. |
| **`pm`** | Own `<pm_docs>/`, mature plans, synthesize product/architecture docs, slice vertical GitHub issues, reconcile post-merge & unblock dependents | Main thread | `.sdlc/*`, `<pm_docs>/`, `<specs>/`, codebase, `gh` issues/board | `<pm_docs>/` (plans, product, architecture, `Home.md`, `_Sidebar.md`), GitHub issues & board | Syncs git before reading; **hard stop** after `synthesize` before creating issues; enforces `max_changed_loc`; never writes app code. |
| **`implement`** | Drive 1 issue (or a dependency-ordered batch) to a merge-ready PR via feasibility gate, worktree, TDD coder, reviewer gate, and PR feedback loop | Orchestrator in main thread + fresh-context Coder & Reviewer subagents | `.sdlc/*`, GitHub issue/PR, `<specs>/`, codebase | Code, tests, `<specs>/`, `<user_docs>/` in worktree; issue checklist; PR; review replies/resolutions; board (`In Progress` / `In Review`) | Feasibility gate before worktree; max 3 review rounds (escalates without PR); never force-pushes/rebases; **never auto-merges**. |
| **`pr-review`** | Independent two-axis review (**Standards** + **Spec**) of changes since a fixed point, published as one real GitHub PR review | Orchestrator in main thread + fresh-context diff-review subagent | `.sdlc/sdlc-config.yml`, `quality-gates.md`, `CLAUDE.md`/`AGENTS.md`, `<specs>/`, git diff | One GitHub PR review (`COMMENT` or `REQUEST_CHANGES`) with inline comments/suggestions | Never edits code; never changes board status; **never submits `APPROVE`**; runs read-only if no PR exists. |

---

## Common Prompts — What to Say

| Goal | Prompt / Command | Skill triggered |
|---|---|---|
| Configure a new or existing repo | `/setup` or *"Set up `.sdlc/` for this repo"* | `setup` |
| Shape a rough feature idea | `/brainstorm` or *"Let's brainstorm adding webhooks"* | `brainstorm` |
| Verify how a library or API actually behaves | *"Research how library X handles retries at our pinned version"* | `research` |
| Try 3 UI layouts or test a state machine live | *"Prototype 3 layout variants for the dashboard"* | `prototype` |
| Find why a calculation or dataset is wrong | *"Diagnose why total balance reads 0 for archived accounts"* | `diagnose` |
| Open or advance a plan | `/pm` or *"Resume plan 02"* | `pm` (`plan.md`) |
| Turn a settled plan into durable docs | *"Synthesize this plan"* | `pm` (`synthesize.md`) |
| Cut reviewed docs into GitHub issues | *"Plan issues for this"* / *"Slice this"* | `pm` (`issues.md`) |
| Decide what to build next | *"What should I work on next?"* | `pm` (`reconcile.md`) |
| Build a single issue end to end | `/implement 42` or *"Implement issue 42"* | `implement` |
| Build a batch of issues in one PR | `/implement 42 to 46` or *"Implement issues 42, 44, 45"* | `implement` (`batch.md`) |
| Run a two-axis PR review | `/pr-review main` or *"Review PR #88 since main"* | `pr-review` |
| Triage and fix review comments on a PR | *"Handle the review comments on PR #88"* | `implement` (step 8) |
| Clean up & unblock dependents after merging | *"Post-merge for #42"* | `pm` (`reconcile.md`) |
