# History Website: Industrial Revolution Flashcards

A study site for the World History unit on the Industrial Revolution. It has the same structure as `~/Desktop/Bio Website` with a redesigned look.

- **Flashcards:** 30 terms in 3 sets: Industry & innovation, Work & city life, and Labor & reform. The cards have a 3D flip, a "Show definition first" toggle, shuffle, and "Got it" tracking. Known cards are **saved between visits** (localStorage key `ir-flashcards-known`).
- **Test mode:** 20 questions on 20 different terms picked at random. Each question is randomly either term → definition or definition → term. It has 4 choices with exactly 1 correct answer: the term itself, 2 decoys from the same set and 1 from another set. Keys 1–4 or A–D answer. A results screen lists the missed terms.

## Code
- Everything is in one file, `index.html` (HTML, CSS and JS; no build step). Google Fonts loads Spectral, Source Serif 4 and IBM Plex Mono, falling back to Georgia.
- `C` holds `[setIndex, term, definition]`. The definitions were copied exactly from the user's screenshots of the term lists.
- `make(k,type)` builds a test question; `N=20` sets the test length.
- Light and dark themes follow the system setting.
- Check for syntax errors with `osascript -l JavaScript` (Node isn't installed).

## Status (2026-12-08)
- Built and checked locally: the script parses, and 2,000 simulated tests produced no malformed questions. Screenshots were checked in light and dark mode at desktop and phone width.
- Git is set up locally. It is **not on GitHub yet**; it would deploy the same way as Bio Website (a public repo under ShorebreakOS, then GitHub Pages from `main` at `/`).
