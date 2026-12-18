# ASHFALL DUEL

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/minov9/ashfall-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/minov9/ashfall-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Entered on [make.fun](https://make.fun).

A complete, original card game that plays offline in a desktop browser
from its own static files. Built for the make.fun bounty
"Make the best card game" (best-card-game-20261218-0000).

You are the Ember Heir, duelling the Hollow King across a moonlit
ash-field. Each turn your embers grow (1 → 8) and refill; spend them on
creatures and spells from an 18-card original pool with three keywords —
**Rush** (attacks at once), **Guard** (must be attacked first) and
**Drain** (heals your hero). Creatures strike back when attacked. The
King plays his own deck and hand, trades up when it profits him, holds
burn for lethal, and heals when wounded. Three court moods — Story,
Standard, Brutal — set his life total and opening hand.

## Play

Open `game/index.html` in a desktop browser. No network, no build step,
no assets — everything (art, animation, synthesized sound) is in the
one file.

- Mouse: click a card to select, click again (or a target) to play;
  click a glowing creature, then its target.
- Keyboard: `1`–`9` select a card, `Enter` plays it, `Space` ends the
  turn, `Esc` cancels.

## Layout

- `game/index.html` — the whole game.
- `screenshots/` — title, battle table, victory and defeat, rendered
  from the game's own code (`?shot=battle|victory|defeat` presets a
  deterministic showcase state; `?seed=N` fixes the shuffle).
- `main.ts` — Node 22 entrypoint: copies `game/` and `screenshots/`
  into `out/` and writes `out/dossier.json`.

## License

MIT — see `LICENSE`.
