# Emberfall Tactics

[![make.fun competition](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/danusatriyo04-rgb/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/danusatriyo04-rgb/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)


An original turn-based tactics game in a single static HTML file — no build
step, no network requests, no external assets. Open `game/index.html` in a
desktop browser and play offline with keyboard and mouse.

Lead five ember-knights (Knight, Archer, Mage, Cleric, Scout) across three
maps against the Ashen Host. Units act in speed order each round: move on the
grid (blue tiles), then strike a foe in class range (red tiles) with a damage /
hit / crit forecast and counterattacks. Forests, hills and forts grant defence
and evasion; forts mend their holder; archers gain +1 range on hills; mage
magic splashes adjacent foes; the cleric mends allies. Heroes earn XP, level
up, and carry their levels into the next chapter, ending with the Ashen Warden.

Controls: click tiles, or arrow keys + Enter. `E` waits, `Esc` reselects,
`M` toggles the synthesized sound effects.

## Entry layout (make.fun)

- `main.ts` — Node 22 program that copies `game/` and `screenshots/` to
  `/output` (`MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json` via
  `vendor/makefun-game.ts` (kit copy, unchanged).
- `game/index.html` — the whole game.
- `screenshots/` — real renders of the game (`?shot=play|boss|title|victory`).

Local run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

MIT licensed.
