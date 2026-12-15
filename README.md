# Elote on Solana

![Elote's fair: a Mexican market you walk through, where each stand is an app](docs/img/header.png)

**Live app: https://www.elote.baby** (Solana devnet, test tokens only)

Elote brings Mexican products and Mexican markets on chain, as a fair you walk through. At the **gacha** you spin a pirinola and win a bottle of tequila or mezcal, or a voucher for a memecoin or a tokenized stock. At the **exchange desk** a bottle voucher is sold for test USDC, or exchanged for one of 18 tokens at CoinGecko's price posted on chain. The **export pool** funds a pallet of tequila and mezcal shipped from Mexico to Thailand; investors hold a ticket.

This repository holds the three Solana programs behind the app, their clients, tests and scripts. The web app's code is a separate repository and is not part of this submission; its screens are below.

Built for the Superteam × CoinGecko "Long Tail" hackathon, Consumer Apps track.

| Folder | Program | Devnet address | What it does | Licence |
|---|---|---|---|---|
| [`canje/`](canje/) | `elote_canje` | [`EA362KCPju8xNGGXER9L6XSrF1o1Zswm6UfQQsU4QqJm`](https://explorer.solana.com/address/EA362KCPju8xNGGXER9L6XSrF1o1Zswm6UfQQsU4QqJm?cluster=devnet) | The exchange desk: reserves every prize, pays token vouchers, buys bottle vouchers for USDC, exchanges them at CoinGecko's price, points, the CoinGecko screen and price feeder | MIT |
| [`gacha/`](gacha/) | `tequila_gacha` | [`2LVXXXxVUMQPnewQGKpNDb3dRRfhVdbSmhYwNppfuAis`](https://explorer.solana.com/address/2LVXXXxVUMQPnewQGKpNDb3dRRfhVdbSmhYwNppfuAis?cluster=devnet) | Sells spins, draws prizes with MagicBlock VRF inside an ephemeral rollup, mints each prize as a Metaplex Core asset | GPL-3.0-or-later |
| [`pool/`](pool/) | `elote_pool` | [`BGdJQxxJoHiLH2VS6HAGHe5kQuKKq9dwrPeX7DEEwYyM`](https://explorer.solana.com/address/BGdJQxxJoHiLH2VS6HAGHe5kQuKKq9dwrPeX7DEEwYyM?cluster=devnet) | A pool with a share token; the web's export pool reads pool [`GdXBWEum…yxjAr`](https://explorer.solana.com/address/GdXBWEumPN4xydc2dtE8mc5BSmSDhXP1EFZTrkjyxjAr?cluster=devnet) | MIT |

Each folder keeps its own README (the full reference), licence, Cargo workspace and git history, merged here with `git subtree`.

## The app

![The fair: the gacha with its 5, 15 and 50 USDC tables, Mexican spirits, and the export stand](docs/img/fair.png)

The app opens on the fair. Walk with the arrows or tap where to go; each stand opens its screen as a panel.

- **Gacha** (`/app/gacha`): 15 test USDC a spin, packs of 1, 3 or 5. Prizes are bottles and vouchers for BONK, WIF and NVIDIA.
- **The tables of 5, 15 and 50 USDC** (`/app?stand=table-5`, `table-15`, `table-50`): multiplier machines whose prizes are value vouchers at 0.7x to 3x the ticket.
- **Exchange**: CoinGecko's market mood and the 18 assets a prize can become, each with its full CoinGecko sheet.
- **Export pool**: what the pallet carries, its milestones and route, deposit and withdraw.

All four machines play with ONE test USDC: one faucet claim (150 test USDC every 8 hours) plays every stand.

| | |
|---|---|
| ![The 3D spin stage after a top prize](canje/docs/img/spin-stage.png) | ![What each face holds: six prizes, odds and the live value of each token voucher](canje/docs/img/prizes.png) |
| ![The exchange stand: CoinGecko's market mood and the 18 assets](docs/img/exchange.png) | ![The export pool: what the pallet carries](docs/img/export-pool.png) |

*Screens of the live site on devnet with no wallet connected, 11 and 15 Dec 2026. The spin stage is from 11 Dec.*

### Play

1. Open https://www.elote.baby/app/gacha and connect a wallet set to devnet (Phantom, Solflare, Backpack), or continue with email for a Privy wallet.
2. Get a little devnet SOL at https://faucet.solana.com, then 150 test USDC from the desk's faucet.
3. Spin. Purchase and delegation are on Solana; the spin, the VRF draw and the settlement run in a MagicBlock ephemeral rollup, and the prize comes back to Solana as a Metaplex Core asset.
4. Sell a bottle voucher for test USDC, or exchange it for a token at the price posted on chain ("Price data by CoinGecko"). Each sale or exchange earns points; points pay for spins.

From a terminal, with [bun](https://bun.sh) 1.3 and no key:

```sh
cd canje && bun install
export MONTAJE=feria-mixta          # the machine the web plays; feria-5, feria-15 or feria-50 for a table
bun scripts/jugar.ts cartera        # a throwaway wallet; fund it at https://faucet.solana.com
bun scripts/jugar.ts grifo          # 150 test USDC
bun scripts/jugar.ts tirar 1        # pay, draw, claim (base layer)
bun scripts/jugar.ts estado         # balances, posted prices, your vouchers
bun scripts/jugar.ts vender 1       # or: cambiar 1 TSLAx
```

## How CoinGecko is used

CoinGecko decides which tokens the desk may pay with, how many tokens a voucher is worth, and what an exchange pays.

- **The screen** ([canje/scripts/precios/seleccionar.ts](canje/scripts/precios/seleccionar.ts)) reads CoinGecko's Solana memecoin category and tokenized stocks, ETFs and commodities with a Solana mint, then filters by liquidity, 24h volume, age and holder concentration: 133 candidates, 17 passed, plus NVIDIA.
- **The feeder** ([canje/scripts/precios/alimentador.ts](canje/scripts/precios/alimentador.ts)) posts `/simple/price` to every desk in one v1 transaction, with liquidity and, for stocks, a reference from perpetual markets. It runs on GitHub Actions about every 20 minutes. The program refuses a price more than an hour old or outside an hourly band.
- **The web** shows market data from CoinGecko through its own server functions; the key never reaches the browser.

The full endpoint table is in [canje/README.md](canje/README.md#how-coingecko-api-is-used).

## How Solana is used

- **Anchor programs**, all three on devnet, with tests that load the real gacha, Metaplex Core and Token-2022 binaries (LiteSVM, MagicSVM).
- **MagicBlock**: ephemeral rollups for the draw, VRF, session keys and Magic Actions in the gacha ([gacha/README.md](gacha/README.md)).
- **Metaplex Core** vouchers that the player owns and can transfer; the desk burns and pays in one transaction.
- **Token-2022** test stock tokens with the same issuer powers as a real xStock; classic SPL for memecoins, gold and USDC.
- **Backed promises**: opening a machine and reserving every prize is one transaction, and the harness checks after every transaction that each vault covers what its vouchers are owed.
- **Squads** multisig as the pool's council ([pool/README.md](pool/README.md)).

## Build and test

Rust 1.89, Solana CLI 4.1.2, Anchor 1.2.1, bun 1.3.

```sh
# the gacha (the desk's tests load its binary)
cd gacha && cargo build-sbf --tools-version v1.54 && (cd tests-magicsvm-rs && cargo +stable test) && cd ..

# the desk
cd canje && bun install && bun test scripts && bun run tipos
NO_DNA=1 anchor build --ignore-keys --arch v0 --tools-version v1.54 -- --features devnet-grifo
TEQUILA_GACHA_DIR=$PWD/../gacha cargo test -p elote_canje --features devnet-grifo
cd ..

# the pool
cd pool && NO_DNA=1 anchor build --ignore-keys --arch v0 --tools-version v1.54 -- --features localnet && cargo test -p elote_pool && cd ..
```

Devnet accepts only sBPF v3 for new deployments, so the desk and the gacha on devnet are the same sources built with `--arch v3`. Each folder's README has its own build, deployment and verification details.

## What changed in December

- **canje/**: the whole desk, from 8 Dec: CoinGecko screen and feeder, the desk program, points, multiplier machines, the fair's shared test USDC, `liberar` and the two-step authority transfer. Upgraded on devnet on 14 Dec.
- **gacha/**: built for MagicBlock Blitz v10 in November. In December, one guard (its rollup validator cannot change while a machine is open), upgraded on 15 Dec.
- **pool/**: built before December. The web now presents it as the export pool.

Per-day detail: [canje/README.md](canje/README.md#what-was-built-since-1-december-2026), [gacha/README.md](gacha/README.md#since-blitz-v10).

## Safety

- **Devnet only, test tokens.** tUSDC, tBONK, tNVDA, tTSLA and the rest are test mints with no value, not issued or backed by their real issuers. Only their prices are real. No bottle is shipped.
- **No keys in this repository.** A scan of the full history for keypair arrays, key files, private key headers, CoinGecko keys and JWTs found none (15 Dec).
- **Not audited.** The programs have tests and internal reviews, not an audit.
