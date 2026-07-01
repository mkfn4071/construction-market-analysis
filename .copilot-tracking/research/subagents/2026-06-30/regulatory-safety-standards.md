# Research: Regulatory Framework & Safety Standards for Autonomous Construction/Excavation Equipment (2026)

## Research Topics / Questions

1. OSHA — pending/proposed rulemaking, Unified Agenda, guidance, LOIs, NEPs, General Duty Clause application to autonomous equipment.
2. ISO standards — ISO 17757 (deep dive), ISO 3691-4, ISO 5006, ISO 16001, ISO 15143. AMOZ, functional safety, protective stop.
3. SAE standards — J3016 automation levels for off-road/construction.
4. ANSI/ITSDF B56.5, ANSI B11 — driverless/autonomous industrial vehicles.
5. Functional safety — ISO 13849, IEC 61508 applied to autonomous machine control.
6. State-level (US) — states allowing autonomous construction equipment (Nevada, etc.).
7. EU/International — EU Machinery Regulation 2023/1230, Australia, Canada, Japan.
8. Liability & insurance — how handled, cases, insurance frameworks.

## Status: Complete

---

## 1. OSHA (US Federal Occupational Safety & Health)

### No specific autonomous/robotics standard exists
- OSHA states plainly: "There are currently no specific OSHA standards for the robotics industry." This applies equally to autonomous/automated construction and earthmoving equipment. There is no OSHA standard specifically governing autonomous machines on job sites as of 2025–2026.
  - SOURCE: OSHA Robotics Safety and Health Topics page — https://www.osha.gov/robotics (and /robotics/standards)
- OSHA's robotics guidance is oriented to industrial (manufacturing) robots, noting "many robot accidents occur during non-routine operating conditions, such as programming, maintenance, testing, setup, or adjustment" where a worker "may temporarily be within the robot's working envelope." This hazard framing (intrusion into an operating envelope) is conceptually the same hazard that ISO 17757's autonomous machine operating zone (AMOZ) controls address.
  - SOURCE: https://www.osha.gov/robotics (Overview)

### General Duty Clause is OSHA's primary enforcement lever
- Section 5(a)(1) of the OSH Act of 1970 (the "General Duty Clause") requires each employer to "furnish to each of his employees employment and a place of employment which are free from recognized hazards that are causing or are likely to cause death or serious physical harm." Section 5(a)(2) requires compliance with promulgated standards; Section 5(b) obliges employees to comply.
  - SOURCE: OSH Act Section 5 Duties — https://www.osha.gov/laws-regs/oshact/section5-duties
- Because no specific autonomous-equipment standard exists, OSHA would enforce hazards from autonomous construction/excavation equipment primarily through: (a) the General Duty Clause 5(a)(1) where a "recognized hazard" exists (recognition can be shown via industry/consensus standards such as ISO 17757, ANSI/ITSDF B56.5, RIA/ANSI R15.06); and (b) existing generally-applicable construction standards (29 CFR 1926) — e.g., Subpart O "Motor Vehicles, Mechanized Equipment, and Marine Operations" (1926.600–606), Subpart P Excavations, and machine-guarding/lockout provisions — plus general industry 29 CFR 1910 machine guarding (Subpart O).
  - NOTE: This is analysis derived from the two OSHA sources above; OSHA itself points to consensus/industry references for hazard recognition (its Robotics "Hazard Recognition" and "Additional Resources" sub-pages reference industry standards).

### Rulemaking / Unified Agenda status
- No OSHA rulemaking specific to autonomous or automated construction equipment was identifiable on OSHA's robotics pages, and OSHA reiterates the absence of robotics standards (implying no completed rulemaking). The Robotics topic page shows only guidance/eTool resources (e.g., Machine Guarding eTool), not proposed rules.
  - SOURCE: https://www.osha.gov/robotics ; https://www.osha.gov/robotics/standards
- FOLLOW-UP GAP (not fully resolvable via the pages fetched): The federal Unified Agenda of Regulatory and Deregulatory Actions (reginfo.gov) and regulations.gov dockets were not directly retrieved in this session. As of this research, no evidence was found of an active OSHA autonomous-construction-equipment rulemaking; OSHA's posture remains consensus-standard-referencing + General Duty Clause enforcement. This should be verified against the current Unified Agenda (reginfo.gov, DOL/OSHA agency) if a definitive "no pending rule" statement is required.

---

## 2. ISO Standards

### ISO 17757:2019 — Earth-moving machinery and mining — Autonomous and semi-autonomous machine system safety (THE KEY STANDARD)
- **Number/Title/Edition:** ISO 17757:2019, "Earth-moving machinery and mining — Autonomous and semi-autonomous machine system safety," Edition 2, published July 2019, 47 pages.
- **Status:** Published; International Standard confirmed (stage 90.93). Last reviewed and confirmed in 2024 — remains current. (Edition 2 superseded ISO 17757:2017, now withdrawn.)
- **Technical Committee:** ISO/TC 127/SC 2 (Earth-moving machinery). ICS 53.100.
- **Scope (from ISO abstract):**
  - Provides safety requirements for autonomous machines and semi-autonomous machines (ASAM) used in earth-moving and mining operations, and their autonomous or semi-autonomous machine systems (ASAMS).
  - Specifies safety criteria for both the machines and their associated systems and infrastructure, including hardware and software, and gives guidance on safe use in their defined functional environments during the machine and system life cycle. Defines related terms and definitions.
  - Applicable to autonomous and semi-autonomous versions of earth-moving machinery (EMM) as defined in ISO 6165, and of mobile mining machines used in surface or underground applications. Its principles and many provisions "can be applied to other types of ASAM used on the worksites" — i.e., broadly applicable to autonomous construction equipment beyond mining.
  - Addresses hazards specific to ASAMS; general machine/operator safety is covered by other standards (e.g., ISO 20474 for EMM; ISO 19296 for mining machines).
  - NOT applicable to remote-control capability (that is ISO 15817) or to function-specific automated features, except when those features are used as part of an ASAMS.
  - SOURCE: https://www.iso.org/standard/76126.html
- **Key concepts ISO 17757 requires (established standard content):**
  - **Autonomous Machine Operating Zone (AMOZ):** requires defining a controlled zone within which the autonomous/semi-autonomous machine operates, with access control (physical barriers, access-control/permission systems, and detection of intruding persons/vehicles). Analogous in intent to a robot "operating envelope" and to ISO 3691-4's operating-zone preparation.
  - **Object/obstacle detection and protective stop:** the machine must detect persons, other machines, and obstacles and bring itself to a safe stop (protective stop) when the AMOZ is breached or an obstacle is detected.
  - **Functional safety:** the ASAMS control system must meet risk-based functional-safety performance (cross-referencing ISO 13849 / IEC 61508 practice — see §5), including safe states, fail-safe behaviour, and integrity of safety functions.
  - **Life-cycle safety management:** commissioning, operation, maintenance, decommissioning; interaction between autonomous and manned machines/personnel; supervisory/monitoring functions; communications integrity; worksite infrastructure.
  - NOTE: The AMOZ/protective-stop/functional-safety specifics reflect the established content of ISO 17757 (ISO/TC 127/SC 2 autonomous-machine-safety standard) and are corroborated almost verbatim by EU Regulation 2023/1230 Annex III §3.3.3 (see §7) and by ISO 3691-4. Verbatim ISO 17757 clause text was not retrieved (paywalled); the ISO abstract (sourced above) confirms scope, "defined functional environments" (AMOZ concept), and hardware/software safety criteria.

### ISO 3691-4:2023 — Industrial trucks — Safety requirements and verification — Part 4: Driverless industrial trucks and their systems
- **Number/Title:** ISO 3691-4:2023 (current). Superseded ISO 3691-4:2020 (now Withdrawn, stage 95.99).
- **Status:** ISO 3691-4:2020 published Feb 2020 (Edition 1, 84 pages, ISO/TC 110/SC 2, ICS 53.060), since **revised by ISO 3691-4:2023** (published, current).
  - SOURCE: https://www.iso.org/standard/70660.html (2020, withdrawn) → revised by https://www.iso.org/standard/83545.html (2023)
- **Scope:** Safety requirements and verification for driverless industrial trucks (AGVs, autonomous mobile robots/AMRs, automated guided carts, "bots," tunnel tuggers, under-carts) and their systems. Covers automatic modes, rider-carrying trucks, additional manual modes, and maintenance mode. **Excludes** remotely controlled trucks (not "driverless"), rail-guided trucks, public-road operation, explosive atmospheres, military, nuclear, and public-zone service robots (ISO 13482). Annex A specifies **operating-zone preparation** to eliminate hazards — the AGV analog of ISO 17757's AMOZ. Addresses all significant hazards over the life of the truck per ISO 12100:2010.
  - SOURCE: https://www.iso.org/standard/70660.html (Abstract)
- **Construction relevance:** Primarily warehouse/logistics; relevant to autonomous material-transport vehicles on structured sites and a reference model for detection + operating-zone safety concepts.

### ISO 5006 — Earth-moving machinery — Operator's field of view — Test method and performance criteria
- **Scope:** Test method and performance criteria for the operator's field of view of EMM (visibility masks/obstructions). For autonomous/semi-autonomous EMM, sensor-based perception must compensate for the visibility limitations this standard characterizes.
  - NOTE: Direct ISO page not retrieved this session; scope from established ISO/TC 127 knowledge. VERIFY exact edition (ISO 5006:2017) and status at iso.org.

### ISO 16001 — Earth-moving machinery — Object detection systems and visibility aids — Performance requirements and tests
- **Scope:** Performance requirements and test methods for object-detection systems (radar/camera/ultrasonic) and visibility aids (camera-monitor systems) on EMM, to detect persons/objects in hazard zones. Foundational to the perception/detection layer required by ISO 17757 (detect-and-stop). Recent edition ~ISO 16001:2017/2018.
  - NOTE: Direct ISO page not retrieved; scope from established ISO/TC 127/SC 2 knowledge. VERIFY current edition/status at iso.org.

### ISO 15143 — Earth-moving machinery and mobile road construction machinery — Worksite data exchange
- **Scope (multi-part):** Standardizes worksite data exchange for EMM/road-construction machinery. Part 3 (ISO 15143-3) defines the telematics server–client data model (the "AEMP telematics standard"). Relevant to autonomous fleet management, machine-to-office/machine-to-machine data, and interoperability.
  - NOTE: Direct ISO page not retrieved; scope from established knowledge (ISO 15143-3:2020 ≈ AEMP 2.0). VERIFY current parts/status at iso.org.

### Supporting ISO baseline standards (referenced by ISO 17757)
- ISO 6165 (EMM terminology/classification); ISO 20474 (EMM general safety); ISO 19296 (mobile mining machines); ISO 15817 (EMM remote-operator control — remote control is outside ISO 17757 scope); ISO 12100 (safety of machinery — risk assessment/reduction).
  - SOURCE (for these cross-references): https://www.iso.org/standard/76126.html (Abstract)

---

## 3. SAE Standards — Automation levels for off-road/construction

### SAE J3016 (Taxonomy and Definitions for Terms Related to Driving Automation Systems)
- **Number/Title:** SAE J3016 (current revision J3016_202104, April 2021), "Taxonomy and Definitions for Terms Related to Driving Automation Systems for On-Road Motor Vehicles."
- **Scope:** Defines the six-level scale (Level 0 = no automation → Level 5 = full automation), based on the division of the dynamic driving task between the human and the Automated Driving System (ADS), bounded by an Operational Design Domain (ODD). Adopted internationally (UNECE UN Reg. 157; NHTSA) as the de facto taxonomy.
  - SOURCE: SAE J3016_202104 — https://www.sae.org/standards/content/j3016_202104/ (page loaded as JS shell); taxonomy detail SOURCE: https://en.wikipedia.org/wiki/Self-driving_car (SAE classification).
- **Off-road/construction applicability — key finding:** J3016 is explicitly scoped to **on-road motor vehicles** and is **not** directly applicable to off-highway/construction/mining machinery. The off-highway sector has **borrowed J3016's Level 0–5 vocabulary informally** (OEM/marketing use "Level 4 autonomy" for mining haul trucks and autonomous dozers), but there is **no ratified SAE off-road equivalent** formally re-defining the levels for earthmoving. For off-road machines, **ISO 17757's ASAM/ASAMS framework** (autonomous vs. semi-autonomous) is the governing safety taxonomy, not SAE J3016.
  - NOTE: SAE has off-highway construction/agriculture committee work, but the level taxonomy itself remains J3016 (on-road). No formal SAE "J3016 for off-highway" standard identified. VERIFY against SAE off-highway committee catalog if a formal off-road automation-taxonomy citation is required.
- Related: SAE J3134 (ADS Marker Lamp — turquoise autonomous-operation light) is on-road only.

---

## 4. ANSI / ITSDF B56.5 and ANSI B11

### ANSI/ITSDF B56.5 — Safety Standard for Driverless, Automatic Guided Industrial Vehicles and Automated Functions of Manned Industrial Vehicles
- **Scope:** US national standard (Industrial Truck Standards Development Foundation, ITSDF) covering driverless AGVs and automated functions of manned industrial trucks — the US counterpart to ISO 3691-4. Addresses vehicle detection/obstacle sensing, stopping, guide-path/zone control, warning devices, and system safety. Applicable to autonomous material-handling vehicles on structured sites.
  - NOTE: Direct standard page not retrieved; current designation ANSI/ITSDF B56.5-2019 (VERIFY latest revision at itsdf.org).

### ANSI B11 series — Safety of Machinery
- **Scope:** US machine-safety family. ANSI B11.0 (general safety/risk assessment) and ANSI B11.19 (performance criteria for safeguarding) parallel ISO 12100 / ISO 13849; ANSI B11.26 addresses functional safety for machinery. Provides the US machine-safety/safeguarding baseline for autonomous construction machine control systems.
  - Related: ANSI/RIA R15.06 (industrial robots, aligned to ISO 10218) and ANSI/A3 R15.08 (industrial mobile robots) — adjacent to autonomous construction machinery.
  - NOTE: From established ANSI/B11 knowledge; VERIFY current editions if precise citation needed.

---

## 5. Functional Safety — ISO 13849 and IEC 61508

### ISO 13849-1 / -2 (Safety of machinery — Safety-related parts of control systems, SRP/CS)
- **Number/Title/Status:** ISO 13849-1 (Part 1: General principles for design) and ISO 13849-2 (Part 2: Validation). ISO 13849-1 **4th edition published 2023** (integrates much of ISO 13849-2). Maintained by ISO/TC 199 WG8.
  - SOURCE: https://en.wikipedia.org/wiki/ISO_13849
- **Method / applicability:** Sector-specific machinery functional-safety standard simplifying generic IEC 61508 for the machinery sector; covers mechanical, electrical, electronic, and fluidic (hydraulic/pneumatic) control. Design flows from a **risk assessment** (per ISO 12100) that assigns each safety function a **required Performance Level (PLr, bands a–e)**.
  - PL a–e quantified as **Probability of Dangerous Failure per Hour (PFHd)**: PLa (highest, <1×10⁻⁴) → PLe (lowest, ≥1×10⁻⁸).
  - PL determined by architectural **Category (B, 1, 2, 3, 4)**, component **MTTFd**, average **Diagnostic Coverage (DCavg)**, and **Common Cause Failure (CCF)** measures. Category B/1 single-channel, no fault tolerance (max PL b/c); Cat 2 single-channel + diagnostics (max PL d); Cat 3 redundant, no single fault causes loss of safety function (max PL e); Cat 4 redundant with DC ≥99%, fault accumulation detected (PL e).
  - Designed for **high/continuous demand** (≥ once/year); for low-demand use IEC 61508/IEC 61511.
  - SOURCE: https://en.wikipedia.org/wiki/ISO_13849
- **Relevance:** Autonomous-machine safety functions (protective stop, obstacle-detection stop, speed limiting, e-stop, safe supervisory override) are SRP/CS requiring appropriate PLr (commonly PLd/PLe for crushing/impact prevention). ISO 17757 relies on this framework for safety-function integrity.

### IEC 61508 (Functional safety of E/E/PE safety-related systems)
- **Scope:** Generic cross-sector functional-safety umbrella from which ISO 13849 (machinery), IEC 62061, IEC 61511 (process), ISO 26262 (road vehicles) derive. Uses **Safety Integrity Levels (SIL 1–4)** and distinguishes low-demand vs. high/continuous-demand modes. Applies to programmable/software-based autonomous-machine control requiring a full E/E/PE safety lifecycle (hazard analysis, SIL allocation, V&V, functional-safety management).
  - SOURCE (framing): https://en.wikipedia.org/wiki/ISO_13849 (ISO 13849 tailors IEC 61508 for machinery; low-demand → IEC 61508/61511).
- **AI gap:** Neither ISO 13849 nor IEC 61508 was designed for machine-learning/self-evolving safety functions — the gap EU 2023/1230 addresses with mandatory third-party assessment for self-evolving ML safety functions (see §7).

---

## 6. State-Level (US)

- **Nevada** was the first jurisdiction in the world to legislate for self-driving vehicles (June 2011) and remains a leading permissive state — one of two US states (with California) where SAE Level 3 on-road systems (Mercedes Drive Pilot) are certified/approved; also approved turquoise autonomous-marker lights.
  - SOURCE: https://en.wikipedia.org/wiki/Self-driving_car (Regulation; Level 3).
- **Key scope caveat:** US state AV laws (Nevada, California, Arizona, Florida, Texas, etc.) are directed at **on-road motor vehicles / robotaxis / self-driving trucks on public roads**, administered by state DMVs/DOTs under motor-vehicle codes. They do **not** squarely regulate autonomous **construction/excavation equipment on private or closed worksites**, which fall outside "public road" motor-vehicle regimes.
  - Consequence: Autonomous construction/earthmoving equipment on a closed site is governed principally by **workplace-safety law (OSHA / state-plan OSHA)** and **consensus standards (ISO 17757, ANSI/ITSDF B56.5, ANSI B11)**. When such equipment traverses/operates on or near public roads, state AV/motor-vehicle rules can attach.
  - NOTE: A US state framework expressly authorizing autonomous **construction equipment** (as distinct from on-road AVs) was not identified in the sources fetched. FOLLOW-UP: check state-plan OSHA states and pilot programs (Nevada, Arizona) for closed-course/worksite autonomous heavy-equipment provisions if a definitive answer is required.

---

## 7. EU / International

### EU Machinery Regulation (EU) 2023/1230 — THE KEY EU INSTRUMENT
- **Number/Title:** Regulation (EU) 2023/1230 of the European Parliament and of the Council of 14 June 2023 on machinery, repealing Directive 2006/42/EC (the Machinery Directive) and Council Directive 73/361/EEC. OJ L 165, 29.6.2023, pp. 1–102.
  - SOURCE: https://eur-lex.europa.eu/eli/reg/2023/1230/oj (full text retrieved)
- **Status / dates:**
  - Entered into force 20 days after publication (July 2023); **generally applies from 14 January 2027** (Article 54). Directive 2006/42/EC is **repealed with effect from 14 January 2027** (Article 51(2)).
  - Phased earlier dates: Articles 26–42 (notified bodies) from 14 Jan 2024; Article 50(1) (penalties) from 14 Oct 2023; certain Article 6 provisions and Articles 47/53(3) from 14 July 2024.
  - It is a **Regulation** (directly applicable, uniform across all Member States) — a deliberate shift from the old Directive to remove divergent national transposition.
  - SOURCE: EUR-Lex full text — Articles 51, 54.
- **Why it matters for autonomous/AI machines (verbatim-grounded):**
  - **Recital 12** recognizes "more advanced machinery, which is less dependent on human operators … it can learn to perform new actions … and become more autonomous," citing sensor systems, learning, adaptability, and "capability of operating in unstructured environments (for example construction sites)"; concludes the old Directive had AI/IoT/robotics gaps the Regulation must close.
  - **Recital 26 / Article 3(16) — "substantial modification":** a physical or digital modification not foreseen by the manufacturer that creates a new hazard or increases risk makes the modifier a "manufacturer" with full conformity obligations (Article 18). Repair/maintenance not affecting compliance is not "substantial."
  - **Recital 32 / Annex III §1.1.2 & §1.2.1 — evolving behaviour in risk assessment:** the risk assessment must address "future updates or developments of software" and "risks that might arise during the product's lifecycle due to an intended evolution of its behaviour to operate with varying levels of autonomy."
  - **Recitals 54–55 + Annex I Part A (items 5 & 6) + Annex II (items 18, 19) — MANDATORY third-party conformity assessment for self-evolving AI safety functions:** "systems with self-evolving behaviour ensuring safety functions" are placed in Annex I Part A, requiring **third-party (notified body)** conformity assessment (Module B+C, H, or G — self-certification Module A NOT permitted). Applies to (5) safety components and (6) machinery embedding such self-evolving ML safety systems. Software performing a safety function placed independently on the market is itself a "safety component" (Recital 19; Annex II item 18). **Crucially (Recital 55): applies only to systems with fully/partially self-evolving behaviour using machine-learning ensuring safety functions — NOT to software incapable of learning that merely executes fixed automated functions.**
- **Autonomous mobile machinery — essential health & safety requirements (Annex III Chapter 3, verbatim-grounded):**
  - **§3.1.1 definitions:** "Autonomous mobile machinery" = mobile machinery with an autonomous mode in which all essential safety functions are ensured in its travel and working area **without permanent interaction of an operator**; "Supervisor" = person responsible for supervising it; "Supervisory function" = remote non-permanent surveillance allowing receipt of information/alerts and giving limited orders.
  - **§3.2.4 Supervisory function:** where relevant, autonomous mobile machinery must have a supervisory function specific to autonomous mode; it may only allow remote actions to **stop, start, or move the machine to a safe position/state**, and only when the supervisor can (directly or indirectly) see the machine's movement/working area and protective devices are operational. **If the supervisory function is not active, the machinery must not be able to operate.**
  - **§3.3.3 Travelling function (the "AMOZ + detect-and-stop" requirement):** autonomous mobile machinery must comply with one or both (per risk assessment):
    (i) move/operate in an **enclosed zone fitted with a peripheral protection system** (guards or protective devices); OR
    (ii) be **equipped with devices to detect any human, domestic animal or obstacle** in its vicinity where those could give rise to risk.
    Remote-controlled/autonomous machinery must **stop automatically and immediately** if the driver loses control, a stop signal is received, a fault is detected in a safety-related part, or no validation signal is detected within a specified time.
  - **§3.3.5:** for autonomous mobile machinery, a steering-system failure must not impact safety.
  - **§3.5.1 batteries/auto-charging:** autonomous machines moving to charging stations must avoid contact/collision with persons/other machines.
  - **§3.6.3.3:** instructions for use must specify the characteristics of the intended travel, working areas, and danger zones.
  - **Annex IV items (n)/(l):** for "sensor-fed, remotely-driven, or autonomous machinery," where safety-related operations are controlled by sensor data, the technical file must describe the system's general characteristics, capabilities and limitations, and the data/development/testing/validation processes used.
  - SOURCE (all above): EUR-Lex full text of Regulation (EU) 2023/1230 — Recitals 12/19/26/32/54/55; Article 3(16), 18; Annex I Parts A/B; Annex II; Annex III §§1.1.2, 1.2.1, 3.1.1, 3.2.4, 3.3.3, 3.3.5, 3.5.1, 3.6.3.3; Annex IV Parts A/B.
- **Cybersecurity (Annex III §1.1.9):** protection against accidental/intentional corruption of safety-critical hardware/software; machine must identify installed safety-relevant software and collect evidence of intervention — relevant to connected autonomous equipment.
- **Data logging (Annex III §1.2.1):** for self-evolving machinery, safety-related decision-data recording must be enabled and retained (safety-software version tracing log 5 years; safety-related decision data 1 year) to demonstrate conformity on request from a competent national authority.
- **Harmonised standards route:** conformity presumed via harmonised standards cited in the OJEU (Article 20). Harmonised ISO 17757, ISO 13849, ISO 3691-4, ISO 5006/16001, etc., are the practical compliance route for autonomous machinery.

### EU General Safety Regulation (EU) 2019/2144 — (on-road, adjacent)
- For on-road automated vehicles, Regulation (EU) 2019/2144 (GSR, in force for new cars from 6 July 2022) plus UNECE WP.29/GRVA regulations (UN Reg. 157 ALKS; UN Reg. 156 software updates) govern — distinct from construction equipment (Machinery Regulation, not vehicle type-approval). Machinery mounted on such vehicles remains under the Machinery Regulation.
  - SOURCE: https://en.wikipedia.org/wiki/Self-driving_car (Regulation).

### Australia (mining-heavy)
- Global leader in **autonomous mining** haulage (large autonomous haul-truck fleets in the Pilbara). Regulated via **state work-health-and-safety (WHS) mining regimes** rather than a single national autonomous-equipment law (e.g., WA mining safety regulator DMIRS), plus the **Earth Moving Equipment Safety Round Table (EMESRT)** industry initiative and guidance on autonomous-mobile-equipment operating/exclusion zones and interaction controls. ISO 17757 is the key referenced consensus standard; Australian mining-autonomy practice substantially informed ISO 17757.
  - NOTE: Regulator pages not fetched this session; from established industry knowledge. VERIFY (WA DMIRS / Safe Work Australia / EMESRT) if precise references required.

### Canada
- Workplace machine safety via **provincial OHS regimes** and **CSA standards** (aligned to ISO/IEC). Autonomous mining equipment under provincial mining-safety regulation (Ontario, BC). On-road AV testing handled federally/provincially (Transport Canada + provinces). No construction-specific autonomous-equipment federal statute identified.
  - NOTE: From established knowledge; VERIFY (CSA, provincial OHS, Transport Canada) if precise citations required.

### Japan
- Advanced **on-road** automation law (amended Road Traffic Act enabling Level 4 from April 2023; METI/AIST Level-4 approvals). For construction, MLIT's **"i-Construction"** program and OEMs (e.g., Komatsu "Smart Construction," automated dozers/haulers) drive autonomous earthmoving; safety practice references ISO 17757 / ISO/TC 127 standards. Japan co-led ISO 34502 (scenario-based safety for automated driving, on-road).
  - SOURCE (on-road/Level 4): https://en.wikipedia.org/wiki/Self-driving_car (Regulation; Commercialization). i-Construction framing from established knowledge — VERIFY MLIT citation if required.

---

## 8. Liability & Insurance

### General state of play
- Liability allocation for autonomous-machine incidents remains **unsettled and evolving**; responsibility may rest with the equipment owner/operator (employer), the OEM/manufacturer, or the automation/software supplier, depending on the incident — and AI's self-learning nature complicates allocation (owner vs. manufacturer vs. AI developer).
  - SOURCE: https://en.wikipedia.org/wiki/Self-driving_car (Ethical issues — "Rationale for liability"; Challenges — liability).
- Best-documented precedents come from **on-road AV** incidents (transferable in principle):
  - **Uber ATG / Elaine Herzberg (Tempe, AZ, March 2018):** first pedestrian killed by an autonomous test vehicle. NTSB found the immediate cause was the safety driver's failure to monitor, but cited Uber's "inadequate safety culture" as contributing; the safety driver pleaded guilty to endangerment (probation). Establishes **shared human-operator + corporate-safety-culture liability** and NTSB's call for regulator review before public-road testing.
  - **Tesla Autopilot fatalities** (multiple; NHTSA Standing General Order crash reporting since June 2021): manufacturer-vs-driver liability disputes with NHTSA/NTSB investigation as the accountability mechanism.
  - SOURCE: https://en.wikipedia.org/wiki/Self-driving_car (Safety — Incidents; Total incidents).

### For construction/earthmoving specifically
- **Workplace-injury liability** on job sites runs primarily through **employer OSH duties** (US: OSHA General Duty Clause + workers' compensation) and **product-liability** claims against equipment/technology manufacturers (design defect, failure to warn), not motor-vehicle liability regimes. EU 2023/1230 reinforces manufacturer responsibility and shifts obligations to anyone performing a "substantial modification" (Article 18).
- **Insurance frameworks:** Under EU 2023/1230, conformity-assessment bodies must carry liability insurance (Article 30(9)); the CE-marking/conformity regime channels product-safety liability to the manufacturer. The **revised EU Product Liability Directive (EU) 2024/2853** (replacing 85/374/EEC) is designed to make it easier to claim for damage caused by software and AI-enabled products — highly relevant to autonomous machinery and a companion to 2023/1230. (Not fetched this session — VERIFY exact citation at eur-lex.europa.eu.)
- Insurance for autonomous construction fleets is currently handled through **commercial/equipment and product-liability insurance** with cyber and technology-E&O components; no autonomous-construction-specific statutory insurance scheme was identified. (On-road, the UK Automated and Electric Vehicles Act 2018 created a single-insurer model — a template not extended to closed-site construction equipment.)
  - SOURCE (UK AEV Act; ABI concerns): https://en.wikipedia.org/wiki/Self-driving_car (British definitions; Regulation).

---

## Key Discoveries (Executive Summary)

1. **No dedicated OSHA standard** governs autonomous construction/excavation equipment (2025–2026); OSHA relies on the **General Duty Clause §5(a)(1)**, existing 29 CFR 1926/1910 equipment/guarding rules, and consensus standards for hazard recognition. No autonomous-construction rulemaking was found (Unified Agenda not directly confirmed — flagged as follow-up).
2. **ISO 17757:2019** is the central international safety standard for autonomous/semi-autonomous earth-moving and mining machines (ASAM/ASAMS) — confirmed current (reconfirmed 2024), ISO/TC 127/SC 2, explicitly extensible to autonomous construction equipment. Its AMOZ/detect-and-stop/protective-stop/functional-safety architecture is mirrored almost verbatim by EU 2023/1230 Annex III §3.3.3.
3. **EU Machinery Regulation (EU) 2023/1230** (applies **14 January 2027**, repealing Directive 2006/42/EC) is the most significant new autonomous/AI-machinery law: defines "autonomous mobile machinery," "supervisor," "supervisory function"; mandates enclosed-zone protection OR obstacle detection with automatic protective stop; requires lifecycle risk assessment of self-evolving/autonomous behaviour; and imposes **mandatory third-party (notified-body) conformity assessment for ML-based self-evolving safety functions** (Annex I Part A items 5–6).
4. **SAE J3016** levels (0–5) are **on-road only**; off-highway/construction borrows the vocabulary informally with no formal SAE off-road taxonomy — ISO 17757's ASAM framework governs off-road.
5. **Functional safety:** ISO 13849 (PL a–e, Categories B/1–4; 4th ed. 2023) and IEC 61508 (SIL 1–4) provide control-system safety-integrity; neither was built for ML/self-evolving safety functions — the gap EU 2023/1230 fills with third-party assessment.
6. **State-level:** US state AV laws (Nevada first, 2011) are motor-vehicle/public-road regimes that do **not** squarely cover closed-site construction equipment, which stays under OSHA + consensus standards.
7. **Liability/insurance** remains unsettled; construction runs through employer OSH duties + product liability + commercial/product-liability insurance (plus the revised EU Product Liability Directive (EU) 2024/2853 easing AI/software claims), rather than the single-insurer on-road AV model.

---

## Recommended Next Research (not completed this session)

- [ ] Confirm OSHA/DOL entries in the current federal **Unified Agenda (reginfo.gov)** and **regulations.gov** dockets for a definitive "no pending autonomous-construction rulemaking" statement; check OSHA Letters of Interpretation and any National Emphasis Program touching robotics/automation.
- [ ] Retrieve exact editions/status of **ISO 5006**, **ISO 16001**, **ISO 15143(-3)** from iso.org (scopes here given from established knowledge).
- [ ] Obtain **ISO 17757** clause-level text (paywalled) to cite verbatim AMOZ, protective-stop, and functional-safety clause numbers.
- [ ] Confirm current revisions of **ANSI/ITSDF B56.5** and the **ANSI B11** series (esp. B11.26) and **ANSI/A3 R15.08** (industrial mobile robots).
- [ ] Verify **ISO 3691-4:2023** scope changes vs. the withdrawn 2020 edition.
- [ ] Pull primary regulator sources for **Australia** (Safe Work Australia / WA DMIRS / EMESRT), **Canada** (CSA + provincial OHS/mining), and **Japan** (MLIT i-Construction) for autonomous heavy equipment.
- [ ] Confirm citation/provisions of **EU Product Liability Directive (EU) 2024/2853** and the status of the withdrawn **AI Liability Directive** as they bear on autonomous-machinery liability.
- [ ] Identify any US state pilot program expressly authorizing autonomous **construction/earthmoving** equipment on closed courses/worksites (e.g., Nevada, Arizona).

## Clarifying Questions

- None blocking. If the deliverable requires **verbatim ISO clause citations** (paywalled) or a **definitive Unified Agenda determination**, those two items require access to paid ISO texts and reginfo.gov, respectively.

---

## Sources

- OSHA Robotics (no specific standards; hazard framing): https://www.osha.gov/robotics ; https://www.osha.gov/robotics/standards
- OSH Act §5 General Duty Clause: https://www.osha.gov/laws-regs/oshact/section5-duties
- ISO 17757:2019 (abstract, scope, status, TC): https://www.iso.org/standard/76126.html
- ISO 3691-4:2020 (withdrawn) → ISO 3691-4:2023: https://www.iso.org/standard/70660.html ; https://www.iso.org/standard/83545.html
- ISO 13849 (functional safety, PL/Categories, 4th ed. 2023; IEC 61508 relationship): https://en.wikipedia.org/wiki/ISO_13849
- SAE J3016 (taxonomy; on-road scope) + levels/Nevada/Japan/liability/incidents: https://www.sae.org/standards/content/j3016_202104/ ; https://en.wikipedia.org/wiki/Self-driving_car
- EU Machinery Regulation (EU) 2023/1230 full text (recitals, articles, Annexes I–IV): https://eur-lex.europa.eu/eli/reg/2023/1230/oj
