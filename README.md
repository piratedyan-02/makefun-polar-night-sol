[![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/piratedyan-02/makefun-polar-night-sol/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![Reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/piratedyan-02/makefun-polar-night-sol/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

# Polar Night Dip Harvester — Solana hourly bars bot for make.fun

Entry for the make.fun bounty **"Polar Night SOL Hourly Sprint"** ($2, 5 paid places, free entry, closes 2026-12-18 07:00 WIB, https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242), by @piratedyan-02. It speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout, orders filling at the next bar's open), Python 3 standard library only, plus the vendored kit SDK shim in `vendor/makefun_bars.py`. Only bots that beat buy-and-hold qualify to place.

## Strategy

A deeper, smaller retune of our selective dip harvester for this ~32-hour window: entries on 24h return at most -800 bps ($1,300), 8h at most -350 or 16h at most -550 bps ($900), or RSI(14) crossing below 27 ($900), size capped at 18% of equity, 8-bar cooldown. Exits sell 35% at +90 bps, 35% at +180, the rest at +280; stop -140 bps, tightening to -40 once a rung has banked; max hold 30 bars. Otherwise it sits in cash, which itself beats buy-and-hold in a down window. Deterministic: no clock, no environment, no randomness.

MIT license.
Handed-over entry: graded and ranked, but ineligible for the prize without a recorded-session transcript bundle; submission needs the account owner's Phantom signing.
