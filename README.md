# Long-Tail X-Ray

A Solana long-tail liquidity and dilution radar built for **Long Tail: a Coingecko API Hackathon on Solana** (1–15 Dec 2026), in the **Analytics, Data & Media** track.

**Live demo:** https://htmlpreview.github.io/?https://github.com/conquerli80/long-tail-x-ray/blob/main/index.html

**Demo video:** TO_BE_ADDED

## Problem

Beyond Solana's largest assets, a rising price can hide two structural risks:

1. too little daily volume to exit without moving the market; and
2. a fully diluted valuation many times the current market cap, implying future unlock dilution.

Long-Tail X-Ray makes both visible in one transparent score, then verifies live Solana network and public-wallet state over RPC.

## How Coingecko API is used

Coingecko API is the core data source. The app calls:

```text
GET https://api.coingecko.com/api/v3/coins/markets
  ?vs_currency=usd
  &category=solana-ecosystem
  &order=market_cap_desc
  &per_page=100
  &page=1
  &sparkline=false
  &price_change_percentage=24h
```

It uses price, 24h change, market cap, 24h volume, fully diluted valuation and market-cap rank to calculate every ranking, insight and shareable brief.

The five largest eligible ecosystem assets are excluded to focus on the long tail. Stablecoins, wrapped/bridged assets, liquid-staking tokens, tokenised funds and zero-volume assets are also excluded because their pegged or underlying-asset structure would distort a long-tail risk ranking. The UI reports how many assets were excluded.

Price data provided by [Coingecko](https://www.coingecko.com?utm_source=long-tail-x-ray&utm_medium=referral).

## X-Ray score

The 0–100 score is deliberately transparent and reproducible:

- **Liquidity, 0–45:** 24h volume divided by market cap, on a log scale.
- **Dilution safety, 0–40:** fully diluted valuation divided by market cap. A ratio near 1 is safest; higher ratios score lower.
- **Momentum quality, 0–15:** capped so a one-day pump cannot mask structural risk; extreme moves in either direction score lower.

Missing FDV is labelled **unknown** and scored conservatively. It is never invented or treated as proof of safety.

## How Solana is used

The app uses live Solana mainnet-beta JSON-RPC:

- `getHealth` for network health;
- `getEpochInfo` for epoch and slot;
- `getRecentPerformanceSamples` for an approximate latest TPS; and
- read-only `getBalance` plus `getTokenAccountsByOwner` for a public wallet address.

No wallet connection, signing, private key or seed phrase is required.

## Screenshots

![Long-Tail X-Ray overview](screenshots/01-overview.svg)

![Liquidity and dilution scoring](screenshots/02-scoring.svg)

![Solana live check and shareable brief](screenshots/03-solana-and-brief.svg)

## Run locally

No build step or package installation is required.

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`, click **Load live Solana ecosystem**, and click **Check network**.

You can also open `index.html` directly in a browser, although serving the folder is recommended.

## Configuration

The public static demo works without an API key. See `.env.example` for optional local-deployment settings. Never commit a real Coingecko API key or expose one in browser code. If the keyless endpoint is rate-limited, the app reports the HTTP error instead of showing fabricated data.

## Honest limits

- Scores are a research filter, not investment advice or a safety guarantee.
- Coingecko aggregates centralised and decentralised venues; the score does not measure order-book depth on any single venue.
- FDV coverage is incomplete for smaller tokens, which the UI flags instead of hiding.
- The exclusion list is transparent but necessarily heuristic; token structures can change.

## Team

Coin Dada — X: [@coindada101010](https://x.com/coindada101010)
