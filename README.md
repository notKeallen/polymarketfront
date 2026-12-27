# Strike Markets web app

The trading site of **Strike Markets**, a prediction market platform: live odds, real-time charts and funded trading challenges on politics, sports, crypto and culture.

Built by **Nemanja Maslaković** (team lead and software architect) and a small team.

**The source code is private.** I am glad to walk you through it on a call: [nemanja-maslakovic.vercel.app](https://nemanja-maslakovic.vercel.app)

<p>
  <img src="images/strike-desktop.jpg" alt="Strike Markets: a football match with live odds for both teams and a draw, and a panel for buying Yes or No" width="74%">
  <img src="images/strike-phone.jpg" alt="The same page on a phone" width="21%">
</p>

**Stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Lightweight Charts · Recharts · Clerk

## What is in it

- **Markets and events.** Events with two or more outcomes, category pages, search, and price charts that keep moving with live ticks.
- **Live sports.** Scoreboards, set and period scores, and moneyline, spread and total lines next to the trade panel.
- **Live crypto.** Short up or down markets with a spot price chart, a countdown and earlier results.
- **Trading.** One trade panel for desktop and phone, with buying, selling and open positions.
- **Challenges.** Pick a tier, trade its bankroll under the rules, and follow the road from evaluation to payout.
- **Social.** Profiles, a leaderboard, copy trading, comments, watchlists and notifications.

## Two decisions behind it

- **Prices are never invented.** When a market has no real quote, the page shows a dash and not a guess.
- **One socket, many consumers.** Cards, charts and the trade panel share a single price stream.

## The rest of the platform

- [Backend](https://github.com/notKeallen/polymarketback)
- [Admin panel](https://github.com/notKeallen/apanel)
- [Algo trading platform](https://github.com/notKeallen/algoback)
