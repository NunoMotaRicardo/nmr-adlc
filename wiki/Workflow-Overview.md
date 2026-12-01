# Workflow Overview

**adlc** implements an end-to-end Agentic Developer Lifecycle (ADLC) that turns an unstructured idea into reviewed, tested, documented software — without giving up human control over scope, architecture, or merges.

---

## The End-to-End Lifecycle

```mermaid
flowchart TD
    subgraph P1["Phase 1: Shape & Explore"]
        A["Idea or Problem"] --> B["brainstorm\n(1 question at a time)"]
        B --> C["pm: Plan Map\n(0-plan_map.md)"]
        C <--> D1["research\n(primary sources)"]
        C <--> D2["prototype\n(throwaway worktree)"]
        C <--> D3["diagnose\n(reproduce & bisect)"]
    end

    subgraph P2["Phase 2: Plan & Slice"]
        C --> E["pm: Synthesize\n(product/, architecture/, FDRs, ADRs)"]
        E --> G1{"Human Checkpoint:\nReview docs & say go"}
        G1 --> F["pm: Slice Issues\n(vertical slices ≤ max_changed_loc)"]
    end

    subgraph P3["Phase 3: Build & Verify"]
        F --> G["implement: Feasibility Gate\n& Dependency Check"]
        G --> H["Isolated Git Worktree"]
        H --> I["Coder Subagent\n(TDD red-green + specs + user docs + gates)"]
        I --> J["Reviewer Subagent\n(fresh context, max 3 rounds)"]
        J -->|CHANGES REQUESTED| I
        J -->|APPROVED| K["Check off Issue Tasks\n& Open PR (Closes #N)"]
    end

    subgraph P4["Phase 4: Review, Ship & Reconcile"]
        K --> L["pr-review (Standards + Spec)\n& Bot / Human Reviews"]
        L --> M["implement Step 8:\nPR Feedback Loop"]
        M --> G2{"Human Checkpoint:\nApprove & Merge PR"}
        G2 --> N["pm: Post-Merge Reconcile\n(Current State, cleanup, Done, unblock Ready)"]
    end
```

---

## The Four Phases Explained

### Phase 1 — Shape & Explore
Work rarely starts clear enough to code immediately. Instead of letting an agent hallucinate requirements, you start with **`brainstorm`** to interview through every decision branch one question at a time (each with a recommended answer). The result is a coherent goal broken into independently actionable **work items**, each assigned a concrete `Next step`:

- Still vague? → **`brainstorm`**
- Blocked on an external fact, API, or library behavior? → **`research`**
- Needs hands-on feel for a state model, data shape, or UI layout? → **`prototype`**
- Something is broken or drifting and the mechanism is unknown? → **`diagnose`**
- Two understood options remain? → **`decide`** (you and `pm`)

Discovery skills never edit planning docs directly. They return cited findings, verdicts, or confirmed mechanisms to **`pm`**, which records them in the plan and re-evaluates sibling work items.

### Phase 2 — Plan & Slice
**`pm`** maintains the plan folder (`<pm_docs>/plans/<NN>-<slug>/`) as work items mature one step at a time. Once an item (or the whole plan) is settled:

1. **Synthesize (`write-document`)** — `pm` audits the real codebase first, then writes durable product docs (`<pm_docs>/product/`), functional decision records (`fdr/`), architecture docs (`<pm_docs>/architecture/code/`), and architecture decision records (`adr/`).
2. **Human Review Stop** — `pm` stops and asks you to read the synthesized docs before any GitHub issue is created.
3. **Slice (`create-issues`)** — Once you confirm, `pm` cuts vertical slices across the repository layers defined in `.sdlc/repo-structure.md`, ensuring every issue stays under `implement.max_changed_loc` (tests included). It creates issues with acceptance criteria, `Depends On` links, optional parent/sub-issue links, labels, milestones, and sets unblocked non-parent issues to **Ready** on the optional project board.

### Phase 3 — Build & Verify
**`implement`** drives one GitHub issue — or a dependency-ordered **batch** of issues in one shared worktree — to a merge-ready pull request:

1. **Feasibility gate** — Audits the issue against current code and `<specs>/` before creating a worktree. Oversized or underspecified issues stop early for re-slicing.
2. **Isolated worktree** — Creates a clean branch and git worktree (`implement.worktree_path`), runs the dependency setup from `.sdlc/tooling.md`, and moves the issue to **In Progress**.
3. **Coder subagent** — Works in a fresh context following a strict red-green TDD cycle (behavior tests through public interfaces), updates normative `<specs>/` and user-facing `<user_docs>/` in the same PR, and runs all configured `quality_gates.*` (`test`, `lint`, `format_check`, `type_check`) verbatim.
4. **Reviewer subagent (max 3 rounds)** — Audits only the current issue's diff in a fresh context against the 7-point checklist and quality gates. Blocking findings loop back to the coder; if round 3 still fails, the loop stops and escalates without opening a PR.
5. **Open PR** — Checks off completed `- [x]` tasks on the GitHub issue, commits, pushes, opens a PR with `Closes #N`, moves the board to **In Review**, and stops.

### Phase 4 — Review, Ship & Reconcile
Once the PR is open on GitHub:

1. **External & automated review** — Run **`pr-review`** for an independent two-axis audit (**Standards** + **Spec**) published as a real GitHub PR review (`COMMENT` or `REQUEST_CHANGES`, never `APPROVE`), alongside any automated reviewer bots (`review.bots`) or human reviewers.
2. **PR Feedback Loop (`implement` step 8)** — Independently verifies every open review comment against the code (taking nothing on faith), delegates confirmed bugs to the coder with regression tests, writes clear rationales for declined comments, replies inline, resolves every thread, and offers to file follow-up issues for real untracked debt.
3. **Human merge** — You review and merge the PR on GitHub.
4. **Post-merge reconciliation (`pm`)** — Updates `Current State` in `<pm_docs>/architecture/code/*.md` (including cross-cutting/system-overview docs), verifies `<specs>/` and `<user_docs>/` stayed current, removes the worktree, marks the issue **Done**, scans open issues whose `Depends On` just cleared to move them to **Ready**, and summarizes what to work on next.

---

## Human-in-the-Loop Checkpoints

The workflow is deliberately designed around explicit pauses where human judgement matters most:

| Stage | Pause / Gate | Why |
|---|---|---|
| `setup` | One question at a time; never commits | You control your `.sdlc/` contract, folder moves, and git history. |
| `brainstorm` | One question at a time with a recommendation | Surfaces hidden branches before plans or code harden around wrong assumptions. |
| `pm` (`synthesize` → `issues`) | Hard stop after writing planning docs | GitHub issues are outward state; you read and agree to the docs before issues exist. |
| `implement` (Step 1 & 2 / Batch Step 0) | Stops on oversized/underspecified issues, open dependencies, or batch plan confirmation | Prevents wasted worktree runs on poorly scoped or blocked issues. |
| `implement` (Step 5) | Escalates after 3 failed review rounds | Avoids infinite agent loops; no PR is opened on a failing review. |
| `implement` (Step 7) & `pr-review` | Never auto-merges; `APPROVE` is never submitted | Final merge and approval authority always belongs to the human. |
| `implement` (Step 8) | Asks once in a batch before filing follow-up tech-debt issues | Keeps the backlog clean without auto-creating unwanted issues. |

---

## Ownership Matrix: Who Writes What

Clear ownership prevents agents from clobbering each other's files or letting docs drift silently:

| Artifact / Surface | Owner | Notes |
|---|---|---|
| `.sdlc/` configuration | `setup` (human commits) | Read by all other skills; never guessed. |
| `<pm_docs>/plans/` | `pm` exclusively | Discovery skills return findings to `pm`; they never write here. |
| `<pm_docs>/product/`, `<pm_docs>/architecture/`, `Home.md`, `_Sidebar.md` | `pm` | Synthesized from plans and updated (`Current State`) post-merge. |
| `<specs>/` (normative contracts, schemas, invariants) | `implement` (coder) | Updated in the **same PR** as the code change. |
| `<user_docs>/` (install, configure, use) | `implement` (coder) | Updated in the **same PR** as user-facing changes; audited by `pm` post-merge. |
| Application code & test suite | `implement` (coder) | Always written in an isolated git worktree, never on `default_branch`. |
| Throwaway prototypes | `prototype` | Lives in a throwaway worktree, never merges; only the verdict / ADR survives. |
| GitHub Issues & Project board | `pm` & `implement` | `pm` creates, closes, marks `Ready`/`Done`; `implement` moves `In Progress`/`In Review`. |
| GitHub PR Review | `pr-review` | Posts `COMMENT` or `REQUEST_CHANGES`; never modifies code or board status. |

---

## A Day-in-the-Life Walkthrough

Here is what a typical feature looks like from start to finish:

1. **You:** *"Let's brainstorm adding CSV export to the CLI."*
   → **`brainstorm`** asks targeted questions one by one (columns, streaming vs buffered, flag names, error behavior), then returns 2 work items: one needing `research` (checking library streaming behavior) and one needing `write-document`.
2. **You:** *"`/pm` open a plan from this."*
   → **`pm`** creates `<pm_docs>/plans/01-csv-export/0-plan_map.md` and dispatches **`research`** on the streaming question.
3. **`research`** inspects the pinned library's source code and official docs and returns cited findings to **`pm`**. **`pm`** appends them to `1-streaming-export.md` and re-reads item 2 in light of what was learned.
4. **You:** *"Synthesize this plan."*
   → **`pm`** audits the codebase, writes `<pm_docs>/product/csv-export.md` and updates `<pm_docs>/architecture/code/`, then **stops** for your review.
5. **You:** *"Looks good — plan issues."*
   → **`pm`** cuts two vertical issues (`#12` core formatter + unit tests, `#13` CLI command + integration tests, `Depends On: #12`), links them under a Feature parent `#11`, and moves `#12` to **Ready**.
6. **You:** *"`/implement 12`"* (or *"`/implement 12 to 13`"* for batch mode)
   → **`implement`** checks feasibility, creates `.worktrees/issue-12`, runs the coder subagent (red-green TDD + specs + user docs + quality gates) and reviewer subagent until **APPROVED**, checks off `#12`'s tasks, and opens a PR with `Closes #12`.
7. **You:** *"`/pr-review main`"*
   → **`pr-review`** posts a real GitHub PR review with inline Standards and Spec comments.
8. **You:** *"Handle the PR comments on PR #45."*
   → **`implement`** (step 8) verifies every comment, fixes confirmed bugs with regression tests, replies inline, and resolves all threads.
9. **You** review and merge PR #45 on GitHub, then say *"Post-merge for #12"*.
   → **`pm`** updates `Current State`, removes the worktree, marks `#12` **Done**, sees `#13`'s `Depends On` is now clear, and moves `#13` to **Ready**.
