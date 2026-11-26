---
aliases: ["tech/cloud/backend-as-a-service", "tech/cloud/compute-and-hosting/backend-as-a-service"]
type: atomic
tags: [devops, coding/database, coding/architecture, web]
date: 2026-10-04
---

# Backend-as-a-Service

## Idea
A Backend-as-a-Service hands you a hosted database, sign-in, file storage and auto-generated APIs, so a small app can ship without writing a backend at all.

## Definition
A BaaS bundles the parts nearly every app rebuilds: a managed database, **auth** (email, magic links, OAuth providers), object storage, and APIs generated from the schema, often with realtime subscriptions on top. The client talks to it directly using a public key, and access is controlled by database rules such as [[Row-Level Security]] rather than by hand-written endpoints. For a tool with three users this is a huge win: zero auth code, zero API boilerplate, and a free tier. The trade-offs show up later. Free tiers often **pause projects after about a week of inactivity**, so a hobby app can be asleep when you finally open it. Business logic leaks into database policies, functions and triggers that are harder to test and version than ordinary code. And a privileged server key that bypasses the rules must be guarded carefully. A sound shape is to keep any server you do run **stateless**, with all durable state in the BaaS, so the server can be thrown away and rebuilt at will.

### Why teams pass on it, or use it for only part of an app
Supabase is the example throughout, but the same points apply to most BaaS products.

- **It cannot do heavy or long-running work.** Its [[Edge Functions]] are for short jobs. AI agent sessions, video rendering or always-on bots need [[Background Workers]] somewhere else, so the honest setup is often "BaaS for data and logins, plus a server for the heavy part".
- **The security model doesn't forgive mistakes.** With your own server, the database is hidden and your code checks every request. With a BaaS used straight from the browser, the database is reachable from the internet and the per-table rules are the only guard. It is not more security work than running your own server, but a mistake costs more. In 2025 a number of apps made with AI app builders on Supabase leaked user data because tables had no rules. You can also skip this model and let only your own server talk to the BaaS, which makes it behave like any managed database.
- **Business logic only lands in awkward places if you choose "no backend at all".** Most teams keep pricing rules, limits and "can this user do X" in ordinary server-side code (a Next.js server, a small API) and use the BaaS only as database and login.
- **Cost grows differently.** A VPS is a flat price until the machine is full, then a step up, and it is much cheaper per unit of computing. A BaaS starts at a monthly plan (Supabase Pro is about $25) and then charges for compute, storage, bandwidth and monthly active users. Large files and video are where bandwidth bills grow. The VPS is cheaper in money and dearer in your time.
- **Lock-in is partial.** The Postgres data moves easily; auth, storage, realtime, edge functions and rules written against the provider's user IDs need rework.
- **Their outage is your outage.** When the provider or its region is down, so is your app, and all you can do is wait.
- **Compliance and sensitive data.** Health and other regulated data need region choice and signed agreements (HIPAA-style), which come only on higher tiers; some companies must keep data on infrastructure they control.
- **Some apps barely need it.** Internal tools already running on a server gain little by moving, and a desktop app may only need licence keys, which a payment provider can handle.

## Providers
*Checked 2026-11-26.*

| Provider | Database underneath | Open source / self-host | Best known for |
|---|---|---|---|
| **Supabase** | [[PostgreSQL]] | Yes | The default pick: Postgres with RLS, auth, storage, auto REST APIs, realtime, edge functions, vector search |
| **Firebase** (Google) | Document store (Firestore); Postgres via Data Connect | No | Mobile-first apps with document-shaped data |
| **Appwrite** | MariaDB | Yes | Open-source all-in-one; not a drop-in for SQL-heavy apps |
| **PocketBase** | SQLite, one Go binary | Yes | Self-hosting on a tiny budget; one file on one server |
| **Convex** | Its own reactive store | Yes | TypeScript-first, realtime by default; backend written as TypeScript functions |
| **Nhost** | PostgreSQL with GraphQL (Hasura) | Yes | Supabase-like stack with GraphQL instead of REST |
| **AWS Amplify** | DynamoDB and other AWS services | No | Teams already on AWS |
| **Parse Server** | MongoDB or Postgres | Yes | The original 2011 BaaS, revived as open source |

If you would rather assemble the pieces than take a bundle, the database, auth, storage and jobs each have their own providers; see [[Where Should an App Live]].

## Source
The "mobile backend as a service" category emerged around 2011 with Parse, Kinvey and StackMob; Firebase launched in 2011 as a realtime database and was acquired by Google in 2014; Supabase launched in 2020 as an open-source alternative. Who first coined the term could not be verified.

---

## Compass

**Roots** — *where this comes from*
It packages a [[Relational Database]] or document store together with [[Authentication]] and [[Object Storage]], the three things almost every app needs before its first real feature.

**Paths** — *where this leads*
Using it safely means [[Row-Level Security]] on every table and treating the [[Service Role Key]] as a secret, while signup hooks are usually built with [[Database Triggers]].

**Neighbors** — *what lives nearby*
[[Database Auto-Pause]] is the idle behaviour free tiers apply, and [[Stateless Services]] is the matching design for any server you keep beside it.

**Clash** — *what pushes against this*
Vendor lock-in and logic hidden in policies push against it as the app grows, and a public-key client model is unforgiving: one table without a policy is a data leak, which is why [[Fail Closed]] defaults matter.
