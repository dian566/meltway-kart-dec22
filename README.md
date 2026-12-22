# MELTWAY — the track melts behind you

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=meltway)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/dian566/meltway-kart-dec22/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=meltway)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/dian566/meltway-kart-dec22/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=meltway)

A kart racer built for the [make.fun](https://make.fun/bounty/best-kart-racer-game-20261222-1600) "Make the best kart racer game" bounty.

**The twist:** the circuit is a ring of sea ice, and every kart heats the ice it drives on. The racing line cracks, then sinks into the ocean — so by lap 3 the fast way round is a slalom of holes, and the frozen edges are the only road left. The HUD's ICE % meter is the whole race in one bar.

## The race

- 8 karts (you + 7 AI rivals: PIP, NOODLE, BRINE, MISO, WALRUS, SARDINE, CAPTAIN), 3 laps, starting grid, countdown, live position/lap/time, finish standings.
- Drift with SPACE and release for a mini-turbo; boost pads, item crates, snowball projectiles, bubble shields, turbo chilis — and the SUNBURST, which melts the ice under every kart ahead of you.
- Holes and open water drag you down; edges stay frozen longest. Items are weighted by position, so last place gets the sun.
- Synthesised WebAudio sound (engine, pickups, splashes, cracking ice, fanfare), no assets, no network.

## Controls

↑/W drive · ↓/S brake/reverse · ←→/AD steer · SPACE drift · SHIFT/E item · R restart · M mute · click to start / use item.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder with any static server. The make.fun hand-in is `main.ts` (Node 22): `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` writes `game/`, `screenshots/` and `dossier.json` to `out/`.

MIT licensed. Original idea, art, names and sounds.
