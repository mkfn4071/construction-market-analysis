# RaaS Pricing Deep Dive — Autonomous Construction Equipment

## Research Topics / Questions

Investigate ACTUAL disclosed pricing, contract structures, and business models for:

1. Built Robotics — Exosystem retrofit, RPD 35, RPS 25; RaaS model; per-pile / solar piling economics
2. Dusty Robotics — FieldPrinter / FieldPrint Platform; rental / subscription / per-sqft pricing
3. Doxel — AI progress monitoring SaaS pricing tiers, enterprise contract sizes
4. Exodigo — Underground mapping per-project / per-mile / per-acre pricing
5. Propeller Aero — subscription tier pricing, DirtMate unit cost
6. Pronto AI — AHS retrofit cost, per-truck pricing, subscription
7. ASI (Autonomous Solutions Inc.) — Mobius platform licensing, per-vehicle retrofit cost

Plus general RaaS economics: monthly rates, RaaS vs purchase vs lease, payback period, labor-savings justification.

Each finding must note SOURCE and disclosure type (officially disclosed / analyst estimate / case study).

## Status

Complete (primary questions answered; several specific dollar figures remain vendor-confidential / RFQ-only as noted)

## Clarifying Questions

- None blocking. Note: for 5 of 7 companies (Built, Doxel, Exodigo, Pronto, ASI) exact dollar amounts are RFQ/confidential — the "specific pricing" available is the model/structure plus a small number of third-party estimates. If firm quotes are required, direct RFQs to each vendor are the only reliable path.

## Recommended Next Research

- [ ] Built Robotics: pull disclosed contract/deployment values from customer announcements (e.g., SOLV Energy, Blattner/Quanta, DEPCOM, McCarthy) and any per-pile figures in trade press (Solar Power World, pv magazine, ENR).
- [ ] Built Robotics "Exosystem" retrofit: confirm whether it is still offered and any historical RaaS day/month rate.
- [ ] Dusty Robotics: extract $ figures from Skanska, Truebeck, LIFTbuild case studies; verify the $6,000/mo (Robotomated) vs $15k–18k/mo (BRO Builder) discrepancy directly with Dusty.
- [ ] Doxel: search for leaked/enterprise ACV figures (PitchBook, case studies with owners like Southern Company, Shell, Kaiser) and any per-sq-ft rate.
- [ ] Exodigo: find disclosed DOT / rail / utility contract values (e.g., California HSR, MTA, DOT pilots) to replace the low-confidence $15k–40k/project extrapolation with Exodigo-specific numbers.
- [ ] Propeller Aero: confirm base Platform Annual Plan list price and DirtMate hardware unit cost (contact-sales gated); check reseller/marketplace listings.
- [ ] Pronto AI + ASI: find per-truck / per-vehicle retrofit costs from mining deployment press (e.g., Heidelberg Materials for Pronto; mining/ag/defense for ASI).
- [ ] Read the full Zacua Ventures Construction Robotics Report 2026 PDF directly (did not render via fetch) for consolidated RaaS pricing benchmarks and payback tables.
- [ ] Cross-check the general RaaS monthly-rate benchmarks (currently AI-synthesized) against a primary analyst source (e.g., ABI Research, Interact Analysis, McKinsey) for citable numbers.

## Findings

### 1. Built Robotics (RPD 35 / RPS 25 / Exosystem)

- **Model = Robot-as-a-Service (RaaS), per-pile pricing.** Officially confirmed: RPD 35 is offered under a RaaS model; customers pay based on usage rather than buying the robot. Per-pile rate is customized per project (pile size, weight, foundation type, total scope). NO public per-pile dollar figure disclosed. Source: builtrobotics.com solar-piling page (official); Bing Copilot synthesis 2026.
- **Per-pile rate drivers (officially described):** pile specs (up to 19 ft, W6-W8 sections), project scale (economies of scale on tens-of-thousands-pile farms; smaller projects higher per-pile due to mobilization), minimum deployment periods, site prep/equipment (mini excavators, telehandlers), geography (US + Australia). Maintenance, integration, support bundled into per-pile rate. Source: builtrobotics.com (official) + robotomated.com.
- **Productivity claims (drive ROI):** RPD 35 installs 300+ piles/day with a 2-person crew; utility-scale solar foundations built "up to 5x faster" than traditional methods. RPD 35 carries up to 224 piles / 34,000 lb payload. RPS 25 accuracy: within 1.0° from plumb, 15 mm from design elevation. Fleets operate up to 24 hrs/day. Source: builtrobotics.com (official) + PR Newswire 2023-03-14 launch + Solar Power World 2023-03-14.
- **NO disclosed contract values / deployment costs / customer spend.** Homepage stats: 40 deployments, "0 hours" counter, 0 jobsite injuries, 8 safety layers. Robotomated lists purchase price as "RFQ" — no MSRP; pricing on request only.
- **Exosystem (earlier retrofit product):** original Built product was an AI retrofit kit ("Exosystem") turning standard excavators/dozers/etc. into autonomous machines, offered as RaaS. Company has since pivoted focus to solar piling (RPD 35 / RPS 25). NO current disclosed Exosystem pricing found. NEEDS follow-up.
- Disclosure type: business model = OFFICIALLY DISCLOSED; specific dollar amounts = NOT DISCLOSED (RFQ only).

### 2. Dusty Robotics (FieldPrinter / FieldPrint Platform)

- **Model = lease / subscription only; Dusty does NOT sell robots.** No purchase price, no ownership. Officially: usage-based ("pay only for days on site") + unlimited FieldPrint Platform access + onboarding. Source: dustyrobotics.com/pricing (official, structure only — no public $).
- **DISCLOSED PRICING (third-party, from direct discussions with Dusty reps — BRO Builder LLC analysis, 2026):**
  - Daily lease: **$1,250 per day (prepaid)**
  - Unlimited quarterly plan: **$18,000 per month**
  - Unlimited annual plan: **$15,000 per month**
  - Mandatory one-time training fee: **$6,000** (on-site or virtual, applies regardless of lease length)
  - Additional cost: third-party vector/plan conversion (drawings converted to robot-ready vector format) — extra upfront expense, not quantified.
  - Source: brobuilder.llc/dusty-robotics-price-2026.php — analyst/practitioner analysis "based on direct research and detailed discussions with Dusty Robotics representatives." NOT an official Dusty price sheet. Disclosure type: REPORTED (dealer/practitioner).
- **Alternative figure:** Robotomated lists "Dusty FieldPrinter 2.0 — $6,000/mo subscription." Conflicts with the BRO Builder $15k-18k/mo figures; likely a lower-tier or dated/approximate number. Disclosure type: third-party listing, unverified.
- **Official pricing tiers (structure, no $):** three buckets — (1) Daily Utilization (pay per day used), (2) Platform Access (unlimited FieldPrint Platform), (3) Implementation (onsite operator training, virtual VDC training, Dusty Academy). "Additional plans available for high-volume customers." All plans include: Dusty Portal, Laser Tracker, FieldPrinter robot, iPad + joystick, US-based support. Source: dustyrobotics.com/pricing (official).
- **Stated ROI threshold:** Dusty positions ROI at ~**50,000 sq ft or more** of layout work (needs continuous/concentrated utilization to pencil out). Source: BRO Builder analysis.
- **Productivity:** one operator lays out 10,000–15,000 sq ft/day; 1/16" accuracy at 600 DPI; prints within 1.75" of obstacles; multi-trade in one pass. Source: dustyrobotics.com (official) + fixedlabs.ai.
- **DISCLOSED CASE-STUDY SAVINGS:**
  - Jenco (multi-trade layout): **"$80,000 in direct savings with Dusty"** — customer quote. Source: dustyrobotics.com/customers/jenco (official case study).
  - Skanska, Truebeck, LIFTbuild case studies exist (qualitative; no $ extracted yet). NEEDS follow-up for numbers.
- **Best-fit economics (analyst):** GCs/framers/MEP on $20M+ projects with dense multi-trade layouts (data centers, hospitals, industrial). Source: fixedlabs.ai.

### 3. Doxel (AI progress monitoring SaaS)

- **Model = custom enterprise subscription; NO public price.** Officially: cost determined by capabilities needed + amount of construction work + size/complexity of jobsites. Source: doxel.ai/pricing + doxel.ai/faqs (official).
- **Pricing mechanics (officially disclosed structure):**
  - Value-based metric tied to project scale/complexity; larger portfolios = lower per-unit cost.
  - NO per-seat fee — unlimited users included.
  - Integrations (Primavera P6, Procore, Autodesk) typically included.
  - No extra VDC work required (Doxel handles BIM-based tracking).
  - Onboarding typically under 2 weeks once BIM model provided.
  - Quote via sales contact only.
  - Source: doxel.ai (official), synthesized via Bing Copilot 2026.
- **ROI claim:** objective %-complete data delivers projects "up to 11% faster" in some cases. Source: b2bsalestools.com (third-party citing Doxel).
- **NO disclosed dollar figures / contract sizes found.** Disclosure type: model = disclosed; dollar amounts = NOT DISCLOSED. NEEDS follow-up for any leaked enterprise contract $.

### 4. Exodigo (underground / subsurface mapping)

- **Model = per-project service** (full-stack subsurface digital twins via multi-sensor drone + ground survey + AI). Exodigo does NOT publish per-mile or per-acre pricing.
- **ESTIMATED project cost: ~$15,000–$40,000+ per project** — varies by acreage, corridor length, density, deliverables. This is an ANALYST/INDUSTRY ESTIMATE extrapolated from comparable subsurface-mapping/utility-locating services (designtransitionstudio.com, latestcost.com via Bing Copilot 2026), NOT an official Exodigo figure. Disclosure type: ANALYST ESTIMATE (low confidence).
- Positioned as premium vs. standard utility locating (delivers full subsurface digital twin, not just paint marks). NO official per-unit or contract values disclosed. NEEDS follow-up for disclosed DOT / rail / large-infra contract values.

### 5. Propeller Aero (drone survey SaaS + AeroPoints + DirtMate)

- **Model = tiered annual SaaS subscription (platform access) + hardware (AeroPoints GCPs, DirtMate).**
- **DISCLOSED / structured pricing (from Propeller data-services description, official):**
  - **Platform Annual Plan** includes: **30 BYOD ("Bring Your Own Data") credits/year** (each credit = 4 gigapixels of photogrammetry OR 100 million point-cloud points, covering DEM / orthomosaic / point cloud uploads); **40 standard users** included/year; **4 TB cloud storage**; unlimited site support (multiple survey areas).
  - Additional BYOD credit packs sold in blocks of **15, 30, 55, or 110 credits**.
  - **AeroPoints processing subscription: $999 per year per group.** Source: propelleraero.com/data-services-description + Bing Copilot 2026. Disclosure type: OFFICIALLY DISCLOSED (structure + AeroPoints $999/yr); base platform annual $ = NOT public (contact sales).
- **DirtMate (real-time earthworks tracking sensor) unit cost: NOT disclosed publicly.** NEEDS follow-up (likely bundled hardware + subscription). Propeller full platform annual list price is quote-based; third-party reports historically place Propeller platform in the low-to-mid five figures/year range but no firm official number confirmed here.

### 6. Pronto AI (autonomous haulage systems — AHS retrofit)

- **Model = OEM-agnostic retrofit + tiered "Pronto AHS Editions" portfolio** (first tiered AHS portfolio for mining). Source: pronto.ai press release "Pronto Unveils AHS Editions" (official).
  - **Pronto AHS Vision** — HDR cameras + AI-first, lowest cost, rapid deployment, simplest retrofit, minimal labor; for quarry/aggregate operators; standard weather.
  - **Pronto AHS VLR** — Vision + Lidar + Radar; "fail-operational" continuous production through dust/fog/precip; ultra-class deep-pit trucks.
  - **Pronto AHS VLR 360** — full 360° sensor coverage, perimeter digitization, mixed-traffic ultra-class (e.g., Komatsu 980, Caterpillar 798).
  - All editions retrofit onto any existing haul truck (no OEM-specific equipment).
- **Per-truck subscription / retrofit cost: NOT publicly disclosed.** Disclosure type: model/tiers = OFFICIALLY DISCLOSED; dollar amounts = NOT DISCLOSED. NEEDS follow-up for any per-truck or fleet contract $ from mining customer announcements.

### 7. ASI (Autonomous Solutions Inc.) — Mobius platform

- **Model = modular, OEM-agnostic feature-based software licensing (Mobius command & control).** Officially: customers enable features from remote-control (steer/brake/accelerate) up to full automation; license upgrades unlock autonomous capability incrementally. Source: asirobots.com/mobius (official).
- **Licensing mechanics (officially described):**
  - Modular feature modes — start with basic remote operation, unlock autonomy as needed (license upgrades per feature).
  - Client/server model — central server does heavy compute, thin field clients; enables large enterprise fleet deployments.
  - Fleet-size flexibility — one operator can run multiple vehicles across "thousands of miles"; licensing likely scales with fleet size / operational complexity.
  - Pilot-to-scale path — begin with small pilot, expand after validating efficiency.
- **Cost drivers (officially acknowledged, no $):** number of vehicles, level of autonomy / modules selected, site complexity + integration, technical support / customization.
- **Per-vehicle retrofit / licensing cost: NOT publicly disclosed.** Disclosure type: model = OFFICIALLY DISCLOSED; dollar amounts = NOT DISCLOSED. NEEDS follow-up for any per-vehicle kit cost from mining/ag/defense deployments.

### 8. General RaaS Economics for Construction Robotics (industry benchmarks)

> NOTE: Figures below are ANALYST / MARKET-BENCHMARK ESTIMATES (synthesized from 2026 industry data via Bing Copilot), NOT vendor-disclosed. Use as directional context, not quotes.

- **Typical RaaS monthly subscription rates (2026 market benchmarks):**
  - Entry-level / collaborative robots (simple tasks, light payload): **$1,000 – $2,500 / month**
  - Industrial-grade construction robots / AMRs: **$2,500 – $5,000 / month**
  - High-capacity / humanoid / advanced physical-AI multi-function robots: **$5,000 – $10,000+ / month**
  - Fees generally bundle installation, maintenance, software updates, technical support, remote monitoring.
  - Source: Bing Copilot synthesis of 2026 market data (ANALYST ESTIMATE).
- **Capital (outright purchase) cost benchmarks:** **$150k – $750k per robot**; bricklaying robots often **$400k – $600k**. Source: same (ANALYST ESTIMATE).
- **RaaS vs Purchase vs Lease (industry framing):**
  - RaaS = highest per-month cost BUT fastest payback when labor savings are large, uptime is critical, and capital is constrained; converts CapEx to OpEx; bundles maintenance/support; lowest upfront commitment.
  - Purchase = lowest 5-year total cost + strongest long-term ROI, but full CapEx + maintenance burden on owner.
  - Lease = middle ground.
  - Source: Bing Copilot synthesis (ANALYST framing).
- **Why RaaS/outcome-based fits construction (VC thesis):** "RaaS and outcome-based pricing fit construction better than CapEx. Subscription and per-m² / per-pile / per-scan contracts align with project budgets and risk, and are emerging as the dominant model." Source: Zacua Ventures — Construction Robotics Report 2026 (PDF; excerpt captured via search index — full PDF did not render, NEEDS direct read for more data points).
- **Payback justification:** driven by labor cost savings + schedule compression + rework reduction. Company-specific ROI anchors found: Dusty ~50k sq ft/project breakeven threshold + Jenco $80k direct savings; Built RPD 35 "up to 5x faster" foundations + 300+ piles/day with 2-person crew.
