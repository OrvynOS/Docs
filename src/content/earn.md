---
title: Earn
description: Lend USDC or ETH on Base or Ethereum through Morpho vaults, from your own wallet.
---

[Earn](https://app.orvyn.cash/finance?tab=earn), in Finance, lets you lend **USDC** or **ETH** on **Base** or **Ethereum** through vaults on **Morpho**, a lending protocol. A vault is run by a specialist firm, its **curator**, which chooses what the vault lends against. Borrowers pay interest, which makes your share of the vault worth more.

> [!WARNING]
> **You could lose some or all of your money.** Rates change and aren't guaranteed, ETH's price can fall, and you may have to wait to withdraw. Orvyn isn't a bank, Earn isn't a savings account, and there's no deposit insurance.

## How it works

- **It's your wallet.** You approve each deposit and withdrawal in your own wallet. **Orvyn never holds the money.** Your vault shares, and the money you withdraw, can only go to that same wallet.
- **Orvyn takes no fee.** Vaults can charge their own. The page shows each vault's fees, and Orvyn reads them again just before you deposit. The rates shown are after vault fees. Curators can change their fees later.
- **Orvyn tries each deposit and withdrawal first**, without sending anything, so you find out about most problems before your wallet opens. If the vault's network can't be reached, deposits wait, but you can still withdraw an amount.
- **A USDC deposit needs two approvals:** one to let the vault take exactly that much USDC, and one for the deposit.
- **ETH vaults hold WETH**, a token worth exactly 1 ETH. When you deposit ETH, Orvyn first turns what you need into WETH (a third approval), using any WETH you already have first. About 0.0002 ETH on Base, or 0.003 ETH on Ethereum, stays in your wallet for network fees. When you withdraw, a second approval turns the WETH back into ETH.
- **Network fees** are paid in ETH, on the vault's network. **On Ethereum they can be several dollars for each step**, so small amounts may cost more in fees than they earn. On Base they're usually cents.

**Deposits can be closed, but withdrawals are always open.** Each vault shows whether it's taking deposits. You accept the risks before your first deposit, and again when they change. For now, there's a limit on how much you can have in Earn across every vault, including what it has earned. ETH counts at its price at the time.

## The vaults

Each vault is separate, with its own loans, even when two share a name on different networks.

| Vault | Lends | Networks | Curator | Fee today |
| --- | --- | --- | --- | --- |
| **Gauntlet USDC Prime** | USDC | Base, Ethereum | Gauntlet | None |
| **Steakhouse Prime USDC** | USDC | Base, Ethereum | Steakhouse Financial | None |
| **Grove x Steakhouse USDC** | USDC | Base | Steakhouse Financial | None |
| **Steakhouse High Yield USDC** | USDC | Base, Ethereum | Steakhouse Financial | 5% of interest |
| **Gauntlet USDC Frontier** | USDC | Ethereum | Gauntlet | None |
| **Gauntlet WETH Balanced** | ETH | Base | Gauntlet | None |
| **Gauntlet WETH Prime** | ETH | Ethereum | Gauntlet | None |
| **Steakhouse Prime ETH** | ETH | Base, Ethereum | Steakhouse Financial | 5% of interest |

"High Yield" and "Frontier" vaults lend against riskier collateral, for a higher rate.

We checked every vault on its network, the first four on 1 and 2 December 2026 and the rest on 2 December 2026:

- All were created by Morpho's official Vault V2 factory on their network, and lend the asset they say.
- All have **permanently given up the controls that could stop people withdrawing or moving their shares**, and none has such a control set.
- Adding a market, or raising the limit on one, needs notice: 7 days for most, 3 days for Steakhouse High Yield USDC and Gauntlet WETH Balanced.
- Gauntlet needs 1 to 3 days' notice to change its fees. Steakhouse needs none.

**More vaults don't always spread the risk.** Many lend against the same collateral, often in the same Morpho market. The Earn page shows what each one lends against now.

## What could go wrong

- **Losses:** loans could go bad, there could be bugs in Morpho, the vault or the network, price data could be wrong, the curator could make poor decisions, or USDC could lose its $1 value. Losses lower the value of everyone's shares.
- **ETH's price:** ETH vaults earn in ETH. If ETH's price falls, what you have is worth fewer dollars, even when the vault earns.
- **Waiting to withdraw:** the vaults lend most of their money out. If too many people withdraw at once, you may have to wait until borrowers repay or others deposit. Earn shows how much you can withdraw right now.
- **Curators:** within the notice periods above, they can change what the vault lends against and its fees.

Selling or earning crypto can mean you owe tax. This isn't financial advice.

## Where the numbers come from

Your balance, and how much you can withdraw, come from the vault's network. If one can't be read, you'll see "—", never $0. ETH's dollar price comes from Binance. Rates, vault sizes, what the vaults lend against and "Earned so far" come from **Morpho's API**. To work out your earnings, Orvyn sends it your wallet's public address, but only if you have money in the vault. You can still withdraw if that API is down.
