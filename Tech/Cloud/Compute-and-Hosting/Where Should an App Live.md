---
type: atomic
tags: [framework, coding/cloud, coding/architecture, devops, business/startup]
date: 2026-11-26
---

# Where Should an App Live

## Idea
No hosting choice is good or bad on its own. Each one trades money, control and your own hours, and the right home for an app comes from a few questions about who uses it and what it does.

## Definition
Choosing where an app runs means choosing who looks after each layer: the frontend files, the running backend, the database, logins, and background jobs. You can rent one [[Virtual Machines|VPS]] and run all of it yourself, or hand each layer to a managed service. A self-run box is cheap, flexible and handles heavy work, but every patch, backup and outage is yours. Managed services cost more per unit of compute and box you in, but they take the upkeep away. The biggest line is **strangers**. While an app is used only by you, your team or your family, a shared password and a single server are fine. Once strangers sign up, you need real accounts, password resets, emails, payments, uptime someone depends on, and care for other people's data. That is where managed auth, databases and hosting start to earn their price.

### Seven questions to ask about any app
1. **Who uses it?** Us and people we know, or strangers?
2. **What happens if it is down for a day?** A shrug, or lost money and trust?
3. **Whose data does it hold?** Ours, or strangers' personal or payment details?
4. **Does it do heavy or long-running work?** AI agent sessions, video processing, indexing files, big scheduled jobs.
5. **Who maintains it, and how many hours a week does that cost?**
6. **What does it cost at 10 users, and at 10,000?**
7. **How hard is it to move later?** Plain [[PostgreSQL]] and [[Docker]] images move easily; proprietary databases and logic hidden in a vendor's rules do not.

### The usual home for each kind of app

| Kind of app | Usual home | Common providers |
|---|---|---|
| Tools for yourself, your team or family | One VPS running containers behind a [[Reverse Proxy]] | Hetzner, DigitalOcean, Hostinger, Linode (Akamai), Vultr, AWS Lightsail |
| Content and static sites | [[Frontend Hosting]] | GitHub Pages, Cloudflare Pages, Netlify, Vercel |
| Simple apps for strangers (accounts, save and show data) | Frontend host plus a [[Backend-as-a-Service]] | Vercel or Netlify, with Supabase, Firebase, Appwrite, Convex or PocketBase |
| Apps with business rules or billing | Frontend host, your own backend on [[Managed Web Hosting (PaaS)]], a managed database | Railway, Render, Fly.io, Azure App Service, Google Cloud Run; database on Supabase, Neon or AWS RDS |
| Heavy or long-running work (AI agents, pipelines) | Your own backend or workers, plus a job queue | VPS or PaaS for workers; Inngest, Trigger.dev or a queue for jobs; [[Serverless Functions]] for short jobs |
| Desktop and mobile apps | Nothing to host for the app; a small backend only for accounts, licences and updates | App Store / Play Store; GitHub Releases for installers; payment providers that handle licence keys |
| Large scale, many teams | Many services on a big cloud | AWS, Azure, Google Cloud with [[Kubernetes]] |

### The pieces, if you assemble rather than bundle

| Piece | Self-run | Managed providers |
|---|---|---|
| Database | Postgres or SQLite in a container | Supabase, Neon, AWS RDS, Azure Database for PostgreSQL, PlanetScale |
| Logins ([[Authentication]]) | Auth library in your app | Supabase Auth, Firebase Auth, Clerk, Auth0, WorkOS, Microsoft Entra |
| File storage ([[Object Storage]]) | Disk on the VPS | AWS S3, Cloudflare R2, Supabase Storage |
| Background jobs | cron, systemd services | Inngest, Trigger.dev, Supabase cron and queues |
| Email | Your own mail server (rarely worth it) | Resend, Postmark, AWS SES |
| Payments | Not something to self-run | Stripe; merchants of record that also handle tax, such as Paddle, Lemon Squeezy and Polar |

## Source
Worked out on 2026-11-26 while mapping our own apps against the hosting options, in a conversation with Claude. The "one server does it all" style is well known among solo founders, for example Pieter Levels running several businesses from a single server with SQLite. Provider lists checked 2026-11-26; Heroku, the original PaaS, moved to maintenance-only ("sustaining engineering") in February 2026, so it is left out.

---

## Compass

**Roots** — *where this comes from*
It is a build-versus-buy call applied to infrastructure: every layer is either a [[Virtual Machines|machine]] you look after or a service like [[Managed Web Hosting (PaaS)]] that looks after itself for a fee.

**Paths** — *where this leads*
Answering the questions honestly tells you when to move a layer off your own box, and keeping the backend [[Stateless Services|stateless]] with durable state in one database makes that move cheap when the day comes.

**Neighbors** — *what lives nearby*
[[Blast Radius]] is the same thinking from the failure side: one box running everything means one outage takes everything down, and [[RTO and RPO]] are how you decide how much of that you can live with.

**Clash** — *what pushes against this*
It is easy to over-engineer early; [[First Make It Work, Then Make It Better]] argues for the cheap single server until the questions say otherwise, while [[Cold Start]] and vendor limits are the hidden costs that make "just use managed" less free than it looks.
