# Contributing

Thanks for taking the time to help. This is a small project, and the notes below are meant to make contributions easy to review and safe to merge.

## What is welcome

- **Documentation:** fixes and clarifications to the README, the `docs/` folder or the other guides.
- **Repository organization:** templates, CI, editor configuration and similar housekeeping.
- **Content reports:** a wrong answer, a missing or mislabelled question, a broken video link or timestamp. Please open an issue with the [content correction](https://github.com/heramn/calc-bc/issues/new?template=content_correction.yml) template.
- **Bug reports:** layout or behaviour problems. Please use the [bug report](https://github.com/heramn/calc-bc/issues/new?template=bug_report.yml) template and include your browser and device.

## About `index.html`

`index.html` is the entire production site at <https://mrmckean.vercel.app>, and every push to `main` deploys it. To keep production stable:

- **Do not modify `index.html` unless an issue explicitly asks for that change.** This includes reformatting, whitespace cleanup, adding a doctype, or splitting the file up. Pull requests that touch it without that context will be asked to drop the change.
- When a change to the site is requested, keep the diff to the minimum needed and describe the visible effect in the pull request.
- Do not rename the `localStorage` keys (see [docs/architecture.md](docs/architecture.md#storage)). Renaming them wipes everyone's saved progress.

The file is about 6.5 MB, mostly base64-encoded images, and most editors handle it poorly. If you only need to read part of it, use a tool such as `grep` or `less` rather than opening it in an editor that may reformat it on save.

## Testing locally

No tools are needed beyond a browser. Open `index.html` directly, or serve the folder:

```sh
python3 -m http.server 8000
# visit http://localhost:8000
```

If your change touches `index.html`, check at least the following in a desktop browser and on a narrow window or phone:

- [ ] Unit 4 and Unit 5 tabs both load, and the section chips show the right counts.
- [ ] Back and Next, the Jump to menu, and the section chips navigate correctly.
- [ ] Show answer reveals and hides the solution.
- [ ] Mark done updates the counter and chips, and survives a page reload.
- [ ] The Videos list opens on Unit 5 sections and its links open YouTube at the right time.
- [ ] Light and dark themes both render clips legibly.
- [ ] Keyboard shortcuts work: <kbd>←</kbd> <kbd>→</kbd> <kbd>A</kbd> <kbd>D</kbd> <kbd>V</kbd> <kbd>T</kbd> <kbd>Esc</kbd>.
- [ ] A link such as `#41-3` opens that question.

If your change does not touch `index.html`, confirm that it is unchanged:

```sh
git diff --stat -- index.html   # should print nothing
```

For documentation changes, preview the Markdown on GitHub (or in your editor) and check that relative links resolve. CI also checks local links in Markdown files.

## Pull requests

1. Fork the repository and create a branch from `main` with a descriptive name, such as `docs/usage-typos` or `fix/dark-mode-contrast`.
2. Keep each pull request focused on one change. Separate unrelated fixes.
3. Write commit messages in the imperative mood, with a short summary line ("Fix broken link in deployment guide").
4. Fill in the pull request template, including how you tested.
5. Add a line under **Unreleased** in [CHANGELOG.md](CHANGELOG.md) if the change matters to users or contributors.

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.
