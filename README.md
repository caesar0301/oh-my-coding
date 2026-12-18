# Oh-My-Coding

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills Format](https://img.shields.io/badge/format-Agent%20Skills%201.0-blue)](https://agentskills.io)

Oh-My-Coding (OMC) is a **multi-skill repo** of Agent Skills for coding work.
It currently ships two independent skills:

| Skill                                          | Short name | What it does                                                                                                                                                                        |
| ---------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`oh-my-coding`](skills/oh-my-coding/)         | OMC        | Decidable API design guidance: a seven-principle, shape-neutral philosophy plus curated case studies from large-scale data APIs. Borrow the philosophy, never the shape.            |
| [`oh-my-codereview`](skills/oh-my-codereview/) | OMCR       | Deep static code review of a change set (Git or SVN) that produces one structured, evidence-backed report with severity-graded findings, a conclusion, and a prioritized todo list. |

## Skills

### oh-my-coding — decidable API design guidance

It turns API design from taste into seven checkable invariants and keeps
real-world API knowledge in isolated, informative case studies.

> **Borrow the philosophy, never the shape.**

What it provides:

- A shape-neutral **philosophy** of seven principles — one operation envelope,
  resource-oriented bounded verbs, cursor-first pagination, request-scoped
  idempotency, uniform envelope with additive evolution, two-layer
  machine-readable errors, and projection as parameter — each with rules and an
  acceptance test.
- A **case-study subcategory** for Google BigQuery API design, including the
  explicit list of vendor shapes that must not be copied.
- A strict separation of layers: project contracts > philosophy > case studies.
  Adding a case study never changes the philosophy.

Structure:

```text
skills/oh-my-coding/
├── SKILL.md                              # skill entry point, modes, workflow
└── references/
    └── api-design/
        ├── README.md                     # reference-layer contract, dispatch, subcategory index
        ├── philosophy.md                 # normative seven principles (shape-neutral)
        └── google-bigquery-api-design.md # informative case study subcategory
```

Modes:

| Mode               | Trigger                                   | Scope                                             |
| ------------------ | ----------------------------------------- | ------------------------------------------------- |
| `design` (default) | "design this API", "add a new capability" | Apply all seven principles to a proposed contract |
| `review`           | "review this API design"                  | Audit a contract for violations, with evidence    |
| `principle`        | "explain P3"                              | One principle only                                |

### oh-my-codereview — evidence-bound static code review

You point it at a change. OMCR pins the reviewed revision to an immutable SHA,
maps exactly what changed, applies language-agnostic review rules plus
pluggable per-language packs, then delivers a single report whose findings a
maintainer can trust and act on.

> **Findings a maintainer can trust and act on.**

That means:

- **Evidence-bound** — every Critical/Major finding cites a location, quotes real code, and states a concrete consequence
- **Mechanically validated** — the report skeleton, placeholders, and sibling references are checked by `validate_report.py` before delivery
- **Severity is a rubric, not a mood** — Critical / Major / Minor / Learning / Praise, with conclusions `Approve` / `Comment` / `Request Changes`
- **Scope-disciplined** — review only the requested scope; never modify the reviewed code
- **Layered knowledge** — language-agnostic rules stay separate from pluggable language packs; adding a language never requires editing a general rule

A single, reproducible four-step workflow:

```
Prepare → Context → Review → Report
```

Every run produces exactly one deliverable: `.omcr/{review-id}/code-review.md`.
All artifacts for one review live in that single output directory.

Modes (select from a single phrase; when none matches, `full` is used without
asking):

| Mode             | Trigger example                                  | Scope                                        |
| ---------------- | ------------------------------------------------ | -------------------------------------------- |
| `full` (default) | "review this MR", "code review"                  | All applicable categories                    |
| `necessity`      | "should this change be made?"                    | Necessity only                               |
| `security`       | "only check security"                            | Security only                                |
| `documentation`  | "only review doc consistency"                    | Documentation only                           |
| `concurrency`    | "only check concurrency"                         | Concurrency only                             |
| `dependencies`   | "only check licenses and dependencies"           | Dependencies only                            |
| `io`             | "only check path and IO safety"                  | IO only                                      |
| `style`          | "only check style"                               | Style only, via the applicable language pack |
| `simplification` | "can this be clearer without changing behavior?" | Behavior-preserving simplification only      |

The skill is **static analysis only**: it does not execute the reviewed code or
run its tests, and it never modifies the reviewed code. Language-agnostic rules
live in `references/general/`; language-specific knowledge lives only in
`references/languages/{lang}/`. Two packs ship by default:

| Pack      | Covers        | Normative style authority                                                                                                                                                                                   |
| --------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `python/` | `.py`, `.pyi` | Official Google Python Style Guide, vendored verbatim                                                                                                                                                       |
| `rust/`   | `.rs`         | Curated digest of the [Rust Style Guide](https://doc.rust-lang.org/style-guide/), [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/), and [Effective Rust](https://www.effective-rust.com/) |

A repository's own `rustfmt.toml`, `clippy.toml`, or style configuration takes
precedence on conflict. To add a language, follow
[the pack contract](skills/oh-my-codereview/references/languages/README.md).

## Quick start

### Install

**Claude Code Marketplace**

```text
/plugin marketplace add caesar0301/oh-my-coding
/plugin install oh-my-coding@oh-my-coding
/plugin install oh-my-codereview@oh-my-coding
/reload-plugins
```

**npx skills**

```bash
npx skills add caesar0301/oh-my-coding
```

### Use it in plain language

Once the skills are loaded, talk naturally:

| You might say                                                         | What runs                                                          |
| --------------------------------------------------------------------- | ------------------------------------------------------------------ |
| "Review this API design against the seven principles"                 | `oh-my-coding` review mode                                         |
| "How should I add a post-processing action without breaking clients?" | `oh-my-coding` design mode                                         |
| "Explain P4 with the BigQuery case study"                             | `oh-my-coding` principle mode                                      |
| "Review this MR", "review the changes"                                | `oh-my-codereview` full review of the change set                   |
| "Review this diff against main"                                       | `oh-my-codereview` full review of `--range main...HEAD`            |
| "Only check security"                                                 | `oh-my-codereview` single-category `security` review               |
| "Is this change necessary?"                                           | `oh-my-codereview` `necessity` review                              |
| "Only check style"                                                    | `oh-my-codereview` `style` review via the applicable language pack |

## Repository layout

```
oh-my-coding/
├── skills/
│   ├── oh-my-coding/                    # API design skill (OMC)
│   │   ├── SKILL.md
│   │   └── references/api-design/
│   └── oh-my-codereview/                # Static code review skill (OMCR)
│       ├── SKILL.md
│       ├── references/
│       │   ├── general/                 # Language-agnostic review rules
│       │   └── languages/               # Pluggable per-language packs (python/ and rust/ included)
│       └── scripts/
│           ├── analyze_git_diff.py      # Git/SVN diff analysis → changes.json
│           └── validate_report.py       # Report skeleton validation
├── .claude-plugin/marketplace.json      # Claude Code marketplace manifest (multi-plugin)
├── Makefile                             # Format / check targets
└── .github/workflows/ci.yml             # CI: JSON / YAML / Markdown format checks
```

Details: [`skills/oh-my-coding/SKILL.md`](skills/oh-my-coding/SKILL.md) and
[`skills/oh-my-codereview/SKILL.md`](skills/oh-my-codereview/SKILL.md).

## Adding a reference subcategory (oh-my-coding)

1. Add `skills/oh-my-coding/references/api-design/<case>.md` with a principle
   mapping table and an explicit "do not copy" section.
2. Add one row to the subcategory tables in `references/api-design/README.md`
   and `SKILL.md`.

No philosophy or workflow changes are needed.

## Development

For contributors working in this repo:

```bash
make help
make check           # CI: JSON/YAML/MD format checks
```

History in [`CHANGELOG.md`](CHANGELOG.md).

## License

MIT License — see [LICENSE](LICENSE).
