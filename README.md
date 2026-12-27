# BotArena — a replayable duel arena for autonomous bots

A complete, static browser app where two deterministic bot strategies secretly
bid on delivery orders. Watch a duel live, replay a loss order by order, check
the round-robin leaderboard, and compare two versions of your own bot on
identical tasks.

## How to open

Open `game/index.html` in desktop Chrome — no build step, no server, no network
requests. Everything (engine, bots, UI) is in that one file. Locally you can
also run `node serve.ts` and open http://localhost:8080.

## The discipline: sealed-bid delivery orders

- A duel has exactly **30 delivery orders**. Each order needs **1–5 capacity
  units** and pays at most **8–28 points** (the price ceiling).
- Each bot starts with **24 capacity units**.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity. Each submits one hidden integer bid, or passes.
- A bid is valid only if it is **above the bot's cost (3 points per capacity
  unit)**, **not above the ceiling**, and the bot has enough capacity left.
- The **lowest valid bid wins**. On equal bids a fixed seat priority decides
  (first seat). The winner spends the capacity and earns **bid − cost**.
- Every order sequence is played **twice with the seats swapped** (60 orders
  total). The higher total score wins the duel; equal totals are a draw.
- **Determinism:** the same seed and the same two bots always produce exactly
  the same duel log. The seed and a short hash of the log are shown on the
  Arena and Replay screens.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play order by order
   with both bids, the winner, capacity left and running score visible;
   play / pause / step forward / step back / to end.
2. **Replay** — open any finished duel from its seed and step through every
   order, with a plain-language explanation of why each order was won or lost.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat
   orders, 16 fixed seeds): wins, draws, losses, league points (3/1/0) and
   average score.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same 24 seeds; see the score difference and the list
   of orders where the result changed.
5. **Developer** — the bot interface (below), plus JSON export and import of a
   full duel log. Import re-runs the duel and verifies the log hash.

## Built-in bots (deterministic)

- **Sprint** — bids low (cost+1) to win volume.
- **Marge** — bids for margin, just under the ceiling.
- **Taktik** — adapts to remaining capacity and orders left; guards scarce
  capacity, only takes juicy orders when capacity is tight.
- **Zufall-fix** — seeded pseudo-random bids; chaotic but perfectly replayable.
- **Taktik v2** — shades bids by capacity pressure, spends freely in the endgame.
- **Sprint v2** — Sprint that skips oversized low-ceiling orders.

## Bot interface — how to add a bot

A bot is a JavaScript function that receives the visible state and returns an
integer bid, or `null` to pass:

```js
// state = { order, ordersLeft, size, ceiling, cost, capacity, leg, rng }
//   order: 1..30 · size: 1..5 · ceiling: 8..28 · cost: 3*size
//   capacity: your remaining capacity (starts at 24, resets each leg)
//   rng: seeded PRNG — use it instead of Math.random() to stay replayable
// return: integer bid with cost < bid <= ceiling, or null to pass
function myBot(state) {
  if (state.capacity < state.size) return null;   // cannot fulfil
  if (state.ceiling - state.cost < 4) return null; // margin too thin
  return state.cost + 2;                           // undercut margin bots
}
```

Add it to the `BOTS` array in `game/index.html`:

```js
{ id: "mybot", name: "MyBot", tag: "What it does", fn: myBot }
```

It then appears in every bot picker, the leaderboard and version comparison.

## Repository layout

- `game/index.html` — the whole app (static, offline).
- `main.ts` — Node 22 entry that writes `game/`, `screenshots/` and
  `dossier.json` to `/output` (kit requirement; `MAKEFUN_OUTPUT_DIR` overrides
  locally).
- `vendor/makefun-game.ts` — vendored make.fun library, unmodified.
- `screenshots/` — 1 live duel, 2 replay, 3 leaderboard, 4 version comparison
  (seed and log hash readable in 1 and 2).
- `LICENSE` — MIT.

![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)
![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/karmilanerila/botarena2200/rank.svg)
![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/karmilanerila/botarena2200/reward.svg)

[Bounty page on make.fun](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
