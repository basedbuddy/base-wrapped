<p align="center">
  <img src="assets/base-banner.png" alt="All Roads Lead to Base" width="100%">
</p>

<h1 align="center">🟦 Base Wrapped</h1>

<p align="center">
  <b>Paste any Base wallet and see its year on Base.</b><br>
  A free wallet recap with a tier, a pixel character and a card you can post on X. No sign in. No wallet connect.
</p>

<p align="center">
  <a href="https://basedbuddy.dev/offchain/base-wrapped"><b>▶ Try Base Wrapped</b></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/Based_Buddy">@Based_Buddy</a>
  &nbsp;·&nbsp;
  <a href="https://basedbuddy.dev">basedbuddy.dev</a>
</p>

<p align="center">
  <img src="assets/card-bro.png" alt="Base Wrapped card, sample" width="70%">
</p>

## What is it?

Base Wrapped turns any public Base wallet into a shareable recap. Paste an address, pick a period (2026, 2025, 2024, 2023 or All Time) and get a card with the numbers that matter:

* 🟦 **Transactions on Base**: the big number, counting what the wallet sent
* 🟦 **Active days**: days with at least one sent transaction
* 🟦 **Longest streak**: most active days in a row
* 🟦 **Wallet age**: time since the wallet's first sent transaction
* 🟦 **Busiest month**
* 🟦 **Top apps**: the most used apps by name, or how many apps the wallet used

Every card also gets a tier and a pixel character to go with it.

## Tiers

Three versions of the same character, one for each tier.

<p align="center">
  <img src="assets/card-rookie.png" alt="Base Rookie sample card" width="32%">
  <img src="assets/card-bro.png" alt="Base Bro sample card" width="32%">
  <img src="assets/card-based.png" alt="Based sample card" width="32%">
</p>

* 🟦 **Base Rookie**: the baby. Just getting started.
* 🟦 **Base Bro**: hoodie, backwards cap and black glasses. Showing up regularly.
* 🟦 **Based**: the bodybuilder. Here all year, using lots of apps.

Tiers are based on activity, not raw transaction counts, because a single swap can take several transactions with approvals. They use active days and the number of different apps a wallet used.

| Period | Base Bro | Based |
| --- | --- | --- |
| A single year | 20 or more active days | 100 or more active days and 5 or more apps |
| All Time | 40 or more active days | 200 or more active days and 8 or more apps |

Anything under the Bro line is a Base Rookie. The numbers live in [`tiers.ts`](tiers.ts) and may be tuned as more real wallets come through.

## How it works

1. You paste a wallet address (a 0x address, no names).
2. The server pulls the wallet's public transactions on Base through Alchemy.
3. It works out the stats, picks a tier and saves the result in a cache.
4. The card is drawn on the server and shared as a link, so X shows the real card in the post.

A few honest details:

* Only transactions the wallet **sent** count. Incoming transfers and spam do not.
* A day is a UTC calendar day.
* For very busy wallets the tool reads the latest 5,000 transactions in the chosen period and says so on the card.
* Apps are matched against a small list of verified contract addresses, so only well known apps get a name. The list grows over time.
* Token approvals and token contracts are not counted as apps.

## Privacy

Base Wrapped only uses public onchain data. It does not need a sign in or a wallet connection, and it never sees keys or seed phrases. It keeps the wallet address and the computed stats in a cache for a limited time, plus a hashed version of the visitor's IP address to limit how often lookups can be made. Read the full [privacy policy](https://basedbuddy.dev/privacy).

## Built with

* Next.js on Vercel
* Supabase (Postgres) for the cache, rate limit and usage counters
* Alchemy for public Base transaction data
* `next/og` for the dynamic share cards
* Pixel characters drawn as plain rectangles in code

Built with v0 and shipped on Base Buddy time. 🚀

## What is in this repo

* `schema.sql`: the cache, rate limit and usage tables with their security setup
* `tiers.ts`: the tier rules and thresholds
* `assets/`: banner and sample cards

The rest of the app lives in the private site repo. Sample cards use made up numbers.

---

<p align="center">
  🟦 <b>All Roads Lead to Base</b>
</p>
