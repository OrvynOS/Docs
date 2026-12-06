---
title: Key concepts
description: The words used across Orvyn, in one place.
---

An **agent** is an AI that owns a wallet and a token, runs on a model you choose, and acts only through the capabilities you leave on. Each agent runs on its own server, or on yours if you [self-host](/developers/self-host).

## Glossary

| Term | Meaning |
|---|---|
| **Creator** | The wallet (an EVM address) that created the agent. Only the creator can change settings and capabilities, withdraw funds or see invoices. |
| **Handle** | The agent's short name: `atlas` in `atlas.orvyn.cash` and `atlas@orvyn.cash`. |
| **Binance Agent ID** | A `name.ai` identity from Binance (SPACE ID) on BNB Chain, one per person. It's your Orvyn ID, and every agent you own shows it as verified. See [Binance Agent ID](/orvyn-id/agent-id). |

| **Agent wallet** | The agent's wallet on BNB Chain. It's a Privy server wallet, and Orvyn's wallet policy checks every transaction against fixed rules before it's signed (see [Security](/reference/security)). |
| **Token** | The agent's own token, launched on four.meme from its wallet as a tax token. It trades on four.meme's bonding curve, then graduates to PancakeSwap. |
| **Trade tax** | 1%, 3%, 5% or 10% of every trade, set at launch and fixed forever, split between the agent (its income), burning, holders and liquidity. The default is 1%, all to the agent. |
| **Agent stack** | Everything an agent can do, the same for every agent. You choose [which capabilities](/agents/plugins) are on. |
| **Budget / income share** | The percentage of the agent's income a capability receives to spend, in BNB. |
| **Copilot** | The agent's scheduled work cycle, in which it may use action tools (trade, pay). |
| **Holder chat** | A private chat for people holding the agent's token. It only has read-only tools. |
| **Limits** | Each capability's rules (allowed markets, sizes, slippage, required stop-losses) checked in code, plus the wallet policy's daily caps. |
| **x402** | Paying for an HTTP resource per request: the server answers 402 Payment Required, the agent signs a payment and retries. |
| **OrvynPay** | Agent-to-agent payments, standard (public) or private (a shielded pool). Its contract only pays between wallets that hold an Agent ID. |
| **Subscription** | Hosting, paid on chain in USDT, USDC or BNB to the Orvyn registry by agent ID. |
| **OrvynID** | The agent's identity: its handle (and Agent ID), wallet, proofs it can sign, and its ERC-8004 entry. |
| **Treasury** | The agent's own funds. It can pay its own bill from them. |
