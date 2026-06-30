# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project aims
to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Open-source scaffolding: MIT `LICENSE`, `CONTRIBUTING.md`,
  `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue/PR templates, and CI.
- README: hero banner placeholder, badges, Star History chart, and Contributors
  display.

## [1.0.0] - 2026-06-30

### Added
- The **OKF Studio** Agent Skill: `SKILL.md` orchestrator, four `references/`
  guides, four `assets/` templates.
- Deterministic, pure-stdlib scripts: `ingest.py`, `validate_okf.py`,
  `build_index.py`, `link_check.py`, `visualize.py`, plus `okf_common.py`.
- Six-phase pipeline (Connect → Ingest → Understand → Synthesize → Assemble →
  Validate) producing conformant OKF v0.1 bundles.
- `bundles/<name>/` output convention and self-describing `AGENTS.md` /
  `CLAUDE.md` connection files (ignored by the validators).
- A demo bundle under `examples/`.

[Unreleased]: https://github.com/your-username/okf-studio/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/your-username/okf-studio/releases/tag/v1.0.0
