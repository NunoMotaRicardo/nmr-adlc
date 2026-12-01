# Discovery & Exploration

Before writing planning docs or slicing GitHub issues, ambiguous ideas need clarity, external assumptions need proof, tricky designs need to be felt in motion, and bugs need confirmed root causes.

**adlc** provides four specialized discovery skills: **`brainstorm`**, **`research`**, **`prototype`**, and **`diagnose`**. None of them write to `<pm_docs>/plans/` or merge code to your default branch — they return concrete findings, verdicts, or work items to **`pm`**, which records them in the plan.

---

## Choosing the Right Skill

Pick the skill by what the work item actually lacks:

| What is missing? | Use | Output returned to `pm` |
|---|---|---|
| Scope, goal, or trade-offs are still diffuse | **`brainstorm`** | Confirmed decisions + independently actionable work items with next steps |
| An external fact decides it (library semantics, API behavior, spec, data format) | **`research`** | Cited answer from primary sources + impact on work item |
| A state model, data shape, or UI layout can't be settled on paper | **`prototype`** | Answer/verdict + design ready for an ADR (code is thrown away) |
| Something in code or stored data is wrong and the cause is unknown | **`diagnose`** | Local reproduction, causal mechanism, blast radius, and fix sketch |

> Running the wrong discovery skill wastes time: a brainstorm where an external fact is missing turns into guessing; a prototype where two options are already understood builds throwaway code unnecessarily.

---

## `brainstorm` — Relentless Interactive Interview

**When to use:** Opening a new plan from a rough idea, stress-testing a design, asking to be grilled, or advancing a `pm` work item whose next step is `brainstorm`.

### How it works
- **One question at a time, with a recommended answer first.** You can confirm, correct, or pick an alternative without doing all the framing yourself.
- **Looks before asking.** Checks nearby code, `<pm_docs>/`, `<specs>/`, and existing plan detail files before asking you something already discoverable in the repo.
- **Relentless on every branch.** Keeps interviewing until every open branch — including ones that surfaced mid-session — is confirmed or explicitly deferred with a reason.
- **Writes no files.** Returns its output to `pm`.

### Two entry points
1. **Opening a plan** — Drives toward the shared goal first, then splits the findings into work items.
2. **Advancing one work item** — Scoped strictly to that item (and its detail file). Questions that belong to sibling items are returned in the report rather than resolved out of scope.

### Splitting into work items
A finding becomes its own work item when **it can be handed to someone carrying no context on the others**. For each work item, `brainstorm` captures:
- The finding or open question
- Why it is independent
- Dependencies it has or creates (by work-item title)
- Its concrete **next step** (`brainstorm`, `research`, `prototype`, `diagnose`, `decide`, `write-document`, `create-issues`, or `implement`)

---

## `research` — Primary-Source Investigation

**When to use:** Whenever a decision turns on an external fact — how a library behaves at the pinned version, an API's real response shape, a file format, or a standard.

### Core rules
- **One sentence, one question.** States a crisp question before reading starts so it doesn't return an unfocused literature review. Additional questions are noted as still open.
- **Primary sources only:**
  - *Library or API behavior* → its source code and official docs at the exact version pinned in your repo's lockfile/manifest — not blog posts.
  - *Data format or provider semantics* → provider documentation plus a real sample from the actual endpoint or store.
  - *This repo's behavior* → the actual code, `<specs>/*.md`, and git history.
  - *Standards and specs* → the spec text itself.
- **Flags secondary sources.** If a claim can only be backed by a secondary write-up, it is explicitly flagged as secondhand along with the primary source that couldn't be reached.
- **Runs in the background** when supported so you can keep working while it reads.

### Structured report
Every question returns four parts:
1. **The answer** — stated plainly.
2. **The evidence** — URLs, file paths and line numbers, versions, or quoted command output. Claims without a source do not ship.
3. **What it means for the work item** — how the finding alters shape, scope, or next step.
4. **What stayed open** — unresolved questions and what would settle them.

---

## `prototype` — Throwaway Code That Answers One Question

**When to use:** When a design question can't be settled on paper — *"does this state transition model actually feel right?"* or *"which layout makes this screen clear?"*

### Isolated & disposable by design
`prototype` creates a **dedicated git worktree** using `prototype.worktree_path` and `prototype.branch` from `.sdlc/sdlc-config.yml` (installing dependencies per `.sdlc/tooling.md`). Because the branch **never merges** to `default_branch`:
- Repo conventions, tests, polish, and abstractions are skipped on purpose so you learn fast.
- Data is strictly in-memory or read from a **read-only copy** — never the real production store.
- One command runs it from the worktree.

### Two prototype branches

#### 1. Logic Prototype (`LOGIC.md`)
For business logic, state machines, or data transformations.
- Isolates the pure logic in its own module (no I/O, no terminal prints) behind a clean interface (`(state, action) -> state`, state machine, or pure transforms).
- Drives it with a tiny interactive terminal shell that redraws the full screen on every keypress, displaying the full current state and keyboard shortcuts at the bottom.
- Ideal for catching *"wait, that transition shouldn't be legal"* bugs in the idea itself.

#### 2. UI Prototype (`UI.md`)
For visual layout, information hierarchy, and interaction feel.
- Generates **structurally different variations** (default: 3 — `VariantA`, `VariantB`, `VariantC`) — not minor color tweaks.
- Strongly prefers mounting inside an **existing route** via a `?variant=` query parameter so you judge the variants against real headers, real density, and real data (a standalone `/prototype` route is a last resort).
- Renders a high-contrast floating switcher bar at bottom-center with `←` / `→` keyboard cycling and shareable URLs.

### What survives
**Only the answer survives — never the code.**
- The verdict goes to `pm` (recorded in the work item's detail file).
- A validated design (winning layout, confirmed state model, and why alternatives failed) is captured as a dated ADR in `<pm_docs>/architecture/adr/` via `pm`.
- Real production code is built later from an issue via `implement`. Once you're done learning, remove the worktree (`git worktree remove <prototype.worktree_path>`) and discard the branch.

---

## `diagnose` — Root-Cause Investigation

**When to use:** When something in the codebase or stored data produces wrong values, fails unexpectedly, or drifts between two representations, and the mechanism isn't known yet.

### Scope & boundaries
- **In scope:** Local, reproducible, read-only investigation across the repo's code (per `.sdlc/repo-structure.md`), test suite, `<specs>/` invariants, and data at rest.
- **Out of scope:** Live production operations (running-system logs, network/connectivity, scheduled jobs). If the evidence only lives in production, `diagnose` hands it back rather than speculating.
- **Read-only:** `diagnose` never writes fixes or mutates stored data. Fixes go through `pm` → `implement`.

### Five-step method
1. **State the symptom precisely** — Observed vs. expected with concrete values.
2. **Reproduce locally** — A failing test, direct store query, or service call before theorizing. If it cannot be reproduced, that is the first finding.
3. **Narrow / bisect** — Check values at each layer boundary (per `.sdlc/repo-structure.md`) or use `git log` / `git bisect` to isolate where valid input first turns wrong.
4. **Confirm the mechanism** — Pinpoint the exact line or data condition and demonstrate causality (making the symptom appear and disappear on demand).
5. **Report to `pm`** — Returns: **Symptom**, **Reproduction** (exact command/test), **Mechanism**, **Blast radius** (other records, date ranges, downstream consumers), **Fix sketch** (plus regression test idea), and **What stayed unexplained**.
