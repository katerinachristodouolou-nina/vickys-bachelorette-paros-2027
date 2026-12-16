# The Bach Club · Vicky's Bachelorette Weekend est. 2027

A website (three tabs: Welcome, The Trip, The Crew — hash routing in one file) for Vicky's bachelorette weekend in Paros, Greece, shared with the bridesmaids. Hosted on GitHub Pages from the `main` branch (root).

## How the site is built
- Everything lives in `index.html`: HTML, CSS (in `<style>`) and JavaScript (in `<script>`). No build step, no frameworks.
- All party content (title, blurb, bride's note, countdown date, itinerary, villa, costs, deadlines, crew) lives in the `PARTY` object near the bottom of `index.html`. Change content there, not in the HTML markup.
- Theme: coastal and chic, "Seashells & Wedding Bells". Nude sand, white, driftwood brown and light Aegean blue, with all hand-lettering in red. Colours are CSS variables in `:root`. Fonts: Bodoni Moda (headings), Mrs Saint Delafield (red hand-lettering), Instrument Sans (body).
- The welcome page is an animated beach (SVG waves washing up the sand, a pearl strand, hand-drawn shells you can tap for notes). Keep it the one big moment; the rest is quieter scrapbook detail (tape, flipping polaroids and postcards, ticket day picker, tick-off receipt, dinner-theme swatch cards with mood boards in a pop-up).
- Mood boards live in `images/mood/`; the bride photo is `images/vicky.jpg`.
- Villa photos live in `images/stay/`; crew photos are `images/crew/<firstname>.jpg` (lowercase, 4:5 crop).

## Rules
- Keep it one self-contained `index.html` unless asked otherwise. Images go in an `images/` folder.
- It must look good on phones first; most bridesmaids will open it on mobile.
- The site is public: never add home addresses, door codes, phone numbers or payment account numbers.
- GitHub Pages can't store form submissions. To collect answers from the bridesmaids, embed a Google Form (or similar) rather than building a backend.
- Commit straight to `main` with a short, clear message; the live site updates within a couple of minutes.
