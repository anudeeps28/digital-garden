---
type: atomic
tags: [coding/architecture, devops, coding/distributed-systems]
date: 2026-11-26
---

# Background Workers

## Idea
A background worker is your own code running on its own, away from web requests, to do the slow or heavy jobs. The code is the same wherever it runs; the place you run it only decides who looks after the machine.

## Definition
A worker is a long-lived process that picks up a task and does it: runs an AI agent session, renders a video, ingests a batch of files, sends a nightly digest. It is kept apart from the web app so a user's page never waits on it. The same worker code can live in different places:

- **On your own [[Virtual Machines|VPS]]**, as a systemd service, a [[Docker]] container or a [[Cron]] job. You look after the machine: updates, restarts after crashes, logs, disk space. Cheapest per unit of computing.
- **On an app platform** ([[Managed Web Hosting (PaaS)]]) such as Railway, Render or Fly.io. You push the same code and they keep it running, restart it, collect logs and patch the machine. Costs more for the same power, takes less of your time.
- **On [[Serverless Containers]]** such as Google Cloud Run jobs, for batches that should cost nothing between runs.

A kitchen picture helps: the worker is the cook, a VPS is your own kitchen that you clean and repair, and an app platform is a rented kitchen with cleaning staff. What none of these gives you on its own is the ticket system that tracks orders, times them and sends a failed dish back; that is [[Job Orchestration]].

## Providers
- **Your own server** — any VPS (Hetzner, DigitalOcean, Hostinger) running systemd, Docker or cron.
- **App platforms** — Railway, Render (background workers and cron jobs), Fly.io, Heroku worker dynos (Heroku is maintenance-only since February 2026).
- **Big clouds** — Azure Container Apps jobs, Google Cloud Run jobs, AWS ECS on Fargate.

## Source
The worker pattern goes back to batch jobs on mainframes; Heroku's "web dyno plus worker dyno" split (around 2009) made it the default shape for web apps. Captured 2026-11-26 from a conversation with Claude comparing a VPS worker, a Railway worker and job services.

---

## Compass

**Roots** — *where this comes from*
It exists because [[Edge Functions]] and [[Serverless Functions]] have time and CPU limits, and because a web request should never wait on slow work.

**Paths** — *where this leads*
Workers usually pull tasks from a [[Message Broker]] or a database table, and once failures start to matter they are wrapped in [[Job Orchestration]] for retries and schedules.

**Neighbors** — *what lives nearby*
[[Idempotency]] is what makes a worker safe to retry, and [[Backpressure]] is what stops a flood of tasks from overwhelming it.

**Clash** — *what pushes against this*
A worker that fails at night with nobody watching is a [[Silent Failure]], and a worker on the same box as everything else widens the [[Blast Radius]] of any crash.
