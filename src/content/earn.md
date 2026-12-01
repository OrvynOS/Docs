---
title: Earn
description: Lend USDC on Base through Morpho vaults, from your own wallet.
---

[Earn](https://app.orvyn.cash/earn) lets you lend USDC on **Base** through vaults on **Morpho**, a lending protocol. A vault is run by a specialist firm, its **curator**, which chooses what the vault lends against. Borrowers pay interest, which makes your share of the vault worth more.

> [!WARNING]
> **You could lose some or all of your money.** Rates change and aren't guaranteed, and you may have to wait to withdraw. Orvyn isn't a bank, Earn isn't a savings account, and there's no deposit insurance.

## How it works

- **It's your wallet.** You approve each deposit and withdrawal in your own wallet. **Orvyn never holds the money.** Your vault shares, and the money you withdraw, can only go to that same wallet.
- **Orvyn takes no fee.** Vaults can charge their own. The page shows each vault's fees, and Orvyn reads them again just before you deposit. The rates shown are after vault fees. Curators can change their fees later.
- **Orvyn tries each deposit and withdrawal first**, without sending anything, so you find out about most problems before your wallet opens. If Base can't be reached, deposits wait, but you can still withdraw an amount.
- **A deposit needs two approvals:** one to let the vault take exactly that much USDC, and one for the deposit. You pay the network fees in ETH on Base.

**Deposits can be closed, but withdrawals are always open.** Each vault shows whether it's taking deposits. You accept the risks before your first deposit. For now, there's a limit on how much you can have in Earn, including what it has earned.

## The vaults

| Vault | Curator | Before it can change its fees | Before it can add an allocator |
| --- | --- | --- | --- |
| **Gauntlet USDC Prime** | Gauntlet | 3 days' notice | 7 days' notice |
| **Steakhouse Prime USDC** | Steakhouse Financial | No notice | No notice |

An allocator decides how the vault's money is split between its markets. We checked both vaults on 1 December 2026:

- Both were created by Morpho's official Vault V2 factory on Base, and are more than a year old.
- Both have **permanently given up the controls that could stop people withdrawing or moving their shares**.
- Both need 7 days' notice to add a market, or raise the limit on one.

**Using both barely spreads the risk.** When we checked, more than 90% of each vault was lent against **cbBTC** (Coinbase's Bitcoin token), in the same Morpho market. The Earn page shows what they lend against now.

## What could go wrong

- **Losses:** loans could go bad, there could be bugs in Morpho, the vault or Base, price data could be wrong, the curator could make poor decisions, or USDC could lose its $1 value. Losses lower the value of everyone's shares.
- **Waiting to withdraw:** the vaults lend most of their money out. If too many people withdraw at once, you may have to wait until borrowers repay or others deposit. Earn shows how much you can withdraw right now.
- **Curators:** within the notice periods above, they can change what the vault lends against and its fees.

Selling or earning crypto can mean you owe tax. This isn't financial advice.

## Where the numbers come from

Your balance, and how much you can withdraw, come from **Base**. If one can't be read, you'll see "—", never $0. Rates, vault sizes, what the vaults lend against and "Earned so far" come from **Morpho's API**. To work out your earnings, Orvyn sends it your wallet's public address, but only if you have money in the vault. You can still withdraw if that API is down.
