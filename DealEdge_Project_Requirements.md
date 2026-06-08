# DealEdge — Project Requirements

**Buyer/investor-side real-estate deal-intelligence & negotiation engine.**

| | |
|---|---|
| **Author** | Badri Narayanan R |
| **Mentor** | Suresh K |
| **Version** | 1.0 |
| **Prepared** | 2026-06-07 |

_Extracted from `DealEdge_Project_Idea.mp4` (28:47, Zoom screen-share, Tamil + English).
Recorded **Thu Jun 4** (clock visible on-screen: "Thu Jun 4 2:0x PM"). Everything below is
**traceable to on-screen content** in the recording. The spoken audio was too noisy for reliable
transcription, so requirements are derived from the video frames; the one short "inferred"
section at the end is clearly labelled._

---

## 0. How to read this document
- **[SHOWN]** = literally visible on screen / read off a frame.
- **[INFERRED]** = a product requirement implied by what was shown, not stated outright.
- The video is essentially a **live demo of a manual workflow** the presenter already performs
  by hand (ChatGPT + a stack of websites). The project is to **productize that workflow**.
- The **5925 La Posada Place** walkthrough (Section 7) is the canonical end-to-end example and
  should be treated as the **acceptance test case** for the build.

---

## 1. Product vision [SHOWN as a demo; framing INFERRED]
A **buyer-side real-estate intelligence & negotiation assistant**. Given a single listing, the
tool aggregates everything publicly knowable about the property *and its current owner*, feeds it
to an LLM, and returns a **fair-value estimate, a deal-score grade, a rent-vs-buy / 5-year
outlook, and a ready-to-use negotiation script** (offer → expected counter → target close).

The presenter demonstrates doing this entirely by hand in ChatGPT. The ChatGPT sidebar [SHOWN]
reveals he does this *routinely* for big purchases — the chat history is full of both
**real-estate** and **car-negotiation** analyses (see Section 6). The project turns this repeated
manual process into a repeatable tool.

---

## 2. Target users [INFERRED from the demo]
- Individual home **buyers / investors** who want an information edge in negotiation.
- The presenter mentions a **5-year horizon, possible relocation, preference for low upkeep, and
  interest in basement rental income** [SHOWN in ChatGPT prompt context] — i.e., the typical
  user is an owner-occupier who also thinks like a light investor.
- Audience in the call is addressed respectfully (Tamil *ஐயா/"sir"*; "Sushma" referenced) —
  this was a **pitch/teaching session** of the idea to another person.

---

## 3. Core workflow — functional requirements (the 4 data stages + AI engine)

The demo stitches together four data sources, then an LLM. Each is a required integration.

### 3.1 Listing-portal ingestion [SHOWN]
Pull the listing from consumer portals. Two were used live:
- **Homes.com** — primary listing page, photo gallery, "About This Home" copy, Highlights,
  per-area **Map with property lines**, "Explore this Area" stats, listing-agent block.
- **Redfin** ("Powered by Rocket") — overview, **Neighborhood** tab (schools, Lifestyle scores),
  **Property details**, **Sale & tax history**, **Climate**, 3D Walkthrough / Floor Plans /
  Street View, photo gallery, and a **Payment calculator**.

**Fields to capture (seen across the two portals):**
price; price-drop badge & amount; beds / baths; sqft; **$/sqft**; estimated monthly payment;
total views; year built; builder; neighborhood; property type; lot size; HOA dues; listing agent
+ brokerage + phone; full marketing description; photo set incl. floor plan & 3D tour; map /
property lines; **schools w/ GreatSchools ratings**; **Walk Score / Local Logic "Lifestyle"
scores**; **price-drop history & days-on-market**.

### 3.2 County public-records integration [SHOWN]
- **Douglas County Assessor** (`apps.douglas.co.us`). Two assessor tabs were open at once.
- **Fields captured:** Account # (R0612745), Parcel # (2349-094-09-074), legal/location
  description, Account Type (Residential), **2026 actual value, assessed value, school assessed
  value**, **Sales History** (grantor → grantee, dates, prices, **deed type**), Building Details
  (year built, stories, **above-grade vs basement sqft**), Land Details (acreage), **Tax
  Authorities & total mills**, Documents (Notice of Determination / Valuation), Notifications.
- Requirement: reconcile **listing data vs. county records** (this is a core value-prop — see the
  square-footage discrepancy in Section 7.4).

### 3.3 Owner skip-tracing [SHOWN]
- **Radaris** people-search on the owner's name ("Greg Morroni").
- **Fields captured:** all name matches in the US, **age, name variants/aliases, relatives &
  associates (with ages), full address history, phone numbers**, plus pointers to deeper
  background reports (TruthFinder).
- **Purpose [INFERRED]:** infer **seller motivation** (e.g., owner already moved, multiple prior
  addresses, life stage) to inform the negotiation.

### 3.4 AI analysis engine [SHOWN]
- **ChatGPT** (`chatgpt.com`) is the synthesis layer. The active chat is titled
  **"Property Comparison La Posada"**. It ingests all the above and produces the outputs in
  Section 4. Quirk to preserve: it **cites Redfin inline** ("Redfin +1") on its claims.
- Requirement: the engine must accept the user's **personal context** (horizon, upkeep
  tolerance, rental-income interest) and tailor the recommendation to it.

---

## 4. Required AI outputs (the deliverables of the tool) [SHOWN — verbatim]

These are read directly off the ChatGPT response and define the tool's output contract.

### 4.1 Deal-score bands (report verbatim, including the overlap quirk)
| Price | Verdict |
|---|---|
| $675k–690k | Fair market value |
| $650k–665k | Very good deal |
| Under $640k | Steal |
| Under $625k | Run, don't walk |

> Note the bands overlap/clash slightly ("Steal <$640k" vs "Run, don't walk <$625k"). This is
> the model's raw output — preserve it; don't silently "clean" it into a tidy schema.

### 4.2 "Why" — justification bullets [SHOWN verbatim]
- Originally listed around **$745k**; has already seen meaningful price reductions. _(Redfin +1)_
- On market roughly **2–3 months** → buyers resisting current pricing. _(Redfin +1)_
- Finished living area only **~1,959 sqft above grade**; remainder is **unfinished basement**.
- It's a 2024 Toll Brothers home w/ upgrades in desirable Allison Ranch, **but** you'll still
  spend significant money to finish the basement.

### 4.3 Situation-specific assessment [SHOWN verbatim]
- Buy at **$660k and keep the $15k seller credit** → effective ~**$645k** = "excellent purchase".
- Seller accepts **$635k–640k plus the credit** → "a genuine bargain".
- **$600k–625k** → would be surprised if accepted, but would be one of the strongest buys among
  the Parker homes analyzed recently.

### 4.4 Negotiation script — 3 steps [SHOWN verbatim]
1. **Offer $625,000.**
2. **Expect a counter around $675,000–690,000.**
3. **Try to settle around $650,000–660,000 and retain the $15,000 credit.**

> ⚠️ Spec clarity: the **$635–640k** figure (4.3) is the *bargain threshold*, NOT the expected
> counter. The expected counter is **$675–690k** (= the fair-market band). Keep them distinct.

Personal "buy-without-overthinking" number: **$650,000 or less net of credits**. Above
**$700,000** → relying too heavily on future appreciation.

### 4.5 Rent-vs-buy comparison [SHOWN verbatim]
- Comparable rent ≈ **$3,000/month**.
- Rent for 5 years ≈ **~$180k**; owning costs ≈ **~$230k**; difference ≈ **~$50k**.
- In a flat market, ownership could leave you **worse off than renting by tens of thousands**.
- Of the mortgage payment, only ~**$34k** goes to principal (equity) over the period; rest is
  interest.

### 4.6 Five-year outcome model (assuming purchase at $660k) [SHOWN verbatim]
| Market outcome | Approx. economic result |
|---|---|
| Home value flat | Slight loss vs renting (~$20k–50k) |
| 3% annual appreciation | Roughly break-even to +$50k |
| 5% annual appreciation | +$75k to +$150k |

### 4.7 "The bigger question" — qualitative recommendation [SHOWN verbatim]
Treat the purchase as a **lifestyle decision first, investment second**. For a 5-year horizon the
key is **buying at the right price** ($650–660k reasonable; $700k+ over-reliant on appreciation).
Wouldn't buy expecting big profit; **basement-finishing potential** (utility + resale + rental)
is the **strongest argument in favor**.

---

## 5. The deal-scoring / valuation logic to replicate [SHOWN, to be formalized]
The tool's "deal score" should be derived from the same signals ChatGPT used:
1. **Original list vs. current price** (price-reduction magnitude) — $745k → $679,900.
2. **Days on market** (2–3 months = soft demand).
3. **Finished vs. unfinished area** (1,959 finished + 1,959 unfinished basement).
4. **Last-sale price from county records** ($756,778 in May 2024 → seller is at/under water).
5. **Builder / upgrades / location** premium.
6. **Seller credits** offered (the recurring **$15k credit** lever).
7. **Comparable sales** (Section 7.5).
8. **User's hold horizon & risk tolerance.**

---

## 6. Evidence the workflow is reusable across many deals [SHOWN]
The ChatGPT left sidebar (chat history) is itself a requirement source — it shows the **same
method applied repeatedly**, and implies a **multi-deal / portfolio** view is wanted:

- Real estate: _Property Comparison La Posada_, _Allison Ranch Neighborhood Revi…_, _Denver Home
  Prices Outlook_, _Comparative Analysis 17325 Bird…_, _Transactional Broker in CO_, _Bargain and
  Sale Deed CO_.
- Cars (same negotiate-with-data pattern): _Lyriq Lease Return Deals_, _Lyriq 2024 2025
  Discounts_, _Honda Prologue EX vs Touring_, _Lease Buyout Negotiation Tips_, _2024 LYRIQ Lease
  Buy_, _Escalade Depreciation Estimate_, _Cadillac XT5 Price Negotiation_, _2009 Acura MDX
  Sale/Value_, _2026 Subaru Crosstrek MSRP_, _2025 Escalade Price Evaluation_, _Honda Prologue
  Lease Buy_, _Lincoln Navigator Price_.

Open browser tabs throughout [SHOWN]: 4× Gmail, _Allison Ranch Neighborhood_, **Untitled
spreadsheet** (stayed in background — never foregrounded; see note), _New Cadillac Model_,
2× _Assessor_, _5925 La Posada_, _Greg Morroni – Agent_, _Zoom My Notes_.

> **Untitled spreadsheet:** open the whole session but never brought to the foreground in any of
> the 56 distinct scene frames, so its contents are unknown. Its presence implies the user keeps
> a **deal-tracking spreadsheet** — a likely feature (see Section 9), but its columns can't be
> stated from the video.

---

## 7. Canonical worked example = acceptance test: **5925 La Posada Place, Parker, CO 80134**

### 7.1 Listing facts [SHOWN — Homes.com & Redfin]
- Price **$679,900**, badge **"$65K PRICE DROP"** (Redfin separately notes a recent **$35K** cut).
- **3 bd / 2 ba**; "ranch"/1-story; **$326 / sqft**; **Total Views 4,994** (Homes.com).
- **Estimated payment ≈ $4,415/mo** (Homes.com) / **$4,538/mo** (Redfin calculator).
- Built **2024 by Toll Brothers**; **Allison Ranch** neighborhood; **>$120K in upgrades**, 10'
  ceilings, chef's kitchen (KitchenAid, quartz). Lot **7,405 sqft**. Single-family.
- Listing agent: **The GHS Group, Kentwood Commercial, (303) 773-3399**.
- Redfin highlights: Fitness Center, Clubhouse, Primary Bedroom Suite, Open Floorplan,
  Traditional Architecture, **Northeast Elementary rated A−**.
- Redfin offer flow: "Request showing", **"Start an offer"**, "Ask a question (720) 636-8728".

### 7.2 Neighborhood / lifestyle [SHOWN — Redfin]
- **Schools (GreatSchools):** Legacy Point Elementary (PreK-5, 2.3mi) **5/10**; Leman Classical
  Academy (Charter K-8, 1.8mi) **8/10**; Lutheran High (Private 9-12, 4.4mi).
- **Lifestyle (Walk Score / Local Logic):** Car required **0.1/10**; Some bikeability **2.4/10**;
  Silent Zone **10.0/10**; Always calm **0.2/10**.

### 7.3 Payment calculator breakdown [SHOWN — Redfin = $4,538/mo]
Principal & interest **$3,573**; Property taxes **$678**; HOA dues **$128**; Home insurance
**$159**; Utilities (add). Down payment **20% ($135,980)**; Home price **$679,900**; Loan
**30-yr fixed @ 6.88%**.

### 7.4 County records [SHOWN — Douglas County Assessor]
- Account **R0612745**, Parcel **2349-094-09-074**, Legal "LOT 181A-1 CIELO 1 2ND AMD 0.17 AM/L".
- Owner of record: **JMJ Family Trust** (5925 La Posada Pl).
- **2026 actual value $750,399**; assessed **$51,030**; school assessed **$52,910**.
- **Built 2024, 1 story, 1,959 sqft above ground + 1,959 sqft basement.** Land **0.17 acres**.
- **13 Tax Authorities, total mills 167.728.**
- **Sales History:** 05/09/2024 — **$756,778** Special Warranty Deed Joint, **Toll Southwest LLC
  → Greg Morroni & Kathleen Morroni**; then 11/11/2025 — **$0** Special Warranty Deed (transfer
  into the JMJ Family Trust).

> **7.4a — Square-footage discrepancy (illustrates the cross-check value-prop):** Assessor =
> **1,959 above-grade + 1,959 basement**; Homes.com = **2,084 sqft**; Redfin = **4,168 sqft
> total**; ChatGPT reasoned from **1,959 above grade**. These don't reconcile cleanly — exactly
> why the tool must surface listing-vs-records conflicts rather than trust one number.

### 7.5 Comparables examined [SHOWN]
- **14260 Hop Clover Trail, Parker** — $625,000, 3 bd / 2.5 ba, **2,279 sqft**, **$274/sqft**,
  est. **$3,966/mo**, built **2023**; agent Jennifer Walthall, Metro 21 RE Group. Marketing:
  main-floor office w/ French doors, loft, pasture views.
- **5509 Sawdust Loop, Parker** — $1,149,900, 6 bd / 6 ba, **6,263 sqft**, 0.29-acre lot, 3-car,
  community pool (a larger Redfin search result, shown as market context).

### 7.6 Owner background [SHOWN — Radaris]
**Greg Morroni, age 55**, prior address **16954 Desert Wine Ln, Parker, CO 80134**; aka Kathleen
Morroni / Gregory J Morroni; relatives Jenna (53), Kathleen (59), Timothy (58) Morroni, etc.;
prior locations across CO, ID (Emmett), SD, LA; multiple phone numbers. → signals seller has
already moved on (motivation cue).

### 7.7 Expected output for this case
The full Section 4 output (bands, why, negotiation script, rent-vs-buy, 5-yr table). A correct
build, fed 7.1–7.6, should reproduce: **offer $625k → counter $675–690k → settle $650–660k +
keep $15k credit; "buy-without-overthinking" ≤ $650k net.**

---

## 8. Recurring themes from the (partially salvageable) audio [SHOWN/heard]
- "Every house I buy is listed on Redfin like this…" / "we take this data so I can go back" —
  a **reusable, documented process**.
- Broker/agent role, **~3% commission**, "who pays for Redfin", **transactional broker in CO**.
- Hedging metaphor: *"two hands — even if you lose one hand, you win"* = value of superior info.
- Checking whether a listing is **original vs. relisted**, and whether a seller is **selling at a
  loss** (ties to the county last-sale-price check).

---

## 9. Candidate features [INFERRED — clearly not stated, derived from the demo]
- **One-input pipeline:** paste a listing URL → auto-pull portal + county + owner data → AI report.
- **Deal-tracking spreadsheet / dashboard** across multiple candidate properties (implied by the
  open spreadsheet tab + the multi-deal chat history).
- **Negotiation-script generator** as a first-class output (offer/counter/settle + credit lever).
- **Cross-source reconciliation & conflict flags** (sqft, value, price-drop) — see 7.4a.
- **Seller-motivation scoring** from skip-trace + county transfer history.
- **Extensible to other big purchases** (cars) — same negotiate-with-data engine (Section 6).

---

## 10. Open questions / gaps
- **Spreadsheet contents unknown** (never foregrounded) — confirm the desired tracking schema.
- **County-records source is Douglas County-specific** — productizing needs a multi-county /
  national records strategy.
- **Skip-tracing (Radaris) raises compliance/privacy questions** (FCRA, consent) for a product.
- **Audio was not usable** — any verbal requirements not mirrored on screen are not captured here;
  a clearer re-recording or notes would close residual gaps.

---
_Companion files: [`README.md`](README.md) (project overview & narrative summary) and [`DealEdge_Project_Plan.md`](DealEdge_Project_Plan.md) (full project plan & technology stack)._
