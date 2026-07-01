# Nightfall: The Observatory Problem

A short, replayable **literary game** for the classroom — an interpretive companion to Isaac Asimov's 1941 novelette *Nightfall*. Built as the **Option A (pulp-magazine) redesign** of the original *Nightfall / Kalgash* prototype.

It keeps the original's real-time **3D world of Kalgash** — six suns, one hidden moon, thirty thousand stars, a procedural ridge and an observatory refuge — and wraps it in the Option A shell: a full pulp menu system, a redesigned HUD, an Observatory decision hub, event cards, multiple interpretive endings, and a copyable student reflection log.

> This game is an *adaptation, not a replacement* for the story. As you play, notice what the game turns into rules: **light, fear, evidence, public trust, and memory.** Your goal is not only to survive Nightfall, but to decide what should be preserved when the light returns.

---

## Play

Open `index.html` from a web server (GitHub Pages, or `python3 -m http.server` in this folder). It needs no build step — a single HTML file plus the asset pack. A WebGL-capable browser is required.

**Controls** — `WASD` move · mouse look · `Shift` run · `Space` jump · `E` gather fuel / recover evidence / **enter the Observatory** · `F` plant a torch (1 fuel) · `Esc` pause.

## The loop (5–10 minutes)

1. **Survey the ridge** — gather fuel from trees and recover glowing **evidence fragments**.
2. **Build safe light** — plant torches; **Composure** drains in darkness and drains fast under the Stars, and recovers in light.
3. **Reach the Observatory** and press `E` — choose only 2–3 of six stations. You can't do everything; interpretation is a matter of priority.
4. **Survive the eclipse** — your **ending** reflects what you understood and preserved, not just whether you lived.

## Systems

- **Meters** — Composure (orientation under darkness), Light Exposure, Public Trust, Evidence (0–5), Fuel, Eclipse Timer.
- **Roles** — Astronomer · Journalist · Citizen · Archivist (each changes starting resources and how trust, composure, or evidence behave).
- **Difficulty** — Student · Standard · Hard · Custom (runtime, drain, evidence goal, and Public Trust are instructor-adjustable in Custom).
- **Chapters** — I *Before Nightfall* (full loop) · II *The Eclipse* (start at dusk) · III *The Stars* (start at totality, for demos/discussion).
- **Observatory stations** — Telescope, Archive Wall, Debate Table (event card), Flame Room, Broadcast Tower, Window Slit.
- **Endings** — Dawn Survived, Archivist, Witness, Warning Unheeded, False Comfort, Archive Lost, Collapse.
- **Reflection log** — every run ends with a copyable record + a discussion prompt; runs can be saved to the local **Observatory Archive**.

## Accessibility (Settings)

Reduced motion (no camera sway or flashing), high-contrast HUD, larger text, sound on/off, and instructor prompts. Preferences persist locally. No rapid flashing is used during the star reveal.

## Instructor tip

Append `?debug` to the URL to expose a small `window.NF` helper (jump to the Observatory hub, an ending, etc.) for demonstrations. It has no effect on normal play.

## Credits & disclosure

World of Kalgash after Isaac Asimov, *Nightfall* (1941). **No copyrighted story text is reproduced** — all in-game fragments are original paraphrase. Pulp "Option A" art direction, the 3D world, and the classroom design were assembled with **generative-AI tools under human direction**.
