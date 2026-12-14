# CONCRETE

**A PS1-style first-person horror game that runs from a single HTML file.**

You wake inside a procedurally generated brutalist concrete facility. Six shards are hidden somewhere in its halls — collect them all and the exit door opens. But the facility is not empty. Figures stand at the end of corridors and watch you. The lights fail. Your sanity frays. And after the door… it keeps going.

<p align="center">
  <img src="screenshots/title.png" width="48%" alt="Title screen">
  <img src="screenshots/corridor.png" width="48%" alt="A concrete corridor, lit only by your flashlight">
  <img src="screenshots/figure.png" width="48%" alt="A figure standing at the end of the corridor">
  <img src="screenshots/pause.png" width="48%" alt="Pause menu with the debug action panel">
</p>
<p align="center"><i>title screen · a corridor · something is standing there · pause menu + debug panel</i></p>

## How to run

No build, no server, no install:

1. Download or clone this repo
2. Open `index.html` in any modern browser

That's it — the game ships with a local copy of three.js and works straight from `file://`.
(If you prefer a server: `python3 -m http.server` → http://localhost:8000)

## Controls

| Input | Action |
|---|---|
| `W A S D` + mouse | Move / look |
| `F` | Flashlight |
| `E` | Take a pill (+55 sanity — they're scarce) |
| `LMB` | Fire the pistol — *if* you find one. One bullet: it wounds the figure, and the wound buys you ~20 seconds before it closes and the hunt starts again. |
| `M` | Mute |
| `O` | Visual debug mode |
| `Esc` | Pause / release mouse |

## Features

- **PS1 render pipeline** — 426×240 internal resolution, vertex snapping, ordered dithering, film grain, vignette, chromatic aberration, and glitch bursts as your sanity drops
- **Bodycam layer** — REC ● indicator with timestamp, barrel distortion, view lag
- **Procedural facility** — a new maze every run; dim shard guides point the way to the exit door
- **Sanity system** — creeping dread events as it falls; the facility reacts to you
- **The figures** — they appear, they stare, they hunt. Sometimes in packs. One of them carries a lamp, and it isn't for you. A wounded figure flees — and leaves a trail of blood on the floor that stays behind as evidence, even after you die.
- **Endless escalation** — opening the exit door is not an ending. The facility just gets worse.
- **All audio synthesized** — every sound effect is generated live with WebAudio oscillators and noise. The game has zero audio files.
- **Debug action panel** — spawn a pistol, trigger a hunt, or tune ambient/lamp brightness from the pause menu

## Tech notes

- The entire game is one `index.html` (~3,400 lines) plus a bundled `three.min.js` (three.js r160, UMD build — required so the game runs from `file://` with no server)
- No external assets and no network fetches at all: geometry, textures, and all sound are generated at runtime; the title font ("About Dead" by Paula Baptista & Bruno Breda, 100% free license) is subset and embedded as a woff2 data URI, so the game runs fully offline from `file://`
- No build step, no dependencies, no frameworks

## Repo layout

```
index.html    the entire game
three.min.js  three.js r160 (UMD, bundled locally)
screenshots/  README screenshots
```
