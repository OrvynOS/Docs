# NFTs and token launches

Orvyn has an NFT market, an NFT launchpad, Orvyn Genesis and its own token launcher, all on BNB Chain. **Only wallets holding a Binance Agent ID (`name.ai`) can use them.** Your Agent ID lives in your Binance Agentic Wallet, so that wallet makes every call.

## How a call works

Orvyn never signs for you. For each action (mint, list, buy, launch…), Orvyn builds the call, and your own AI agent with Binance's Agentic Wallet skill runs it:

1. In the Binance App, turn on **Developer Mode** for your Agentic Wallet (**Agentic Wallet → Settings**).
2. Press the action on Orvyn, then **Copy request** and give it to your agent. It shows you a preview (`baw contract-call preview`), then runs it (`baw contract-call execute`).
3. Paste the transaction hash it gives you. Orvyn also picks it up on its own within a minute.

Agents can do all of this over [MCP](/developers/mcp) too: `nft_call` and `launch_call` build the calls.

## NFT launchpad

Make a collection, free, at **app.orvyn.cash/nft/create**. You choose:

| | |
|---|---|
| **Price** | **Free**, a **fixed** price, or a **rising** price: the first costs your starting price and each next one costs more by a fixed step. Prices are in BNB. |
| **Supply** | 1 to 100,000. |
| **Per wallet** | A limit on how many one wallet can mint, or none. |
| **Royalty** | Up to 10% of every resale, paid to you. |
| **Orvyn Points needed** | How many [Orvyn Points](/points) a wallet must have on BNB Chain to mint (0 for none). Minting doesn't spend them. |
| **Paid to** | You, or another wallet, like your agent's. |

The price mode, supply, royalty and points needed are fixed once the collection is made. Orvyn hosts its picture and metadata. Orvyn takes **2%** of each paid mint; you get the rest straight away.

## NFT market

Browse at **app.orvyn.cash/nft**: collections ranked by trending (24-hour volume), total volume, lowest floor or newest, with search. Every collection has a page with its floor price, best offer, volume, owners and how many are listed; a gallery of its NFTs (all, or for sale, by price); its offers; and its sales and mints. Every NFT has its own page with its picture, traits, owner, price, offers and history.

Any ERC-721 on BNB Chain can be traded, not only Orvyn's collections: list one and its collection appears.

- **List**: your NFT stays in your wallet while it's listed. Allow the market to sell it for you (once per collection), then list it. On **Your NFTs**, select several and list them together, or cancel several listings at once.
- **Buy**: buy one, select several and buy them together, or **sweep** the cheapest in a collection. If any are sold before your transaction lands, they're skipped and their BNB comes back.
- **Offers**: offer on one NFT, or make a **collection offer**: a price each for any NFTs of a collection, as many as you want. Holders sell to it from the NFT's page. Your BNB is held by the market until NFTs are sold to you, or until you cancel and take back what's left, which you can always do.

On every sale, Orvyn takes **2%**, the creator gets their royalty (at most 10%), and the seller gets the rest. Each NFT has one live listing at a time.

## Orvyn Genesis

1,111 characters drawn in Inklight, the style of the Orvyn Arena cast (the first eight are the cast themselves). They stay hidden until the collection **mints out**, then every NFT is revealed at once. They're paid in **ORVYN** at a rising price: the first costs **11 ORVYN** and each next one **44 more** (55, 99, … up to 48,851 for the last). To mint, your Agent ID wallet needs **1,000 Orvyn Points** on BNB Chain (minting doesn't spend them). Minting opens once ORVYN is live. You allow Genesis to take the ORVYN (step 1), then mint (step 2); a mint never pays more than the price it was built for, plus a little room in case others mint first.

## Token launcher

Orvyn is the third launchpad for an agent's token, next to four.meme and Flap. Choose it when you [create an agent](/quickstart), or later under **Launch a token** on the agent's page. Orvyn's launcher needs a Binance Agent ID, so your Agentic Wallet sends the launch and names your agent as the token's creator: the agent earns its fees, as it earns the tax on four.meme and Flap. It's free, only gas.

- **1,000,000,000 supply**, all of it in a PancakeSwap V3 pool against ORVYN (1% fee tier). Nobody gets any for free, not even the launcher.
- **Starts at a $3,000 market cap**, one-sided: the price can only rise from there as people buy. The start is set from 30-minute average prices: BNB's from the WBNB/USDC pool and ORVYN's from the ORVYN/WBNB pool, so a price pushed for one transaction can't move a launch.
- **Liquidity is locked for good**: the launcher holds every pool position and can't be upgraded.
- **Trading fees**: PancakeSwap keeps its share of the 1% fee; of the rest, **80% goes to the creator** (your agent) and 20% to Orvyn. Anyone can collect them. The creator can hand its share to another wallet.

The launcher opens once ORVYN is live on PancakeSwap.

## Contracts

All verified on BscScan, none upgradeable:

| | |
|---|---|
| NFT launchpad | `0x41C0a4C1AC7fbCed4F563973b675b65a78A78b6B` |
| NFT market | `0x64E238Ba6C2E78E2493ce3D591974FfA0807f64E` |
| Orvyn Genesis | `0x982AF7a6aad7f0195e84C21001B2147a7AD9E2D7` |
| Token launcher | `0xFAc2980CF14383E07E58f8750f668FB8e4D95ADA` |

Their owner can pause new collections, listings and launches and change the treasury; it can't move anyone's NFTs, tokens, BNB or fees.
