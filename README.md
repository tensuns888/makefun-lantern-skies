# Lantern Skies 灯海夜航

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

A night flight over a lantern-lit bay. Chase view, moonlit mountains, a
lighthouse beam and town lights below: thread **8 glowing target rings**,
then slow down and land on **Runway 09** for an S/A/B grade.

![Lantern Skies](screenshots/2-ring.jpg)

## How to play

Open `game/index.html` in any modern browser — fully offline, single file,
no network, no external assets. Or serve it with `node serve.ts`.

| Action | Input |
| --- | --- |
| Pitch | **W / S** or ↑ / ↓ |
| Roll | **A / D** or ← / → |
| Throttle | **Shift** up / **Ctrl** down |
| Steer | Mouse |
| Start / restart | Enter, click, **R** |

## Rules (fixed)

- 8 target rings ahead, each worth **+1000**; the next ring glows gold with
  its distance, lanterns top-left light as you thread them.
- HUD always shows **ALT / SPEED / HDG**, throttle bar, and lit gauges
  (altimeter, airspeed, heading, sink rate).
- Landing: reach Runway 09 at **≤180 kt**, sink **≤470**, near the
  centreline. Grade **S** (≤150 kt, sink ≤320), **A**, or **B**;
  too fast, too steep or off the runway ends the flight.
- Ditching in the bay before the runway also ends the flight.

Synthesized WebAudio chimes — no audio files.

## Screenshots

Staged scenes rendered by the real game code via URL parameters:
`?shot=title`, `?shot=ring`, `?shot=burst`, `?shot=landing`.

## Tech

One self-contained `game/index.html` (vanilla HTML/CSS/JS, one 1280×800
canvas, zero dependencies, zero external resources). Terrain, sea, plane
and instruments are drawn procedurally. Pure logic (ring pass, landing
grades) sits in a marked block; `node check.mjs` runs its autotest plus
offline-reference and screenshot checks. `window.__game` exposes state.

## License

MIT — see [LICENSE](LICENSE).
