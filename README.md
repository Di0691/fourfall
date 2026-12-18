# fourfall

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Di0691/fourfall/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Di0691/fourfall/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**FOURFALL — Duel of the Four Suits.** An original, complete card duel in one static HTML file.
You are the Dawn Fox (36 HP); across the table sits Mother Umbra, the Night Owl (128 HP).
Her next move is always telegraphed — plan around it.

- **▲ EMBER** (red) — raw fire damage
- **● TIDE** (blue) — shield & control
- **◆ GROVE** (green) — healing & growth
- **★ ASTRAL** (gold) — draw, drain & energy

Each turn you get ⚡3 energy and a fresh hand of 5 from a 26-card deck. Play the **same suit
twice in a row** to start a **CHAIN**: every extra link adds **+3 power** to that card.
From round 4 her strikes grow +1 each round, so race her down or block the 22-damage
ECLIPSE STRIKE. Title screen, both hands on the table, readable costs/values/suits,
HP/energy/shield/score, win and loss screens. Mouse or keys 1–5, Space ends the turn, R restarts.
Zero dependencies, no network requests, WebAudio blips.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# hand-in check (writes out/game, out/screenshots, out/dossier.json):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
