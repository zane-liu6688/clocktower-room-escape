# clocktower-room-escape

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/zane-liu6688/clocktower-room-escape/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/zane-liu6688/clocktower-room-escape/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

An original escape-room game in a single static HTML file — built for the
make.fun bounty “Make the best escape room game”
(best-escape-room-game-20261221-1600).

You are locked in a clocktower keeper's room at night. One room, one frame,
three locks:

1. **The dial lock** — a grandfather clock whose hands must be turned to the
   moment time stopped in the room (the keeper's log on the desk records it).
2. **The keypad lock** — a steel safe with a 4-digit code: the year the tower
   was raised, carved on the brass plate under the painting, in plain sight.
3. **The key lock** — the tower door, opened with the brass key from the safe.

Everything you find goes into the inventory bar at the bottom. The art is
hand-drawn inline SVG (moonlit arched window with rain, swinging pendulum,
flickering lamp, drifting dust), and every sound is synthesized live with
WebAudio — no image, audio, font, or network assets at all.

## Play

Open `game/index.html` in a desktop browser. It plays offline from the file.

- **Mouse**: click the logbook, painting, clock, safe, and door to look closer.
- **Keyboard**: digits type on the safe keypad, arrow keys turn the clock dial,
  `Enter` tries the dial lock, `H` asks for a hint, `Esc` steps back.
- `?shot=start|clue|keypad|win` loads the states used for the screenshots.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, no dependencies)
- `main.ts` — Node 22 entry program: copies `game/` + `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `screenshots/` — 4 real renders of the game (cover first)
- `shots.json` — the screenshot states, for reproduction

## License

MIT — see `LICENSE`.

## Run it

```sh
open game/index.html
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
