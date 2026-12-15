---
type: atomic
tags: [coding/architecture, web, api]
date: 2026-12-14
---

# API Gateway

## Idea
An API gateway is the single front door that every client request passes through. It routes each request to the right backend service and handles the shared jobs (auth, rate limits, logging) once, so each service doesn't have to.

## Definition
Behind an **API gateway**, clients know one address instead of dozens of service addresses. When a request arrives, the gateway runs the **cross-cutting concerns** every request needs: it checks the auth token, applies [[Rate Limiting]], adds a request ID, logs the call and terminates TLS. Then it **routes** the request (`/orders/*` to the orders service, `/users/*` to the users service) and passes the response back. Some gateways also translate protocols, cache responses or combine several service calls into one. The services behind it can then assume every request is already authenticated and limited, and focus on their own logic. The gateway should hold **no business rules**: it decides *where* a request goes and *whether* it may enter, never *what* the answer is. Common products include AWS API Gateway, Kong, Azure API Management, Apigee and Nginx.

## Source
The pattern became widespread with microservices in the early 2010s. Netflix's Zuul, open-sourced in 2013, was an influential early example, sitting in front of the APIs that served Netflix's apps on many device types. Chris Richardson's microservices.io pattern catalog made "API Gateway" the standard name and covers the [[Backends for Frontends]] variant as one gateway per client type. The idea is older than the name: it's the Facade pattern from object-oriented design applied to a network of services, and enterprise service buses did similar routing in the 2000s.

---

## Compass

**Roots** — *where this comes from*
It is a [[Reverse Proxy]] given API-specific jobs: the same "one address in front of many servers", plus auth, limits and per-route rules. It runs request-by-request concerns as a pipeline, like [[Middleware]] does inside a single app, but at the edge of the whole system.

**Paths** — *where this leads*
Once one shared gateway can't fit every client's needs, teams add [[Backends for Frontends]] behind it, often stacked as client → gateway → BFF → services. A single shared door also needs [[Graceful Degradation]] and careful limits, so one slow service or noisy caller doesn't take everything down.

**Neighbors** — *what lives nearby*
It is the front edge of [[Headless Backend + Thin Client]]: every thin client goes through it to reach the headless backend. It lives right next to [[Rate Limiting]], which is usually enforced at the gateway rather than inside each service.

**Clash** — *what pushes against this*
Every request passes through it, so it is a single point of failure with a large [[Blast Radius]] and adds a network hop to every call. When teams start putting business logic in it, it turns into a shared bottleneck that every team has to change, which is the coupling microservices were meant to avoid.
