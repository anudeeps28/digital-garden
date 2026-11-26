---
aliases: ["tech/cloud/compute-and-hosting/where-should-an-app-live"]
type: atomic
tags: [framework, coding/cloud, coding/architecture, devops, business/startup]
date: 2026-11-26
---

# Where Should an App Live

## Idea
No hosting choice is good or bad on its own. Each one trades money, control and your own hours, and the right home for an app comes from a few questions about who uses it and what it does.

## Definition
Choosing where an app runs means choosing who looks after each layer: the frontend files, the running backend, the database, logins, and background jobs. You can rent one [[Virtual Machines|VPS]] and run all of it yourself, or hand each layer to a managed service. A self-run box is cheap, flexible and handles heavy work, but every patch, backup and outage is yours. Managed services cost more per unit of compute and box you in, but they take the upkeep away. The biggest line is **strangers**. While an app is used only by you, your team or your family, a shared password and a single server are fine. Once strangers sign up, you need real accounts, password resets, emails, payments, uptime someone depends on, and care for other people's data. That is where managed auth, databases and hosting start to earn their price.

### Three jobs every app needs
The choice gets clearer once you see that a backend is really three separate jobs, and each can be owned by you or by a provider:

1. **Running code** — backend logic, AI sessions, workers, bots.
2. **Keeping data safe** — the database, backups, restores, upgrades.
3. **Knowing who someone is** — sign-up, login, password resets, Google sign-in, sessions, blocking password guessing.

A VPS gives you a machine for job 1, and you build or install jobs 2 and 3 yourself. A [[Backend-as-a-Service]] like Supabase mostly sells jobs 2 and 3, plus a small, light slice of job 1. So the question is never "VPS or Supabase" but **which of the three jobs you want to own**. What the BaaS really sells is not compute but the boring, dangerous-to-get-wrong parts of jobs 2 and 3.

| Setup | You run | Someone else runs |
|---|---|---|
| Everything on one VPS | All three jobs | Nothing |
| VPS plus a login library (Better Auth, Auth.js) | Code, database, login code | Nothing, but the risky login parts come ready-made |
| Self-hosted Supabase or PocketBase on a VPS | The machine | Nothing, but you get the BaaS features |
| BaaS plus a VPS or PaaS worker (common) | The heavy code | Data, logins |
| BaaS plus a frontend host only | Nothing | Everything (light apps only) |

"Focus on customers, not servers" points toward the lower rows; "we already run a cheap server well" points toward the upper rows. Neither is right in general; they put the upkeep in different places.

### The jobs around the core
The three jobs decide where an app lives. A complete product needs more jobs around them, most of which only show up once real users or money arrive.

| Job | What it does | Self-run | Managed examples |
|---|---|---|---|
| **Serving the frontend** | Sends the pages and app files to users | Static files behind a [[Reverse Proxy]] | [[Frontend Hosting]]: Vercel, Netlify, Cloudflare Pages, GitHub Pages |
| **Storing files** | Holds large files (video, images, uploads) and delivers them fast | Disk on the server | [[Object Storage]]: AWS S3, Cloudflare R2, Supabase Storage |
| **Shipping changes** | Deploys code, runs domains and DNS, keeps HTTPS certificates current | git pull, Traefik or Caddy with Let's Encrypt | [[CI-CD Pipeline\|CI/CD]]: GitHub Actions, platform auto-deploys on Railway or Vercel |
| **Watching it** | Logs, uptime checks and error alerts, so you hear about a break before a user does | Log files, health-check scripts | Sentry, Better Stack, Grafana, Datadog |
| **Protecting it** | Firewall, [[Rate Limiting]], blocking attack traffic | ufw, fail2ban | Cloudflare, a [[Web Application Firewall (WAF)]] |
| **Talking to users** | Emails, push notifications, SMS | Your own mail server (rarely worth it) | Resend, Postmark, AWS SES, Twilio |
| **Taking money** | Checkout, subscriptions, tax, invoices, licence keys | Never self-run | Stripe; Paddle, Lemon Squeezy and Polar also handle tax |
| **Understanding usage** | What people do, where they drop off, what they pay for | A database table and SQL | PostHog, Plausible, Google Analytics |

AI products add four jobs of their own:

| Job | What it does | Examples |
|---|---|---|
| **Calling models** | Sends prompts and gets answers | Anthropic API, OpenAI, or the user's own subscription |
| **Finding the right context** | Embeddings and vector search for [[RAG (Retrieval-Augmented Generation)\|RAG]] | pgvector (in Supabase), Pinecone, Qdrant |
| **Checking the AI's work** | Traces of each run, [[Evals]], cost tracking | Langfuse, LangSmith, Braintrust |
| **Running your own models** | GPU machines for open models or fine-tuning | Modal, Replicate, RunPod |

The surrounding jobs are almost always rented, even by teams that run their own servers: nobody sensible builds payments or email delivery. Watching and protecting are the ones most often self-run and most often left half done, which is how a [[Silent Failure]] goes unnoticed.

### Seven questions to ask about any app
1. **Who uses it?** Us and people we know, or strangers?
2. **What happens if it is down for a day?** A shrug, or lost money and trust?
3. **Whose data does it hold?** Ours, or strangers' personal or payment details?
4. **Does it do heavy or long-running work?** AI agent sessions, video processing, indexing files, big scheduled jobs. Those outgrow [[Edge Functions]] and need [[Background Workers]], often with [[Job Orchestration]] once failures matter.
5. **Who maintains it, and how many hours a week does that cost?**
6. **What does it cost at 10 users, and at 10,000?** A VPS grows in steps (flat until full, then a bigger box) and is cheap per unit; managed services grow smoothly with usage and cost more per unit, in exchange for your hours.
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
