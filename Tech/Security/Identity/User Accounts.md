---
type: atomic
tags: [coding/security, saas, business/startup]
date: 2026-11-26
---

# User Accounts

## Idea
A user account is everything an app knows about who a customer is and what they are allowed to use, from the login itself to their plan, payments and settings.

## Definition
"Accounts" covers two layers. The **login layer** is [[Authentication]]: sign-up, email verification, password or Google sign-in, sessions, password resets and blocking repeated password guessing. Passwords are never stored as typed; they are stored as a slow, salted hash, so not even the app's owners can read them. The **account layer** is what the app hangs off that identity: name and email, which plan the person is on, whether they have paid, a licence key for a desktop app, settings and usage. Checking that account layer on each request ("is this person Pro?") is [[Authorization]]. The login layer is the boring, dangerous part to build by hand, which is why most small teams rent it from an auth provider or a [[Backend-as-a-Service]] and keep only the account layer in their own database. Payment providers often own a third slice: the subscription and licence state, which they report back to the app through webhooks.

## Providers
- **Bundled with a BaaS** — Supabase Auth, Firebase Authentication, Appwrite.
- **Dedicated auth services** — Clerk, Auth0 (Okta), WorkOS, Microsoft Entra External ID, Amazon Cognito.
- **Libraries you run yourself** — Better Auth, Auth.js (NextAuth), Lucia-style session code; Keycloak as a self-hosted server.
- **Licences and subscriptions** — Stripe, Paddle, Lemon Squeezy, Polar.

## Source
Captured 2026-11-26 from a conversation with Claude about what "accounts for paid products" means when choosing a backend. Password hashing guidance comes from the OWASP Password Storage Cheat Sheet.

---

## Compass

**Roots** — *where this comes from*
It is [[Authentication]] plus [[Authorization]] made concrete for a product: first prove who the person is, then look up what they bought.

**Paths** — *where this leads*
Where the login layer lives is one of the three jobs in [[Where Should an App Live]], and once accounts belong to strangers, every table holding their data needs rules like [[Row-Level Security]].

**Neighbors** — *what lives nearby*
An [[Identity Provider (IdP)]] is the enterprise version of the login layer, and [[OAuth 2.0 and OIDC]] are the standards behind "Sign in with Google".

**Clash** — *what pushes against this*
Every account is personal data you are now responsible for, and a login system built by hand without [[Rate Limiting]] or proper hashing is one of the most common ways small apps get breached.
