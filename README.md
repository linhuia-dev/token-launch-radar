# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/linhuia-dev/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/linhuia-dev/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

An entry for [make.fun bounty token-radar-01](https://make.fun/bounty/token-radar-01) — build the best token launch radar. It reads a sealed snapshot of every protocol DefiLlama tracks, finds the ones that record no token yet, ranks them by what a token launch would be worth, and shows how to farm each one.

## What it does

- **`main.ts`** (Node 22, standard library only, no network, deterministic) reads the snapshot, scores every rankable pre-token protocol, and writes `board.json`, the dashboard data, and `dossier.json`.
- **The board: 198 rows.** All 40 watchlist protocols (TVL ≥ $50M, no token on record) plus 158 more pre-token protocols the floor leaves out — every rankable pre-token protocol in the snapshot. Tokenized protocols are never ranked; the top 24 are shown separately at their market caps.
- **The model (`radar-2`, comparable multiples)** — stated in full on the dashboard:
  `implied = TVL × comparable × growth × retention × chains × launch probability`, where the comparable is the median FDV/TVL of tokenized protocols in the same category (≥3 peers, else the global median of 0.21x, clamped to [0.03, 1.50]). Growth comes from 7-day TVL change, retention and launch probability from how long the protocol has run with no token, and the chain factor from multi-chain reach. No protocol name is special-cased.
- **The dashboard** (`dashboard/`, pure static, no network): sortable board table, search, filters by chain / category / TVL, watchlist-only toggle, a detail view for every protocol with the model line by line and a six-step farm plan with costs and time, plus the comparables table the model priced from.
- **Top of the board:** Steakhouse Financial — $451.6M implied, on $2.75B TVL at a 0.21x comparable.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Two runs on the same snapshot produce byte-identical output.

## Caveats

Implied value is a model, never a price: it does not predict whether or when a token is issued. A protocol on this board *records* no token in the snapshot — that is not proof it has none. Never pay to claim an airdrop and never share a seed phrase.

## License

MIT — see [LICENSE](LICENSE).
