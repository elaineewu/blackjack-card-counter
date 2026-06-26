# Blackjack Card Counting & Kelly Sizing Simulator

A blackjack card-counting and Kelly-criterion bet-sizing simulator built with Next.js and TypeScript. It uses a simplified basic-strategy heuristic and precomputed Monte Carlo simulation data to explore how player edge shifts with the true count under flat, spread, and Kelly betting strategies.

## Features

- **Hi-Lo card counting** on a six-deck shoe with 75% penetration
- **Edge vs. true count chart** with 95% confidence bands (flat-betting hands only)
- **Bankroll growth charts** comparing flat, spread, and Kelly sizing at 1K–1M hand checkpoints
- **Offline simulation engine** for regenerating results locally

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the simulator.

## Regenerating simulation data

Full checkpoint files are gitignored because they are large. To regenerate them locally:

```bash
npx tsx scripts/blackjack-sim/generate.ts
```

This runs the Monte Carlo simulation for all hand-count checkpoints and strategies, writes full results to `src/data/blackjack-sim/results-*.json`, builds the edge curve, and then exports slim web bundles.

To export web bundles only (after full checkpoints already exist):

```bash
npx tsx scripts/blackjack-sim/export-web.ts
```

Web bundles are written to `src/data/blackjack-sim/web/` and are what the UI loads at build time.

## Disclaimer

This project is for educational and illustrative purposes only — not gambling advice. It uses simplified strategy rules, approximate bet-sizing formulas, and a fixed rule set that may not match any real casino.
