# CONCRETE

**A PS1-style first-person horror game that runs from a single HTML file.**

You wake inside a procedurally generated brutalist concrete facility. Six shards are hidden somewhere in its halls — collect them all and the exit door opens. But the facility is not empty. Figures stand at the end of corridors and watch you. The lights fail. Your sanity frays. And after the door… it keeps going.

<p align="center">
  <img src="screenshots/title.png" width="48%" alt="Title screen">
  <img src="screenshots/corridor.png" width="48%" alt="Depth 1 — THE BRUTALIST, lit only by your flashlight">
  <img src="screenshots/depth2.png" width="48%" alt="Depth 2 — THE DROWNED, blue-green and standing water">
  <img src="screenshots/depth6.png" width="48%" alt="Depth 6 — THE MEAT, wet red and blood in the walls">
  <img src="screenshots/figure.png" width="48%" alt="A figure standing at the end of the corridor">
  <img src="screenshots/pause.png" width="48%" alt="Pause menu with the debug action panel">
</p>
<p align="center"><i>title screen · depth 1 · depth 2 — THE DROWNED · depth 6 — THE MEAT · something is standing there · pause menu + debug panel</i></p>

## How to run

No build, no server, no install:

1. Download or clone this repo
2. Open `index.html` in any modern browser

That's it — the game ships with a local copy of three.js and works straight from `file://`.
(If you prefer a server: `python3 -m http.server` → http://localhost:8000)

Jump straight into a depth for testing with `?depth=N` in the URL (e.g. `index.html?depth=6`).

## Controls

| Input | Action |
|---|---|
| `W A S D` + mouse | Move / look |
| `F` | Flashlight |
| `E` | Take a pill (+55 sanity — they're scarce). The HUD hint next to your crosshair shows how many you're carrying |
| `LMB` | Fire the pistol — *if* you find one. One bullet: it wounds the figure, and the wounded figure sprints out of your sight along the maze path away from you, then re-condenses somewhere else on the level. It will not creep back down the maze at you — what you shot stays gone until the wound closes. The shot is a true 3D ray against one hitbox that covers the whole figure — aim as high as you like, the head is part of the deal |
| `M` | Mute |
| `O` | Visual debug mode |
| `Esc` | Pause — from the pause screen you can restart the run, exit to the menu, or open the debug panel |

Mouse look needs the browser's pointer-lock permission to capture the cursor. If the lock
never takes (some Opera GX / Edge setups refuse it silently), the game notices within a
second, tells you, and steers the view with raw mouse deltas anyway — clicks retry the
capture until it lands, then shoot again.

Debug events (force any sanity event while playing):

| Input | Action |
|---|---|
| `H` | A face slams into view in front of you |
| `J` | A figure manifests down the hall |
| `K` | A corpse is revealed nearby |
| `L` | A face flickers into view |
| `1`–`4` | Force a specific hallucination face |
| `U` | Whisper |
| `I` | Scream |
| `B` | Blackout |
| `N` | Lamp ambush |

## Features

- **PS1 render pipeline** — 426×240 internal resolution, vertex snapping, ordered dithering, film grain, vignette, chromatic aberration, and glitch bursts as your sanity drops
- **Bodycam layer** — REC ● indicator with timestamp, barrel distortion, view lag
- **Six depths, six places** — every depth is a different facility, not the same concrete with a new seed: THE BRUTALIST (warm grey, the original), THE DROWNED (blue-green, standing water, rusted pipes), THE FURNACE (rust-orange, dense beams, crates), THE CHAPEL (pale sickly green-white, bone pillars), THE EMBER (scorched black, glowing floor cracks), and THE MEAT (wet red, blood in the walls). Each has its own fog, lamp tones, concrete tint, beam rhythm, and accent architecture — and each repeat of the cycle runs darker and closer. Wall textures are one continuous painted-on canvas sampled by world position, so patterns flow across box boundaries with no seams or tiling
- **Procedural facility** — a new maze every run; dim shard guides point the way to the exit door. Shards are **hold-to-take**: stand in one for ~1.4s and it fills — but a figure watching you in line-of-sight stalls the fill (and bleeds a little off it), and walking away lets it fade. Grabbing one under its eye is a decision, not a walk-through
- **Sanity system** — creeping dread events as it falls; the facility reacts to you. There is no sanity bar: the bodycam *is* the gauge — the REC light quickens below 55 sanity and strobes in the CHAOS band below 15, and the timestamp starts to stutter. The fray is slow enough (~5 minutes idle) that CHAOS is earned by figures and staring, not the clock; hallucinations only cost sanity when you actually see or hear them, and so does a figure's gaze — proximity and staring only drain you when you can actually see it, never through a wall; and a pill steadies the mind (+55) and quiets the world for 30s, with the regen only holding for the first 10 of them
- **The fraying quickens your feet** — the lower your sanity, the faster you move: a measured 3.4 m/s at full mind, a mad 4.49 m/s at zero — fast enough to finally bleed away from a full-figure lurch. But it's a treadmill: every meter above a measured pace burns your sanity faster, your footfalls quicken with the madness, and the world is melting while you spend it. Standing still is the only way to stop paying for the speed — and the pill is the only way to buy it back
- **Sanity hallucinations** — four low-poly horror faces, embedded as data URIs, that strobe, ghost, and slam into view a split-second in front of you when your mind frays
- **The figures** — they appear, they stare, they hunt. Sometimes in packs. One of them carries a lamp, and it isn't for you. They move like bodies, not ghosts: charges, retreats and circles collide with the walls and slide along faces instead of tunnelling through corners. A wounded figure sprints — genuinely fast, breaking your line of sight — then re-condenses somewhere else on the level, and it does not come back: it holds there, dark-eyed and silent, until the wound heals. It leaves a trail of blood on the floor that stays behind as evidence, even after you die. When one goes extra aggressive, a bellow roars over the hunt — a seamless scream loop, engineered and embedded as a WAV data URI, that creeps higher in pitch the closer and faster it comes for you. It only roars when a figure is actually hunting within 12m (charging, in your sight, or with the exit open) — not from across the level — and its pan and volume track the figure's real position every frame, sweeping and fading as it closes or peels away, and cutting cleanly on pause and on the level-up card
- **Figure roles** — the pack stops being three copies of one idea as depth grows. The **hunter** chases. The **flanker** (from depth 3) cuts corners through the maze and circles instead of charging straight. The **anchor** (from depth 6) takes post near a shard or the exit and guards it: it charges only inside 3.5m, backs off beyond 6m, and circles in between — it doesn't chase you across the floor, it makes the shard expensive
- **Light discipline** — your lamp is a liability as well as a tool. With it burning, figures reveal themselves faster (more so close in) and hunt ~12% faster in line-of-sight; kill it and the dark slows down, at the cost of seeing. The dead-lamp sputter is its own, much worse, factor
- **Endless escalation** — opening the exit door is not an ending. The floor freezes, a card counts the depth you've reached, and it waits for your hand: press **GO DOWN** and the facility just gets worse. Runs are tallied as you go — shards, shots hit/missed, pills taken, figures wounded — and shown on the death and win screens; your best depth and fastest descent to depth 6 persist on the title screen
- **Comfort settings** — in the Settings panel (from the title or pause): **CAPTIONS** puts a quiet text shadow under the audio cues (whispers, screams, the lamp dying), and **REDUCE STROBE** rarifies the face-slam, softens the flicker and CHAOS glitch spikes, and slows the strobing REC light. Both persist alongside FOV and fullscreen
- **Almost all audio synthesized** — every sound effect is generated live with WebAudio oscillators and noise. Three exceptions, all embedded as WAV data URIs: the bellow (a single scream sample processed into a seamless loop), plus the two real screams — `madScream` plays a pitched-down growl sample and `huntScream` plays a scream sample shaped by each figure's rolled voice (playbackRate carries its pitch, harsh voices get a chest-bandpass, growlers keep their sub). Both screams fall back to the original synthesized cry if the sample hasn't decoded yet
- **Dim ceiling lights** — small warm lamps (classic lightbulb tones) dot the concrete throughout the level, just enough to read the walls by and tell one corridor from the next. They actually light the environment: each one sheds a real ambient pool (physical-units falloff, ~1.5–2 effective light on the floor beneath it), and standing near one lifts the hemisphere/ambient fill by up to 40%, so the glow follows you rather than just marking the floor beneath it. Fixtures are nudged clear of the ceiling beams, so you never see one swallowed by a beam. And when a figure is hunting within 12m, the whole circuit panics — every lamp strobes rapidly with dropouts, deeper the closer it gets: a telegraph you feel in the walls before you see it (REDUCE STROBE calms the strobe)
- **Pause screen** — restart the run from floor one, or exit to the title; both drop you cleanly back into a fresh state, bellow and all
- **Debug action panel** — spawn a pistol, trigger a hunt, skip straight to the next depth, or tune ambient/lamp brightness from the pause menu; `H`–`N` and `1`–`4` force any sanity event, including each hallucination face. A sound-check grid lets you audition every single sound in the game — each button plays it and says what it is

## Tech notes

- The entire game is one `index.html` (~4,950 lines) plus a bundled `three.min.js` (three.js r160, UMD build — required so the game runs from `file://` with no server)
- No external assets and no network fetches at all: geometry, textures, and all sound are generated at runtime; every binary asset is embedded as a data URI — the title font ("About Dead" by Paula Baptista & Bruno Breda, 100% free license, subset to woff2), the four hallucination faces (posterized to PS1-style 8-bit PNG), and the bellow loop (WAV) — so the game runs fully offline from `file://`
- No build step, no dependencies, no frameworks

## Repo layout

```
index.html    the entire game
three.min.js  three.js r160 (UMD, bundled locally)
screenshots/  README screenshots
```
