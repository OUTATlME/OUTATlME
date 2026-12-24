<a href="https://www.scoresist.com"><img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/banner.png" alt="SCORESIST: live scores with the story of every match, on Google Play and the web" width="100%"></a>

I build **[SCORESIST](https://www.scoresist.com)**, a live sports app for football, basketball (NBA included), volleyball and Formula 1, and I fix bugs in [open-source projects](#open-source-contributions).

<p>
<a href="https://play.google.com/store/apps/details?id=com.scoresist.app"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="70"></a><a href="https://www.scoresist.com"><img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/web.png" alt="Open scoresist.com" height="70"></a>
</p>

## SCORESIST

Live on Google Play in 178 countries and regions and on the web, in 29 languages, including right-to-left Arabic and Hebrew. iOS is planned next.

- **Live scores that keep up.** Every live match on one screen, refreshed every 15 seconds, with goals, cards and substitutions as they happen.
- **A full match centre.** Lineups on the pitch, statistics, player ratings, head-to-head and live league positions.
- **Every moment on video.** Official highlights and goal clips right on the match timeline, wherever they play in your country.
- **Match news.** Previews, reports, transfers and coach changes in five languages.
- **Built for fans.** Alerts for the matches, teams, leagues and F1 drivers you follow, live match chat, fan ratings and themes in your club's colours.

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/screens.png" alt="SCORESIST on Android: four sports in one app, match videos, lineups and statistics, match news" width="100%">

<img src="https://raw.githubusercontent.com/OUTATlME/OUTATlME/main/assets/desktop.png" alt="SCORESIST on the web: sport tabs, a date strip and results grouped by league" width="100%">

## Open-source contributions

15 merged pull requests in six projects as of December 2026. [See all of them](https://github.com/search?q=author%3AOUTATlME+is%3Apr+is%3Amerged+is%3Apublic+-user%3AOUTATlME&type=pullrequests).

| Project | What I changed |
| --- | --- |
| **[Ant Design](https://github.com/ant-design/ant-design)**<br>React UI library | [`Space` keeps its children mounted](https://github.com/ant-design/ant-design/pull/60295) when a class name changes |
| **[nnU-Net](https://github.com/MIC-DKFZ/nnUNet)** and **[batchgenerators v2](https://github.com/MIC-DKFZ/batchgeneratorsv2)**<br>Biomedical image segmentation, German Cancer Research Center | [Split predictions](https://github.com/MIC-DKFZ/nnUNet/pull/3108) in sequential mode, [complete model exports](https://github.com/MIC-DKFZ/nnUNet/pull/3109), [a clear error](https://github.com/MIC-DKFZ/nnUNet/pull/3118) for ensembles without input, [brightness shifts](https://github.com/MIC-DKFZ/batchgeneratorsv2/pull/33) drawn from the documented distribution |
| **[Patroni](https://github.com/patroni/patroni)**<br>High availability for PostgreSQL | [etcd credentials](https://github.com/patroni/patroni/pull/3866) kept with a URL or proxy, [memory settings](https://github.com/patroni/patroni/pull/3867) rounded like PostgreSQL, [ZooKeeper SSL](https://github.com/patroni/patroni/pull/3883) off when it is set to `false` |
| **[odxtools](https://github.com/mercedes-benz/odxtools)**<br>Vehicle diagnostics data, Mercedes-Benz | Fixes for [writing tables](https://github.com/mercedes-benz/odxtools/pull/560), [variant matching](https://github.com/mercedes-benz/odxtools/pull/565), [environment data](https://github.com/mercedes-benz/odxtools/pull/579), [time zones west of UTC](https://github.com/mercedes-benz/odxtools/pull/586), [fractional coefficients](https://github.com/mercedes-benz/odxtools/pull/590) and [type checks](https://github.com/mercedes-benz/odxtools/pull/563) |
| **[torchquad](https://github.com/esa/torchquad)**<br>Numerical integration on the GPU, European Space Agency | [A guide to running the tests](https://github.com/esa/torchquad/pull/289) |

## Under the hood of SCORESIST

- **App:** Flutter, Riverpod and GoRouter.
- **Website:** SvelteKit on Cloudflare Workers; finished matches are served from Cloudflare's cache.
- **Live layer:** scores, goal banners and match chat reach every open screen through Cloudflare Workers and Durable Objects. Tested with 100,000 simultaneous live connections.
- **API:** NestJS and TypeScript on PostgreSQL with Prisma, split into API copies, a background worker and a dedicated notification sender.
- **Data:** commercial sports data feeds and official YouTube channels, synced by background jobs that share a fixed request budget.
- **Accounts and alerts:** Supabase Auth with Google sign-in, row-level security on every table, Firebase Cloud Messaging for phone notifications.
- **Delivery:** GitHub Actions checks every change; the website ships to Cloudflare and the API to Railway.

Since August 2026: **1,200+ merged pull requests** and **7,400+ automated tests**.

## How I work

- **Product:** I decide what gets built and in what order, and define how every feature should behave.
- **Design:** I direct every screen, from layout and colour to match-day details, and approve the renders before release.
- **Testing:** I test each change on real matches and real phones, from live scores to push alerts.
- **Operations:** I run releases and the production side: hosting, database, sign-in, app-store accounts and costs.
- **Data quality:** I track data across leagues and decide how the app handles gaps and provider errors.

<sub>The SCORESIST source code is private. Club names, logos, photos and match data belong to their respective owners and data providers. Google Play and the Google Play logo are trademarks of Google LLC.</sub>
