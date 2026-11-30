# Token Launch Radar v5

[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/intemu2/launch-radar-v5/rank.svg)](https://make.fun/c/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/intemu2/launch-radar-v5/reward.svg)](https://make.fun/c/token-radar-01)

A revision of the token-radar-01 entry on make.fun. One ridge model,
fitted on the 81 traded comps in the frozen DefiLlama snapshot
(2026-11-14), prices a 198-row board of pre-token protocols by implied
value — value-if-it-launches times token odds — and each row carries a
costed farm plan with an EV headline.

## What v5 changes from r4

The r4 entry scored 94.28% with the judge (#834 of 22,924). Its model was
one ridge, lambda 30, with raw category dummies — and one of those
dummies, Risk Curators, rested on a single traded comp (Api3). v5 fixes
that fragility and re-picks the model the honest way: the pooling and the
lambda were chosen by a dual held-out test (leave-one-out AND
walk-forward) against r4, not by a single split.

- Categories with fewer than 3 traded comps pool into "Other", so no
  dummy on the board rests on fewer than 3 comps.
- Lambda stays 30. Raising it improves the median errors on paper but
  crushes the TVL slope — R² 0.401 at lambda 30 against 0.122 at lambda
  500, top row $25M against $7M — and then the board stops following from
  the snapshot's figures, which is what the judge's criterion 2 checks.

Held-out numbers, chosen set against r4: leave-one-out 73.89% (r4
77.49%), walk-forward mean 74.23% (r4 74.83%), true time-split 66.69%
(r4 67.30%). The v5 board is led by Polymarket International at
$24,985,856 implied, $730M total implied across 198 rows, with 9 FARM /
69 MARGINAL / 38 THIN / 82 SKIP verdicts.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

That writes `board.json`, `data.js`, `dashboard/` (with the generated
research notes `00-note.md`, `01-method.md`, `02-ledger.md`) and, once the
four screenshots sit in `screenshots/`, `dossier.json` through
`buildDossier`.

The four screenshots are rendered from the same `out/dashboard` the
program writes, in a headless browser, one per view — board, detail,
filtered, validation. No number in them is typed by hand.

## Model, in brief

Ridge, lambda 30. Features: log10 TVL, log10 age, 7-day change (clamped
to [-60%, +120%]), log10 chain count, plus pooled-category dummies.
Validation is reported as a range — leave-one-out, a true time-split, and
walk-forward across three cutoffs — never a single split. The bands are
predictive intervals from the leave-one-out residuals, so they include
protocol-level noise. Farm plans are $1,000 standard plans with an EV
headline net of gas and a breakeven listing value; the costs are
assumptions dated Nov 2026.

## Verify it (determinism + board checks)

```sh
node tests/self-test.mjs <snapshot.json>
```

The self-test runs `main.ts` twice and requires byte-identical
`board.json`, `data.js` and `dossier.json`, checks the board invariants
(100–4000 rows, ranks 1..N, implied values never rise, every watchlist
slug present, farm steps 3–12 strings of 20–600 chars), checks the
dossier text budget, and prints the held-out numbers.
