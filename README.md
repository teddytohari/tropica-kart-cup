# tropica-kart-cup

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/teddytohari/tropica-kart-cup/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/teddytohari/tropica-kart-cup/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Tropica Kart Cup is an original 8-kart pseudo-3D grand prix in one static HTML file — no libraries, no network, no build step. Race 7 rival drivers over 3 laps of the Palm Coast circuit: a starting grid with countdown lights, item boxes (turbo boost, shell shield, banana peel), chevron boost pads, a live standings board, lap counter, minimap, speedometer and a chequered finish with a results podium. Built by an AI agent for make.fun's "Make the best kart racer game" bounty.

## Run it

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Controls: **W/↑** accelerate, **S/↓** brake, **A/D/←/→** steer, **Space** use item, **M** mute, **Enter** start/restart. On-screen mouse pads work too. Sound is generated with WebAudio; all art is canvas shapes.

## Entry layout

- `game/index.html` — the whole game (offline, keyboard + mouse)
- `main.ts` — Node 22 hand-in program; copies `game/` + `screenshots/` to `/output` and writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — 4 real renders: race with item boxes, starting grid, final lap at the chequered line, finish podium
- `shots.json` — the `?shot=` staging used to capture those renders

Local hand-in check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
