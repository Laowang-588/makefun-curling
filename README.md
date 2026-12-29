# Golden House Curling — Sweep the Button 🥌

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Laowang-588/makefun-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Laowang-588/makefun-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original top-down curling game in a single offline HTML file.
You play **Crimson** against the **Azure Club** AI over **6 ends, 4 stones
each**. Closest stone to the golden button scores; every stone of yours
nearer than their best adds a point. The hammer (last stone) passes to
whoever didn't score, and a blank end keeps it — just like the real game.

Contest entry for make.fun:
https://make.fun/bounty/best-curling-game-20261228-2125

## How to play

Open `game/index.html` in any modern desktop browser — no build, no
network, no external assets.

- **Aim** with the mouse; the dotted line previews the curling path
- **Hold & release** to charge the weight and deliver the stone
  (guard / draw / takeout markers on the weight meter)
- **A / D** set curl direction, **Q / E** soften or sharpen the curl —
  the stone bends more as it slows, like real ice
- **Sweep!** While your stone slides, hold **SPACE** (or the mouse) and
  wiggle: your two sweepers brush a melted trail that carries the stone
  farther and straighter
- **P** pause · **M** mute · difficulty button cycles the Azure AI
  (Club / League / Championship)

The AI reads the house: it draws to the button, guards its shot rock,
freezes when you're sitting two, and throws takeouts at your counting
stones. Hog-line rule included — a stone that never crosses the hog line
and touches nothing is removed. Stone collisions are near-elastic, so
double takeouts and runbacks are on the table.

## What's inside

- Pebble-textured sheet seen from above: hack, hog line, house rings,
  golden button, back line
- Scoreboard with end, hammer, stones remaining and per-end scores
- Brush trails, ice spray, collision bursts, synthesized WebAudio
  (release rumble, stone clacks, sweeping, scoring chimes)
- All art drawn in code with canvas paths; no commercial assets

## Build

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node ≥ 22.18. `main.ts` uses only the Node standard library
plus the vendored make.fun kit in `vendor/makefun-game.ts`, and writes
`game/`, `screenshots/` and `dossier.json` to the output directory.

## Screenshots

![Sweeping a draw into a contested house](screenshots/1-cover.png)
![Aiming with the curl preview](screenshots/2-aim.png)
![Final end, tied, hammer in hand](screenshots/3-final.png)

## License

MIT — see [LICENSE](LICENSE).
