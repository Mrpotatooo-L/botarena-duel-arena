[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Mrpotatooo-L/botarena-duel-arena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Mrpotatooo-L/botarena-duel-arena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[Build BotArena on make.fun](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

# BotArena — a replayable duel arena for autonomous bots

A complete, self-contained browser app where two bot strategies compete in
sealed-bid delivery-order duels. Developers use it to watch a duel, replay a
loss move by move, and compare two versions of their own bot on identical tasks.

## How to open the app

Open `game/index.html` in desktop Chrome. It is plain static files with no
build step and makes no network request, so it runs offline straight from its
own files. Optional URL parameters: `?screen=arena|replay|leaderboard|compare|developer`,
`?seed=arena-42`, `?a=taktik-v2&b=sprint`, `?step=18`.

To hand the entry in (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` there. In the grader's container the output directory is
`/output`. Before handing in, it also verifies that `game/index.html` makes no
network reference (no absolute or protocol-relative `src`/`href`/`action`/`poster`,
CSS `url(…)` or `@import`, dynamic `import('https://…')`, `fetch`, XHR, WebSocket,
EventSource or `navigator.sendBeacon`), so the offline claim above is checked,
not just asserted. Its one-line summary also reports the screenshots' combined
size and the largest image as a share of the per-image cap.

Keyboard: `Space` plays/pauses, `←`/`→` step back/forward and `R` restarts on
the Arena and Replay screens; `1`–`5` switch screens. Typing in a seed field
or select is never hijacked.

## The discipline: sealed-bid delivery orders

- A duel has exactly 30 delivery orders. Each order needs 1 to 5 capacity
  units and pays at most 8 to 28 points (its price ceiling).
- Each bot starts every leg with 24 capacity units.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity. Each bot submits one hidden integer bid, or passes.
- A bid is valid only if it is above the bot's cost (3 points per capacity
  unit), not above the price ceiling, and the bot has enough capacity left.
- The lowest valid bid wins the order. On equal bids a fixed seat priority
  (seat A) decides. The winner spends the capacity and earns its own bid minus
  its cost.
- Every order sequence is played twice with the seats swapped. The higher
  total score wins the duel; equal totals are a draw.

## Built-in bots (all deterministic)

- **Sprint** — bids cost + 1 to win volume.
- **Marge** — bids for margin, passes thin orders.
- **Taktik v1** — adapts its margin to remaining capacity versus orders left.
- **Taktik v2** — v1 plus endgame capacity dumping, size efficiency, and
  refusing near-cost ceilings early.
- **Zufall-fix** — seeded pseudo-random bids (same seed, same bids).
- **Wall** — only bids when the ceiling leaves at least 10 points of headroom.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play the duel order
   by order with both bids, the winner, capacity left and running score
   visible; play, pause, step forward and back, at 0.5×, 1×, 2× or 4× speed
   (the speed can be changed mid-play and applies immediately). Each bot card
   also shows orders won so far and a 🔥 badge on a win streak of 3 or more.
2. **Replay** — open any finished duel from its seed and step through every
   order, or auto-play it at the same four speeds, with an explanation of why
   each order was won or lost.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat
   orders), with wins, draws, losses, league points (3 per win, 1 per draw)
   and average score. Click any match to replay it.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same seeds, see the score difference, and list the
   orders where the result changed.
5. **Developer** — the bot interface, plus JSON export and import of a full
   duel log (import verifies the log hash and re-runs the duel from its seed).

## Determinism

The same seed and the same two bots always produce exactly the same duel log.
The seed and a short hash of the duel log are shown in the header on every
screen, including in screenshots 1 (live duel) and 2 (replay).

## The bot interface

A bot is a JavaScript factory, created once per leg with the duel seed and its
seat. It returns a function that receives only the visible state and returns
one hidden integer bid, or `null` to pass:

```js
{
  id: "my-bot",
  name: "MyBot",
  description: "What it does, in one line.",
  create(seedInt, seat) {          // seat is "A" or "B"; called once per leg
    return function bid(state) {   // state = visible information only
      // state.orderIndex      0..29
      // state.ordersRemaining 30..1
      // state.order           { size: 1..5, ceiling: 8..28 }
      // state.capacityLeft    0..24 (own capacity only)
      // state.score           own score so far this leg
      // state.seat            "A" | "B"
      const cost = 3 * state.order.size;
      if (state.capacityLeft < state.order.size) return null; // pass
      const bid = cost + 2;
      return bid <= state.order.ceiling ? bid : null;
    };
  }
}
```

## How to add a bot

Append a definition like the one above to the `BOTS` array in
`game/index.html`. It immediately appears in the Arena, Replay, Leaderboard
and Version comparison screens. For a seeded pseudo-random bot, derive a PRNG
from `seedInt` (see `Zufall-fix`) — never call `Math.random()`, or replays
will diverge.

## Screenshots

`screenshots/1-arena.jpg` (live duel in progress), `2-replay.jpg` (replay
stepped to a specific order), `3-leaderboard.jpg`, `4-compare.jpg` (version
comparison). The seed and duel-log hash are readable in screenshots 1 and 2.

## License

MIT — see `LICENSE`.
