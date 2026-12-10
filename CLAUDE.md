# History Website: Industrial Revolution Flashcards

A study site for the World History unit on the Industrial Revolution. It has the same structure as `~/Desktop/Bio Website` with a redesigned look.

- **Flashcards:** 30 terms in 3 sets: Industry & innovation, Work & city life, and Labor & reform. The cards have a 3D flip, a "Show definition first" toggle, shuffle, and "Got it" tracking. Known cards are **saved between visits** (localStorage key `ir-flashcards-known`).
- **Test mode:** 20 questions on 20 different terms picked at random. Each question is randomly either term → definition or definition → term. It has 4 choices with exactly 1 correct answer. Decoys are picked **by length** (`make()` randomly decides how many decoys are longer than the answer, then takes near-length terms on each side), so the right answer is the longest choice only about 25% of the time. Keys 1–4 or A–D answer. A results screen lists the missed terms.

## Images (added 2026-12-08)
- `images/` has 31 JPEGs: one per term plus `hero.jpg` (Coalbrookdale by Night, de Loutherbourg). All come from Wikimedia Commons, resized to 1000px (the hero to 1600px). The folder is about 7 MB.
- 29 images are public domain. Two are Creative Commons and need their credit kept: Productivity (spinning jenny, Markus Schweiß, CC BY-SA 3.0) and Reform (NCLC poster, J.D. Thomas, CC BY-SA 2.0).
- `IMG[k]` in the script is parallel to `C[k]`: `{f, cap, art, lic, licUrl, src, pos}`, where `pos` is the object-position for cropping portraits. `HERO` is the banner image.
- Images appear in the hero banner, the set selector covers (`COVER` indexes), the card fronts (a 16:9 photo) and backs (a photo strip and caption), the "All terms" gallery grid, term → definition test questions, and the missed-terms list. The "Image credits" list at the bottom of the page is generated from `IMG`.
- Definition → term test questions show **no** image, because the picture would give the answer away. With "Show definition first" on, the front photo is hidden for the same reason.

## Cinematic hero (added 2026-12-10)
- The full-screen hero plays `media/reel.mp4`, a 25 s silent loop (2.7 MB, H.264, 1280x720) cut with ffmpeg from three public-domain Commons films: *Le Secret de l'acier* (1912 steelworks), *Empire State Express* (1896) and *Ford assembly line* (c. 1930). `media/poster.jpg` is its first frame. CSS grades it to sepia plus an amber `.tint` layer, and adds film grain, flicker, scratches, spinning gears and rising embers on a canvas.
- Under the hero is a scrolling film strip of all 30 images; clicking a frame opens that card. A sticky toolbar (brand + mode switch) appears after the strip scrolls away. Gallery tiles fade in on scroll and change from sepia to colour on hover.
- With prefers-reduced-motion the video, embers and animations are off, and the Coalbrookdale painting (`images/hero.jpg`) shows instead. There is a Pause film button.
- The films are credited at the top of "Image credits".

## Flashcard + test upgrades (added 2026-12-10)
- Cards: a stacked deck behind the card, 3D tilt and glare following the mouse, drag or swipe right = Got it / left = Review again (GOT IT / REVIEW labels fade in while dragging), a KNOWN stamp, fly-out and slide-in animations, a slow zoom on the photo, and confetti + toast when every card in a set is known. Key R = review again.
- Test: choose 10/20/30 questions (20 default). Three question types: term→definition, definition→term, and **picture→term**. Picture questions only use terms in `PICQ` (images that clearly show one term), and `LOOKALIKE` groups keep confusable terms out of their decoys. The test also has progress dots, a 🔥 streak, a timer, and an explanation card after every answer (picture, term, definition, caption); Enter or → moves on. The results screen shows a letter grade, an animated ring, time and best streak, a by-set breakdown, the missed terms, "Retry the N I missed", and a best score saved in localStorage (`ir-test-best`); scores ≥ 90% get confetti.

## Code
- Everything is in one file, `index.html` (HTML, CSS and JS; no build step). Google Fonts loads Spectral, Source Serif 4 and IBM Plex Mono, falling back to Georgia.
- `C` holds `[setIndex, term, definition]`. The definitions were copied exactly from the user's screenshots of the term lists.
- `make(k,type)` builds a test question; `N=20` sets the test length.
- Light and dark themes follow the system setting.
- Check for syntax errors with `osascript -l JavaScript` (Node isn't installed).

## Status (2026-12-08)
- Built and checked locally: the script parses, and 2,000 simulated tests produced no malformed questions. Screenshots were checked in light and dark mode at desktop and phone width.
- **Live:** https://shorebreakos.github.io/history-flashcards/ (repo https://github.com/ShorebreakOS/history-flashcards, public; GitHub Pages from `main` at `/`). To update: edit, commit, `git push`; the site refreshes in about a minute.
