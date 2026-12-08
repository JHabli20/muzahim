<p align="center">
  <img src="assets/banner.svg" alt="Muzahim" width="100%">
</p>

<p align="center">
  <a href="https://muzahimagency.com/"><img src="https://img.shields.io/badge/Website-muzahimagency.com-1565C0?style=for-the-badge" alt="Website"></a>
  <a href="https://apps.apple.com/app/id6806715594"><img src="https://img.shields.io/badge/App_Store-v1.1.0-111827?style=for-the-badge&logo=apple&logoColor=white" alt="App Store"></a>
  <a href="https://play.google.com/store/apps/details?id=com.devignlb.muzahim"><img src="https://img.shields.io/badge/Google_Play-live-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

A free app and website for one TikTok LIVE creator agency in Cairo, in Arabic and English. Any adult creator can use the public tools. Creators the team accepts get a member area with their figures, levels and reports. I designed it, built it and ship it at Devign LLC.

> [!NOTE]
> The source is private because it is client work. This page covers what the product does and how I build and release it.

<table align="center">
  <tr>
    <td align="center"><b>iOS + Android</b><br>both live</td>
    <td align="center"><b>Arabic first</b><br>full right-to-left</td>
    <td align="center"><b>Light + dark</b><br>both themes</td>
    <td align="center"><b>Free</b><br>no ads, no purchases</td>
  </tr>
</table>

<p align="center">
  <img src="hero/hero.gif" width="260" alt="Short walkthrough of the app">
</p>

<p align="center">
  <img src="screens/01-welcome-free-tools.webp" width="23%" alt="Welcome screen with the free tools">
  <img src="screens/02-rewards-calculator.webp" width="23%" alt="Rewards calculator result">
  <img src="screens/04-my-application.webp" width="23%" alt="Application status tracker">
  <img src="screens/06-reports-dark.webp" width="23%" alt="Performance report in dark mode">
</p>

<p align="center"><sub>Screens from the public store listing, built on a demo account. All data is demo data.</sub></p>

## What it does

- A rewards and diamonds calculator. Enter a month's diamonds, valid days and LIVE hours and it shows the level reached, the diamond tier and an estimated reward in Egyptian pounds. It is information only.
- LIVE guides and tips in Arabic and English.
- Public events, announcements and competitions.
- Apply to join, with a tracker for the status of the application.
- A member area with monthly figures, levels and targets, weekly and monthly performance reports, messages with the team, boost requests and events.
- Sign-in with Apple or email, and a support page.
- No ads, no subscriptions, no in-app purchases, and no money moves through it.

## How it is built

```mermaid
flowchart LR
  subgraph app [Mobile app, React Native + Expo]
    P["Public tools<br/>calculator, guides, events, apply"]
    M["Member area<br/>figures, reports, messages"]
  end
  W["Web console<br/>team and agents"]
  P --> API
  M --> API
  W --> API
  API["Laravel 12 API<br/>role-based access"]
  API --> DB[("MariaDB<br/>real tenant + demo tenant")]
  API --> R[("Redis")]
  API --> AI["Opt-in AI reports"]

  classDef client fill:#DBEAFE,stroke:#3B82F6,color:#0B1220
  classDef core fill:#DCFCE7,stroke:#22C55E,color:#0B1220
  classDef data fill:#FEF3C7,stroke:#D97706,color:#0B1220
  classDef ai fill:#F3E8FF,stroke:#A855F7,color:#0B1220
  class P,M,W client
  class API core
  class DB,R data
  class AI ai
```

- **Arabic is the base language,** not a translation added later. The layout is fully right-to-left, and English is the second language.
- **The calculator follows the agency's own rules.** It uses the reward rules and display rate the agency configured, so the estimate matches how that agency works, and it is labelled as an estimate.
- **A real tenant and a separate demo tenant.** Store review and screenshots use the demo tenant with synthetic data, so no real member data is ever shown.
- **Public tools and member data are kept apart.** Anyone adult can use the calculator and guides. Figures, reports and messages appear only after the team accepts a creator.
- **Creators, agents and staff use the same app and a web console,** each according to their role.
- **One client, one build.** It is a custom build for a single agency, not a multi-agency product.

## How I ship it

- iOS goes through TestFlight before the App Store, Android goes out through Google Play, and a change is not done until both platforms are checked.
- The iOS and Android store builds run on different runtime versions, so each over-the-air update is published separately per platform and lane. I then check the update server to see what a phone really receives, and every update keeps the previous one ready as the way back.
- Before each backend release the databases are backed up. The release installs in one attempt, and if that fails the previous version is restored straight away. A health check confirms the site is up after every deploy.
- Automatic rollback only happens when the previous release works with the current database state. If it does not, the release stops and reports instead of guessing.
- Backend, console, mobile and deployment checks run before each release, against a real MariaDB test database.

## AI features

Weekly and monthly performance reports can be written with AI help for members who opt in. It is off until the member turns it on.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>
