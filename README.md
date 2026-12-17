# Rally

**Find, join and host local pickup sports games. Payments, waitlists and host payouts are handled in the app.**

[App Store](https://apps.apple.com/app/id6775017967) | [Google Play](https://play.google.com/store/apps/details?id=com.texsic.rally) | [rallypickup.com](https://rallypickup.com)

<p align="center">
  <img src="images/1-home.png" alt="Home feed of open games filtered by sport" width="200">
  <img src="images/2-detail.png" alt="Game detail with price, spots left, roster and waitlist" width="200">
  <img src="images/3-host.png" alt="Host a game form with sport, format, venue, time and price" width="200">
  <img src="images/4-wallet.png" alt="Profile with rating, Rally credit packs and payouts" width="200">
</p>

Pickup games run on group chats: someone books the field, counts heads, collects money and hunts for a replacement when a player drops. Rally puts the whole loop in one app.

## Features
- Browse nearby games on a map or list, filtered by sport.
- Join free games in one tap; pay for paid games with card, Apple Pay or Google Pay.
- Waitlists that promote the next player automatically when a seat opens.
- Hosts create games with a venue, capacity, minimum players and price, and get paid out through Stripe Connect.
- Short games alert the host, then cancel and refund automatically.
- Push notifications, Apple, Google and email sign-in, six languages, and share links that open the app.

## Stack
| Layer | Technology |
|---|---|
| Mobile app | React Native, Expo, Expo Router, TypeScript |
| Backend | Supabase: Postgres with row-level security, Edge Functions (Deno), cron jobs |
| Payments | Stripe, Apple Pay, Google Pay, Stripe Connect payouts |
| Notifications | Expo push (APNs, FCM) |
| Maps | Google Maps and Places |
| Release | EAS Build and Submit, Cloudflare Pages website |

## Engineering highlights
- **Money logic on the server.** Prices, fees and credits are computed server-side; seats confirm only after a verified payment, and credit spending is locked against double spends.
- **Security.** Row-level security on every user table, plus a SQL guard suite that checks the rules after each migration.
- **Tested.** 21 Jest test files, about 140 tests, covering payments math, payouts, deep links, notifications and translations.

## My role
Designed, built and shipped by Mohammad Abu Shariha: product, mobile app, backend, payments, website and store releases. Source is private; happy to walk through it in an interview.
