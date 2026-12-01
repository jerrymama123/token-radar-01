# Pulse Radar — token launch radar

A token launch radar for make.fun's `token-radar-01` bounty. It ranks the
pre-token protocols in a frozen DefiLlama snapshot by an implied value computed
from the snapshot's own figures (TVL, seven-day growth, age with no token, and
chain count), and gives every ranked protocol a six-step farm plan with a cost
and a time per step.

## Layout

- `main.ts` — the entrypoint: reads `/input/snapshot.json`, writes
  `/output/board.json`, `/output/data.js`, `/output/dashboard/`,
  `/output/screenshots/` and `/output/dossier.json`.
- `lib/radar.ts` — the model (`pulse-2`), the board builder, the farm-plan
  derivation and the board checks.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`. No
  network: every figure it shows comes from `data.js` beside it.
- `vendor/makefun-board.ts` — the kit's dossier library, copied unchanged.
- `screenshots/` — three real renders of the page: the board, a protocol's
  detail view, and a filtered view.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Then serve `out/` with any static server and open `dashboard/` in a browser.

## The model

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -50, 150) / 100 x 0.60)
  x (0.65 + min(age_days, 1460) / 1460 x 0.35)
  x (1 + min(chains - 1, 5) x 0.04) )
```

The board covers all 40 watchlist protocols plus every other rankable
pre-token protocol below the $50M floor (226 rows). Live-token protocols are
kept apart in their own view at their market caps. Implied value is this
entry's own estimate, never a price; "no token" means the protocol's
DefiLlama record carries no token, not proof that none exists.
