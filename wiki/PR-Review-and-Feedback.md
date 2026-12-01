# PR Review & Feedback

Once a pull request is open, **adlc** closes the quality loop with two complementary steps:
1. **`pr-review`** — An independent, two-axis diff audit (**Standards** + **Spec**) published as a real GitHub PR review with inline comments and code suggestions.
2. **PR Feedback Loop (`implement` step 8)** — Triage, verification, regression-tested fixes, inline replies, and thread resolution for all review comments (from `pr-review`, automated bots, or humans).

---

## Part 1: Two-Axis Review (`pr-review`)

`pr-review` runs as an orchestrator in your main thread and delegates the actual code audit to a fresh-context subagent (`diff-review.md`). It never modifies code and never changes board status.

### Inputs & invocation
Invoke with a fixed point (commit SHA, branch, tag, `HEAD~5`, or your default branch) and optionally a PR number or spec/issue pointer:
- `/pr-review main`
- *"Review PR #195 since main"*
- *"Review changes since `v0.3.0`"*

If no open PR exists for the current branch, `pr-review` automatically runs **read-only** and prints the structured report in chat instead of publishing to GitHub.

### The Two Independent Axes

Findings are kept strictly separate across two unranked axes so a PR can cleanly pass one and fail the other without hiding either signal:

#### Axis 1 — Standards
Audits the diff against:
- **Repo coding conventions** (`CLAUDE.md` / `AGENTS.md`).
- **Normative contracts & layering rules** (`<specs>/*.md` and `.sdlc/repo-structure.md`).
- **Repo non-negotiables** (retired/reference code constraints, coupling rules, data-path rules, no secrets).
- **Fowler Code Smell Baseline** (*Refactoring*, ch. 3): 12 smells evaluated as **judgement calls** (never hard violations), with repo standards always taking precedence:
  - *Mysterious Name* · *Duplicated Code* · *Feature Envy* · *Data Clumps* · *Primitive Obsession* · *Repeated Switches* · *Shotgun Surgery* · *Divergent Change* · *Speculative Generality* · *Message Chains* · *Middle Man* · *Refused Bequest*.

> **CI owns mechanics; `pr-review` owns judgement.** Lint, formatting, type checking, security scanning (SAST), and tests are assumed to be gated by CI (unless `.sdlc/quality-gates.md` says otherwise), so `pr-review` spends its attention on design, contracts, and intent.

#### Axis 2 — Spec
Resolves the spec source automatically (in priority order: explicit issue/spec prompt → commit message `#N` / `Closes #N` → matching `<specs>/*.md` or `<pm_docs>/architecture/adr/`) and reports:
- **`missing`** — Requirements asked for by the issue/spec that are missing or partial.
- **`scope-creep`** — Behavior added in the diff that nobody asked for.
- **`wrong`** — Requirements that appear implemented but contradict the spec.

### Anchored Inline Comments & Publishing
1. Every finding is verified against the post-image file on disk (from `git rev-parse --show-toplevel`, handling git worktrees accurately) and anchored to its exact patch line (`RIGHT` for added/modified lines, `LEFT` for removed/context lines). Cross-file or unanchored findings go cleanly into the top-level review body.
2. Clean, mechanical single-location fixes include GitHub ```` ```suggestion ```` blocks; structural refactors are described in prose so suggestions never mangle code.
3. The orchestrator builds a pending GitHub review via `jq` and submits it in one atomic review event:
   - **`REQUEST_CHANGES`** — when there is at least one *hard* Standards violation or a `missing` / `wrong` Spec finding.
   - **`COMMENT`** — otherwise.
   - **`APPROVE` is never submitted.** Approval and merge authority stays exclusively with you.
4. Verifies the posted review body via `gh api` before reporting the review URL and comment counts.

> **Why `pr-review` doesn't move board status:** A review finding is a *claim* until verified against the code. Triage happens in `implement` step 8, which is where the issue moves back to `In Progress` if real code fixes are confirmed.

---

## Part 2: PR Feedback Loop (`implement` Step 8)

Whenever a PR receives review comments — from automated bots listed in `review.bots`, from `pr-review`, or from human reviewers — trigger the feedback loop (e.g., *"Handle the review comments on PR #45"* or `/implement` with the PR number).

### Step-by-step triage and resolution

1. **Load open top-level comments** — Fetches all un-replied PR review comments (automatically triaging any unlisted commenting bot and offering to add it to `review.bots` in `.sdlc/sdlc-config.yml`).
2. **Attach to the PR branch** — Uses the existing issue worktree (or fetches `pull/<N>/head:pr-<N>`). Only ever adds commits — **never force-pushes, amends, or rebases**.
3. **Verify every finding against real code** — Takes nothing on faith. Reads surrounding callers, domain models, and `<specs>/` contracts, then classifies each comment:
   - **Confirmed bug (blocking)**
   - **Confirmed non-blocking** (style, minor robustness, nitpick)
   - **Confirmed but out of scope or unreachable**
   - **Not a bug** (reviewer misread code or spec)
   - Ambiguous findings are flagged to you before resolving.
4. **Board decision after triage** — Only if at least one confirmed finding requires code changes does the issue move back to **`In Progress`** (in batch mode, mapped via `git blame` so only implicated issues move). If everything is declined or already tracked, the issue stays at **`In Review`**.
5. **Fix confirmed bugs (Coder subagent)** — Batches confirmed fixes to `coder.md` with two extra requirements:
   - One **regression test per fix** (failing before, passing after).
   - **Docs updated in the same commit** if the fix changes a `<specs>/` contract or `<pm_docs>/architecture/` `Current State` (including cross-cutting/system-overview docs).
   - Commits describe *what* was fixed and *why* (never vague *"address PR comments"*).
6. **Reason through non-fixes** — For declined or out-of-scope items, writes a concise explanation (actual risk, why it doesn't apply now, what would make it worth revisiting) and checks existing issues/docs to avoid filing duplicates for non-blocking findings.
7. **Reply inline & resolve every thread** — Replies directly on each comment thread (with commit SHA + regression test for fixes, or the rationale for declines), then resolves every replied thread via GitHub GraphQL `resolveReviewThread`.
8. **Offer to track remaining real debt** — Asks you once in a batched question whether to open follow-up GitHub issues for any real, untracked, unfixed findings or carry-forward notes.
9. **Check & resolve merge conflicts** — Checks whether the PR has merge conflicts against `default_branch` and resolves them.
10. **Board & report** — Moves any issue that dropped to `In Progress` back to **`In Review`**, prints a complete triage summary, and stops for you to review and merge.
