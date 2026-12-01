# Planning & PM

The **`pm`** skill is the backbone of the ADLC planning process. Running in the main thread, `pm` owns your planning documentation (`<pm_docs>/`), GitHub issues, and (when configured) your GitHub Project v2 board. It never writes application code.

---

## Before Every Session: Sync First

Before reading any plan or routing any issue, `pm` fetches and fast-forwards the local branch to `origin/<default_branch>` (and sibling target repos in [Multi-Repo Mode](Multi-Repo-Mode)). This prevents acting on a stale plan that another session already reconciled. When a planning doc's `"Next step"` line disagrees with live GitHub issue state, `gh issue view` is always authoritative.

---

## The Four `pm` Workflows

`pm` routes your request to one of four focused workflows:

| When you want to… | Example prompts | Workflow |
|---|---|---|
| Open, resume, or advance a plan, or record findings from a discovery skill | `/pm`, *"resume plan 03"*, *"record these research findings"* | **1. Plan** (`plan.md`) |
| Turn a matured plan into durable product & architecture docs | *"synthesize this plan"* | **2. Synthesize** (`synthesize.md`) |
| Cut reviewed docs into buildable GitHub issues | *"plan issues"*, *"slice this"* | **3. Issues** (`issues.md`) |
| Reconcile after a PR merges, unblock dependents, or pick what to build next | *"post-merge"*, *"move issues to ready"*, *"what should I work on next?"* | **4. Reconcile** (`reconcile.md`) |

---

## 1. Maintaining a Plan (`plan.md`)

A plan is a collection of work items sharing one goal that start diffuse and **mature one concrete next step at a time**.

### Plan folder layout
Each plan lives under `<pm_docs>/plans/<NN>-<slug>/` (with an immutable, repository-wide two-digit sequence number):

- **`0-plan_map.md`** — The lean, permanently readable index you re-read every session. Contains:
  - Header block: **Status** (`active`, `parked`, or `complete`), **Date**, and a one-paragraph **Summary** of the goal.
  - Work-item table: `Work item | Target repo (multi-repo) | Next step | Description | Status`.
  - Brief sections per item holding only its finding/open question, why it is independent, and named dependencies.
- **`<N>-<slug>.md`** — Created the first time a work item receives substantive work. Accumulates everything returned by discovery and PM steps under dated headings (research findings + citations, diagnosis evidence, prototype verdict, brainstorm decisions, synthesized doc paths, filed issue numbers) so the full decision history stays readable.

### The `Next step` vocabulary
Every work item has exactly **one** concrete next step (an item needing two next steps is split into two work items):

| Next step | Handled by | Meaning |
|---|---|---|
| `brainstorm` | `brainstorm` skill | Shape, scope, or goal is still diffuse |
| `research` | `research` skill | An external fact decides it |
| `prototype` | `prototype` skill | Needs hands-on exploration of logic or UI |
| `diagnose` | `diagnose` skill | Defect or data drift whose mechanism is unknown |
| `decide` | `pm` + you | Two named, understood options; ready to choose |
| `write-document` | `pm` (`synthesize.md`) | Resolved enough to become durable docs |
| `create-issues` | `pm` (`issues.md`) | Synthesized docs have been **reviewed by you**; ready to slice |
| `implement` | `/implement <N>` | Sliced into a GitHub issue |
| `None` | — | Completed; history recorded in `Status` |

### The 5-step session loop
1. **Read the plan** — Opens `0-plan_map.md` and active detail files. (If no plan exists yet, starts with `brainstorm` rather than an empty folder.)
2. **Advance one work item** — Proposes which item to advance and why; dispatches on your go-ahead.
3. **Record what came back** — Appends full findings/evidence under a dated heading in `<N>-<slug>.md`, updates `Next step` and `Status` in `0-plan_map.md`.
4. **Re-read the plan in light of it** — Walks **every other work item** to check whether the new finding settles a sibling question, removes a redundant item, creates a new dependency, or reshapes scope. This keeps the plan coherent instead of drifting into parallel monologues.
5. **Report** — Summarizes what advanced, what changed elsewhere, and recommends what to advance next.

### Plan retirement
When every work item's `Next step` reaches `None`, `pm` marks the plan **complete** (retired) and updates `<pm_docs>/_Sidebar.md`. The detail files stay in place as the permanent decision trail.

---

## 2. Synthesizing Docs (`synthesize.md`)

When a plan or topic is settled (`write-document`), `pm` turns raw session findings into durable repository documentation:

1. **Audit against the real codebase first** — Reads routers, services, and storage so docs never contradict reality.
2. **Functional conclusions → `<pm_docs>/product/`** — Writes or updates one topic file (`<topic>.md` with Problem & Context, Actors & Goals, numbered Business/Functional Rules, Analytical Basis, Decisions, Open Questions) and creates dated Functional Decision Records at `<pm_docs>/product/fdr/YYYY-MM-DD-<slug>.md` (Context / Decision / Consequences).
3. **Technical decisions → `<pm_docs>/architecture/`** — Updates affected `<pm_docs>/architecture/code/*.md` files (preserving `Current State` and `Open Technical Decisions`), writes dated Architecture Decision Records in `<pm_docs>/architecture/adr/`, and links to `<specs>/*.md` rather than duplicating normative specs.
4. **Navigation update** — Adds new articles, FDRs, and ADRs to `<pm_docs>/_Sidebar.md` and `<pm_docs>/Home.md`.
5. **Hard Stop for Human Review** — `pm` reports what it wrote and **stops**. It never advances directly to creating GitHub issues until you have read the docs and explicitly confirmed.

---

## 3. Slicing into GitHub Issues (`issues.md`)

Once you confirm the synthesized docs, `pm` slices the work into small, vertical, buildable GitHub issues.

### Vertical slices & the LOC ceiling
`pm` reads the target repo's `.sdlc/repo-structure.md` to learn its actual layers and `.sdlc/sdlc-config.yml` for `implement.max_changed_loc` (default `500`, including tests). If a slice would exceed `max_changed_loc`, `pm` **must** split it into sequential dependent issues using one of three strategies:

- **Data-First Split** *(preferred for storage & schema features)* — Issue 1: domain models + storage repository + unit tests; Issue 2: service logic + API/CLI + integration tests (`Depends On: #Issue1`).
- **Capability / Scenario Split** *(preferred for complex workflows)* — Issue 1: core happy path + standard validation; Issue 2: reversals, bulk modes, or edge cases (`Depends On: #Issue1`).
- **Interface & Provider Split** *(preferred for external API integrations)* — Issue 1: DTOs, abstract interface, mock fixtures; Issue 2: live provider implementation + integration tests (`Depends On: #Issue1`).

### Parent issues & sub-issues
When grouping adds clarity, `pm` uses a fixed parent vocabulary (reusing an open parent if one already covers the scope):
- **`epic`** — Ongoing capability area with an indeterminate timeline.
- **`feature`** — Time-bounded, self-contained capability.
- **`task`** — Operational or maintenance container.

Children are linked using **both** native GitHub sub-issue links (`POST /issues/<parent>/sub_issues`) **and** a checklist in the parent issue's body.

### Standard issue template
Every buildable issue carries:
- **Summary**
- **Vertical Slice** (layers touched per `.sdlc/repo-structure.md`)
- **Coexistence & Sync** (retired/legacy compatibility notes, or `N/A`)
- **Implementation Tasks** (checkboxes ticked by `implement` before opening the PR)
- **Acceptance Criteria** (testable behaviors, not implementation steps)
- **Technical Notes** (links to `<specs>/`, contracts, gotchas)
- **Estimated LOC** (per layer + tests, at or under `implement.max_changed_loc`)
- **Depends On** (`#issue` refs, or `none`)

### Initial board status (when `github.project` is configured)
- Unblocked (`Depends On: none`) **and** not a parent → **`Ready`**
- Has open `Depends On`, or is a parent (`epic`/`feature`/`task`) → **`Backlog`**

---

## 4. Post-Merge Reconciliation & Backlog Triage (`reconcile.md`)

Called at the end of `implement` (step 9) or on demand after you merge a PR:

1. **Diff review & architecture sync** — Reviews what landed and updates `Current State` in `<pm_docs>/architecture/code/*.md`, explicitly checking cross-cutting and system-overview docs whenever a contract or public surface changed (flipping planned → shipped markers).
2. **Spec & user-docs audit** — Verifies `<specs>/` and `<user_docs>/` were updated in the PR; if a user-facing change missed user docs, notes the gap and opens a follow-up issue rather than silently writing user docs in `pm`.
3. **Cleanup & board update** — Closes the issue if the PR didn't, removes the issue's git worktree, prunes stale worktree metadata, and moves the board item to **`Done`**.
4. **Automatic dependent unblocking** — Searches open issues referencing `#<NNN>` in their `Depends On` line. Any issue whose dependencies are now all closed moves to **`Ready`** (or is reported as unblocked when no board is configured).
5. **"What should I work on next?"** — Ranks `Ready` issues by: (1) unblocked, (2) milestone/phase alignment, and (3) estimated size under `max_changed_loc`, presenting a one-line rationale per pick.
