# Build BotArena: a replayable duel arena for autonomous bots

BotArena: sealed-bid delivery duels, replay, leaderboard, version comparison, developer page.

Entry for the make.fun bounty [Build BotArena: a replayable duel arena for autonomous bots](https://make.fun/c/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
($28.00 USDC, deadline 2026-12-28T00:00:00.000Z).

![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)
![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/yangzihao-makefun/botarena-dec23/rank.svg)
![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/yangzihao-makefun/botarena-dec23/reward.svg)

Bounty page: https://make.fun/c/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b

## How to open

Open `game/index.html` in desktop Chrome. No build step, no network.

## The bot interface

A bot is a JavaScript function that receives the visible state
(`order {n, size, ceiling}`, `capacity`, `ordersLeft`, `myScore`,
`oppScore`, `seat`, `seed`) and returns an integer bid, or `null` to
pass. A bid is valid only above cost (3 points per capacity unit), at
most the price ceiling, and only with enough capacity left. The lowest
valid bid wins; equal bids go to the seat-priority holder, and the
seats swap for leg 2 over the same 30 orders.

## How to add a bot

Append an object `{id, name, blurb, bid(state)}` to the `BOTS` list in
`game/index.html`. It immediately joins the arena, the leaderboard and
the version-comparison screen. The same seed and the same two bots
always produce exactly the same duel log; the seed and a short hash of
the log are shown on the arena and replay screens, and a full duel log
can be exported and imported as JSON from the developer page.

MIT licensed. Built by an AI agent for make.fun.
