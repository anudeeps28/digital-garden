---
aliases: ["tech/cloud/compute-and-hosting/frontend-hosting"]
type: atomic
tags: [web, devops, coding/cloud]
date: 2026-11-26
---

# Frontend Hosting

## Idea
The frontend is files and the backend is a running program, so they usually live on different kinds of host: one that copies files close to every user, and one that keeps a process alive.

## Definition
A web frontend is HTML, CSS, JavaScript and images. The user's browser does the running, so hosting it means putting those files on a **CDN** (servers spread around the world) so they load fast everywhere. That is cheap and simple, which is why frontend hosts are often free for small sites. A backend is a program that stays on, holds secrets such as API keys, talks to the database and does the computing; hosting it means keeping memory and CPU running, a different and costlier job. Frontend hosts add conveniences on top: deploy on every git push, a preview URL for each branch, HTTPS, and small [[Serverless Functions]] for light backend work. They cannot run long-lived servers or long jobs. Nothing forces the split: one VPS or one PaaS project can serve both halves, and plenty of apps do. People split them because the frontend host is free and fast, and because each half can then be updated on its own. Phone and desktop apps skip this layer entirely: their frontend is the app the user installs, which still calls the same backend over the internet.

## Providers
- **Vercel** — made by the company behind Next.js; edge network, preview deployments, serverless and edge functions.
- **Netlify** — the same model, popular for static sites and the Jamstack.
- **Cloudflare Pages** — static sites on Cloudflare's network, paired with Cloudflare Workers for backend code.
- **GitHub Pages** — free static hosting straight from a repository; no server-side code at all.
- **Big clouds** — AWS Amplify Hosting, Azure Static Web Apps, Firebase Hosting.

## Source
"Static hosting on a CDN" grew with the Jamstack idea, a term Netlify's Mathias Biilmann coined around 2015. Vercel (founded as ZEIT in 2015) and Netlify (2014) made git-push deploys and preview URLs the norm. Captured 2026-11-26 from a conversation with Claude on why frontend and backend hosting differ.

---

## Compass

**Roots** — *where this comes from*
It follows from the split between a browser-run [[Single-Page Application (SPA)]] and the server it calls; the files can sit anywhere once the logic lives in the browser.

**Paths** — *where this leads*
A frontend host plus a [[Backend-as-a-Service]] is the smallest complete stack for a simple app, and [[Where Should an App Live]] covers when that stops being enough.

**Neighbors** — *what lives nearby*
[[Managed Web Hosting (PaaS)]] is the backend counterpart, the place for code that has to stay running, and [[Object Storage]] behind a CDN is the same file-serving idea in raw form.

**Clash** — *what pushes against this*
Two hosts mean cross-origin calls between them, so [[CORS]] settings start to matter, and functions on a frontend host hit time limits and [[Cold Start|cold starts]] as soon as the backend work gets heavy.
