# Implementation Loop

The **`implement`** skill takes one GitHub issue — or a dependency-ordered **batch** of issues — from a planned issue to a merge-ready pull request.

It runs as an **orchestrator** in your main thread and delegates actual coding and internal review to two separate fresh-context subagents (**Coder** and **Reviewer**). Where a tool does not support subagents, it runs each brief as an explicit inline phase without reusing the orchestrator's reasoning.

---

## Single-Issue Loop (`/implement <issue#>`)

```mermaid
flowchart TD
    S1["1. Feasibility & Scoping Gate"] --> S2["2. Dependency Check & Board → In Progress"]
    S2 --> S3["3. Create Isolated Git Worktree"]
    S3 --> S4["4. Coder Subagent\n(TDD + specs + user docs + quality gates)"]
    S4 --> S5["5. Reviewer Subagent\n(fresh context, 7-point checklist)"]
    S5 -->|"CHANGES REQUESTED\n(rounds 1–2)"| S4
    S5 -->|"Still failing\n(round 3)"| ESC["Stop & Escalate\n(no push, no PR)"]
    S5 -->|APPROVED| S6["6. Check off Implementation Tasks on Issue"]
    S6 --> S7["7. Commit, Push, Open PR\nBoard → In Review (STOP)"]
    S7 --> S8["8. PR Feedback Loop\n(if review comments arrive)"]
    S8 --> M{"Human Merges PR"}
    M --> S9["9. Remove Worktree & Handoff to pm Reconcile"]
```

### Step 1 — Feasibility & Scoping Gate
Before touching git, the orchestrator audits the issue against the current codebase and `<specs>/`:
- Does it fit as one vertical slice within `implement.max_changed_loc` (tests included)?
- Are the Acceptance Criteria concrete and testable?
- Are the referenced `<specs>/` contracts complete and current?

If the issue is too large or underspecified, `implement` **stops immediately** and proposes a split or `/pm` re-slice rather than burning cycles in a worktree.

### Step 2 — Read, Confirm, Start
- Fetches the full issue via `gh issue view <NNN>`.
- Stops immediately if any issue in `Depends On` is still open.
- Asks you to confirm only when there is a real risk of misalignment, ambiguity, missing info, or high LOC.
- Moves the issue to **`In Progress`** on the GitHub Project board (skipped silently if `github.project` is not configured).

### Step 3 — Isolated Git Worktree
Creates a dedicated worktree from `default_branch` using the templates in `.sdlc/sdlc-config.yml`:
```bash
git worktree add <implement.worktree_path> -b <implement.branch> <default_branch>
```
Checks with `git check-ignore` that the worktree directory is gitignored (and asks before editing `.gitignore` if not). All coding, testing, and reviewing happen inside this worktree — your main checkout stays clean.

### Step 4 — Coder Subagent (`coder.md`)
Runs in a fresh context inside the worktree:
1. Installs dependencies per `.sdlc/tooling.md` (fresh worktrees have no dependencies yet).
2. Reads `CLAUDE.md`/`AGENTS.md`, `.sdlc/repo-structure.md`, and relevant `<specs>/*.md`.
3. Follows a **red-green TDD loop**, one behavior at a time:
   - **Plan** behaviors from Acceptance Criteria (not implementation steps).
   - **Tracer bullet** — one failing test (RED) + minimal code to pass (GREEN) proving the end-to-end path.
   - **Increment** — repeat RED → GREEN for each remaining behavior, testing through public interfaces so tests survive refactors.
   - **Refactor** — only on GREEN.
4. Updates **`<specs>/`** (contracts/schemas altered by the change) and **`<user_docs>/`** (whenever user-visible behavior changes) in the same PR. Leaves `<pm_docs>/` alone.
5. Runs every configured command under `quality_gates.*` (`test`, `lint`, `format_check`, `type_check`) verbatim from `.sdlc/sdlc-config.yml`. Never commits or pushes.

### Step 5 — Reviewer Subagent (`reviewer.md`, max 3 rounds)
Runs in a fresh context over **only the current issue's diff**, never writes code:
1. Re-runs `quality_gates.test`, `lint`, `format_check`, and `type_check`.
2. Audits a **7-point checklist**:
   - **Correctness** — every Acceptance Criterion, edge cases, failure paths.
   - **Specs & contracts** — matches `<specs>/*.md` and layer/module boundaries.
   - **Coexistence** — retired/reference code areas untouched unless authorized; alignment mechanisms respected.
   - **User docs** — `<user_docs>/` updated if user-visible behavior changed.
   - **Tests** — behavior-focused, public-interface, independent, non-trivial.
   - **Clarity** — intention-revealing names, named constants, no dead code or needless complexity.
   - **Completeness & safety** — no TODOs/placeholders, no debug prints, no secrets, repo conventions respected. (SAST is deferred to CI / `.sdlc/quality-gates.md`.)
3. Returns a structured verdict (`APPROVED` or `CHANGES REQUESTED`), findings (`BLOCKING` / `NON-BLOCKING`), and a **PR description draft**.
4. **Loop & escalation:** Blocking findings on rounds 1–2 go back to the coder in the same worktree. If round 3 still fails, `implement` **stops and escalates** with the branch name and findings — no push and no PR.

### Step 6 — Check Off Implementation Tasks
Because GitHub only auto-checks native sub-issue links (not markdown checkboxes inside an issue body), `implement` reads the issue body and flips genuinely completed `- [ ]` lines under **Implementation Tasks** to `- [x]`, leaving anything deferred unchecked with a note in the PR body.

### Step 7 — Commit, Push & Open PR
Commits in the worktree, pushes the branch, opens a PR against `default_branch` using the reviewer's draft (including `Closes #<NNN>`, quality-gate results, and any non-blocking notes), moves the board to **`In Review`**, and **stops**. `implement` never merges a PR.

### Step 8 — PR Feedback Loop
If automated bots, `pr-review`, or human reviewers leave comments on the PR, enter Step 8 (or invoke `implement` with the PR number directly). See **[PR Review & Feedback](PR-Review-and-Feedback)**.

### Step 9 — After You Merge
Removes the worktree (idempotently) and hands off to **`pm` post-merge reconciliation** to update `Current State`, mark the issue **Done**, and move newly unblocked dependents to **Ready**.

---

## Batch Mode (`/implement 139 to 144`)

When you pass multiple issues — a range (`#139 to #144`), a list (`#139, #141, #144`), or a set description (*"the remaining issues of plan 10"*) — `implement` automatically enters **batch mode** (`batch.md`):

- **Same repository only:** Because one PR can only close issues in its own repo, a mixed-repo set is split by repo and run as separate batches.
- **Upfront Batch Plan (one confirmation):**
  1. Expands ranges against GitHub (`gh issue list --state all`) so missing or already-closed issues are caught immediately.
  2. Builds the dependency graph from `Depends On` and shared-file coupling.
  3. Handles open external dependencies explicitly — proposing either to pull in a small `Ready` same-repo dependency or to drop the dependent issue and its transitive dependents. Stops if a dependency cycle is found.
  4. Topologically sorts the issues (placing independent issues that edit the same files adjacent) and runs the feasibility gate **per issue** (`max_changed_loc` applies per issue, never to the batch total).
  5. Presents the complete plan and waits for **one go-ahead** before creating the worktree.
- **One shared worktree, per-issue commits & scoped reviews:**
  - Derives batch worktree/branch names from `implement.worktree_path` and `implement.branch` (e.g., `.worktrees/issue-139-144`).
  - Implements each issue sequentially in dependency order: marks that issue `In Progress`, tells the coder which prior batch issues already landed (and not to rewrite them), scopes the reviewer diff strictly to `git diff <prev_sha>..HEAD`, checks off that issue's tasks, commits, and pushes after each issue.
  - Full quality gates must be **green at every issue boundary**.
- **Failure isolation:** If one issue fails 3 review rounds or hits a coder blocker:
  - Preserves the attempt on branch `batch-failed-<issue>`.
  - Resets the shared branch to `<last good SHA>` so the branch stays green.
  - Skips only that issue and issues that depend on it, continuing with any independent remainder.
  - Skipped/failed issues stay `In Progress`, never get a `Closes #N` line, and are listed in a **Not included** section of the final PR.
- **One PR at the end:** Opens a single PR closing every landed issue, moves only landed issues to `In Review`, maps any PR review comments back to their owning issue via `git blame`, and reconciles the whole batch once merged.
