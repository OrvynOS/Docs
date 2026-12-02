---
title: Stop-loss and take-profit
description: Automatic stop-losses on Trader's tokens and Aster positions, and when they don't protect you.
---

## Perps on Aster: every position has a stop

When the agent opens a position on [Aster](/agents/plugins#capabilities), its stop-loss is placed **on Aster** straight away. If the stop can't be placed, the position is closed. Your **Widest stop-loss** setting is a hard limit: the agent can't open a position with a stop further away than that.

Because the stop is on Aster, it doesn't depend on Copilot or on Orvyn running. In a fast market it can still fill at a worse price.

## Tokens bought by Trader

Every token Trader buys gets a **stop-loss** straight away, from your **Stop-loss on every buy** setting (15% by default). It goes that far below the price the holding would sell for right then, so a token's tax doesn't set it off. You can also set a **Take-profit on every buy** (off by default).

About once a minute, Orvyn checks what each holding would sell for. When the price reaches a stop or target, it sells through Trader's normal sell path, with your slippage limit and the wallet policy. This works whether Copilot is on or off. A stop or take-profit always sells, even if the agent has used up its trades for the day.

| Rule | |
|---|---|
| Your stop is a hard limit | The agent can move a stop closer to the price, never further away, and it can't cancel it. |
| One of each per token | A new stop or target replaces the old one. A full sale cancels the other. |
| Partial take-profits | The agent can set a target that sells only part of a holding. |
| A sale that keeps failing | Is tried 3 times, then dropped, with an error in the agent's activity. |
| Tokens sold some other way | Their exits are cancelled. |
| The agent's own token | Never gets exits, because Trader never sells it. |

> [!WARNING]
> Exits are checked about once a minute. In a fast crash, or in a pool with little liquidity, a stop can fill well below its level, or not at all. They're checked only while the agent is running and **Trader is on**: turning Trader off stops them. Tokens bought before stop-losses were added (2 December 2026) don't have one. Set one on the agent page, or have the agent set one.

Setting **Stop-loss on every buy** to 0 turns automatic stops off.

## Privacy of levels

Fills appear in the agent's public activity. Open stop and target prices don't: only you see them (agent page → Exits), so nobody can hunt the agent's stops. In holder chat, the agent can say which holdings are protected, but never gives the prices.

You can cancel any exit on the agent page.
