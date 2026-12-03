# Architecture

The application is one static HTML file, `index.html`, of about 6.5 MB. It has no build step, no framework, no dependencies to install and no backend. Opening the file in a browser is the same as running the app.

## File layout

`index.html` contains, in order:

1. **Head content and styles.** A `<title>`, a Google Fonts stylesheet link, and one `<style>` block. Theme colours are CSS custom properties on `:root`, overridden under `:root[data-mode="dark"]`.
2. **Theme bootstrap.** A small inline `<script>` that reads the saved theme from `localStorage` and applies dark mode before the page paints, which avoids a flash of the light theme.
3. **Markup.** The header (unit tabs, section chips, counter, theme toggle), the question card and the navigation bar. Content inside the card is rendered by script.
4. **Application script.** One inline `<script>` holding the content data and all behaviour.

The file begins directly with `<title>` and has no `<!DOCTYPE html>`, `<html>`, `<head>` or `<body>` tags. Browsers parse it correctly anyway, and the deployed site depends on this exact file, so the markup is intentionally left as it is. No HTML validator is run against it for this reason.

## Data model

All content is declared as constants in the application script.

| Constant | Contents |
| -------- | -------- |
| `SECTIONS4`, `SECTIONS5` | Sections for each unit. Each section has an `id` (such as `"4.1"`), a `title`, an optional assignment `note`, and a list of required questions `qs`. |
| `IMG` | A map from clip name to a base64 `data:image/png` URL. Every instruction, question and solution clip lives here. |
| `PARTS` | One entry per unit: its id, its `localStorage` key, its sections, and the label shown above the unit tabs. |
| `SHORT` | Short section names used on the section chips. |
| `VIDEOS` | Unit 5 video lists by section: title, YouTube video id, and one or more `[start, end, note?]` time ranges. |

Each question records its exercise number `n`, the clip names for its instructions (`instr`), question (`img`) and solution (`sol`), and its textbook `page`. At startup each question also gets a key built from the section id without the dot and the exercise number, for example `41-3`. That key is used for progress tracking and URL hashes.

## Rendering

The script keeps the current unit, the index of the current question and the set of completed keys in memory. `render()` rebuilds the question card, section chips, Jump to menu and counters from that state. It then updates the URL hash with `history.replaceState`, saves progress and refits the clips. Every action (navigate, toggle answer, mark done, switch unit) changes state and calls `render()`.

A `hashchange` listener handles links to a specific question, including links that switch units.

## Layout fitting

`fit()` scales every clip in the card by one shared factor so the whole question fits the available height without scrolling. It tries several arrangements, such as answer beside or below the question and instructions beside or above the question. For each arrangement it binary-searches the largest scale between 0.08× and 1.8× that fits, then picks the best result. It runs after images load, on resize, and once web fonts are ready.

On small screens (`max-width: 760px` or `max-height: 560px`) fitting is skipped and the page uses a normal scrolling layout.

## Storage

All persistent state is in `localStorage`, and every access is wrapped in `try`/`catch`, so the app still works when storage is unavailable (progress is simply not saved).

| Key | Value |
| --- | ----- |
| `calc-unit4-hw-v1` | JSON `{"done": [...question keys], "pos": number}` for Unit 4 |
| `calc-unit5-hw-v1` | The same structure for Unit 5 |
| `calc-hw-part-v1` | The last unit viewed (`4` or `5`) |
| `calc-hw-mode` | `"dark"` or `"light"` |

On first visit with no saved unit, the viewer opens Unit 5. A matching URL hash takes precedence over the saved unit and position.

Renaming any of these keys would orphan existing users' progress, so they should be treated as a stable interface.

## External resources

- **Google Fonts** (Source Serif 4, IBM Plex Sans, IBM Plex Mono) are loaded at runtime. System fonts are used if they cannot load.
- **YouTube** links in the Unit 5 videos list open in a new tab with `rel="noopener noreferrer"`. No video is embedded in the page.

Nothing else is fetched. There are no analytics, cookies or third-party scripts.
