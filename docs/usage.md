# Usage guide

This guide covers everything the viewer does. It applies equally to the [live site](https://mrmckean.vercel.app) and to a local copy of `index.html`.

## Layout

- **Header.** Unit tabs (Unit 4, Unit 5), one chip per section showing how many questions are done, the number of questions left in the unit, and the theme toggle. A thin bar under the header shows overall progress for the unit.
- **Question card.** The section and question number, the textbook page, any assignment note for the section, the instruction clip and the question clip. When you reveal the answer, the solution clip appears beside or below the question.
- **Navigation bar.** Back, Show answer, Mark done and Next.

Clips are scaled together so the whole question fits on screen without scrolling. On narrow or short screens (up to 760 px wide or 560 px tall) the page switches to a scrolling layout with a sticky navigation bar.

## Moving between questions

- Use **Back** and **Next**, or <kbd>←</kbd> and <kbd>→</kbd>.
- Use the **Jump to** menu to go straight to any question. Questions are grouped by section, and finished ones are marked with ✓.
- Click a **section chip** to jump to the first unfinished question in that section. If the section is complete, it opens the first question.
- Click a **unit tab** to switch units. Each unit remembers where you left off.

## Answers

Press **Show answer** or <kbd>A</kbd> to reveal the solution-manual answer for the current question. Press it again to hide it. The answer is hidden again whenever you move to another question.

## Progress

Press **Mark done** or <kbd>D</kbd> to mark the current question done, and press it again to undo. Completed questions show a "Done" badge, a ✓ in the Jump to menu, and count toward the section chip and the unit progress bar. A section chip shows ✓ once all its questions are done.

### Where progress is stored

Progress is saved automatically in your browser's `localStorage`. Nothing is sent to a server, and there is no account or sync.

As a result:

- Progress belongs to one browser on one device. Another browser, another device or a private window starts fresh.
- Progress is tied to the site's origin. The live site, a `file://` copy and `http://localhost` each keep separate progress.
- Clearing site data for the page erases progress.

The storage keys are listed in [architecture.md](architecture.md#storage).

### Resetting progress

The viewer has no reset button. To start over, clear the site data for the page in your browser settings. To reset only one unit, open the browser's developer tools and remove that unit's key from Local Storage (`calc-unit4-hw-v1` or `calc-unit5-hw-v1`).

## Section videos (Unit 5)

Each Unit 5 section has a **Videos** button that lists related YouTube videos. Each video has one or more time ranges, and each range opens YouTube in a new tab at its start time. The button does not appear for Unit 4 sections.

Open or close the list with the button or <kbd>V</kbd>. Close it with <kbd>Esc</kbd> or by clicking anywhere outside it.

## Theme

Toggle between light and dark with the moon/sun button or <kbd>T</kbd>. The page always starts in light mode until you choose dark; it does not follow the operating system setting. Your choice is remembered. In dark mode the scanned clips are inverted so they remain readable on a dark background.

## Keyboard shortcuts

| Key | Action |
| --- | ------ |
| <kbd>←</kbd> | Previous question |
| <kbd>→</kbd> | Next question |
| <kbd>A</kbd> | Show or hide the answer |
| <kbd>D</kbd> | Mark done or not done |
| <kbd>V</kbd> | Open or close the videos list (only when the section has videos) |
| <kbd>T</kbd> | Toggle light/dark theme |
| <kbd>Esc</kbd> | Close the videos list |

Shortcuts are ignored while a form control such as the Jump to menu has focus, and when <kbd>Ctrl</kbd>, <kbd>Alt</kbd> or <kbd>⌘</kbd> is held, so browser shortcuts keep working.

## Linking to a question

The URL hash always reflects the current question, so you can bookmark or share a link to it. The format is the section number without the dot, a hyphen, and the exercise number:

```text
https://mrmckean.vercel.app/#41-3    Section 4.1, question 3
https://mrmckean.vercel.app/#53-9    Section 5.3, question 9
```

Opening such a link switches to the right unit automatically. A hash that does not match a required question is ignored.

## Known limitations

- **Section 4.6 (Numerical Integration).** The exercise page for this section was not available in the source material, so its 8 questions show a placeholder instead of a question clip. The solution-manual answer is still available and restates each problem.
- **Fonts.** The page loads its typefaces from Google Fonts. Offline, it falls back to system fonts. Everything else, including all clips, is embedded in the file.
