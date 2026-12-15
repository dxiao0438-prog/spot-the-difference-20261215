# Lantern Lane — Spot the Difference

[![Make the best spot the difference game](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![Rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/dxiao0438-prog/spot-the-difference-20261215/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![Reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/dxiao0438-prog/spot-the-difference-20261215/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

An original spot-the-difference game for the make.fun bounty
"Make the best spot the difference game".

Three hand-built picture pairs, drawn procedurally on canvas with no
assets and no network: **Lantern Lane at Dusk** (7 differences),
**Harbour Morning** (9) and **Garden Noon** (11). Differences mix
recolours, missing objects, extra objects and moved objects — a cat
that slips away, a sail that turns striped, a sun that puts on
sunglasses.

- Click either picture to guess; found spots ring green on both sides
- HUD tracks level, found count, differences left, timer and score
- Wrong clicks cost 25 points and 5 seconds; hints cost 40
- Keyboard play: arrow keys move the ring, Enter guesses, H hints, N next
- Static files under `game/`; open `game/index.html` in a desktop browser

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with
the vendored make.fun library. MIT licensed.
