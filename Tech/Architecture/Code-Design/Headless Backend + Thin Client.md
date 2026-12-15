---
type: atomic
tags: [coding/architecture, web, framework]
date: 2026-12-14
aliases: ["Client-Server Split", "Headless Backend", "Thin Client"]
---

# Headless Backend + Thin Client

## Idea
Put all the data and rules in a backend that has no UI and talks only through an API. Each client (web, mobile, CLI, agent) then only displays the data and collects input, so you can add a new frontend without touching the logic.

## Definition
A **client–server split** draws one hard line through an app. The **headless backend** owns everything that must be true for every user: the database, the business rules, permissions and validation. It has no screens. Its only face is an API (REST, GraphQL, RPC). The **thin client** owns only presentation. It renders what the API returns, turns clicks into API calls, and holds no rule that the backend doesn't enforce again. Two things follow. First, any number of clients can share one backend: a web app, an iOS app, a command-line tool and an AI agent all call the same endpoints and get the same answers. Second, the client is never trusted. Anything it checks (a required field, a price) is a convenience for the user, and the backend checks it again, because anyone can call the API directly. "Thin" describes where the logic lives, not how much code there is: a rich [[Single-Page Application (SPA)]] is still a thin client if it holds no rules of its own.

## Source
The client–server model goes back to the 1970s–80s, when networked personal computers started talking to shared servers. Thin clients were popular in the 1990s, Larry Ellison's "network computer" being the best-known example. "Headless" spread in the 2010s through headless CMSs, which deliver content only through an API to whatever frontend wants it. Around the same time, the API-first movement and mobile apps made "one backend, many clients" the default for web products.

---

## Compass

**Roots** — *where this comes from*
It is [[Separation of Concerns]] drawn along a network boundary. The backend core with an API in front of it is [[Ports and Adapters]] at the scale of the whole system, where each client is just another adapter.

**Paths** — *where this leads*
Once the backend is headless, clients can be swapped freely, and the API needs a [[Shared Contract Package]] or published schema so they all agree on its shape. The backend checks every request with [[Runtime Schema Validation]] because it can't trust any client. When different clients need differently shaped data, teams add [[Backends for Frontends]], a thin API layer for each client.

**Neighbors** — *what lives nearby*
[[Server-Authoritative State]] is the same split applied to live, shared state: clients send intents and the server decides. [[Backend-as-a-Service]] sells a headless backend you don't run yourself, and [[Stateless Services]] are what make the backend easy to scale behind many clients.

**Clash** — *what pushes against this*
Every action costs a network round trip, so thin clients add [[Optimistic UI]] and caching, which slowly push logic back into the client. Server-rendered apps blur the line on purpose, and for a small single-client app, a hard split can add an API layer nobody needed.
