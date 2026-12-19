# Buyrun — Case Study

**A modular business platform for small businesses in Turkey: one shared backend that powers the
website, the owner's admin panel, a mobile app and our own operations console.**

> The source code is private (commercial product). This repository documents the architecture,
> the engineering decisions and what I built.

**Role:** co-founder & lead developer — architecture, backend, integrations, panels. Built with a
multi-agent AI workflow (see [agentic-web-pipeline](https://github.com/suleymank3291/agentic-web-pipeline)).
**Stack:** Next.js 16 · React 19 · TypeScript · Drizzle ORM · PostgreSQL (Neon) / PGlite locally ·
Capacitor (Android + iOS) · Vercel · S3/R2.

---

## The problem

Small businesses (beauty salons, vet clinics, dental clinics, local shops) need more than a
website: online booking with deposits, a shop, payments, e-invoicing, customer messaging and
marketplace orders. Today they glue 4–6 subscriptions together. Buyrun gives each business a
custom-designed site, and every "module" is a switch on one shared backend.

## Architecture

```mermaid
flowchart TB
    subgraph Sites["Business websites (one repo per business, from niche templates)"]
        S1[Beauty salon]:::s
        S2[Vet clinic]:::s
        S3[Dental clinic]:::s
    end
    APP[Owner mobile app<br/>Capacitor · Android/iOS]
    subgraph Core["Merkez — shared backend (Next.js + Drizzle + Postgres)"]
        direction LR
        K[Site keys &<br/>tenant isolation]
        B[Booking engine<br/>+ reminders]
        M[Shop: variants, stock,<br/>coupons, shipping, returns]
        P[Payments]
        F[E-invoice]
        N[Notifications]
        PZ[Marketplace sync]
        ADM[Owner admin panel]
        OPS[Operations console<br/>TOTP · provisioning]
    end
    Sites -- server-side proxy,<br/>key never reaches the browser --> Core
    APP --> ADM
    P --- PP[iyzico · PayTR · Shopier ·<br/>bank POS · transfer · COD]
    F --- FF[UBL-TR · Paraşüt · NES]
    N --- NN[WhatsApp · Netgsm SMS ·<br/>Telegram · e-mail]
    PZ --- MM[Hepsiburada · n11 · Amazon]
    OPS -- one click --> V[Vercel project + env +<br/>domain + DNS + GitHub repo]
    classDef s fill:#f4efe6,stroke:#999;
```

**Key design rules**

- **Single source of truth is the backend.** Sites keep only presentation (copy, colours); products,
  services, prices and availability come from Merkez. The cart lives in the browser but the total is
  recomputed server-side on every view.
- **Each sub-module is a provider switch.** WhatsApp vs. Netgsm, iyzico vs. PayTR, Paraşüt vs. NES,
  each marketplace — enabled per business, with a fake provider for every real one so the whole
  system runs and is tested without real accounts ("build as if it exists; only `.env` changes later").
- **Site keys never reach the browser.** Each site talks to Merkez through its own `server-only` proxy.
- **The admin panel edits content, not structure.** Owners change text and images in place;
  adding/removing sections is blocked at the endpoint level, because the designs are bespoke.

## Selected engineering problems

**Deposits that hold a slot without double-booking.** Payment providers report "paid" but never
"abandoned". If the booking were created after payment, someone else could take the slot while the card form
is open. So the booking is created *before* payment in a `pending` state with a payment deadline
(default 20 min); the scheduler cancels expired holds, drops their reminders and frees the slot.
Duplicate payments are blocked per reservation (a paid order → 409; an unpaid attempt is reused),
covering the "paid but never returned to the site, then paid again" case. Refunds were deliberately
simplified to "always full + always cancel".

**Signature-verified payment callbacks.** iyzico (`IYZWSv2` HMAC-SHA256 auth, response signatures),
PayTR and Shopier each sign differently — e.g. Shopier's callback signature does not include the
amount, so the stored amount is authoritative, never the callback's. Money is integer kuruş end to end.

**One-click provisioning.** From the operations console a new business goes from approved
application to a live site: GitHub repo from the niche template → seed content → Vercel project,
environment, domain and DNS → panel account invitation. Tested end to end against fake GitHub/Vercel
servers.

**Turkish e-invoicing.** UBL-TR generation, provider adapters (Paraşüt, NES), a retrying queue and
PDF output, tied to shop orders and booking deposits.

## Scale & quality

- 150k+ lines of TypeScript in the backend (incl. tests), 54 schema migrations
- **66 test suites** (payments, booking engine, shop, invoicing, marketplaces, panel roles, tenant gates…)
- Live-acceptance checklists per provider (iyzico, PayTR, Garanti, NestPay, Paraşüt, NES, n11, Hepsiburada, Amazon)
- Three niche website templates (beauty, veterinary, dental) and a public product site

## What I learned

- Designing for **failure paths first** (abandoned payments, duplicate callbacks, expired holds)
  is where most of the real work in payments is.
- **Fake providers are a product feature**, not test scaffolding: they let a small team build every
  integration before signing a single contract.
- Running a long project with AI coding agents works only with **written architecture and decision
  logs** — every agent reads the same canonical docs before touching code.
