<!-- markdownlint-disable-file -->
# Task Research: Autonomous Heavy Equipment for Excavation & Construction

Comprehensive analysis of autonomous and semi-autonomous heavy equipment automation for excavation, grading, hauling, surveying, and construction work. Covers all major OEMs, startups, products, pricing, business cases, and regulatory landscape.

## Task Implementation Requests

* Find all examples of automating heavy equipment for excavation/construction work
* Include links to products and solutions
* Include business cases and pricing structures
* Build a simple web app for viewing the analysis

## Scope and Success Criteria

* Scope: All commercially available and recently-announced autonomous/semi-autonomous heavy equipment — excavators, bulldozers, graders, dump trucks, compactors, drones, AI/CV systems, teleoperation, startups
* Assumptions: Market-facing products; includes both full autonomy and semi-autonomous (operator-assisted) solutions; excludes pure R&D not yet in commercial deployment
* Success Criteria:
  * All major OEMs covered (Caterpillar, Komatsu, Volvo, Hitachi, Liebherr, DEVELON/Hyundai, John Deere)
  * All key startups covered (Built Robotics, Exodigo, Dusty Robotics, Doxel, Pronto AI, ASI)
  * Pricing data included where available
  * Business cases with specific ROI data points
  * Web app built and deployed at workspace root

## Subagent Research Documents

.copilot-tracking/research/subagents/2026-06-29/autonomous-excavation-equipment.md
.copilot-tracking/research/subagents/2026-06-30/raas-pricing-deep-dive.md
.copilot-tracking/research/subagents/2026-06-30/oem-autonomy-roadmaps.md
.copilot-tracking/research/subagents/2026-06-30/company-status-verification.md
.copilot-tracking/research/subagents/2026-06-30/regulatory-safety-standards.md

## Deep-Dive Findings (2026-06-30 Follow-Up Research)

### CRITICAL: Company Status Changes (M&A and Shutdowns)

* **SafeAI Inc. — ACQUIRED by Pronto.ai** (completed 2025-07-15, Business Wire). Raised ~$59M total ($38M Series B Dec 2022). ASIL D safety tech folded into Pronto's multi-sensor premium tier. safeai.ai now redirects to pronto.ai.
* **Pronto AI — ACQUIRED by Atoms** (Travis Kalanick's physical-AI company, ex-CloudKitchens; closed ~Q1 2026, Atoms launched via TechCrunch 2026-03-13). Now anchors the "Atoms Mining" division. Deployments: 2M+ tons hauled at Heidelberg Materials' Lake Bridgeport quarry TX; 100+-truck global Heidelberg deal.
* **Scaled Robotics / Naska.AI — IN LIQUIDATION / SHUT DOWN.** Spanish entity registered as "Naska.ai S.L. (en Liquidación)"; appears on "Top 5 Tech Failures of 2025." Website residual.
* **Doxel "WELD" pivot — NOT CONFIRMED** (misattribution). Doxel repositioned to "Real-Time Construction Optimization"; data-center push (Stream Data Centers, Aug 2025). ~$56.5M raised, ~$3.9M revenue.

### NEW Major Startups (2024–2026)

* **Bedrock Robotics — THE standout new entrant.** Ex-Waymo founders (Boris Sofman). Emerged from stealth 2025-07-16 with $80M; then **$270M Series B (Feb 2026), $350M+ total, ~$1.75B valuation** (CapitalG, NVIDIA, Tishman Speyer, 8VC, NEA). "Operator" same-day reversible retrofit kit for excavators/dozers/loaders. 65,000+ cu yds mass excavation with Sundt Construction (Phoenix); Champion Site Prep, Zachry.
* **Gravis Robotics** — ETH Zurich spinout (2022). ~$23M round Nov 2025 (IQ Capital, Zacua Ventures, Holcim strategic). Retrofit "Rack" for excavators/loaders. **Powers DEVELON's "Real X" autonomous excavators.** Deployed 7 countries; Manchester Airport (Taylor Woodrow); Flannery plant-hire rental partnership.
* **FieldAI** — Irvine CA. **$405M raised (Aug 2025), ~$2B valuation** (Bezos, NVIDIA, Bill Gates, Khosla, BHP Ventures, Temasek). Physics-first robot foundation models for field/industrial/construction robots.

### NEW OEM Products & Roadmaps

* **John Deere 460 P-Tier Autonomous Articulated Dump Truck** (CES 2025, Jan 7) — flagship autonomous construction machine for quarry operations. Second-Gen Autonomy Kit (computer vision + AI + 16-camera pods). Factory-ready + retrofit paths. Stack: Blue River Technology + Bear Flag Robotics (2021). "SmartDetect" branding NOT confirmed in primary sources.
* **Caterpillar "Next Era of Autonomy in Construction"** (CES 2026, Jan 7) — autonomous Excavators, Loaders, Haul Trucks, Dozers, Compactors + Site Optimization (VisionLink/MineStar). Claims **Level 4 autonomy**. Luminar Iris LiDAR partner. To be spotlighted at CONEXPO 2026. Autonomous mining fleet: 11+ billion tonnes moved.
* **Caterpillar Cat 777 autonomous** — hit **1 million tons hauled** at Luck Stone Bull Run quarry (2025-07-15), aggregates-industry first.
* **Volvo CE TA15** — fully autonomous, battery-electric articulated hauler in the **TARA** line (Volvo Days 2024). Pilot/pre-commercial. Distinct from Volvo Autonomous Solutions (on-highway freight).
* **Komatsu iMC 3.0** — on new PC220LC-12/PC220LCi-12 excavators (bauma 2025 / Sept 2025); factory-integrated 3D boundary control.
* **Komatsu + EARTHBRAIN + TIER IV** (announced 2025-09-18) — autonomous HM400 ADT (40t) and HD785 rigid dump truck (94t). **Target: practical use by FY2027.**
* **DEVELON "Real X"** (bauma 2025) — autonomous crawler excavators: trenching, bulk earthwork, truck-loading. +30% output. Powered by Gravis Robotics. Concept-X → Concept-X2 → Real X lineage.
* **Liebherr "Autonomous Operations"** wheel loader — won bauma 2025 Innovation Award (Digitalisation).
* **Bobcat RogueX / RogueX2 / RogueX3** — all-electric autonomous concept loaders (concepts only).

### DISCLOSED Pricing (Deep-Dive)

* **Dusty Robotics (third-party disclosed, BRO Builder 2026):** $1,250/day prepaid | $18,000/mo unlimited quarterly | $15,000/mo unlimited annual | $6,000 one-time training. ROI breakeven ~50,000 sq ft/project. Lease/subscription only — does NOT sell robots. (Conflicting Robotomated figure: $6,000/mo.)
* **Propeller Aero (official):** AeroPoints processing $999/yr per group. Platform Annual Plan: 30 BYOD credits + 40 users + 4 TB storage + unlimited sites. Base platform $ and DirtMate unit cost not public.
* **Built Robotics (official model):** RPD 35 = Robot-as-a-Service, **per-pile pricing** (customized). 300+ piles/day with 2-person crew; "up to 5x faster." No public $ figure.
* **General RaaS benchmarks (analyst est.):** Entry $1,000–2,500/mo | Industrial $2,500–5,000/mo | Advanced $5,000–10,000+/mo. Outright purchase $150k–750k/robot. RaaS = highest monthly but fastest payback + CapEx→OpEx conversion.
* **Doxel, Exodigo, Pronto AI, ASI:** all RFQ/confidential — no public dollar figures.

### Regulatory Deep-Dive (Key Standards)

* **ISO 17757:2019** — "Earth-moving machinery and mining — Autonomous and semi-autonomous machine system safety" (ISO/TC 127/SC 2, reviewed 2024). THE key earthmoving-autonomy standard. Covers Autonomous Machine Operating Zone (AMOZ) with access control, object/obstacle detection + protective stop, risk-based functional safety. Explicitly extends to construction worksites. Excludes remote control (ISO 15817).
* **EU Machinery Regulation (EU) 2023/1230** — applies **2027-01-14**, repealing Machinery Directive 2006/42/EC. Directly addresses autonomous/AI machinery: Recital 12 names construction sites; Annex III §3.3.3 mandates enclosed zone OR obstacle-detection + automatic protective stop (EU mirror of ISO 17757 AMOZ). **Mandatory third-party (notified-body) conformity assessment for ML-based self-evolving safety functions** — self-certification not allowed.
* **OSHA** — No autonomous/robotics-specific standard; enforcement via General Duty Clause §5(a)(1) + existing 29 CFR 1926/1910. No autonomous-construction rulemaking evident.
* **SAE J3016** — on-road only; off-highway borrows Levels 0–5 informally; ISO 17757 ASAM framework governs off-road.
* **ANSI/ITSDF B56.5** (driverless AGVs, US counterpart to ISO 3691-4:2023); **ANSI B11** series incl. B11.26 functional safety.
* **Functional safety:** ISO 13849 (PL a–e, 4th ed 2023) + IEC 61508 (SIL 1–4); neither designed for self-evolving ML — gap EU 2023/1230 fills.
* **EU Product Liability Directive (EU) 2024/2853** — eases AI/software liability claims.

## Key Discoveries

### Market Size

* **$5.31B (2025) → $9.49B (2030) at 12.32% CAGR** (Mordor Intelligence)
* Semi-autonomous = 69.75% of 2024 revenue; fully autonomous growing at 17.83% CAGR
* Labor shortage (2.2M worker gap by 2026) is the #1 business driver

### Products Covered in Web App (27 products across 8 categories)

**Autonomous Excavators:** Built Robotics Exosystem, Built Robotics RPD 35, Cat Command, Volvo EC230, DEVELON semi-auto
**Autonomous Bulldozers:** Komatsu iMC 2.0, Cat Command for Dozing, Liebherr+Trimble factory integration
**Grade Control:** Trimble Earthworks, Topcon 3DMC, Hexagon/Leica iCON
**Autonomous Haulage:** Komatsu AHS (600+ trucks), Cat MineStar, Hitachi AHS, ASI Mobius, Pronto AI
**Compaction:** Caterpillar IC, Dynapac SEISMIC, Hamm HCQ Navigator
**Drone Surveying:** DJI Matrice 400 + Zenmuse L3, Skydio X10 + Dock, Propeller Aero + DirtMate
**Startups/AI:** Exodigo, Dusty Robotics, Doxel, John Deere CES 2025, Trimble Ecosystem

### Pricing Highlights

| Category | Entry Cost |
|----------|-----------|
| Grade control retrofit (Trimble/Topcon) | $15,000–$50,000 hardware + ~$5,000/yr software |
| Komatsu iMC dozer adder | $30,000–$80,000 |
| Cat Command dozer kit | $50,000–$200,000+ |
| AHS haul truck system | $500K–$1M+ per truck (enterprise) |
| DJI Matrice 350 RTK drone | ~$13,000 |
| DJI Zenmuse L2 LiDAR | ~$8,500 |
| Propeller Aero platform | ~$500–$1,500/month |
| Skydio X10 | ~$20,000+ |

### Web App Built

File: index.html (workspace root)
Size: ~94KB single-page app
Tabs: Products & Solutions (38 products) | Pricing Comparison (29 rows) | Business Cases | Startups & M&A | Market Analysis | Recent Developments (13 entries) | Regulatory
Deep-dive additions: M&A/status table, startup funding cards, ISO 17757 + EU Machinery Regulation 2023/1230 detail, concrete Dusty pricing, RaaS benchmarks, 11 new OEM/startup products (Cat Next Era, Komatsu iMC 3.0, John Deere 460 P-Tier, DEVELON Real X, Volvo TA15, Bedrock, Gravis, FieldAI, etc.)

## Selected Approach

Single-page HTML/CSS/JavaScript app with all data embedded. Dark-themed, mobile-responsive. Six navigation tabs covering all research dimensions. Product cards with filtering by category and full-text search. Pricing comparison table. ROI/business case cards. Market analysis with segment bars. Regulatory framework cards. All product links to vendor websites.

## References

* Mordor Intelligence: https://www.mordorintelligence.com/industry-reports/autonomous-construction-equipment-market
* Built Robotics: https://www.builtrobotics.com
* Caterpillar Command: https://www.cat.com/en_US/products/new/technology/command.html
* Komatsu: https://www.komatsu.com
* Hitachi CM AHS: https://www.hitachicm.com/global/en/solutions/solution-linkage/ahs/
* Trimble: https://www.trimble.com
* Topcon: https://topconpositioning.com/machine-control
* Hexagon/Leica: https://leica-geosystems.com
* Pronto AI: https://pronto.ai
* ASI Construction: https://asirobots.com/construction
* Dusty Robotics: https://www.dustyrobotics.com
* Propeller Aero: https://www.propelleraero.com
* Exodigo: https://www.exodigo.com
* Doxel: https://www.doxel.ai
* Skydio: https://www.skydio.com
* DJI Enterprise: https://enterprise.dji.com
* Volvo CE: https://www.volvoce.com
* DEVELON: https://www.develon-ce.com
