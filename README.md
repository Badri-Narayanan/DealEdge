# DealEdge

![Status](https://img.shields.io/badge/status-concept%20%2F%20proof--of--concept-blue)
![Stack](https://img.shields.io/badge/stack-FastAPI%20%C2%B7%20React%20%C2%B7%20Claude-1f3a5f)
![Domain](https://img.shields.io/badge/domain-PropTech%20%C2%B7%20Real%20Estate-2e5a88)
![License](https://img.shields.io/badge/license-Proprietary-lightgrey)

> **A buyer / investor-side real-estate deal-intelligence & negotiation engine.**
> Paste one listing → get a defensible deal decision and a ready-to-use, data-backed negotiation plan — not just *what to offer*, but *how much cheaper it gets if you wait a month.*

| | |
|---|---|
| **Author** | Badri Narayanan R |
| **Mentor** | Suresh K |
| **Version** | 1.0 |
| **Status** | Concept → Proof-of-Concept |
| **Last updated** | 2026-06-07 |

---

## Table of Contents

- [Overview](#overview)
- [Origin: a manual workflow worth productizing](#origin-a-manual-workflow-worth-productizing)
- [What DealEdge does](#what-dealedge-does)
- [The differentiator: the seller-desperation / offer-timing model](#the-differentiator-the-seller-desperation--offer-timing-model)
- [How it works](#how-it-works)
- [Technology stack](#technology-stack)
- [Worked example — 5925 La Posada Place](#worked-example--5925-la-posada-place-parker-co)
- [Competitive landscape & moat](#competitive-landscape--moat)
- [Compliance by design](#compliance-by-design)
- [Roadmap](#roadmap)
- [Repository structure](#repository-structure)
- [Documentation](#documentation)
- [Author & mentor](#author--mentor)
- [Disclaimer](#disclaimer)

---

## Overview

**DealEdge** turns a single property listing into a **fair-value estimate, a deal-score grade, an investor return model, and a concrete negotiation script** — offer → expected counter → target close. From one input (a listing URL or screenshot), the engine pulls county records, an automated valuation (AVM), and comparable sales; reconciles them against the listing and **flags conflicts**; scores the deal; infers the seller's situation from **public records only**; and returns a **negotiation bracket timed to the seller's carrying-cost burn.**

The underlying data — records, AVM, comps — is commoditized and available from a dozen vendors. DealEdge's defensible value is the **reasoning layer** built on top of it.

> **Guiding principle:** *Build the reasoning layer; rent the data.*

The primary customer is the **real-estate investor / flipper**, so the headline outputs are **ARV, rehab, MAO, and projected margin** — not owner-occupier rent-vs-buy outputs. The current build target is an **investor pitch artifact plus a thin, working proof-of-concept**: designed for scale, but not yet built for it.

---

## Origin: a manual workflow worth productizing

The project began as a live, informal walkthrough (captured in the source recording) in which the presenter demonstrates **how he personally researches and negotiates a residential purchase** — by hand, using ChatGPT plus a stack of public data sources. He does this routinely for big purchases (the chat history is full of both real-estate and car-negotiation analyses).

DealEdge is the proposal to **turn that repeated manual process into a repeatable, defensible product** for buyers and investors.

The manual workflow stitched together four sources, then an LLM:

1. **Listing portals** (Homes.com, Redfin) — price, beds/baths, sqft, $/sqft, photos, 3D tour, floor plans, price-drop history, school ratings, walk/bike/noise "Lifestyle" scores, payment calculator.
2. **County public records** (e.g., Douglas County Assessor) — parcel #, assessed/actual value, sales history (grantor → grantee, dates, prices), deed types, tax authorities.
3. **Owner background** — to infer seller motivation. **DealEdge replaces this with public-records-only inference** (no skip-tracing) to stay legally clean.
4. **An LLM as the analysis engine** — synthesizes everything into valuation, risk assessment, and a negotiation plan.

---

## What DealEdge does

**Customer-agnostic core (the engine)**
- **Deal-score bands** — fair value / good deal / steal.
- **Cross-source reconciliation & conflict flags** — surfaces listing-vs-records discrepancies (sqft, value, price history) instead of trusting one number.
- **Negotiation script** — offer → expected counter → target settle, including the seller-credit lever.
- **Seller-motivation score** — inferred from public records only.
- **Seller-desperation / offer-timing model** — the novel piece (see below).

**Investor output layer (the primary deliverable for flippers)**
- **ARV (After-Repair Value)** — comp-derived, post-renovation.
- **Rehab cost estimate** — user input or condition-tier ($/sqft) heuristic.
- **MAO (Maximum Allowable Offer)** — `MAO = 0.70 × ARV − rehab` (the 70% is configurable).
- **Holding / carrying cost** over the projected hold.
- **Flip margin & exit timeline** — projected profit, ROI, break-even sale price.
- **Rental / BRRRR view** (secondary) — cap rate, cash-on-cash, DSCR for buy-and-hold investors.

---

## The differentiator: the seller-desperation / offer-timing model

This is what **no incumbent ships.** It converts **time** into **negotiating leverage.**

**Inputs** (public records + listing only — no skip-trace): monthly carrying cost (debt service + tax + HOA + insurance + utilities + opportunity cost of trapped equity); listing trajectory (original list, each price cut, cadence, DOM vs. local median); records signals (deed/trust transfers, prior sale-vs-list, evidence the owner has already moved).

**Outputs:** the current negotiation bracket; the **projected bracket if the buyer engages in 30 / 60 days**; the **expected \$ improvement from waiting** — paired, critically, with **the probability the property sells before then**, so the advice is honest.

> ⚠️ **Honesty guardrails (in the product and the pitch):** the "wait and save" figure is a **heuristic**, explicitly labeled as such and to be validated against historical DOM → price-cut data before being presented as predictive. It is always paired with the probability the property sells while you wait — surface both or neither.

---

## How it works

```mermaid
flowchart TD
    A[Listing URL / screenshot] --> B[Ingestion]
    DATA[(Licensed APIs:<br/>records · AVM · comps)] --> B
    B --> C[Reconcile &<br/>conflict-flag]
    C --> D[Analysis engine<br/>Claude, tiered]
    D --> D1[Deal score]
    D --> D2[Negotiation script]
    D --> D3[Motivation &<br/>offer-timing]
    D --> D4[Investor layer<br/>ARV · MAO · margin]
    D1 & D2 & D3 & D4 --> E[Report + deal-tracking dashboard]
```

**Pipeline stages**

1. **Ingestion** — licensed APIs for parcel/records/AVM/comps; user-pasted listing parsed by Claude vision for portal-only fields (price-drop badge, lifestyle scores, marketing copy).
2. **Reconciliation** — deterministic cross-check of listing vs. records; emit conflict flags.
3. **Analysis** — tiered Claude calls produce the outputs above; deterministic features are computed in code, then handed to the model for synthesis and explanation (the model does not invent the numbers).
4. **Persistence** — deal saved to the portfolio dashboard.

---

## Technology stack

| Layer | Choice | Rationale |
|---|---|---|
| **Frontend** | React (Vite SPA) + Tailwind | Fast to build a credible dashboard; great for a demo |
| **Backend** | Python + FastAPI | The AI/data ecosystem; async, typed, quick |
| **LLM** | Anthropic **Claude** via the Claude Agent SDK / Messages API + tool use, tiered **Haiku → Sonnet → Opus 4.8** | Multimodal, pay-per-use, strongest on valuation/negotiation reasoning |
| **Orchestration** | Tool-use agent loop; **prompt caching** + **Batch API** | Cost control |
| **Database** | Postgres (e.g., Supabase) | Deals, users, portfolio |
| **Vector / RAG** | pgvector *(phase 2, not MVP)* | Ground synthesis in comps/market context |
| **Object storage** | S3-compatible | Listing screenshots, generated reports |
| **Auth** | Clerk / Auth0 / Supabase Auth | |
| **Billing** | Stripe | Per-report + subscription |
| **Infra** | Vercel (FE) + Fly.io / Render / AWS (BE) | Cheap to start, scales later |

**LLM cost strategy (tiered):** Haiku 4.5 for extraction → Sonnet 4.6 for mid-reasoning → Opus 4.8 for final synthesis. With prompt caching and the Batch API, fully-loaded COGS lands at **≈ \$0.40–0.90 / report** against a **\$5–15 / report** or **\$49–199 / mo** price point — a healthy **>85% gross margin**.

---

## Worked example — 5925 La Posada Place, Parker, CO

The project's canonical **acceptance-test case**. Listed **\$679,900** (3 bd / 2 ba, built 2024 by Toll Brothers, Allison Ranch); already a **~\$65K price drop**; ~2–3 months on market. County records show it last sold **05/09/2024 for \$756,778** — i.e., the seller is at/under water.

Fed these inputs, a correct build reproduces:

> **Offer \$625,000 → expect a counter \$675,000–690,000 → settle \$650,000–660,000 while retaining the \$15,000 seller credit** (effective price ≈ \$645k). "Buy-without-overthinking" number: **≤ \$650k net of credits.**

This example also showcases the **cross-check value-prop**: the assessor (1,959 sqft above grade + 1,959 basement), Homes.com (2,084 sqft), and Redfin (4,168 sqft total) **do not reconcile** — exactly the kind of conflict DealEdge surfaces rather than hiding.

---

## Competitive landscape & moat

| Incumbent | What it does well | What it does **not** do |
|---|---|---|
| **PropStream** | Nationwide records, comps, equity lists, skip-tracing | No deal-by-deal negotiation strategy; no offer-timing model |
| **DealMachine** | Driving-for-dollars, rehab calc, ARV | Sourcing-first; no seller-motivation-timed negotiation |
| **Privy** | MLS-style feed, automated ARV | Market discovery, not per-deal tactics |
| **HouseCanary / Mashvisor** | AVM/forecasts, rental analytics | Data & analytics, not a negotiation engine |
| **AI entrants (ChatARV, Homesage.ai)** | AI comps / conversational analysis | Comp generation, not a full negotiate-with-data agent |

**The gap (the moat):** every incumbent stops at *data and a deal score.* None produces a concrete negotiation script, a quantified seller-desperation/timing model, or an agent that runs the ground game. DealEdge licenses the same data and **wins on the reasoning layer.**

> *"PropStream tells you what a house is worth. DealEdge tells you what to offer, what the seller will accept, and how much cheaper it gets if you wait a month — then writes the offer."*

---

## Compliance by design

- **FCRA / DPPA — avoided by design.** Public-records-only motivation inference; no skip-tracing, no people-search, no consumer reports.
- **Fair Housing Act.** Motivation logic never uses or infers protected characteristics — restricted to property/financial signals (DOM, price cuts, carrying cost, deed transfers).
- **Portal ToS.** No scraping of Redfin / Homes.com; the hybrid model (user-pasted data + licensed APIs) is the compliant path.
- **Data licensing.** Each provider's redistribution terms are honored.

---

## Roadmap

- **Phase 0 — Proof of concept (pitch demo).** *(0a)* Feed the already-extracted La Posada numbers into the tiered Claude pipeline to prove the deal bands, negotiation script, and timing model reproduce, plus the investor layer (ARV/MAO/margin). *(0b)* A small, isolated data-integration spike wiring one pay-as-you-go provider end-to-end.
- **Phase 1 — MVP.** One-input pipeline (paste → report), investor output layer as the primary surface, deal-tracking dashboard, Stripe billing, single national records provider.
- **Phase 2 — Differentiation & scale.** Validate the desperation model against historical DOM → price-cut data; add pgvector RAG; portfolio/bulk Batch-API analysis; broaden coverage.
- **Phase 3 — Expansion.** Re-enable an owner-occupier layer for consumer buyers; extend the same negotiate-with-data engine to adjacent big-ticket purchases (e.g., vehicles).

---

## Repository structure

| File | Description |
|---|---|
| [`README.md`](README.md) | This document — project overview & narrative summary. |
| [`DealEdge_Project_Plan.md`](DealEdge_Project_Plan.md) | Full project plan & technology stack (vision, scope, architecture, LLM strategy, economics, roadmap). |
| [`DealEdge_Project_Requirements.md`](DealEdge_Project_Requirements.md) | Detailed requirements, traceable to the source recording, with the canonical acceptance-test case. |
| `DealEdge_Project_Idea.mp4` | The original screen-share recording the project is derived from. |

---

## Documentation

- 📄 **Project Plan & Technology Stack** → [`DealEdge_Project_Plan.md`](DealEdge_Project_Plan.md)
- 📋 **Project Requirements** → [`DealEdge_Project_Requirements.md`](DealEdge_Project_Requirements.md)

---

## Author & mentor

| Role | Name |
|---|---|
| **Author** | Badri Narayanan R |
| **Mentor** | Suresh K |

---

## Disclaimer

DealEdge is at the **concept / proof-of-concept** stage. All valuation, deal-score, and negotiation outputs are **decision-support estimates, not financial, legal, or investment advice.** Figures in the documentation (token budgets, cost estimates, savings projections) are planning estimates to be validated before external use. The repository is **proprietary and confidential** — for internal and investor review.
