<a href="https://www.scoresist.com"><img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/banner.png" alt="SCORESIST — live scores with the story of every match" width="100%"></a>

I build **[SCORESIST](https://www.scoresist.com)**, a live sports app for football, basketball (NBA included), volleyball and Formula 1. I run the product end to end: what we build, how it looks and how it holds up on match day.

## Where to find it

- **Web:** live at [www.scoresist.com](https://www.scoresist.com).
- **Android:** in testing on Google Play; public release coming soon.
- **iOS:** planned after Android.
- **Languages:** 29, including right-to-left Arabic and Hebrew.

## What it does

- **Live scores that keep up.** Every live match on one screen, refreshed every 15 seconds, with goals, cards and substitutions as they happen.
- **A full match centre.** Stadium photo, scorers, statistics, player ratings, head-to-head and absences.
- **Every moment on video.** Official highlights, goal clips right on the match timeline, and a Videos tab with key moments and interviews, wherever they play in your country.
- **Lineups on the pitch.** Formations, player photos, ratings and match events in one view.
- **Standings with context.** Qualification zones, recent form, home and away tables, and live league positions next to each score.
- **Built for fans.** Google sign-in, favourites synced across devices, goal and lineup alerts on your phone, an on-screen banner when a match you follow has a goal or a red card, live match chat, fan ratings, share cards and themes in your club's colours.

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/screens.png" alt="SCORESIST on Android: match day, a match centre, a lineup and fan mode in club colours" width="100%">

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/desktop.png" alt="SCORESIST on the web: sport tabs, a date strip and league-grouped results" width="100%">

## Under the hood

- **App:** Flutter, Riverpod and GoRouter for Android (iOS later).
- **Website:** SvelteKit on Cloudflare Workers, with pages search engines can read.
- **Live layer:** live scores, goal banners and match chat reach every open screen through Cloudflare Workers and Durable Objects; the server produces, Cloudflare distributes. Tested with 100,000 simultaneous live connections.
- **API:** NestJS and TypeScript on PostgreSQL with Prisma, split into API copies, a background worker and a dedicated notification sender.
- **Data:** commercial sports data feeds and official YouTube channels, synced by background jobs that share a fixed request budget.
- **Accounts:** Supabase Auth with Google sign-in, and row-level security on every table.
- **Alerts:** Firebase Cloud Messaging for phone notifications.
- **Delivery:** GitHub Actions checks every change; the website ships to Cloudflare and the API to Railway.

Since August 2026: **900+ merged pull requests** and **5,000+ automated tests** running on every change.

## How I work

- **Product:** I decide what gets built and in what order, and define how every feature should behave.
- **Design:** I direct every screen, from layout and colour to match-day details, and approve the renders before release.
- **Testing:** I test each change on real matches and real phones, from live scores to push alerts.
- **Operations:** I run releases and the production side: hosting, database, sign-in, app-store accounts and costs.
- **Data quality:** I track data across leagues and decide how the app handles gaps and provider errors.

The code is written with AI coding assistants under my direction, and nothing ships without my sign-off.

<sub>The application source code is private. Club names, logos, photos and match data belong to their respective owners and data providers.</sub>
