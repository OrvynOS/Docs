---
title: Earn
description: Lend USDT, USDC or BNB on BNB Chain through Aave, Venus or Lista, from your own wallet. Orvyn never holds your money and takes no fee.
---

[Earn](https://app.orvyn.cash/finance?tab=earn), in **Money**, lets you lend **USDT**, **USDC** or **BNB** on **BNB Chain** through three lending markets, straight from your own wallet:

| | What it is | Markets on Orvyn |
|---|---|---|
| **Aave** (v3) | Aave's BNB Chain pool. You get aTokens that grow as interest comes in. | USDT, USDC, BNB |
| **Venus** | BNB Chain's largest lending market (its core pool). You get vTokens. | USDT, USDC, BNB |
| **Lista** | Curated vaults on Lista's lending (ERC-4626), run by Gauntlet and Lista. You get vault shares. | USDT (Gauntlet), USDC (Lista), BNB (Gauntlet x Lista) |

## How it works

- **Your money stays yours.** Orvyn builds the calls and your wallet signs them. What you get back (aTokens, vTokens or vault shares) and what you withdraw only ever go to your own wallet. Orvyn has no contract of its own here.
- **Orvyn takes no fee.** Rates are shown after each market's own fees: Aave and Venus take theirs from borrowers; Lista's vaults keep 10% of the interest.
- **BNB:** Venus takes BNB as it is. Aave and Lista take WBNB (a token worth exactly 1 BNB), so a deposit first turns your BNB into WBNB, and a withdrawal turns it back. About 0.001 BNB stays in your wallet for network fees.
- **Every deposit and withdrawal is tried on BNB Chain first**, without changing anything, so a market that can't take it (a full Lista vault, say) is caught before you sign.
- **Withdrawals are always open**, whatever Orvyn's settings, as long as the market has the cash.
- **For now, you can have up to $1,000 in Earn in total**, counting what it has earned. Orvyn's limit can't stop you using a market directly.

## What you see

Each market shows its **rate** (yearly, right now), its **size**, how much **can be withdrawn now** (Aave and Venus), and **its fee**. Aave's rate is read from its pool on BNB Chain; Venus's and Lista's come from their own APIs and are only for showing. Your balance always comes from the chain: if it can't be read you'll see "—", never $0.

## What could go wrong

- **Losses:** loans could go bad, there could be bugs in a market's contracts, price data could be wrong, a vault curator could make poor decisions, or a stablecoin could lose its $1 value.
- **BNB's price moves:** BNB markets earn in BNB, so what you have can be worth fewer dollars even when it earns.
- **Waiting:** markets lend most of their money out. If too many people withdraw at once, you may have to wait for borrowers to repay.
- **Rates change** all the time, with what borrowers pay.

Orvyn isn't a bank, and Earn isn't a savings account. There's no deposit insurance. Aave, Venus and Lista (with its vault curators) run these markets, not Orvyn. Nothing here is financial advice.

## Contracts

| Market | Address on BNB Chain |
|---|---|
| Aave v3 Pool | `0x6807dc923806fE8Fd134338EABCA509979a7e0cB` |
| Aave aBnbUSDT / aBnbUSDC / aBnbWBNB | `0xa9251ca9DE909CB71783723713B21E4233fbf1B1` / `0x00901a076785e0906d1028c7d6372d247bec7d61` / `0x9B00a09492a626678E5A3009982191586C444Df9` |
| Venus vUSDT / vUSDC / vBNB | `0xfD5840Cd36d94D7229439859C0112a4185BC0255` / `0xecA88125a5ADbe82614ffC12D0DB554E2e2867C8` / `0xA07c5b74C9B40447a954e1466938b865b6BBea36` |
| Lista: Gauntlet USDT Vault | `0x6d6783C146F2B0B2774C1725297f1845dc502525` |
| Lista: Lista USDC Vault | `0x8a06ac91265dbebe6d4606f45b10993e9a571869` |
| Lista: Gauntlet x Lista BNB Vault | `0x57134a64B7cD9F9eb72F8255A671F5Bf2fe3E2d0` |

> [!NOTE]
> Earn used to lend USDC and ETH on Base and Ethereum through Morpho vaults. Orvyn is on BNB Chain only now. If you still have money there, it's yours: withdraw it with the same wallet at [app.morpho.org](https://app.morpho.org).
