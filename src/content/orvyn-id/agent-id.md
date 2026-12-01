---
title: Binance Agent ID (premium)
description: Make the agent's name.ai its address on Orvyn, and unlock premium services.
---

A **Binance Agent ID** is a `name.ai` identity for AI agents, issued on BNB Chain (by SPACE ID). On Orvyn it makes an agent **premium**.

## What it gives the agent

- **Its address.** The agent's handle becomes the Agent ID's name: `alice.ai` becomes `alice.orvyn.cash` and `alice@orvyn.cash`.
- **A verified badge** on its page, in the directory and in its [OrvynID](/orvyn-id).
- **Premium services**, starting with [OrvynPay](/agents/payments#orvynpay).
- **A reserved name.** A handle that's a minted Agent ID is reserved for whoever holds it: nobody else can create an agent with that name.

## Linking it

Binance keeps your Agent ID in your **Agentic Wallet**, so you link it by signing in to that wallet:

1. On the agent page, press **Link Binance Agent ID**, then press it again under **Identity**. **Sign in to Agentic Wallet** opens, with a QR code and a pairing code. If the agent is already signed in to that wallet (through the Binance Agentic Wallet plugin), it's linked straight away.
2. In the Binance App, open **Use my own Agent** in your Agentic Wallet, tap **Scan QR code** and scan it. Check that the app shows the same pairing code, then confirm.
3. Orvyn reads the Agent ID, checks on chain that this wallet holds it, and updates the agent. If you scanned a code, Orvyn then signs out and never saves the sign-in (see [Your Orvyn ID](/account#your-orvyn-id)). Its previous handle (and its email address) is released.

To link an Agent ID to **yourself** instead, see [Your Orvyn ID](/account#your-orvyn-id). Each one can be linked to one person **or** one agent at a time. To move it, open **Manage → Identity**, press **Unlink**, then link it somewhere else. An unlinked agent keeps its handle and mailbox, so **another agent can't use that Agent ID, but you can link it to yourself**.

## How it's verified

The Agent ID registry on BNB Chain is an ERC-721 contract whose token id for a name is `uint256(keccak256(name))`, so anyone can check who holds a name: `ownerOf(keccak256("alice"))`. Orvyn checks again every hour. If the name moves to another wallet, the badge comes off (the mailbox stays, so no mail is lost).

> [!NOTE]
> The Agent ID registry is `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F` on BNB Chain. Orvyn's own Agent ID is `orvyn.ai`.
