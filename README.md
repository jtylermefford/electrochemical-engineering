# Electrochemical Engineering: interactive lecture notes (public edition)

Interactive lecture notes for **ChE 194 · Electrochemical Engineering** at UC Santa Barbara, by J. Tyler Mefford.

**Read the notes:** <https://jtylermefford.github.io/electrochemical-engineering/>

These notes are a companion to Thomas F. Fuller and John N. Harb, *Electrochemical Engineering* (Wiley, 2018). They follow the book chapter by chapter, and section, equation, and illustration numbers refer to the book. Figures from the book and from journal articles are not reproduced (a short text description stands in their place), and every worked example and practice problem uses new numbers written for these notes.

## What's here

| File | Contents |
|---|---|
| `index.html` | Table of contents: every lecture with a description and its list of interactive panels |
| `Lecture1_interactive.html` … `Lecture22_interactive.html` | One self-contained page per lecture (Lecture 8 covers Lectures 8 and 9, so there is no Lecture 9 file) |
| `robots.txt` | Lets search engines read the pages' `noindex` tag (see below) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

Each lecture opens with a review of the previous one and contains worked examples, interactive panels driven by sliders, quizzes, a summary of key equations, a glossary, and practice problems with solutions. Navigation bars at the top and bottom of every lecture link to the previous lecture, the contents, and the next lecture, so the set reads like a textbook. Pages work offline once loaded, on laptops, tablets, and phones, with no login or plugins.

## Accessibility

The pages are built to WCAG 2.1 AA: every interactive panel has a text description, colour is always paired with text labels, all controls (including the clickable plots) work from the keyboard, slider values are announced to screen readers, and the layout reflows at 320 px width. Automated checks (axe-core) pass on every page. If you find a barrier, please open an issue.

## Search engines

Every page carries `<meta name="robots" content="noindex, nofollow">`, so the site is reachable by link but kept out of search results. To make it searchable later, remove that tag from each HTML file (it sits right after `<meta charset="utf-8">`).

## License

Copyright © 2026 J. Tyler Mefford. The text, worked examples, practice problems, and interactive panels are licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). Material owned by others is cited where it appears and is not covered by this license. See [LICENSE.md](LICENSE.md).

## Disclaimer

Provided for education only, as is, without warranty of any kind. The models and numbers are teaching approximations and may contain errors; check calculations independently and do not rely on them for design, safety, or regulatory decisions. These notes are not endorsed by the University of California, John Wiley & Sons, or the textbook's authors.
