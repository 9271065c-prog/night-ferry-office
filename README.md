# night-ferry-office

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/9271065c-prog/night-ferry-office/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/9271065c-prog/night-ferry-office/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Night Ferry Office** — an original escape room game built for make.fun's
"Make the best escape room game" bounty. Rain, a locked harbour ticket office,
and the last ferry. One room in a single frame, three locks, every clue in
plain sight:

1. **The brass drawer** — the timetable poster circles the last boat and warns
   you to mind the minute hand. The harbour clock's minute hand *is* the key.
2. **The keypad safe** — the tide table under the desk lamp circles the high
   water; the safe keeps those four digits, afternoon first.
3. **The ferry gate dial** — ring the harbour bell and watch the signal lamps:
   wave, gull, wave, star. Then oil the rusty hinges and feed the token slot.

An inventory bar holds what you find (brass key, oil can, torn ticket stub,
ferry token), an objectives list tracks the escape, hints are free, and the
clock is ticking. All art is drawn with Canvas 2D and every sound — bell,
keypad, token clink, ferry horn — is synthesised with WebAudio. No network
requests, no external assets.

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. Controls: mouse to
look and click, keys `1`–`4` to select inventory items, `H` for a hint, `M`
to mute, `Esc` to step back from a close-up. Screenshots are staged with
`?shot=1` … `?shot=4`.

## Layout

- `game/index.html` — the whole game (scene, puzzles, inventory, sound)
- `main.ts` — Node 22 entry program: copies `game/` and `screenshots/` to
  `/output` (`MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json` via the
  vendored library
- `vendor/makefun-game.ts` — make.fun's kit library, copied unchanged
- `screenshots/` — four real renders of the game
- `serve.ts` — tiny static server for local play

MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
