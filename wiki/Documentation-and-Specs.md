# Documentation & Specs

**adlc** separates repository documentation into **three distinct folders**, each with a clear audience, purpose, and skill owner. Paths are never hardcoded in the skills — every skill reads them from the **Folders** table in `.sdlc/repo-structure.md`.

---

## The Three Documentation Folders

| Key | Default | Audience | Holds | Written by | Read by |
|---|---|---|---|---|---|
| `specs` | `specs` | Implementers & reviewers | Normative technical specs: contracts, schemas, file formats, invariants, layering rules (`contracts/`, `layering-rules.md`) | `implement` (coder), in the **same PR** as the code | Every skill verifying behavior against contracts |
| `pm_docs` | `docs` | Builders & decision-makers | Planning & design docs: `plans/`, `product/` (articles, `fdr/`), `architecture/` (`adr/`, `code/`), `sources/`, navigation in `Home.md` & `_Sidebar.md` | `pm` exclusively (`plans/` is `pm`-only) | `brainstorm`, `implement`, `prototype`, `pr-review` |
| `user_docs` | `wiki` | End users | How to install, configure, and use what the repo ships | `implement` (coder), in the **same PR** as user-facing changes; audited by `pm` post-merge | Humans; optionally mirrored to the GitHub Wiki |

### Why keep them separate?
- **Technical specs (`<specs>/`) must never drift from shipped code.** Because `implement` updates them inside the same PR as the code change, they remain the normative ground truth for what the codebase actually enforces today.
- **Planning docs (`<pm_docs>/`) evolve before and after code.** Plans start diffuse, accumulate research and diagnosis history, synthesize into product articles, FDRs, and ADRs, and have their `Current State` reconciled after merges. Keeping `pm` as the sole writer prevents half-baked edits and preserves a clean decision trail.
- **User docs (`<user_docs>/`) serve people using the software**, not people reading internal plan maps or FDRs. Separating `user_docs` from `pm_docs` lets you mirror clean end-user documentation to a public GitHub Wiki without exposing internal planning artifacts.

---

## Configuring Folder Paths

In `.sdlc/repo-structure.md`:

```markdown
## Folders

| Key | Folder | Holds | Written by |
|---|---|---|---|
| `specs` | `specs` | Technical specs: normative contracts, schemas and invariants | /implement, in the same PR as the code |
| `pm_docs` | `docs` | Planning and design docs: `plans/`, `product/`, `architecture/`, `sources/` | /pm |
| `user_docs` | `wiki` | User documentation: how to install, configure and use what the repo ships | /implement, in the same PR as the user-facing change |
```

### Flexible configurations
- **Disable a folder (`none`):** Set any key to `none` if your repository doesn't use it (for example, a docs-only repo with `specs: none`, or an internal service with `user_docs: none`).
- **Share `pm_docs` and `user_docs`:** You may point both keys to the same folder (e.g. `wiki`) if you intentionally want your planning docs published alongside your user docs on the GitHub Wiki.
- **Existing repos with custom layouts:** When you run `setup` in an existing repo (for instance, one using MkDocs, Docusaurus, Sphinx, or mdBook where `docs/` is already user docs), `setup` inspects folder contents and lets you keep paths in place, migrate with `git mv` + link updates, or split a mixed folder.
- **Legacy fallback:** If `.sdlc/repo-structure.md` has no **Folders** table (configured before these keys existed), skills fall back to `specs = specs`, `pm_docs = wiki`, `user_docs = none` and suggest running `setup`.

---

## Inside `<pm_docs>/`

The default directory layout managed by `pm`:

```text
<pm_docs>/
├── Home.md                        # Index page (maintained by pm)
├── _Sidebar.md                    # Navigation sidebar (maintained by pm)
├── plans/
│   └── 01-feature-slug/
│       ├── 0-plan_map.md          # Lean status table & work-item overview
│       └── 1-work-item.md         # Dated history of research, diagnoses, verdicts, issues
├── product/
│   ├── <topic>.md                 # Functional rules, actors, analytical basis
│   └── fdr/
│       └── YYYY-MM-DD-<slug>.md   # Functional Decision Records
├── architecture/
│   ├── code/
│   │   └── <module>.md            # Descriptive architecture & Current State
│   └── adr/
│       └── YYYY-MM-DD-<slug>.md   # Architecture Decision Records
└── sources/                       # Reference material cited by product/analytical docs
```

*(In multi-repo umbrella repos, single-app product docs live under `<pm_docs>/product/<app>/<topic>.md` and `<pm_docs>/product/<app>/fdr/`, while cross-system docs stay at `<pm_docs>/product/`.)*

---

## Linking & Wiki Mirroring

- **Relative Markdown links inside `<pm_docs>/`:** `pm` writes relative links with the `.md` extension (e.g., ``[the FDR](../product/fdr/2026-07-29-example.md)``) so links resolve on disk and in GitHub's repository viewer. Cross-repo links use full GitHub URLs.
- **GitHub Wiki mirroring (`wiki-sync.yml`):** When enabled during `setup`, `.github/workflows/wiki-sync.yml` mirrors your `user_docs` folder (with `rsync --delete`) to `<repo>.wiki.git` on every push to `default_branch`. Remember to edit files in the repository's `user_docs` folder — never directly on the GitHub Wiki UI, because the next push overwrites manual wiki edits.
