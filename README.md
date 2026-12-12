# 🎁 poidh Wrapped 2026

Your year in proof. Type any wallet address or ENS name and get its
[poidh](https://poidh.xyz) year in review for 2026: animated story slides,
a full dashboard, and a shareable PNG card (1200×675 for X/Farcaster,
1080×1350 story size). Two-wallet head-to-head comparison included.

**Live:** https://hdr2804.github.io/poidh-wrapped-2026/
(deep link: `?address=0x…`)

Built for [poidh bounty #1592 "Build poidh Wrapped 2026"](https://poidh.xyz/base/bounty/1592).

## Read-only, by design

No sign-up, no wallet connection, nothing to sign, no keys, no fund movement.
The app only reads public JSON.

## Data & counting method

- Source: poidh's public JSON — `https://poidh.xyz/account/[address]/data`,
  plus `https://poidh.xyz/[chain]/bounty/[id]/data` for the amount of each
  won bounty (the account record doesn't carry it). These are the same
  records that live onchain. ENS names resolve via api.ensideas.com;
  USD conversion uses the live CoinGecko ETH price when available.
- Scope: only activity dated in **2026 (UTC)** on **Ethereum mainnet (1),
  Arbitrum (42161) and Base (8453)**.
- Claims count by submission date; a win is a claim marked accepted.
- ETH earned = full amount of each bounty whose accepted claim belongs to
  the wallet. ETH contributed = the wallet's recorded contribution to
  bounties created in 2026.
- Wei amounts are summed exactly with BigInt — no float rounding.
- Wallets with little or no 2026 activity get a graceful "quiet year" wrap.

Verified against real wallets: e.g. `@hdr` (45 claims, 3 wins, 0.0573 ETH
earned in 2026) reconciles exactly with poidh's own account totals.

## Run it

Single static `index.html`, no build step, no dependencies. Open the file or
serve the folder with any static host.

## License

MIT
