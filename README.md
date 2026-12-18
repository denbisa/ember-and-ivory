# ember-and-ivory

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/denbisa/ember-and-ivory/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/denbisa/ember-and-ivory/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Ember & Ivory — Duel of the Lantern Court**: an original offline card game
built for the [make.fun](https://make.fun) bounty
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).
You are the Ember Fox, challenging the Lantern Keeper across a candlelit court.

## Play

Open `game/index.html` in a desktop browser, or serve the entry locally:

```sh
node serve.ts
# then open http://localhost:8080
```

One self-contained static page: no build step, no network requests, no external
assets. Card art is hand-drawn inline SVG; sound is synthesized with WebAudio.

## The game

- An 18-card original deck (24 cards per side): creatures with attack/health,
  ember costs, and **Guard** / **Swift** / **Drain** keywords, plus six spells.
- Ember grows by one each turn to 10; creatures wait a turn unless Swift;
  Guards must be attacked first; an empty deck bites back with fatigue.
- A three-difficulty AI Keeper that plays on curve, removes threats with Ember
  Lance, veils its biggest creature, trades wisely and hunts lethal.
- Title screen with difficulty choice, a live duel log, turn banners, damage
  floaters, drifting ember motes, victory and defeat screens with match stats,
  and a running "lanterns lit" score across rematches.
- Mouse and keyboard: `1–7` select a card, `Enter` confirm, `E` end turn,
  `Esc` cancel, `M` mute.

## Layout

- `game/index.html` — the whole game (markup, styles, card art, AI, sound)
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged
- `screenshots/` — real renders of the game in a browser; the first is the cover
- `serve.ts` — a tiny static server for local play
- `LICENSE` — MIT

## Check the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That writes `out/game/`, `out/screenshots/` and `out/dossier.json`, exactly as
the grader's run does.
