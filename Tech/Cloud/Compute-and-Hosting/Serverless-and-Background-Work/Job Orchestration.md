---
type: atomic
tags: [coding/architecture, coding/distributed-systems, devops]
date: 2026-11-26
---

# Job Orchestration

## Idea
A job orchestration service does not do the work; it organises it. It keeps the list of jobs, runs them on schedule, retries the ones that fail, and calls your code to do each step.

## Definition
A job orchestrator (also called a durable workflow or background job service) sits between "something should happen" and the code that makes it happen. It:

- keeps a **queue** of jobs waiting to run,
- **schedules** them ("every night at 9pm", "in three days"),
- **retries** a job that fails halfway, with backoff,
- runs **multi-step jobs step by step**, saving each result so a failure at step 4 does not redo steps 1 to 3,
- shows a **dashboard** of what ran, what failed and why.

It then calls your code, wherever it lives (a function on a frontend host, a worker on Railway, or your own VPS), to do the actual work. In the kitchen picture from [[Background Workers]], the orchestrator is the order-ticket system and your code is still the cook. The line is blurring: some services only call code you host, while others can also run your code on their own servers with no time limit, so they act as orchestrator and worker at once. A hand-made version is [[Cron]] for scheduling plus a worker process, which gets you the schedule but not the retries, step memory or dashboard. That is fine for internal tools and starts to hurt when a failed job is something a customer would notice.

## Providers
- **Inngest** — event-driven steps that call endpoints you host.
- **Trigger.dev** — open source; can run your tasks on its own compute without time limits, or self-hosted.
- **Temporal** — open-source durable workflows, used by large companies for long, critical processes.
- **Cloud services** — AWS Step Functions, Azure Durable Functions, Google Cloud Workflows.
- **Inside a database or BaaS** — Supabase cron and queues (pg_cron, pgmq), Postgres-backed libraries such as Graphile Worker and pg-boss, BullMQ on Redis.

## Source
Workflow engines go back to enterprise systems; Uber's Cadence (2017) and its fork Temporal (2019) defined the modern "durable execution" model, and Inngest and Trigger.dev brought it to small teams. Captured 2026-11-26 from a conversation with Claude about the difference between workers and job services.

---

## Compass

**Roots** — *where this comes from*
It grows out of the [[Message Broker]] and [[Cron]]: a queue that also remembers progress and a scheduler that also notices failure.

**Paths** — *where this leads*
Because it retries, every step must be safe to run twice, which makes [[Idempotency]] a requirement, and the [[Outbox Pattern]] is a common way to hand a job over reliably from the database.

**Neighbors** — *what lives nearby*
[[Background Workers]] are the muscle it directs, and [[Edge Functions]] are often what kicks a job off before handing the slow part to it.

**Clash** — *what pushes against this*
It is one more service to pay for and depend on, and for a handful of nightly internal jobs a [[Cron]] line and a check against [[Silent Failure]] are usually enough.
