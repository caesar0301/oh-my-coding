# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Merged the `oh-my-codereview` repository into this repo as a second skill
  (`skills/oh-my-codereview/`), preserving its git history; this repo is now a
  multi-skill repo.
- Marketplace manifest now lists two plugins: `oh-my-coding` and
  `oh-my-codereview`.
- Combined root files (README, CHANGELOG, Makefile, `.gitignore`, CI workflow)
  cover both skills.

## [oh-my-codereview 0.1.1] - 2026-12-18

### Added

- New `simplification` review category (`[simplification]` tag):
  behavior-preserving clarity checks in `references/general/simplification.md`,
  with implementation and structural lenses.
- New `simplification` single-category mode and conditional loading rules in
  `SKILL.md`; the Python and Rust language packs now reference the rule file.
- README modes table and marketplace manifest updated for the new mode; plugin
  version bumped to `0.1.1`.

## [oh-my-codereview 0.1.0] - 2026-10-27

### Added

- Rust language pack (`references/languages/rust/`): `README.md` index, `review-checklist.md` with Rust-specific instantiations of the general category tags, and `rust-style-reference.md`, a curated, attributed digest of the official Rust Style Guide, the Rust API Guidelines, and Effective Rust. Dispatch already worked via `.rs` → `rust` in `analyze_git_diff.py`; no general rule or script changes were needed.
- README "Language packs" section documenting the bundled Python and Rust packs and their style authorities
- Skill skeleton: `SKILL.md` orchestrator with auto-detection, phase-guard, and confirmation gates
- Operations: `init`, `gather`, `analyze`, `lens`, `report`, `recheck`, `audit`, `version`, `workflow`, `qa`
- Review lenses: correctness, security, performance, concurrency, api-contract, test-coverage, adversarial
- Workflow patterns: Standard (default), Rapid, Deep-Audit, Security-Focus, Loop
- Evidence-bound finding format (`F-0NN`), verdict rubric (PASS / PASS_WITH_ISSUES / FAIL)
- Reference docs: REFERENCE, GRAPH, GATES, LLM-STATE, per-op references
- Repo scaffolding: README, Makefile, CI workflow, Claude marketplace plugin manifest

### Changed

- Migrated the `soothe-code-review` skill into this repo as `skills/oh-my-codereview/`, replacing the previous orchestrator-style skill
- Renamed the skill to `oh-my-codereview` with short name **OMCR** (was OCR); rebranded README, Makefile, `.gitignore`, and marketplace manifest
- Review output/state directory renamed `.review/` → `.omcr/`, config file `.codereview` → `.omcr`, and scripts updated accordingly
- README and marketplace descriptions rewritten to describe the migrated static-review skill (modes, `.omcr/{review-id}/code-review.md` report, severity rubric)

## [oh-my-coding 0.0.1] - 2026-11-27

### Added

- Initial `oh-my-coding` Agent Skill with `design`, `review`, and `principle`
  modes and a four-step workflow.
- Seven-principle, shape-neutral API design philosophy (`references/api-design/philosophy.md`).
- API design reference layer contract and subcategory index
  (`references/api-design/README.md`).
- Google BigQuery API design case-study subcategory with principle mapping and
  an explicit "borrow philosophy, never the shape" exclusion list
  (`references/api-design/google-bigquery-api-design.md`).
- Claude plugin marketplace manifest, README, Makefile, and license.
