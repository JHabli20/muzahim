# Muzahim

A free mobile app and website for one TikTok LIVE creator agency, in Arabic and English. I designed, built and ship it at Devign LLC.

**At a glance**

- **What it is:** public tools for any adult creator (rewards calculator, LIVE guides, events, apply to join), and a member area with figures, levels and reports for accepted creators.
- **Who uses it:** creators, and the agency's team and agents through a web console and role-based screens.
- **Stack:** React Native with Expo, TypeScript, Laravel 12, MariaDB, Redis, Docker, and a React web console.
- **Languages:** Arabic (default, full right-to-left layout) and English, with light and dark mode.
- **Links:** [Website](https://muzahimagency.com/) | [App Store](https://apps.apple.com/app/id6806715594) | [Google Play](https://play.google.com/store/apps/details?id=com.devignlb.muzahim)

![Short demo of the app](hero/hero.gif)

<p>
<img src="screens/01-welcome-free-tools.png" width="23%" alt="screen 1">
<img src="screens/02-rewards-calculator.png" width="23%" alt="screen 2">
<img src="screens/04-my-application.png" width="23%" alt="screen 3">
<img src="screens/06-reports-dark.png" width="23%" alt="screen 4">
</p>

Screenshots are from the public store listing, built on a demo account. All data shown is demo data.

## What I built

- Rewards and diamonds calculator: from a month's diamonds, valid days and LIVE hours to the level reached, the diamond tier and an estimated reward in Egyptian pounds. It is information only.
- LIVE guides and tips in Arabic and English.
- Public events, announcements and competitions.
- Apply to join, with a status tracker for the application.
- Member area: monthly figures, levels and targets, weekly and monthly performance reports, messages with the team, boost requests and events.
- Sign-in with Apple or email, a support page, privacy and terms pages, and account deletion inside the app.
- The app is free, shows no ads, has no subscriptions or in-app purchases, and moves no money.

## Key technical decisions

- **Arabic first.** Arabic is the default language and the layout is fully right-to-left. English is the second language, not the base.
- **Per-agency reward rules.** The calculator uses the agency's own configured rules and display rate, so the estimate matches how that agency works. It is labelled as an estimate.
- **A real tenant and a separate demo tenant.** Store review and screenshots use a demo tenant with synthetic data, so no real member data is ever shown.
- **Public tools and member data apart.** Anyone adult can use the calculator and guides. Figures, reports and messages appear only after the team accepts a creator.
- **Role-based access.** Creators, agents and staff use the same app and a web console according to their roles.
- **One client, one build.** This is a custom build for a single agency, not a multi-agency product.

## How I ship safely

- **Store releases.** iOS goes through TestFlight before the App Store. Android goes out through Google Play. A change is not done until both platforms are checked.
- **Over-the-air updates by lane.** The iOS and Android store builds run on different runtime versions, so each update is published separately per platform and per lane, then checked against the update server to see what a phone really receives. Every update has the previous one ready as the rollback.
- **Backend releases with a safe-install step.** Before each release the databases are backed up. The release then installs through a step that makes one attempt and, if it fails, restores the previous version straight away. After every deploy a health check confirms the site is up.
- **Rollback rules.** Automatic rollback happens only when the previous release is compatible with the current database state. If it is not, the release stops and reports instead of guessing.
- **Release checks.** Backend, console, mobile and deployment-contract checks run by hand before each release, against a real MariaDB test database.

## AI features

- **AI-assisted weekly and monthly performance reports** for members, switched on only if the member opts in.

The AI model provider varies by app.

## Links

| | |
|---|---|
| Website | https://muzahimagency.com/ |
| App Store | https://apps.apple.com/app/id6806715594 (current iOS version 1.1.0) |
| Google Play | https://play.google.com/store/apps/details?id=com.devignlb.muzahim |

## What I'd do next

- Add Android screenshots. The images here come from the iPhone store listing.
- Refresh the screenshots, which date from the first store release, while the app has had updates since.
- Add more automated tests around the reward wording and the mobile screens.

Not affiliated with TikTok or ByteDance.

## Contact

[Jad Habli on LinkedIn](https://www.linkedin.com/in/jad-habli/)

Case study only, source code is private.
