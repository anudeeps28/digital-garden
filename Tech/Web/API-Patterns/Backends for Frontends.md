---
type: atomic
tags: [coding/architecture, web, api]
date: 2026-12-14
aliases: ["BFF", "Backend for Frontend"]
---

# Backends for Frontends

## Idea
Instead of one general-purpose API serving every client, give each type of client (web, iOS, Android) its own small backend. Each one reshapes the shared core services into exactly what that client's screens need.

## Definition
A **Backend for Frontend (BFF)** is a thin server layer that belongs to one client experience. The core services stay generic and headless, and the BFF sits in front of them. For each screen, it calls the core services it needs, combines the results, and returns one response in the shape that client wants. It does this for one client only. A mobile BFF might return a small payload in one call to save battery and bandwidth, while the web BFF returns richer data for a bigger page. The usual rule is that **the team that builds the client owns its BFF**, so a frontend team can change its API without waiting on a backend team or breaking another client. The BFF should stay thin: it combines and translates data, and the business rules stay in the core services. Once a BFF starts deciding prices or permissions, the same rule ends up copied, slightly differently, into every BFF.

## Source
The pattern came out of SoundCloud around 2013, when the company stopped running its own apps on the public API it also offered to third parties. Phil Calçado, who worked there, coined the name and described it in "The Back-end for Front-end Pattern (BFF)" (2015). Sam Newman popularized it the same year in his pattern write-up "Backends For Frontends", building on interviews ThoughtWorks did with SoundCloud engineers.

---

## Compass

**Roots** — *where this comes from*
It grows out of [[Headless Backend + Thin Client]]: once one backend serves many clients, a single generic API starts to fit none of them well. It is [[Read Payloads Are Not Write Payloads]] taken one step further, so each API is shaped by who reads it as well as by whether it reads or writes.

**Paths** — *where this leads*
Each BFF fans out to several core services, so it needs [[Graceful Degradation]] when one of them is slow and [[In-Memory Caching]] to avoid repeating the same calls. Team ownership is the real point: it lines up the API boundary with the team boundary, as [[Conway's Law]] predicts it will anyway.

**Neighbors** — *what lives nearby*
An [[API Gateway]] also sits in front of the services, but it is one shared entry point for routing and auth, while a BFF is one per client and owned by that client's team. [[GraphQL]] solves the same "every client wants a different shape" problem from the other side: one flexible API where each client asks for exactly the fields it needs.

**Clash** — *what pushes against this*
Every new client type means another service to deploy and run, and logic tends to leak into BFFs until the [[Single Source of Truth]] for a rule is spread across several of them. With only one client, or clients that need nearly the same data, a BFF is just an extra network hop.
