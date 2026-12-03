# calc-bc

[![Live site](https://img.shields.io/badge/live-mrmckean.vercel.app-2552c8)](https://mrmckean.vercel.app)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A homework viewer for AP Calculus BC, built around the Larson textbook. It shows one required question at a time with its instruction clip, reveals the solution-manual answer when you ask for it, and tracks your progress through each section. The entire app is a single self-contained `index.html` with every clip embedded as an image, so there is nothing to install or build.

**Live site: <https://mrmckean.vercel.app>**

## Features

- **One question at a time.** Each required exercise appears with its textbook instructions and page number. Section 4.6 is a known exception: its exercise page was missing from the source material, so those questions show a placeholder (the solution still restates the problem).
- **Answers on demand.** The solution-manual answer stays hidden until you choose to show it.
- **Progress tracking.** Mark questions done and follow per-section and per-unit progress. Progress is saved in your browser.
- **Section videos (Unit 5).** Each Unit 5 section links to YouTube videos, each opening at the relevant start time.
- **Light and dark themes.** Dark mode inverts the scanned clips so they stay readable.
- **Keyboard-driven.** Every common action has a single-key shortcut.
- **Shareable links.** The URL hash identifies the current question, for example `#53-9` (Section 5.3, question 9).

## Content

| Unit | Topic | Sections | Required questions |
| ---- | ----- | -------- | -----------------: |
| 4 | Integration | 4.1 – 4.6 | 129 |
| 5 | Logarithmic, exponential and inverse trig functions | 5.1 – 5.7 | 190 |

## Keyboard shortcuts

| Key | Action |
| --- | ------ |
| <kbd>←</kbd> / <kbd>→</kbd> | Previous / next question |
| <kbd>A</kbd> | Show or hide the answer |
| <kbd>D</kbd> | Mark the question done or not done |
| <kbd>V</kbd> | Open or close the section's videos (Unit 5) |
| <kbd>T</kbd> | Switch between light and dark theme |
| <kbd>Esc</kbd> | Close the videos panel |

See [docs/usage.md](docs/usage.md) for the full guide.

## Running locally

Clone the repository and open `index.html` in a browser:

```sh
git clone https://github.com/heramn/calc-bc.git
cd calc-bc
open index.html        # macOS; use xdg-open on Linux or start on Windows
```

To serve it over HTTP instead, use any static file server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Progress is stored per origin, so progress saved on the live site does not carry over to a local copy (and vice versa).

## Project structure

```text
.
├── index.html            The entire application: markup, styles, script and embedded images
├── docs/
│   ├── usage.md          Using the viewer: navigation, answers, progress, videos, themes
│   ├── architecture.md   How the single-file app is put together
│   └── deployment.md     How the site is hosted on Vercel
├── .github/              Issue and pull request templates, and Dependabot config
├── .editorconfig         Editor settings (index.html is excluded so it is never rewritten)
├── .gitattributes        Line-ending rules (index.html is never converted)
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
└── SECURITY.md
```

## Documentation

- [Usage guide](docs/usage.md): navigation, answers, progress, videos, themes and deep links
- [Architecture](docs/architecture.md): data model, rendering, storage keys and layout fitting
- [Deployment](docs/deployment.md): Vercel setup and release process

## Deployment

The site is hosted on Vercel and served at <https://mrmckean.vercel.app>. Each push to `main` deploys to production automatically, and there is no build step. Details are in [docs/deployment.md](docs/deployment.md).

## Contributing

Issues and pull requests are welcome, especially for documentation and content corrections. `index.html` is the production site, so please do not modify it unless an issue explicitly asks for that change. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

To report a security concern, see [SECURITY.md](SECURITY.md).

## Screenshots

None yet. Screenshots of the live site are welcome as a contribution.

## License

The code and documentation are released under the [MIT License](LICENSE). Copyright © 2026 Heram Nagabhairu.

Textbook exercises and solution-manual excerpts shown in the viewer remain the property of their respective copyright holders and are not covered by this license.
