<a href="https://zubairportfolio-nine.vercel.app">
  <img src="assets/banner.svg" width="100%" alt="Zubair Javed, full stack developer from Lahore, Pakistan. Web and mobile apps, APIs and cloud. Open to new projects.">
</a>

<p>
  <a href="https://zubairportfolio-nine.vercel.app"><b>Portfolio</b></a> &emsp;
  <a href="https://www.linkedin.com/in/muhammadzubairjaved/"><b>LinkedIn</b></a> &emsp;
  <a href="mailto:zubairjaved254@gmail.com"><b>Email</b></a>
</p>

I am Zubair Javed, a full stack developer from Lahore, Pakistan. I have been writing code since 2020 and building for clients since 2021. My clients are businesses in the United States, the United Kingdom and the Middle East, and the work ranges from mobile apps in the App Store to booking platforms, internal tools and company websites.

Most of my day is spent in React and React Native on the front end and in Node.js or Python with FastAPI on the back end. The data usually lives in MongoDB, PostgreSQL or SQL Server. I deploy to AWS, Azure, Vercel or a Linux server that sits behind Cloudflare and Nginx. My working hours overlap with both the UK and the US East Coast.

## How I work

I read the existing code before I change any of it, and I leave it cleaner than I found it. Nothing is called done until I have tested it in a real browser on a phone screen and a desktop screen. Secrets never go into a repository, and code from outside is checked before it runs on my machine. When a project ends, the client owns the code, the domain and the hosting, and the repository has notes so the next developer can start on the first day.

## Incident report

In December 2026 I found a supply chain attack inside two of my own repositories. Nobody warned me about it. The only clue was a few failed preview builds on branches I never deploy.

<img src="assets/incident.svg" width="100%" alt="Incident log from 19 December 2026. Clue: preview builds failed on branches I never deploy. Found: every branch had a rewritten commit with the real author and date, a loader hidden after hundreds of spaces in the build config, and node init added in front of the dev, build and start scripts. Contain: write access removed, no deploy keys or webhooks found. Clean: six branches fixed through the GitHub API with nothing cloned, and 39 infected preview deployments deleted. Verify: every branch scanned again and my own laptop checked. All clear.">

The attack came from a collaborator's infected laptop. It quietly rewrote the latest commit on every branch, kept the original author and date, and hid a loader after hundreds of spaces in a config file. I removed the access, cleaned every branch through the GitHub API without cloning the code, deleted 39 poisoned deployments and checked my own machine. Everything was clean the same day.

**[Read the full report](notes/supply-chain-incident.md)**, with the signs to look for in your own projects.

## Apps and platforms

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://apps.apple.com/us/app/meditour-global/id6738271103"><img src="assets/work/meditour.jpg" alt="MediTour Global on desktop and phone"></a>
      <h3>MediTour Global</h3>
      <p>A medical tourism app. Patients choose a doctor abroad, then plan the trip and the recovery stay in one place.</p>
      <p><sub>React Native, React, Node.js, MongoDB and Firebase</sub></p>
      <p><a href="https://apps.apple.com/us/app/meditour-global/id6738271103">App Store</a> &emsp; <a href="https://play.google.com/store/apps/details?id=com.meditourapp&hl=en_US">Google Play</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://gilgitgo.pk/"><img src="assets/work/gilgitgo.jpg" alt="GilgitGo.pk on desktop and phone"></a>
      <h3>GilgitGo.pk</h3>
      <p>Bus and car seat booking across Gilgit-Baltistan with live seat availability. Riders pay through JazzCash, EasyPaisa or a bank transfer.</p>
      <p><sub>React, Node.js, Express and MongoDB</sub></p>
      <p><a href="https://gilgitgo.pk/">Website</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://viralagencymethod.com/"><img src="assets/work/viralagency.jpg" alt="Viral Agency Method course platform on desktop and phone"></a>
      <h3>Viral Agency Method</h3>
      <p>A paid course platform for a social media agency. Members sign up, pay through Stripe and unlock the training modules.</p>
      <p><sub>React, Node.js, MongoDB and Stripe</sub></p>
      <p><a href="https://viralagencymethod.com/">Website</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://visiblesolution.llc/"><img src="assets/work/visiblesolution.jpg" alt="Visible Solution website on desktop and phone"></a>
      <h3>Visible Solution</h3>
      <p>The website of a US marketing agency, built on a WordPress theme I wrote from scratch, with a free audit form and a client showcase.</p>
      <p><sub>WordPress, PHP, JavaScript and Hostinger</sub></p>
      <p><a href="https://visiblesolution.llc/">Website</a></p>
    </td>
  </tr>
</table>

## Websites for small businesses

I also build websites for local businesses in the US. Most of them run on WordPress, and all of them are built for local search and for people who find the business on their phone.

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://gcgranitetampa.com/"><img src="assets/sites/gcgranite.jpg" alt="GC Granite Tampa website"></a><br><b>GC Granite Tampa</b><br><sub>Countertops in Tampa, Florida</sub></td>
    <td width="33%" valign="top"><a href="https://ctorreypaintingservices.com/"><img src="assets/sites/ctorrey.jpg" alt="C. Torrey Painting Services website"></a><br><b>C. Torrey Painting</b><br><sub>Painters in New London County, Connecticut</sub></td>
    <td width="33%" valign="top"><a href="https://glitzvibejewells.com/"><img src="assets/sites/glitzvibe.jpg" alt="Glitz Vibe Jewells website"></a><br><b>Glitz Vibe Jewells</b><br><sub>Jewellery store with WhatsApp ordering</sub></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><a href="https://annieafricanhairbraid.com/"><img src="assets/sites/annie.jpg" alt="Annie African Hair Braid website"></a><br><b>Annie African Hair Braid</b><br><sub>Hair braiding in Hayward, California</sub></td>
    <td width="33%" valign="top"><a href="https://eccocrownbraidingstudio.com/"><img src="assets/sites/eccocrown.jpg" alt="Ecco Crown Braiding Studio website"></a><br><b>Ecco Crown Braiding Studio</b><br><sub>Hair braiding in Glen Burnie, Maryland</sub></td>
    <td width="33%" valign="top"><a href="https://samirahairbraiding.com/"><img src="assets/sites/samira.jpg" alt="Samira Hair Braiding website"></a><br><b>Samira Hair Braiding</b><br><sub>Hair braiding in Alameda, California</sub></td>
  </tr>
</table>

There are more on my [portfolio](https://zubairportfolio-nine.vercel.app).

## What I can build for you

| If you need | What I would build |
|---|---|
| A booking platform or a marketplace | A React or Next.js app on a Node.js API, with payments, an admin panel and live availability. |
| An app for iPhone and Android | One React Native codebase with Expo, published to both stores. |
| A website your team can edit | A custom WordPress theme or a fast static site, set up for local search. |
| An internal tool or an automation | React with FastAPI or Node.js, logins with roles, reports, and jobs that read documents and emails with Claude or Gemini. |
| Help with hosting or security | Cloudflare, Nginx and SSL set up properly, a move to new hosting, or a cleanup after a hack. |

## How I set up production

<img src="assets/infra.svg" width="100%" alt="How I set up production. Each request goes from the visitor through Cloudflare (WAF, TLS, CDN, DNS) and an Nginx reverse proxy with rate limits to the app on Node.js or FastAPI, then to MongoDB, Postgres, SQL Server or MySQL. Each release goes from git push and review through CI (tests, lint, build) and security checks (SAST, dependencies, secrets, malware) to AWS, Azure, Vercel or Hostinger, with logs, alerts and a rollback path after it.">

## Tools I use

On the front end I use React, React Native with Expo, Next.js, TypeScript and Tailwind CSS. On the back end I use Node.js with Express, Python with FastAPI, and PHP. For data I use MongoDB, PostgreSQL, SQL Server, MySQL, Firebase and Supabase. I host on AWS, Azure, Vercel and Hostinger, with Docker, Nginx and Cloudflare in front. I also write custom WordPress themes, take payments with Stripe, and use the Claude and Gemini APIs to read documents and emails inside business tools.

If you have something you want built, email or LinkedIn is the quickest way to reach me.
