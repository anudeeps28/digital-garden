---
type: atomic
tags: [coding/cloud, devops, web, coding/architecture]
date: 2026-11-26
---

# Edge Functions

## Idea
An edge function is a small piece of code a platform runs for you, close to the user, for a few seconds when a request arrives. It is built for quick reactions, not for heavy or long work.

## Definition
An edge function is a [[Serverless Functions|serverless function]] that runs on a provider's network of servers spread around the world (the "edge") instead of in one data centre, so it starts fast and answers from somewhere near the user. You write a handler, the platform starts it when an HTTP request comes in, and shuts it down afterwards. The price of that speed is tight limits: little CPU time per request, limited memory, and a wall-clock cap of seconds to a few minutes. That splits work into two kinds:

- **Fits an edge function:** sending a welcome email, handling a payment provider's webhook, checking a token, calling an AI API once, rewriting a request.
- **Does not fit:** **long-running** work that takes minutes to hours or must stay on all the time (a 30-minute AI agent session, a chat bot listening all day), and **heavy** work that needs a lot of CPU or memory (rendering video, processing hundreds of documents). That belongs on [[Background Workers]].

## Providers
- **Supabase** — Supabase Edge Functions, written in TypeScript on the Deno runtime, the "small slice of running code" inside a [[Backend-as-a-Service]].
- **Cloudflare** — Workers, which run in lightweight isolates and nearly remove [[Cold Start|cold starts]].
- **Vercel and Netlify** — Edge Functions next to the [[Frontend Hosting|frontend]] they serve.
- **Others** — Deno Deploy, Fastly Compute, AWS Lambda@Edge and CloudFront Functions.

## Source
Cloudflare Workers (2017) and AWS Lambda@Edge (2017) brought code to CDN locations; Supabase added Edge Functions in 2022. Captured 2026-11-26 from a conversation with Claude about what "heavy or long-running" means when choosing a backend.

---

## Compass

**Roots** — *where this comes from*
It is [[Serverless Functions]] pushed out to the CDN, so it inherits their [[Stateless Services|stateless]] rules and their pay-per-run model.

**Paths** — *where this leads*
Once a job outgrows the time and CPU limits, it moves to [[Background Workers]], often coordinated by [[Job Orchestration]] so the function only has to start the job, not finish it.

**Neighbors** — *what lives nearby*
An [[Edge Gateway]] runs at the same network edge but routes and filters traffic rather than running your logic, and [[Rate Limiting]] is a typical small job an edge function does well.

**Clash** — *what pushes against this*
The limits are the whole trade: anything that needs to hold a connection open, keep state in memory or run for long fights the model, which is why [[Where Should an App Live]] treats heavy work as a separate job from storing data.
