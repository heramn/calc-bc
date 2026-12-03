# Changelog

Notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The project does not publish version numbers, so entries are identified by date.

## [Unreleased]

Documentation and repository organization only. `index.html` is unchanged.

### Added

- `LICENSE` (MIT).
- Documentation in `docs/`: usage guide, architecture overview and deployment notes.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1) and `SECURITY.md`.
- Issue templates for bug reports and content corrections, and a pull request template.
- CI workflow that checks `index.html` is present at the repository root and validates local links in Markdown files.
- Dependabot configuration for GitHub Actions updates.
- `.gitattributes` that stops Git from converting line endings in `index.html`.
- `.editorconfig` and `.gitignore`.
- This changelog.

### Changed

- Rewrote `README.md` with features, keyboard shortcuts, local usage, project structure and deployment notes.

## [Initial release] - 2026-12-02

### Added

- AP Calculus BC homework viewer for the Larson textbook, delivered as a single self-contained `index.html`.
- Unit 4 (Integration): 129 required questions across sections 4.1–4.6.
- Unit 5 (Logarithmic, exponential and inverse trig functions): 190 required questions across sections 5.1–5.7.
- One question at a time with its instruction clip, and the solution-manual answer on demand.
- Per-section progress tracking saved in `localStorage`.
- Per-section YouTube video links for Unit 5.
- Light and dark themes.
- Keyboard shortcuts: <kbd>←</kbd> / <kbd>→</kbd> move, <kbd>A</kbd> answer, <kbd>D</kbd> done, <kbd>V</kbd> videos, <kbd>T</kbd> theme.

[Unreleased]: https://github.com/heramn/calc-bc/compare/90f9509...HEAD
[Initial release]: https://github.com/heramn/calc-bc/commit/90f9509
