# The Bach Club · Vicky's Bachelorette Weekend est. 2027

A website (three tabs: Welcome, The Trip, The Crew — hash routing in one file) for Vicky's bachelorette weekend in Paros, Greece, shared with the bridesmaids. Hosted on GitHub Pages from the `main` branch (root).

## How the site is built
- Everything lives in `index.html`: HTML, CSS (in `<style>`) and JavaScript (in `<script>`). No build step, no frameworks.
- All party content (title, blurb, bride's note, countdown date, itinerary, villa, costs, deadlines, crew) lives in the `PARTY` object near the bottom of `index.html`. Change content there, not in the HTML markup.
- Theme: "Seashells & Wedding Bells" — pearl, white, cream, brown and red. Colours are CSS variables in `:root`. Fonts: Playfair Display (headings), Pinyon Script (red script accents), Jost (body).
- Villa photos live in `images/stay/`; crew photos go in `images/crew/<firstname>.jpg` (lowercase) and show on polaroids in black and white, with a shell placeholder until added.

## Rules
- Keep it one self-contained `index.html` unless asked otherwise. Images go in an `images/` folder.
- It must look good on phones first; most bridesmaids will open it on mobile.
- The site is public: never add home addresses, door codes, phone numbers or payment account numbers.
- GitHub Pages can't store form submissions. To collect answers from the bridesmaids, embed a Google Form (or similar) rather than building a backend.
- Commit straight to `main` with a short, clear message; the live site updates within a couple of minutes.
