[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/cencenbarokah-byte/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/cencenbarokah-byte/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)
# Token Radar — make.fun bounty entry: "Build the best token launch radar"

A radar for protocols whose token does not exist yet: 200 pre-token protocols
ranked by an implied value built from their own figures and their category's
live-token comparables, each with a concrete farm plan. Built for the make.fun
bounty [`token-radar-01`](https://make.fun/bounty/token-radar-01)
($1,325 USDC, ends Mon 14 Dec 2026, 10:00 UTC).

## What this actually is

The bounty is **not** a live Solana token feed. Its sealed snapshot is
DefiLlama's protocol index as of 2026-11-14: 758 protocols at or above $5M
TVL, 40 of them on the watchlist (TVL ≥ $50M, no token on record, not a
wrapped / staked / bridged product of a token that already trades). The entry
reads that snapshot, works out what each pre-token protocol's launch would be
worth, and hands in a web dashboard. An AI judge compares dashboards two at a
time; the 10 highest-ranked entries share the $1,325.

## The model (`radar-2-comparables`)

Implied value follows only from the snapshot's own figures:

1. **Comparables set the price.** For each category, take the live-token
   protocols' market-cap / TVL ratios, winsorise them to [0, 5], take the
   median, then shrink it toward the global median (0.246x) with a prior of 4
   so a thin category cannot claim an extreme multiple:
   `multiple = (n × median + 4 × global) / (n + 4)`, clamped to [0.05, 1.5].
   A category with no live token uses the global median.
2. **One protocol's implied value:**
   `implied = round(TVL × category_multiple × (1 + clamp(change_7d, -60, 120)/100 × 0.5) × (0.6 + min(age_days, 1095)/1095 × 0.4) × (1 + 0.03 × min(chains − 1, 5)))`
3. **The early radar.** Below the $50M watchlist floor, the 160 pre-token
   protocols with the most TVL are added, so the board holds 200 rows.
4. **Farm plans.** Six steps per protocol, derived from its own category,
   chains, TVL and age, each with a cost and a time. No step names a token
   that does not exist, promises an airdrop, or asks anyone to pay to claim.

The top of the board: Steakhouse Financial (~$1.98B implied), Gauntlet
(~$1.18B), Nonce Capital (~$246M). Every row carries the multiple and the
comparables it was scored with, so a reader can check the arithmetic.

## The dashboard

`dashboard/` is a static page that renders with no network (all data is in
`data.js`, written beside it by `main.ts`):

- **Board** — sortable, searchable, filterable by category, chain, minimum
  TVL and watchlist-only; every row shows TVL, 7-day growth, age, category
  multiple and implied value with a bar.
- **Detail view** — click any row: the full implied-value arithmetic,
  the category's live-token comparables, and the six-step farm plan.
- **Live token tab** — the 24 largest live-token protocols at market value,
  never ranked; their market-cap / TVL ratios are the comparables.
- **Method tab** — the formula, the shrinkage rule, and what implied value
  is not (not a prediction, not a price, not financial advice).
- **Model lab** — three sliders re-score the board in the page (category
  multiple scale, growth weight, maturity effect). It changes the view only;
  `board.json` is the submitted run at the defaults.

## Run it

Requires Node.js 22.18 or later (runs on Node 24 here). No dependencies,
no install, no network at run time.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

That writes `out/board.json` (200 rows), `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`. Open `out/dashboard/index.html`
in a browser — it reads `../data.js`, so keep the two together.

Two clean runs write byte-identical outputs (verified with `diff -r`).

## Verify it (the gate, locally)

```sh
node tools/verify.mjs out input/snapshot.json
```

Checks the seven gate rows the sealed scorer checks: dashboard files and
their no-network rule, board rows / slugs / ranks / implied values,
watchlist coverage, farm steps, screenshots (3, PNG, ≤ 512 KiB, long side
≤ 1440, short side ≥ 800) and that `dossier.json` is byte for byte what
`buildDossier` writes from the outputs.

Screenshots are genuine renders of this dashboard, taken with headless
Chromium at 1440×900 (see `tools/shots.mjs`): `1-board.png` the board,
`2-detail.png` a protocol's detail view, `3-filtered.png` a filtered view.

## Files

| Path | What it is |
| --- | --- |
| `main.ts` | Entry point: snapshot in, board + dashboard + dossier out |
| `lib/model.ts` | The valuation model, farm plans, board builder |
| `vendor/makefun-board.ts` | make.fun's dossier library, byte for byte as shipped in the kit |
| `dashboard/` | The static page (`index.html`, `app.css`, `app.js`) |
| `screenshots/` | The three screenshots the entry hands in |
| `input/snapshot.json` | The sealed snapshot, for local runs (the grader mounts its own `/input`) |
| `tools/` | Local helpers only (not part of the entry): screenshot + gate-check scripts |

## Status: ready to submit, not submitted

What is done: the program, the 200-row board, the dashboard, the three
screenshots and the dossier all pass the local gate check.

What is still needed to submit (by the entrant, in the kit's CLI):

1. A Solana wallet linked to the make.fun account (the account's Phantom
   wallet was being set up separately).
2. The transcript bundle of the sessions that built this entry
   (`node cli/makefun.mjs bundle`, run from the kit, from the session that
   built it).
3. `node cli/makefun.mjs submit --repo <this repo> --commit <sha>` — the
   kit signs the entry with the linked wallet. At most 5 submissions a day,
   10 in all; the last one before the deadline is the final entry.

## License

MIT. See `LICENSE`.

## Latest data update (2026-12-19)

After the bounty deadline, the radar was re-run on a fresh DefiLlama snapshot
for portfolio purposes. The original sealed snapshot (`input/snapshot.json`,
2026-11-14) is unchanged; the new snapshot is `input/snapshot-latest.json`
(fetched 2026-12-19 from https://api.llama.fi/protocols, same schema and
watchlist rules as the kit).

- 676 protocols at or above $5M TVL, 31 on the watchlist
- Board: 191 rows (31 watchlist + 160 early), total implied ~$2.69B
- Top of the board: Steakhouse Financial (~$427M implied), Gauntlet
  (~$244M), Hive Protocol (~$180M)

Run it with:

```sh
mkdir -p out-latest && MAKEFUN_OUTPUT_DIR=out-latest node main.ts --input input/snapshot-latest.json
```
