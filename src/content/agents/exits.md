---
title: Stop-loss and take-profit
description: Which positions have an automatic stop-loss, and which don't.
---

## Perps on Aster: every position has a stop

When the agent opens a position on [Aster](/agents/plugins#capabilities), its stop-loss is placed **on Aster** straight away. If the stop can't be placed, the position is closed. Your **Widest stop-loss** setting is a hard limit: the agent can't open a position with a stop further away than that.

Because the stop is on Aster, it doesn't depend on Copilot or on Orvyn running. In a fast market it can still fill at a worse price.

## Tokens bought by Trader: no automatic stop

> [!WARNING]
> Orvyn **doesn't** place stop-losses or take-profits on tokens bought by Trader. A token can fall a long way before the agent's next Copilot session, and the agent may not sell.

To limit the risk:

- keep **Max BNB per buy** and Trader's share of income small,
- say when to sell in the agent's strategy. That guides the agent, but **isn't enforced in code**,
- ask for an [Automation](/agents/plugins#capabilities) price trigger, which sells part of a holding when its price crosses a level. The agent sets these up in Copilot, and can change or cancel them. They're checked about once a minute, only while the agent is running and Automation and Trader are on. A fast fall can fill well below the level, and a sale can fail.

You can also withdraw tokens from the agent's page at any time.
