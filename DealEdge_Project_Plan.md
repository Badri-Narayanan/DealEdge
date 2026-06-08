# DealEdge — Project Plan & Technology Stack

**A buyer/investor-side real-estate deal-intelligence & negotiation engine.**

| | |
|---|---|
| **Author** | Badri Narayanan R |
| **Mentor** | Suresh K |
| **Version** | 1.0 |
| **Prepared** | 2026-06-07 |
| **Status** | Draft for review |

_Companion to [`README.md`](README.md) and [`DealEdge_Project_Requirements.md`](DealEdge_Project_Requirements.md)._

---

## 0. Decisions this plan is built on

Four product decisions were made up front; the entire plan follows from them:

| Decision | Choice | Consequence |
|---|---|---|
| **Build target** | Investor/pitch artifact + thin proof-of-concept | Optimize for credibility and a working demo, not production scale. Design *for* scale; don't build it yet. |
| **Data strategy** | Hybrid — licensed APIs for the compliant core; user-pasted listing data for portal-specific fields | Avoids Redfin/Homes.com ToS violation; keeps records/AVM/comps clean and legal. |
| **Owner intelligence** | Public-records-only motivation inference | No skip-tracing → **no FCRA/DPPA exposure**. |
| **Primary customer** | **Real-estate investors / flippers** | Output contract is ARV / rehab / MAO / margin — **not** the owner-occupier rent-vs-buy outputs in the source video (see §3). |

---

## 1. Product vision

A single-input tool that turns a property into a **defensible deal decision and a ready-to-use negotiation plan**.

> Paste a listing URL (or screenshot) → the engine pulls county records, AVM, and comps; reconciles them against the listing and flags conflicts; scores the deal; infers the seller's situation from public records; and returns a **negotiation bracket timed to the seller's carrying-cost burn** — i.e., not just *what to offer*, but *how the offer should change if you approach now vs. wait 1–2 months.*

The **negotiation + seller-desperation-timing layer is the product.** The underlying data (records, AVM, comps) is commoditized and available from a dozen vendors. Our defensible value is the analysis and strategy built on top of it.

---

## 2. Competitive landscape & moat

The investor-tools market is crowded, and an investor reading this will ask "how is this not PropStream?" first. Answer it directly.

| Incumbent | What it does well | What it does **not** do |
|---|---|---|
| **PropStream** | Nationwide records, comps, equity/filter lists, skip-tracing, outbound | No deal-by-deal negotiation strategy; no offer-timing model |
| **DealMachine** | Driving-for-dollars, rehab calculator, ARV, hyperlocal sourcing | Sourcing-first; no seller-motivation-timed negotiation |
| **Privy** | MLS-style feed, automated ARV, investor-activity tracking | Market discovery, not per-deal negotiation tactics |
| **HouseCanary / Mashvisor / BatchLeads** | AVM/forecasts, rental analytics, list-building | Data and analytics, not a negotiation engine |
| **AI entrants (ChatARV, Homesage.ai)** | AI comps / conversational analysis | Comp generation, not a full negotiate-with-data agent |

**The gap (our moat):** every incumbent stops at *data and a deal score*. None produces (a) a **concrete negotiation script** (offer → expected counter → settle, with the credit lever), (b) a **seller-desperation model** that quantifies the owner's monthly carrying-cost bleed and translates time into negotiating leverage, or (c) an **agent that does the whole ground-game automatically** so the buyer skips or shrinks the 3% broker fee. We are not competing on data; we license the same data and win on the reasoning layer.

> Positioning line for the deck: *"PropStream tells you what a house is worth. DealEdge tells you what to offer, what the seller will accept, and how much cheaper it gets if you wait a month — then writes the offer."*

Sources: [DealMachine — Best RE investing software 2026](https://www.dealmachine.com/blog/best-real-estate-investing-software-in-2026), [PropStream features](https://www.propstream.com/propstream-features), [HouseCanary — PropStream alternatives](https://www.housecanary.com/blog/propstream-alternative), [RealEstateBees — 11 best analysis tools 2026](https://realestatebees.com/guides/software/investment-property-analysis/), [Homesage.ai — AI property platforms 2026](https://homesage.ai/resources/blog/6-best-ai-powered-property-analysis-platforms-2026/), [DealRun — ChatARV review](https://dealrun.ai/blog/chatarv-review).

---

## 3. ⚠️ Output contract: investor-first, not owner-occupier

**This is the most important correction to the source material.** The canonical worked example in the requirements (5925 La Posada, Requirements §4 & §7.7) produces **owner-occupier** outputs: rent-vs-buy, a 5-year appreciation table, "lifestyle decision first." **A flipper does not care about any of that.** Building the POC to "reproduce the La Posada acceptance test end-to-end" would prove the wrong output contract for the chosen customer.

Restructure the outputs into three layers:

### 3a. Customer-agnostic core (keep from the source) — the engine
- **Deal-score bands** (fair value / good / steal) — Requirements §4.1, §5.
- **Cross-source reconciliation & conflict flags** (the sqft/value discrepancies, §7.4a).
- **Negotiation script** — offer → expected counter → settle + credit lever (§4.4).
- **Seller-motivation score** from public records (§3.3 reframed to records-only).
- **Desperation/offer-timing model** (§5 below) — the novel piece.

### 3b. Investor output layer (NEW — the primary deliverable for flippers)
None of this exists in the source video; it must be designed and is the headline value for the chosen customer:
- **ARV (After-Repair Value)** — comp-derived, post-renovation.
- **Rehab cost estimate** — ⚠️ **new data need.** The source has nothing on repair costs. Options: (1) user inputs a rehab budget; (2) condition-tier heuristic ($/sqft bands by scope: cosmetic / moderate / gut); (3) integrate a rehab-estimator dataset later. Flag this openly — an investor will probe it.
- **MAO (Maximum Allowable Offer)** via the **70% rule**: `MAO = 0.70 × ARV − rehab`. Make the 70% configurable.
- **Holding/carrying cost** over the projected hold (taxes + insurance + HOA + debt service + utilities).
- **Flip margin & exit timeline** — projected profit, ROI, and break-even sale price.
- **Rental/BRRRR view** (secondary) — cap rate, cash-on-cash, DSCR for buy-and-hold investors.

### 3c. Owner-occupier layer (de-scoped to a regression baseline)
The La Posada rent-vs-buy / 5-year outputs become a **regression test for the valuation + negotiation engine**, not a shipped feature. They prove the engine reproduces a known-good analysis; they are not the product surface for flippers. (They can be re-enabled later if a consumer-buyer segment is pursued — see §11.)

---

## 4. The deal-scoring logic (formalized)

Deterministic features computed in code, then handed to the LLM for synthesis and explanation (not invented by it):

1. Original list vs. current price (reduction magnitude & velocity).
2. Days on market vs. local median DOM.
3. Last-sale price from county records vs. current list (**is the seller underwater?** — the La Posada owner bought at $756,778 and is listing at $679,900).
4. AVM and comp-derived value vs. list.
5. Finished vs. unfinished area; condition tier (drives rehab).
6. Seller credits offered (recurring lever).
7. Carrying-cost burn rate (feeds §5).
8. Investor math: ARV, rehab, MAO, projected margin (§3b).

Output bands are produced by Claude from these features so the reasoning is explainable and auditable — **preserve the model's raw band output, including overlaps; do not silently "clean" it** (Requirements §4.1 note).

---

## 5. The seller-desperation / offer-timing model (the differentiator)

This is what no incumbent ships. It converts *time* into *negotiating leverage*.

**Inputs (all from public records + listing — no skip-trace):**
- Monthly carrying cost: `mortgage debt service + property tax + HOA + insurance + utilities + opportunity cost of trapped equity`.
- Listing trajectory: original list, each price cut, cut cadence, current DOM vs. local median.
- Records signals: deed/trust transfers (e.g., the La Posada transfer into the JMJ Family Trust), prior sale-vs-list (underwater?), evidence the owner has already moved (new address of record).

**Output:**
- **Current negotiation bracket** (offer / expected counter / target settle + credit).
- **Projected bracket if the buyer engages in 30 / 60 days**, driven by the burn rate and the observed price-cut velocity.
- **Expected $ improvement from waiting** — and, critically, **P(property sells before then)** so the advice is honest.

> ⚠️ **Honesty guardrails (must be in the product and the pitch):**
> - The "wait and save" estimate is a **heuristic**, explicitly labeled as such, to be **validated against historical DOM→price-cut data** before it's presented as predictive. At pitch stage it's a modeled estimate, not a guarantee.
> - Always pair the expected saving with **P(sells while you wait)**. Advising a buyer to wait without that probability is overconfident and can cost them the deal — surface both or neither.

---

## 6. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend — React (Vite SPA) + Tailwind                      │
│  • One-input deal submission  • Deal-tracking dashboard      │
│  • Report view (bands, script, investor layer, timing)       │
└───────────────┬─────────────────────────────────────────────┘
                │ REST / SSE
┌───────────────▼─────────────────────────────────────────────┐
│  Backend — Python FastAPI                                    │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ Ingestion   │→ │ Reconcile &  │→ │ Analysis engine    │   │
│  │ (records,   │  │ conflict-flag│  │ (Claude, tiered)   │   │
│  │  AVM, comps,│  └──────────────┘  │ • deal score       │   │
│  │  listing    │                    │ • negotiation      │   │
│  │  paste/img) │                    │ • motivation/timing│   │
│  └─────────────┘                    │ • investor layer   │   │
│                                     └────────────────────┘   │
│  Storage: Postgres (deals/users) · pgvector (comp/market RAG)│
│           · S3-compatible object store (screenshots/docs)    │
└───────────────┬─────────────────────────────────────────────┘
                │
        Licensed data APIs (records · AVM · comps)
```

**Core pipeline stages:**
1. **Ingestion** — licensed APIs for parcel/records/AVM/comps; user-pasted listing URL or screenshot parsed by Claude's vision for portal-only fields (price-drop badge, lifestyle scores, marketing copy).
2. **Reconciliation** — deterministic cross-check of listing vs. records (sqft, value, price history); emit conflict flags (Requirements §7.4a is the canonical example).
3. **Analysis** — tiered Claude calls (§7) produce the §3 outputs.
4. **Persistence** — deal saved to the portfolio dashboard (the "deal-tracking spreadsheet" implied by the open spreadsheet tab in the video).

---

## 7. LLM strategy — Claude, tiered for cost (with the numbers)

The user delegated Claude-vs-open-source to **cost-effectiveness**. Here is the worked answer.

### Why Claude (not self-hosted OSS) at this stage
The reasoning layer *is* the product, and at pitch/MVP volume, self-hosting a capable multimodal OSS model means a always-on GPU (~$1–2/hr ≈ $1.5K+/mo) plus MLOps headcount — fixed cost that doesn't pay back before product-market fit. Claude is pay-per-use, multimodal (parses listing screenshots directly), and strongest on the valuation/negotiation reasoning. **Use Claude now; revisit self-hosting only past the crossover below.**

### Tiered model assignment (via the Anthropic Claude Agent SDK / Messages API + tool use)
| Stage | Model | Job | Why this tier |
|---|---|---|---|
| Extraction / normalization | **Claude Haiku 4.5** ($1 / $5 per 1M) | Parse listing screenshots & raw records JSON into structured fields | Cheap, fast, multimodal; high-volume |
| Mid reasoning | **Claude Sonnet 4.6** ($3 / $15 per 1M) | Comp reconciliation, conflict flags, motivation features | Strong reasoning at moderate cost |
| Final synthesis | **Claude Opus 4.8** ($5 / $25 per 1M) | Deal bands, negotiation script, desperation model, investor layer | Highest-stakes reasoning; the output the customer pays for |

**Cost levers (all native to the API):**
- **Prompt caching** on the frozen system prompt + scoring rubric (~0.1× read cost on the cached prefix).
- **Batch API** (50% off) for portfolio/bulk runs — the investor use case is inherently multi-deal.

### Worked $/report estimate
Rough per-report token budget (interactive, before caching/batch):

| Stage | Model | In / Out tokens | Cost |
|---|---|---|---|
| Extraction | Haiku 4.5 | 15K / 3K | ~$0.03 |
| Mid reasoning | Sonnet 4.6 | 20K / 4K | ~$0.12 |
| Synthesis | Opus 4.8 | 25K / 8K | ~$0.33 |
| **LLM subtotal** | | | **~$0.48** |

With prompt caching on the shared prefix and Batch API on portfolio runs, the effective LLM cost lands **~$0.25–0.45 / report**. Add pay-as-you-go data lookups (~$0.05–0.20 / property; §8). **Fully loaded COGS ≈ $0.40–0.90 / report.**

Against a price point of **$5–15 / report** or a **$49–199/mo** subscription, gross margin is healthy (>85% on LLM+data COGS).

**Self-hosting crossover:** an always-on GPU (~$1.5K/mo) only beats Claude once monthly LLM spend exceeds it — roughly **~4,000–5,000 reports/month** at ~$0.40 each, before counting MLOps labor. **Recommendation: Claude now; re-evaluate a self-hosted/fine-tuned OSS model at ≥ ~5K reports/month sustained.**

> _Token figures are planning estimates — re-baseline with `count_tokens` on real prompts before quoting externally. Multimodal image inputs count more tokens than the text-only estimate above; size them against real listing screenshots._

---

## 8. Data layer (hybrid, pitch-budget-friendly)

| Need | Source (pitch/POC) | Note |
|---|---|---|
| Parcel / county records / deed & sale history | **RentCast** or **Estated** (pay-as-you-go) | ⚠️ Avoid enterprise CoreLogic/ATTOM contracts at pitch stage — pay-per-call is what makes the POC buildable on budget. |
| AVM / valuation | RentCast AVM (or compute from comps) | |
| Comparable sales | RentCast / records-derived | Feeds ARV + deal score |
| Listing-specific fields (price-drop badge, lifestyle scores, marketing copy) | **User-pasted URL or screenshot → Claude vision** | Sidesteps Redfin/Homes.com ToS |
| Rehab cost | User input or condition-tier heuristic (§3b) | New data need; no source data |

Productizing nationally later means a **multi-county/national records strategy** — the pay-as-you-go providers above already abstract most of the US, which is why they beat the county-by-county scraping the source video demonstrated (Douglas County only).

---

## 9. Compliance (must be a named section in the deck)

- **FCRA / DPPA — avoided by design.** Public-records-only motivation inference; no skip-tracing, no people-search, no consumer reports. This is a deliberate moat *and* a legal safeguard.
- **Fair Housing Act.** The motivation and negotiation logic must **never** use or infer protected characteristics (race, religion, national origin, familial status, disability, etc.). Restrict motivation features to property/financial signals (DOM, price cuts, carrying cost, deed transfers). Document this explicitly — it's both a legal requirement and a trust signal for investors.
- **Portal ToS.** Do not scrape Redfin/Homes.com. The hybrid model (user-pasted data + licensed APIs) is the compliant path.
- **Data licensing.** Honor each provider's redistribution terms; don't cache/resell licensed records beyond what the contract allows.

---

## 10. Technology stack (summary)

| Layer | Choice | Rationale |
|---|---|---|
| Frontend | **React (Vite SPA) + Tailwind** (static-hosted: Vercel/Netlify/S3+CloudFront, or any local web server) | Fast to build a credible dashboard; great for a demo |
| Backend | **Python + FastAPI** | Python is the AI/data ecosystem; async, typed, quick |
| LLM | **Anthropic Claude** via the **Claude Agent SDK / Messages API + tool use**, tiered Haiku→Sonnet→Opus 4.8 | §7 |
| Orchestration | Tool-use agent loop; **prompt caching** + **Batch API** | Cost control |
| DB | **Postgres** (e.g., Supabase) | Deals, users, portfolio |
| Vector / RAG | **pgvector** (phase 2, not MVP) | Ground synthesis in comps/market context — **defer; not POC-critical** |
| Object storage | S3-compatible | Listing screenshots, generated reports |
| Auth | Clerk / Auth0 / Supabase Auth | |
| Billing | **Stripe** | Per-report + subscription |
| Infra | Vercel (FE) + Fly.io/Render/AWS (BE) | Cheap to start, scales later |

---

## 11. Phased roadmap

**Phase 0 — Proof of concept (the pitch demo).** Split into two tracks so the demo is a single script + Claude calls, not the full web app:
- **0a. Analysis-engine POC.** Feed the **already-extracted** La Posada numbers (Requirements §7.1–7.6) straight into the tiered Claude pipeline; prove the **deal bands, negotiation script, and desperation/timing model reproduce** — decoupled from live data. Add the §3b investor layer (ARV/MAO/margin) on top. This is the headline demo.
- **0b. Data-integration spike (separate, smaller).** Wire one pay-as-you-go provider (RentCast/Estated) for one property end-to-end, to prove the pipeline is real. Keep it isolated from 0a.
- _Do **not** build RAG/pgvector or the full dashboard for the POC._

**Phase 1 — MVP.** One-input pipeline (paste URL/screenshot → report), the investor output layer as the primary surface, the deal-tracking dashboard, Stripe billing. Single national records provider.

**Phase 2 — Differentiation & scale.** Validate the desperation model against historical DOM→price-cut data; add pgvector RAG for market grounding; portfolio/bulk Batch-API analysis; broaden data coverage.

**Phase 3 — Expansion.** Re-enable the owner-occupier layer for a consumer-buyer segment; extend the same negotiate-with-data engine to adjacent big-ticket purchases (the source video's car-negotiation chats prove the pattern generalizes).

---

## 12. Unit economics (headline)

- **COGS:** ~$0.40–0.90 / report fully loaded (LLM + data).
- **Price:** $5–15 / report, or $49–199 / mo subscription (investors run many deals → subscription fits).
- **Gross margin:** >85% on variable cost.
- **Crossover to self-hosting:** ~5K reports/mo (§7) — a *good problem*, deferred until it exists.

---

## 13. Open questions to close before/at the raise

1. **Rehab estimation** — user-input vs. heuristic vs. licensed dataset? (Biggest data gap; investors will probe it — §3b.)
2. **Desperation-model validation data** — which historical DOM/price-cut dataset backs the timing claim? (§5)
3. **Deal-tracking schema** — the video's spreadsheet was never on screen; confirm the columns investors actually want.
4. **Primary records provider** — RentCast vs. Estated coverage/price for the target metros.
5. **Pricing model** — per-report vs. subscription vs. hybrid; tie to the investor's deals-per-month.

---

_The negotiation script, deal score, and seller-desperation-timing model are the moat. Everything else — data, ARV, comps — we license and commoditize. Build the reasoning layer; rent the data._
