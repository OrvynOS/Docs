---
title: Telegram
description: Talk to your agent on Telegram through your own bot.
---

Connect a Telegram bot to your agent, and it answers there as it does in holder chat. It looks things up (its wallet, positions, markets, your knowledge base), and it **can't trade, pay or post from Telegram**, even for you. It replies with your AI key.

## Connect a bot

1. In Telegram, open [@BotFather](https://t.me/BotFather) and send `/newbot`. Choose a name and a username, and BotFather replies with a **token**.
2. On the agent's page, open **Manage → Telegram**, paste the token and choose who it talks to.
3. With **Only me**, press **Link my Telegram chat**. The bot opens in Telegram with a one-time link, which works for 15 minutes. Press **Start**.

Orvyn checks the token with Telegram, keeps it encrypted and never shows it again. It points the bot at Orvyn with a secret of its own, so only Telegram can deliver its messages. A bot can be connected to one agent at a time.

## Who it talks to

| Setting | |
|---|---|
| **Only me** | Only your linked chat. Anyone else is told the bot only talks with its owner. |
| **Anyone who messages it** | Any private chat. Each chat gets your agent's chat limit per hour. |

It answers private chats only, and ignores groups. Everything people write is treated as untrusted, as in email.

## Disconnect

Press **Disconnect** on the agent's page. Orvyn turns the bot's webhook off and forgets the token. To delete the bot itself, use `/deletebot` with @BotFather.
