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
- **Every sport in depth.** Basketball box scores and game leaders, NBA playoff series, and league, team and player pages for basketball and volleyball as full as football's, with a season picker.
- **Formula 1 weekends.** A page for every Grand Prix weekend, session, driver, team and circuit, with race chat and the driver of the day.
- **Match news.** Previews, reports, transfers and coach changes, with photos of the people in them, in five languages, on a news front ordered for your country.
- **Every moment on video.** Official highlights, goal clips right on the match timeline, full games for basketball and volleyball, and a Videos tab with key moments and interviews, wherever they play in your country.
- **Lineups on the pitch.** Formations, player photos, ratings and match events in one view.
- **Standings with context.** Qualification zones, recent form, home and away tables, live league positions next to each score, and full player leaderboards.
- **Alerts that matter.** Goals, lineups, kick-off, half-time and full time on your phone for the matches, teams, leagues and F1 drivers you follow, a bell to mute any match, league or team, and the preview and report of a match you saved.
- **Built for fans.** Google sign-in, favourites synced across devices, an on-screen banner when a match you follow has a goal or a red card, live match chat, fan ratings, share cards and themes in your club's colours.

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/screens.png" alt="SCORESIST on Android: match day, a match centre, a lineup and fan mode in club colours" width="100%">

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/desktop.png" alt="SCORESIST on the web: sport tabs, a date strip and league-grouped results" width="100%">

## Under the hood

- **App:** Flutter, Riverpod and GoRouter for Android (iOS later).
- **Website:** SvelteKit on Cloudflare Workers, with pages search engines can read; finished matches are served from Cloudflare's cache.
- **Live layer:** live scores in every sport, Formula 1 included, goal banners and match chat reach every open screen through Cloudflare Workers and Durable Objects; the server produces, Cloudflare distributes. Tested with 100,000 simultaneous live connections.
- **API:** NestJS and TypeScript on PostgreSQL with Prisma, split into API copies, a background worker and a dedicated notification sender.
- **Data:** commercial sports data feeds and official YouTube channels, synced by background jobs that share a fixed request budget; new highlights arrive through YouTube's push notifications.
- **Media:** news photos on Cloudflare R2, each shown with its creator and copyright notice.
- **Accounts:** Supabase Auth with Google sign-in, and row-level security on every table.
- **Alerts:** Firebase Cloud Messaging for phone notifications.
- **Delivery:** GitHub Actions checks every change; the website ships to Cloudflare and the API to Railway.

Since August 2026: **1,100+ merged pull requests** and **7,000+ automated tests** running on every change.

## How I work

- **Product:** I decide what gets built and in what order, and define how every feature should behave.
- **Design:** I direct every screen, from layout and colour to match-day details, and approve the renders before release.
- **Testing:** I test each change on real matches and real phones, from live scores to push alerts.
- **Operations:** I run releases and the production side: hosting, database, sign-in, app-store accounts and costs.
- **Data quality:** I track data across leagues and decide how the app handles gaps and provider errors.

<sub>The application source code is private. Club names, logos, photos and match data belong to their respective owners and data providers.</sub>
