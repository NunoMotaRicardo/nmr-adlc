# adlc — Agentic Developer Lifecycle

Welcome to the documentation for **adlc** (`nmr-adlc`), a tool-neutral plugin that brings a structured, human-in-the-loop Agentic Developer Lifecycle (ADLC) to any GitHub repository.

Instead of asking a single agent session to guess requirements, write code, invent architecture, and open unreviewed PRs all at once, **adlc** separates software delivery into eight focused skills with explicit handoffs, isolated git worktrees, and clear human checkpoints.

```mermaid
flowchart LR
    Idea["Rough Idea"] --> Brainstorm["brainstorm"]
    Brainstorm --> PM["pm (Plan)"]
    PM <--> Discovery["research / prototype / diagnose"]
    PM --> Synth["pm (Synthesize Docs)"]
    Synth --> Gate1{"Human Review"}
    Gate1 --> Slice["pm (Slice Issues)"]
    Slice --> Impl["implement (Worktree: Coder ↔ Reviewer)"]
    Impl --> PR["GitHub PR"]
    PR --> Review["pr-review & Bots"]
    Review --> Feedback["implement (PR Feedback Loop)"]
    Feedback --> Gate2{"Human Merge"}
    Gate2 --> Reconcile["pm (Post-Merge Reconcile)"]
```

---

## Core Philosophy

1. **You own outward state.** Agents draft plans, write docs, implement code, and review diffs — but **you** review synthesized docs before GitHub issues are created, **you** confirm risky scopes or batch plans before worktrees start, and **you** always approve and merge pull requests. No skill auto-merges or submits a GitHub `APPROVE` event.
2. **Zero repo hardcoding.** Skills contain no project names, branch names, folder paths, or test commands. Every repository defines its own layout, quality gates, worktree conventions, and documentation folders in `.sdlc/`. If a required config file is missing, skills stop and tell you rather than guessing.
3. **Clear ownership & Hot/Cold context boundaries.** Plans (`plans/`), unified decisions (`decisions/`), modular current-state specs (`specs/`), and human docs (`user_docs`) each have one home — keeping hot agent context small while preserving full history and artifacts for humans. Discovery skills (`brainstorm`, `research`, `prototype`, `diagnose`) are read-only or throwaway and return their findings to `pm`.
4. **Fresh contexts for adversarial checks.** In `implement` and `pr-review`, the coder, internal reviewer, and two-axis diff reviewer run in fresh subagent contexts (or explicit inline phases where a tool lacks subagents) so review judgement isn't biased by the author's reasoning.
5. **Tool-neutral Agent Skills.** Every skill is a plain `SKILL.md` package distributed via the [nmr-plugins](https://github.com/NunoMotaRicardo/nmr-plugins) marketplace for Claude Code, Antigravity, Gemini CLI, Codex, Copilot CLI, and Cursor.

---

## Documentation Guide

### Getting Started
| Page | What you'll learn |
|---|---|
| **[Installation & Setup](Installation-and-Setup)** | Prerequisites, installing in your AI tool, running `setup` in a new or existing repo, and optional GitHub Project / Wiki setup. |
| **[Workflow Overview](Workflow-Overview)** | The complete end-to-end ADLC flow, human-in-the-loop checkpoints, ownership matrix, and a day-in-the-life walkthrough. |

### The Lifecycle
| Page | What you'll learn |
|---|---|
| **[Discovery & Exploration](Discovery-and-Exploration)** | Turning vague ideas into facts and decisions with `brainstorm`, `research`, `prototype`, and `diagnose`. |
| **[Planning & PM](Planning-and-PM)** | Maturing plans, synthesizing product/architecture docs, slicing vertical GitHub issues, and post-merge reconciliation with `pm`. |
| **[Implementation Loop](Implementation-Loop)** | Running `implement` for one issue or a dependency-ordered batch: feasibility gate, worktrees, TDD coder, and internal reviewer gate. |
| **[PR Review & Feedback](PR-Review-and-Feedback)** | Publishing two-axis GitHub reviews (`pr-review`) and triaging bot/review comments to resolution (`implement` step 8). |

### Configuration & Architecture
| Page | What you'll learn |
|---|---|
| **[Repository Configuration (`.sdlc/`)](Repository-Configuration)** | File-by-file guide to `sdlc-config.yml`, `repo-structure.md`, `tooling.md`, `quality-gates.md`, `repos.yml`, and GitHub Issue/PR templates. |
| **[Documentation & Specs](Documentation-and-Specs)** | How `plans`, `decisions`, `specs`, and `user_docs` separate hot context from cold permanent records. |
| **[Multi-Repo Mode](Multi-Repo-Mode)** | Separating a `project` repo from managed `target` repos (code, operations, IaC, docs) via `repos.yml` and `project_repo`. |

### Reference
| Page | What you'll learn |
|---|---|
| **[Skills Reference](Skills-Reference)** | One-page cheat sheet of all 8 skills, triggers, inputs, outputs, and guardrails. |
