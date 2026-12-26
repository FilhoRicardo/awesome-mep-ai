# Awesome MEP AI

> A curated list of open-source repositories, AI tools and companies for MEP / M&E engineering: Mechanical / HVAC, Electrical, Plumbing, BMS, BIM / Revit and Building Energy.

**🔎 Searchable, filterable directory + free weekly Monday digest → [mepairadar.com](https://mepairadar.com)**

Every entry is vetted by hand and carries plain-English notes on what it does, concrete MEP use cases, how hard it is to adopt for each discipline, how to try it, and the honest catch. Past issues: [Substack archive](https://mepairadar.substack.com).

**24 vetted tools** (14 with a public source-code license, 10 proprietary commercial) · Last verified: **2026-12-26**

## Contents

- [Mechanical / HVAC](#mechanical--hvac) (4)
- [Electrical](#electrical) (4)
- [Plumbing](#plumbing) (2)
- [BMS & Controls](#bms--controls) (4)
- [BIM / Revit & Open BIM](#bim--revit--open-bim) (8)
- [Building Energy](#building-energy) (1)
- [Other](#other) (1)
- [Overview table](#overview-table)
- [Contribute / Submit a Tool](#contribute--submit-a-tool)
- [Sponsor](#sponsor)

## Overview table

| Tool | Primary discipline | Type | License | GitHub stars | Last pushed |
| --- | --- | --- | --- | ---: | --- |
| [OpenReynolds (InviscidAI)](#1-openreynolds-inviscidai) | Mechanical / HVAC | Open source | MIT | 224 | 2026-12-16 |
| [HVAKR](#2-hvakr) | Mechanical / HVAC | Commercial | Proprietary | — | — |
| [Design Master AeroBIM (HVAC for Revit, with AI assistant link)](#3-design-master-aerobim-hvac-for-revit-with-ai-assistant-link) | Mechanical / HVAC | Commercial | Proprietary | — | — |
| [Design Master ElectroBIM MCP Server](#4-design-master-electrobim-mcp-server) | Electrical | Commercial | Proprietary | — | — |
| [pandapower](#5-pandapower) | Electrical | Open source | BSD-3-Clause | 1,351 | 2026-12-17 |
| [Design Master AquaBIM (Plumbing for Revit, with AI assistant link)](#6-design-master-aquabim-plumbing-for-revit-with-ai-assistant-link) | Plumbing | Commercial | Proprietary | — | — |
| [pandapipes](#7-pandapipes) | Plumbing | Open source | BSD-3-Clause | 254 | 2026-12-08 |
| [Brick Schema](#8-brick-schema) | BMS & Controls | Open source | BSD-3-Clause | 421 | 2026-12-13 |
| [Clockworks Analytics](#9-clockworks-analytics) | BMS & Controls | Commercial | Proprietary | — | — |
| [BIMwright rvt-mcp](#10-bimwright-rvt-mcp) | BIM / Revit & Open BIM | Open source | Apache-2.0 | 213 | 2026-12-18 |
| [pyRevitMEP](#11-pyrevitmep) | BIM / Revit & Open BIM | Open source | GPL-3.0 | 82 | 2026-10-01 |
| [IfcOpenShell](#12-ifcopenshell) | BIM / Revit & Open BIM | Open source | LGPL-3.0 | 3,080 | 2026-12-18 |
| [EnergyPlus-MCP (LBNL)](#13-energyplus-mcp-lbnl) | Building Energy | Open source | BSD-style (LBNL) | 136 | 2026-12-16 |
| [MEPdetect (hosted YOLOplan)](#14-mepdetect-hosted-yoloplan) | Electrical | Commercial | AGPL-3.0 | 37 | 2026-08-21 |
| [Bimrock AI (Autotag)](#15-bimrock-ai-autotag) | BIM / Revit & Open BIM | Commercial | Proprietary | — | — |
| [IFClite](#16-ifclite) | BIM / Revit & Open BIM | Open source | MPL-2.0 | 544 | 2026-12-23 |
| [ProtoForge](#17-protoforge) | BMS & Controls | Open source | MIT | 366 | 2026-12-23 |
| [Horizun Revit MCP](#18-horizun-revit-mcp) | BIM / Revit & Open BIM | Open source | Apache-2.0 | 122 | 2026-12-21 |
| [Monta AI](#19-monta-ai) | BIM / Revit & Open BIM | Commercial | Proprietary | — | — |
| [OpenConstructionDesign](#20-openconstructiondesign) | Other | Open source | AGPL-3.0 | 303 | 2026-12-25 |
| [bim-skills](#21-bim-skills) | BIM / Revit & Open BIM | Open source | MIT | 97 | 2026-12-19 |
| [Endra AI](#22-endra-ai) | Electrical | Commercial | Proprietary | — | — |
| [AutoMEP](#23-automep) | Mechanical / HVAC | Commercial | Proprietary | — | — |
| [Smart Building DataHub](#24-smart-building-datahub) | BMS & Controls | Commercial | Proprietary | — | — |

## Mechanical / HVAC

### 1. [OpenReynolds (InviscidAI)](https://github.com/InviscidAI/OpenReynolds)

> ⭐ **Top Pick of the Week, Edition #1**

**Link:** https://github.com/InviscidAI/OpenReynolds · **Type:** Open-source GitHub repo (with optional paid hosted service)

- **Disciplines:** Mechanical/HVAC, CFD, Building Energy, Plumbing
- **Open source vs. commercial:** Open source, MIT License. Self-hosting is free (you pay your own compute and model tokens). Optional hosted workspace: Starter $20/mo (5 full-depth studies), Pro $50/mo (15), Max $150/mo (50), Enterprise on request; 30-day trial requires a card.
- **GitHub:** ⭐ 224 stars · License: MIT · Last pushed: 2026-12-16 · Latest release: v0.6.0 (2026-12-01)
- **Related:** [hosted app](https://app.tryreynolds.com) · [docs](https://tryreynolds.com/docs) · [pricing](https://tryreynolds.com/pricing) · [validation](https://tryreynolds.com/validation)

**What it is:** An open-source AI agent that takes a plain-English description of an airflow, cooling, heating or water problem, builds and runs a real OpenFOAM CFD case, and returns the numbers, figures and the full case files. The README says the solvers are validated against 88 published experiments.

**Why MEP engineers should care:**

- Room comfort and heating checks: e.g. the README's example of a 1.5 kW radiator under a window in a 4 x 5 m room and whether the far corner gets warm.
- Duct and pipe pressure-drop or flow-split checks on fittings, manifolds and bends, using an STL/STEP file or a description.
- External airflow studies such as wind at pedestrian height around a building, before committing to a specialist CFD consultant.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Asking the question is easy, but judging whether the mesh, turbulence model and boundary conditions are right still needs CFD literacy. |
| Electrical | N/A | No electrical-specific workflow. |
| Plumbing | Moderate | Can run pipe/manifold pressure-drop and water cases, but results need the same CFD sanity checks. |
| BMS | N/A | Not a controls or BMS tool. |
| CS/BIM Dev | Easy | pip install, CLI, Python SDK and an MCP server for Claude Code/Cursor; comfortable for anyone who uses a terminal. |

**How to try it:** Browser: https://app.tryreynolds.com. Local: pip install openreynolds && openreynolds login (or openreynolds config to use your own model key) && openreynolds. Local solving needs Docker (openreynolds --local) or your own OpenFOAM (openreynolds --native); Python 3.10+.

**The catch:** It needs an LLM (Reynolds' own, Anthropic, OpenAI or local via Ollama), and local runs need Docker or OpenFOAM. The hosted trial needs a card and auto-renews. The README itself warns a converged run can look right and be wrong: the two-reviewer check (--review) is off by default, and 'openreynolds verify' needs several mesh resolutions. Treat outputs as engineering support, not a stamped result.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 2. [HVAKR](https://www.hvakr.com/)

**Link:** https://www.hvakr.com/ · **Type:** Commercial web app

- **Disciplines:** Mechanical/HVAC, Building Energy
- **Open source vs. commercial:** Commercial SaaS. Pricing page: Solo $240/mo monthly or $200/mo billed yearly (1 seat, 14-day trial); Team $960/mo monthly or $800/mo billed yearly (3 seats, extra seats $80/$67 per month, 30-day trial); Enterprise custom.

**What it is:** A cloud HVAC design tool that takes floor plans, uses AI/OCR to detect spaces, applies ASHRAE/ACCA defaults, and calculates heating and cooling loads and airflows.

**Why MEP engineers should care:**

- Speed up early-stage space takeoff and load calculations from PDF floor plans.
- Keep basis-of-design assumptions visible and editable, starting from ASHRAE 90.1/62.1 tables.
- Export project data and gbXML (Team plan) to feed downstream energy models.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Browser-based, ASHRAE-default workflow aimed at mechanical designers; no install. |
| Electrical | N/A | HVAC-focused. |
| Plumbing | N/A | HVAC-focused. |
| BMS | N/A | Design tool, not controls. |
| CS/BIM Dev | Easy | No setup; data/gbXML export on Team plan for handoff. |

**How to try it:** https://www.hvakr.com/ - Start a Free Trial (14 days Solo, 30 days Team).

**The catch:** Pricey for individuals (from $200/mo billed yearly) and US-standards oriented (ASHRAE/ACCA); check suitability for CIBSE/Irish/EU workflows. Fully cloud-based, so project data lives on their servers.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 3. [Design Master AeroBIM (HVAC for Revit, with AI assistant link)](https://www.designmaster.biz/mechanical)

**Link:** https://www.designmaster.biz/mechanical · **Type:** Commercial Revit add-in

- **Disciplines:** Mechanical/HVAC, BIM/Revit
- **Open source vs. commercial:** Commercial. Dedicated license $500 per seat/year ($50/month); floating license $2,000 per seat/year. 14-day free trial, no credit card.

**What it is:** A Revit add-in for HVAC design whose product page says it links an AI assistant like Claude to the open Revit model, so you describe a change and it builds it in Revit.

**Why MEP engineers should care:**

- HVAC design and ductwork work inside Revit without leaving the model.
- Use plain-English instructions to an AI assistant to make model changes.
- Part of a Design Master Revit family that also covers electrical (ElectroBIM) and plumbing (AquaBIM).

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Runs inside Revit, which most mechanical teams already use; trial is free. |
| Electrical | N/A | Use ElectroBIM instead. |
| Plumbing | N/A | Use AquaBIM instead. |
| BMS | N/A | Design tool. |
| CS/BIM Dev | Easy | Standard Revit add-in install; AI link via MCP. |

**How to try it:** https://www.designmaster.biz/mechanical - Download Free Trial.

**The catch:** Windows/Revit only. The MCP page describes the Design Master MCP server for ElectroBIM and FireBIM and setup via a form; confirm AeroBIM's AI/MCP access is included before buying.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 23. [AutoMEP](https://automep.app/)

**Link:** https://automep.app/ · **Type:** Commercial browser-based AI drafter for AutoCAD & Revit MEP

- **Disciplines:** Mechanical/HVAC, Electrical, Plumbing, BIM/Revit
- **Open source vs. commercial:** Commercial (proprietary). 7-day free trial, paid plans from $39/month, cancel anytime.

**What it is:** A 100% browser-based AI drafting agent for MEP engineers and CAD drafters: upload an AutoCAD DWG or Revit RVT file, describe layout or revision changes in plain English, and download a native edited DWG/RVT (plus PDF) after an automated self-review pass.

**Why MEP engineers should care:**

- Automates repetitive multi-discipline drafting edits — ceiling diffusers/grilles, lighting grids, smoke detectors, receptacles, panels/homeruns, duct/pipe/conduit routing, legends, tagging, and sheet annotations — with zero plugin install.
- Places new geometry on AIA/NCS National CAD Standard layers (e.g., `M-DUCT-SUPP`) or matches an office's existing CAD layer standards and xrefs without binding.
- Runs a separate AI review pass checking clearances (walls, doors/swings, room tags, diffusers) and returns native DWG/RVT files ready for engineer sign-off.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Browser upload + plain-English instructions for diffusers, grilles, dampers, and duct routing with no CAD macros or installs. |
| Electrical | Easy | Handles ceiling lighting grids, smoke detectors, receptacles, panels, and homeruns directly on DWG/RVT plans. |
| Plumbing | Easy | Supports pipe routing, valves, slope annotations, and fixture labels directly on uploaded drawings. |
| BMS | N/A | CAD/BIM drafting automation tool, not a BMS or controls platform. |
| CS/BIM Dev | Easy | Zero local install or Revit/AutoCAD plugin maintenance; outputs native DWG/RVT files. |

**How to try it:** Upload a test DWG or RVT directly at https://automep.app/ (7-day free trial; paid plans start at $39/month).

**The catch:** Cloud-hosted drafting requires uploading project DWG/RVT files (check client NDA/security rules), focuses on drafting/layout rather than stamped engineering calculations, and complex revisions still require careful CAD/BIM QA.

<sub>Verified 2026-12-25 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## Electrical

### 4. [Design Master ElectroBIM MCP Server](https://www.designmaster.biz/mcp)

**Link:** https://www.designmaster.biz/mcp · **Type:** Commercial Revit add-in + MCP server

- **Disciplines:** Electrical, BIM/Revit, AI/MCP
- **Open source vs. commercial:** Commercial. ElectroBIM: dedicated license $2,500 per seat/year ($250/month); floating $10,000 per seat/year. Free trial with no expiration date. MCP pricing not stated separately on the MCP page.

**What it is:** An MCP server that lets AI assistants like Claude work directly in Revit through ElectroBIM, Design Master's electrical design add-in for single-line diagrams and calculations.

**Why MEP engineers should care:**

- Delegate repetitive electrical Revit tasks such as circuiting devices, correcting panel schedules and tagging.
- Review equipment and circuits, move panels and flag overloaded distribution equipment through natural language.
- Keep single-line diagrams and calculations synchronised inside Revit.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | N/A | Electrical tool. |
| Electrical | Moderate | Familiar Revit environment, but you must learn to prompt and always double-check AI edits. |
| Plumbing | N/A | Electrical tool. |
| BMS | N/A | Design tool. |
| CS/BIM Dev | Moderate | MCP setup goes through a Design Master form rather than a self-serve install. |

**How to try it:** https://www.designmaster.biz/mcp - 'Start your free trial' form to be set up with the Design Master MCP.

**The catch:** Expensive per seat, Windows/Revit only. Design Master's own blog (8 Dec 2026) quotes users saying AI output must be double-checked like a junior teammate's work.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 5. [pandapower](https://github.com/e2nIEE/pandapower)

**Link:** https://github.com/e2nIEE/pandapower · **Type:** Open-source GitHub repo

- **Disciplines:** Electrical
- **Open source vs. commercial:** Open source, BSD 3-Clause License.
- **GitHub:** ⭐ 1,351 stars · License: BSD-3-Clause · Last pushed: 2026-12-17

**What it is:** A Python library for modelling and analysing electric power networks (load flow, short circuit and more), built on pandas and compatible with MATPOWER/PYPOWER case formats.

**Why MEP engineers should care:**

- Model building or campus distribution networks and run load-flow studies in Python.
- Check voltage drops and loadings when adding EV chargers, PV or heat pumps.
- Automate repetitive network studies from spreadsheets instead of point-and-click tools.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | N/A | Electrical tool. |
| Electrical | Moderate | Needs basic Python/pandas skills and manual network modelling; no GUI. |
| Plumbing | N/A | Electrical tool. |
| BMS | N/A | Not a controls tool. |
| CS/BIM Dev | Easy | pip install pandapower; tutorials runnable on Binder in the browser. |

**How to try it:** Browser tutorials: https://mybinder.org/v2/gh/e2nIEE/pandapower/master?filepath=tutorials . Local: pip install pandapower

**The catch:** Aimed at power-system analysis rather than building code calculations (e.g. IEC/NEC cable sizing or panel schedules); no graphical interface.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 14. [MEPdetect (hosted YOLOplan)](https://mepdetect.com)

**Link:** https://mepdetect.com · **Type:** Commercial web app (hosted version of open-source DynMEP/YOLOplan)

- **Disciplines:** Electrical, Mechanical/HVAC, Plumbing, Takeoff
- **Open source vs. commercial:** Commercial hosted service: Basic $0 (5 drawings/month), Professional $49/month (14-day trial, card required), Enterprise custom. The underlying YOLOplan repo is open source under AGPL-3.0.
- **GitHub ([DynMEP/YOLOplan](https://github.com/DynMEP/YOLOplan)):** ⭐ 37 stars · License: AGPL-3.0 · Last pushed: 2026-08-21 · Latest release: v1.1.0 (2026-08-06)

**What it is:** A web tool that detects and counts symbols on electrical, HVAC and plumbing drawings (PDF or images), traces circuits on vector PDFs, and exports counts to Excel, CSV or JSON with an annotated sheet to check.

**Why MEP engineers should care:**

- Speed up symbol counts (outlets, switches, diffusers, fixtures) for estimates or QA checks.
- Get circuit netlists from vector electrical PDFs.
- Self-host or customise detection with the open-source YOLOplan code.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Upload a sheet in the browser; no install. |
| Electrical | Easy | Upload a sheet in the browser; circuit tracing on vector PDFs. |
| Plumbing | Easy | Upload a sheet in the browser. |
| BMS | N/A | Drawing takeoff tool. |
| CS/BIM Dev | Moderate | Self-hosting YOLOplan needs Python, and useful results need trained MEP symbol weights. |

**How to try it:** https://mepdetect.com - upload a sheet, no sign-up needed to try. Open source: git clone https://github.com/DynMEP/YOLOplan.git

**The catch:** Accuracy depends on drawing quality and symbol similarity; the vendor publishes no accuracy figure. DWG/DXF must be plotted to PDF. Stored files are not encrypted at rest per its FAQ. AGPL-3.0 on the repo matters for hosted derivatives.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 22. [Endra AI](https://www.endra.ai/)

**Link:** https://www.endra.ai/ · **Type:** Commercial AI MEP design automation platform

- **Disciplines:** Electrical, Mechanical/HVAC, BIM/Revit
- **Open source vs. commercial:** Commercial (proprietary enterprise SaaS; demo-led rollout across the US, UK, EU, and Middle East; no public self-serve pricing).

**What it is:** A Stockholm-based AI MEP engineering automation platform (backed by $75M in funding and piloted by firms including AtkinsRéalis, Ramboll, Buro Happold, Hoare Lea, and AFRY) that turns firm design standards into Playbooks and uses AI agents to generate Revit-synced MEP models, calculations, schedules, and documentation.

**Why MEP engineers should care:**

- Endra Power Studio is live for Electrical: automates unit placement, circuiting, cable and equipment sizing, routing, single-line diagrams, panel/cable/equipment schedules, load calculations, and BOMs.
- Playbooks and Typical Rooms capture firm-specific standards so one designed room replicates across hundreds of similar rooms while preserving institutional knowledge.
- Native Revit sync (workset-aware with revert controls), ISO 27001 / SOC 2 Type II / Cyber Essentials+ / GDPR compliance, and explicit no-training commitment on customer input models.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Hard | Mechanical/HVAC (heating, cooling, ventilation routing, energy modeling, and calculations) is listed as ETA 2027, not live yet. |
| Electrical | Moderate | Purpose-built for electrical engineers with native Revit sync, though encoding firm Playbooks and regional standards requires upfront onboarding. |
| Plumbing | Hard | Plumbing module is marked 'To be announced' with no live release yet. |
| BMS | N/A | Focused on MEP design automation, sizing, and Revit deliverables rather than BMS controls. |
| CS/BIM Dev | Easy | Cloud platform with native Revit sync and structured Playbook configuration; no custom plugin coding needed. |

**How to try it:** Request a live demo via https://www.endra.ai/ (rolling out across US, UK, EU, and Middle East).

**The catch:** Only Electrical (Endra Power Studio) is live today — Mechanical/HVAC is ETA 2027 and Plumbing is TBA. Enterprise demo-gated sales with no self-serve trial or public pricing.

<sub>Verified 2026-12-25 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## Plumbing

### 6. [Design Master AquaBIM (Plumbing for Revit, with AI assistant link)](https://www.designmaster.biz/plumbing)

**Link:** https://www.designmaster.biz/plumbing · **Type:** Commercial Revit add-in

- **Disciplines:** Plumbing, BIM/Revit
- **Open source vs. commercial:** Commercial. Dedicated license $500 per seat/year ($50/month); floating license $2,000 per seat/year. 14-day free trial, no credit card.

**What it is:** A Revit plumbing design add-in whose product page says it connects an AI assistant like Claude to your open Revit model: you describe the work and it does the modeling.

**Why MEP engineers should care:**

- Plumbing design work inside Revit.
- Describe pipe routing or layout changes in plain English and have them modelled.
- Same vendor and interface as the electrical and HVAC Revit tools.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | N/A | Plumbing tool. |
| Electrical | N/A | Plumbing tool. |
| Plumbing | Easy | Works inside Revit; free 14-day trial. |
| BMS | N/A | Design tool. |
| CS/BIM Dev | Easy | Standard Revit add-in install. |

**How to try it:** https://www.designmaster.biz/plumbing - Download Free Trial.

**The catch:** Windows/Revit only. Plumbing coverage is newer per Design Master's blog; confirm it handles your local plumbing code (e.g. Irish/UK standards) before relying on it.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 7. [pandapipes](https://github.com/e2nIEE/pandapipes)

**Link:** https://github.com/e2nIEE/pandapipes · **Type:** Open-source GitHub repo

- **Disciplines:** Plumbing, Mechanical/HVAC, Building Energy
- **Open source vs. commercial:** Open source, BSD 3-Clause License.
- **GitHub:** ⭐ 254 stars · License: BSD-3-Clause · Last pushed: 2026-12-08

**What it is:** A Python pipe-flow calculation library that complements pandapower, aimed at multi-energy grids, in particular heat and gas networks.

**Why MEP engineers should care:**

- Simulate pressure and flow in district heating, LTHW/CHW distribution or gas pipe networks.
- Couple thermal/fluid networks with electrical networks modelled in pandapower.
- Script parametric what-if studies on pipe sizing and pump duties.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Useful for hydronic/district networks but requires Python. |
| Electrical | N/A | Only relevant when coupling with pandapower. |
| Plumbing | Moderate | Pipe-flow capable, but oriented to heat/gas networks rather than building drainage or domestic water sizing. |
| BMS | N/A | Not a controls tool. |
| CS/BIM Dev | Easy | pip install pandapipes; Binder tutorials in browser. |

**How to try it:** Browser tutorials: https://mybinder.org/v2/gh/e2nIEE/pandapipes/master?filepath=tutorials . Local: pip install pandapipes

**The catch:** No GUI; building-services plumbing specifics (fixture units, drainage gradients) are not its focus.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## BMS & Controls

### 8. [Brick Schema](https://github.com/BrickSchema/Brick)

**Link:** https://github.com/BrickSchema/Brick · **Type:** Open-source GitHub repo (metadata standard)

- **Disciplines:** BMS, Building Energy
- **Open source vs. commercial:** Open source, BSD 3-Clause License.
- **GitHub:** ⭐ 421 stars · License: BSD-3-Clause · Last pushed: 2026-12-13

**What it is:** An open schema for describing building equipment, sensors and their relationships as a graph, so BMS data can be understood consistently across buildings and software.

**Why MEP engineers should care:**

- Standardise BMS point naming and relationships across a portfolio before analytics or AI projects.
- Make fault detection and energy analytics portable between buildings.
- Reference ASHRAE Guideline 36 examples included in the repo.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Hard | Requires understanding ontologies/RDF and mapping BMS points. |
| Electrical | N/A | Mainly BMS/controls metadata. |
| Plumbing | N/A | Mainly BMS/controls metadata. |
| BMS | Moderate | Controls engineers know the equipment, but tagging points into Brick takes time and tooling. |
| CS/BIM Dev | Moderate | pip install brickschema and RDFLib examples; graph/SPARQL concepts needed. |

**How to try it:** Docs: https://brickschema.org/ . Local: pip install brickschema

**The catch:** It is a schema, not an application: value comes only after points are mapped, which is manual effort.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 9. [Clockworks Analytics](https://clockworksanalytics.com/)

**Link:** https://clockworksanalytics.com/ · **Type:** Commercial platform

- **Disciplines:** BMS, Building Energy
- **Open source vs. commercial:** Commercial. No public pricing found on the homepage (demo-led: 'Get a demo').

**What it is:** A fault detection and diagnostics (FDD) platform that analyses BMS trend data to find equipment faults and control issues, estimates avoidable energy cost, and offers an AI chat assistant ('Sprocket') plus MCP access for Claude.

**Why MEP engineers should care:**

- Prioritise BMS faults such as simultaneous heating/cooling or failed schedules by avoidable cost.
- Support energy audits by separating control-sequence fixes from capital projects.
- Query building diagnostics through an AI assistant via MCP.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Findings are HVAC-centric, but interpreting and acting on them needs controls knowledge. |
| Electrical | N/A | HVAC/BMS analytics. |
| Plumbing | N/A | HVAC/BMS analytics. |
| BMS | Moderate | Needs BMS trend data integration and point mapping before diagnostics run. |
| CS/BIM Dev | Moderate | MCP/AI access available; integration is vendor-led. |

**How to try it:** https://clockworksanalytics.com/ - request a demo.

**The catch:** Enterprise product with no self-serve trial or public price; needs good-quality BMS data.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 17. [ProtoForge](https://github.com/suoten/ProtoForge)

**Link:** https://github.com/suoten/ProtoForge · **Type:** Open-source GitHub repo (protocol simulator & MCP server)

- **Disciplines:** BMS, Electrical, Mechanical/HVAC
- **Open source vs. commercial:** Open source, MIT License. Free to run locally via Docker or Python (`protoforge-sim`).
- **GitHub:** ⭐ 366 stars · License: MIT · Last pushed: 2026-12-23 · Latest release: v1.22.7 (2026-12-23)
- **Related:** [docs](https://protoforge.jjtt.net/)

**What it is:** A zero-hardware simulator for 39 building and industrial protocols—including BACnet, Modbus TCP/RTU, OPC-UA, IEC 61850, IEC 60870-5-104, and DNP3—with 138+ device templates, 9 fault injections, record-and-replay, and a built-in MCP server for AI agents.

**Why MEP engineers should care:**

- Spin up virtual BACnet controllers, Modbus power meters, and IEC 61850 relays on a laptop to test BMS graphics, FDD rules, and energy dashboards before site commissioning.
- Inject realistic field faults (stuck sensors, drift, noise, intermittent disconnects, packet loss) and replay recorded site traffic to catch brittle BMS/SCADA logic offline.
- Connect Claude or Cursor via the built-in MCP server to generate virtual plant devices, poll live registers, and triage protocol/word-order issues without touching live building hardware.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Useful for simulating AHU/chiller BACnet points during commissioning, but requires Docker or Python setup. |
| Electrical | Moderate | Strong Modbus meter and IEC 61850 SCL/ICD simulation; needs familiarity with register maps and Docker. |
| Plumbing | N/A | Focused on controls, BMS, and electrical/industrial fieldbus protocols. |
| BMS | Easy | One Docker command launches a web UI with ready-made BACnet and Modbus device templates. |
| CS/BIM Dev | Easy | Clean Docker/pip install (`pip install "protoforge-sim[mcp]"`) with CLI assertions and CI support. |

**How to try it:** `docker run -d --name protoforge -p 8000:8000 -e PROTOFORGE_ADMIN_PASSWORD=admin -v protoforge-data:/app/data suoten/protoforge:latest` or `pip install "protoforge-sim[mcp]" && protoforge demo`.

**The catch:** Simulates protocol communication and point data rather than physical thermodynamics—it will not model actual airflow or heat transfer, and default demo credentials should never be exposed on a shared network.

<sub>Verified 2026-12-23 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 24. [Smart Building DataHub](https://bimdance.io/?id=data-hub)

**Link:** https://bimdance.io/?id=data-hub · **Type:** Commercial web platform for BAS/BMS design (with a companion Revit plugin)

- **Disciplines:** BMS, BIM/Revit, Mechanical/HVAC
- **Open source vs. commercial:** Commercial (proprietary, BIMdance Limited). No self-serve trial and no public pricing on bimdance.io; access starts with a demo request. In an August 2026 Revit Add-ons interview, CEO Aleksandr Sutyagin said the annual subscription, covering the cloud platform and the Revit plugin, is 1,500 USD per user per year.
- **Related:** [demo](https://booking.bimdance.io/) · [company](https://bimdance.io/) · [interview](http://revitaddons.blogspot.com/2026/08/exclusive-interview-with-bimdance-ceo.html) · [youtube](https://www.youtube.com/@bimdance)

**What it is:** A browser-based platform from BIMdance for pre-construction building automation (BAS/BMS) design. It keeps controllers, field devices, and equipment in one structured model and generates control schematics, point lists, wiring diagrams, and bills of materials, with Brick Schema and Project Haystack tagging. The submitter says an AI draft can start from HVAC equipment in a Revit model; that AI step is not described on the public product page.

**Why MEP engineers should care:**

- Design the controls system once in the browser instead of keeping point lists, schematics, and BOMs in separate Excel, Visio, and PDF files, so a change can flow through the deliverables.
- Produce point lists, wiring diagrams, and bills of materials from the same model, and tag the data with Brick Schema and Project Haystack for later operations use.
- Use the companion BIMdance Control Design Revit plugin, which the site describes as bi-directionally synced with DataHub, to place devices and calculate cable routes and lengths inside Revit.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Useful when HVAC equipment is the starting point for controls design, but it is a BAS workflow rather than HVAC sizing, and there is no self-serve trial. |
| Electrical | Moderate | Wiring diagrams and cable schedules are relevant to controls wiring, but this is not an electrical power-design tool and adoption still starts with a vendor demo. |
| Plumbing | N/A | Built for building automation design, not plumbing systems. |
| BMS | Moderate | Aimed at BAS engineers designing point lists, schematics, and wiring in the browser, but new users cannot try it without a demo and team onboarding. |
| CS/BIM Dev | Moderate | Browser platform plus a Revit plugin for model sync and cable routing; no public API or self-serve docs were found. |

**How to try it:** Open https://bimdance.io/?id=data-hub and use Request a Demo, which goes to https://booking.bimdance.io/. There is no self-serve trial.

**The catch:** The public site does not describe the AI draft. The submitter says that AI draft needs a Revit model today, and that drafting from PDF specifications and drawings is planned for March 2027. There is no self-serve trial or public price list on bimdance.io; onboarding starts with a demo. Revit 2024–2027 support and a library of over 1,000 products are submitter claims, not stated on the public page.

<sub>Verified 2026-12-26 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## BIM / Revit & Open BIM

### 10. [BIMwright rvt-mcp](https://github.com/bimwright/rvt-mcp)

**Link:** https://github.com/bimwright/rvt-mcp · **Type:** Open-source GitHub repo

- **Disciplines:** BIM/Revit, AI/MCP, Mechanical/HVAC, Electrical, Plumbing
- **Open source vs. commercial:** Open source, Apache-2.0 License.
- **GitHub:** ⭐ 213 stars · License: Apache-2.0 · Last pushed: 2026-12-18 · Latest release: v2.6.0 (2026-12-17)

**What it is:** A local MCP gateway that connects AI clients (Claude, Codex and others) to a running Autodesk Revit 2022-2027 session so they can query, audit and edit model elements, views, sheets and schedules.

**Why MEP engineers should care:**

- Audit MEP models in plain English, e.g. find elements missing parameters or check warnings.
- Batch-edit parameters, build schedules and compute quantity takeoffs.
- Export models to IFC, gbXML, NWC or PDF for coordination and energy workflows.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Installer is simple, but safe use means reviewing AI edits and starting in read-only mode. |
| Electrical | Moderate | Same as mechanical: easy to query, care needed for edits. |
| Plumbing | Moderate | Same as mechanical: easy to query, care needed for edits. |
| BMS | N/A | Revit modelling tool. |
| CS/BIM Dev | Easy | Windows Setup .exe or PowerShell installer configures MCP clients. |

**How to try it:** Download RvtMcp.Setup from https://github.com/bimwright/rvt-mcp/releases/latest, close Revit, run it and pick Revit versions and AI apps.

**The catch:** Windows desktop Revit only (not Revit Viewer). The README notes the Setup .exe is not code-signed. AI agents can modify models, so use --read-only and checkpoints on live projects.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 11. [pyRevitMEP](https://github.com/CyrilWaechter/pyRevitMEP)

**Link:** https://github.com/CyrilWaechter/pyRevitMEP · **Type:** Open-source GitHub repo (pyRevit extension)

- **Disciplines:** BIM/Revit, Mechanical/HVAC, Plumbing, Electrical
- **Open source vs. commercial:** Open source, GPL-3.0 License.
- **GitHub:** ⭐ 82 stars · License: GPL-3.0 · Last pushed: 2026-10-01

**What it is:** A free extension for pyRevit that adds a MEP tab to Revit with tools for creating, checking, managing and exporting MEP elements.

**Why MEP engineers should care:**

- Check spaces vs rooms and copy room data to spaces for load calculations.
- Batch-create systems, dependent views and worksets, and create pipe types from CSV.
- Move airflow data between spaces and terminals and export multiple IFC files.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Ribbon buttons inside Revit once pyRevit is installed. |
| Electrical | Easy | Ribbon buttons inside Revit; some tools are MEP-generic. |
| Plumbing | Easy | Ribbon buttons inside Revit; includes pipe type tools. |
| BMS | N/A | Revit modelling tool. |
| CS/BIM Dev | Easy | Enable via pyRevit Package Manager or git clone into extensions folder. |

**How to try it:** Install pyRevit, then pyRevit > Extensions > Enable pyRevitMEP.

**The catch:** Requires pyRevit and Revit on Windows. Some tools sit under a 'Lab' menu (experimental). GPL-3.0 matters if you redistribute modified code.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 12. [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell)

**Link:** https://github.com/IfcOpenShell/IfcOpenShell · **Type:** Open-source GitHub repo

- **Disciplines:** BIM/Revit, Open BIM
- **Open source vs. commercial:** Open source, LGPL-3.0 (library); ecosystem tools vary, e.g. Bonsai is GPL-3.0-or-later.
- **GitHub:** ⭐ 3,080 stars · License: LGPL-3.0 · Last pushed: 2026-12-18

**What it is:** The main open-source library and geometry engine for reading, writing and converting IFC building models, with a Python API and tools such as IfcConvert, IfcTester (IDS checking) and the Bonsai Blender add-on.

**Why MEP engineers should care:**

- Extract MEP elements, properties and quantities from IFC models without Revit.
- Check delivered IFC models against information requirements using IDS via IfcTester.
- Convert IFC to other formats for coordination or downstream simulation.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Hard | Python scripting needed; Bonsai GUI helps but has a learning curve. |
| Electrical | Hard | Python scripting needed for most workflows. |
| Plumbing | Hard | Python scripting needed for most workflows. |
| BMS | N/A | Not a controls tool. |
| CS/BIM Dev | Easy | pip install ifcopenshell. |

**How to try it:** GUI: Bonsai for Blender (https://bonsaibim.org/). Scripting: pip install ifcopenshell

**The catch:** A toolkit rather than an end-user app; results depend on IFC export quality from authoring tools.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 15. [Bimrock AI (Autotag)](https://bimrock.ai/)

**Link:** https://bimrock.ai/ · **Type:** Commercial Revit add-in

- **Disciplines:** BIM/Revit, Mechanical/HVAC, Electrical, Plumbing
- **Open source vs. commercial:** Commercial. Autotag: $49/month (1 named user); firms/studios $199/month (5 licenses); Enterprise custom. 60-day free trial, no credit card.

**What it is:** A Revit-native AI add-in that automates MEP annotation (Autotag places and tidies duct, pipe and other tags), with an automated MEP layout/routing product (RapidDesign) shown as in development.

**Why MEP engineers should care:**

- Tag a whole floor of MEP services in one run.
- Tidy overlapping tags and leaders on plans and sections.
- Reduce documentation time on Revit MEP deliverables.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Revit add-in with default profiles. |
| Electrical | Easy | Revit add-in with default profiles. |
| Plumbing | Easy | Revit add-in with default profiles. |
| BMS | N/A | Documentation tool. |
| CS/BIM Dev | Easy | Standard Revit add-in install. |

**How to try it:** https://bimrock.ai/ - Download free trial (Revit 2023-2027 on Windows).

**The catch:** Annotation only for now; RapidDesign is in development. Uses cloud processing and needs Revit on Windows. Tag placement still needs checking against office standards.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 16. [IFClite](https://github.com/LTplus-AG/ifc-lite)

**Link:** https://github.com/LTplus-AG/ifc-lite · **Type:** Open-source GitHub repo (WebGPU viewer, TypeScript SDK, CLI & MCP server)

- **Disciplines:** BIM/Revit, Mechanical/HVAC, Electrical, Plumbing
- **Open source vs. commercial:** Open source, MPL-2.0 License. Free to use via the hosted browser viewer, CLI, TypeScript SDK, or self-hosted server.
- **GitHub:** ⭐ 544 stars · License: MPL-2.0 · Last pushed: 2026-12-23 · Latest release: server-v5.0.1 (2026-12-22)
- **Related:** [live app](https://www.ifclite.com/) · [docs](https://ifclite.dev/)

**What it is:** A browser-first, client-side IFC toolkit powered by a Rust/WASM core and WebGPU renderer for parsing, viewing, querying, editing, validating, and exporting IFC2X3, IFC4/4X3, and IFC5 models—complete with a TypeScript SDK, CLI, and MCP server.

**Why MEP engineers should care:**

- Open large federated MEP IFC models straight in the browser with zero installs or cloud uploads, alongside point clouds (LAS/LAZ, E57) and DXF underlays.
- Run automated model completeness, IDS validation, and element quantity checks on HVAC, electrical, and plumbing IFC exports via CLI (`npx @ifc-lite/cli info model.ifc --json`) or AI agents via MCP.
- Geometry uses an exact-arithmetic CSG kernel verified element-by-element against IfcOpenShell, giving BIM teams a fast web/Node alternative to Python-only IFC pipelines.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Easy | Drag-and-drop IFC inspection in the browser at ifclite.com needs zero setup. |
| Electrical | Easy | Browser viewer opens electrical IFC exports and point clouds immediately. |
| Plumbing | Easy | Inspect pipework and sanitary IFC models in the browser with no desktop BIM seat. |
| BMS | Moderate | Viewing IFC asset tags is easy; extracting structured BMS point metadata needs the CLI or SDK. |
| CS/BIM Dev | Easy | Modular npm packages (`@ifc-lite/sdk`, `@ifc-lite/cli`), Rust/WASM core, and MCP server. |

**How to try it:** https://www.ifclite.com/ (drag-and-drop live WebGPU viewer) or `npx @ifc-lite/cli info model.ifc --json`.

**The catch:** WebGPU rendering requires a modern browser (Chrome, Edge, or recent Safari/Firefox); editing and headless automation require Node.js/TypeScript rather than Python.

<sub>Verified 2026-12-23 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 18. [Horizun Revit MCP](https://github.com/HorizunGroup/horizun-revit-mcp)

**Link:** https://github.com/HorizunGroup/horizun-revit-mcp · **Type:** Open-source GitHub repo (Revit add-in & MCP server, with optional commercial Pro edition)

- **Disciplines:** BIM/Revit, Mechanical/HVAC, Electrical, Plumbing
- **Open source vs. commercial:** Community edition is open source under Apache-2.0 (110 tools, free). Optional commercial Pro edition (152 tools) and sister MCPs for Navisworks, Civil 3D, Power BI, and MS Project are offered via Horizun Hub.
- **GitHub:** ⭐ 122 stars · License: Apache-2.0 · Last pushed: 2026-12-21 · Latest release: v6.0.0 (2026-11-23)
- **Related:** [website](https://horizunhub.com/) · [course](https://horizunhub.com/en/academy/revit-mcp-pro-advanced/)

**What it is:** A signed, local-only Revit 2023–2027 add-in and MCP server (110 Community tools) where every typed model write runs as a dry run first with a confirmation token and is read back after commit so the AI agent only reports success when the model matches.

**Why MEP engineers should care:**

- Safer AI-assisted Revit edits: mandatory dry-run rehearsal plus post-commit read-back catches silent Revit API failures before an agent claims a batch change succeeded.
- Automate repetitive MEP model audits, parameter population, sheet creation, and view tagging directly from Claude Desktop, Claude Code, Codex, or ChatGPT without sending models to external servers.
- Signed Windows user-level installer requires no admin rights and keeps models, prompts, and telemetry completely local.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Windows installer is straightforward, but connecting an MCP client and supervising dry-run writes takes initial practice. |
| Electrical | Moderate | Good for panel/fixture parameter audits and sheet batching once the MCP client is wired up. |
| Plumbing | Moderate | Same guided dry-run workflow for schedules, tagging, and QA checks inside Revit. |
| BMS | N/A | Revit BIM authoring and audit tool. |
| CS/BIM Dev | Easy | Signed installer, Apache-2.0 source, and clean stdio/.mcpb registration for Claude and Codex. |

**How to try it:** https://github.com/HorizunGroup/horizun-revit-mcp/releases/latest - Download `horizun-mcp-<version>-setup.exe` for Revit 2023–2027 on Windows and run `horizun_health`.

**The catch:** Windows + Autodesk Revit 2023–2027 only. Some advanced batch/automation tools (42 of 152) are reserved for the paid Pro edition, and every AI edit still requires engineering review on live project models.

<sub>Verified 2026-12-23 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 19. [Monta AI](https://www.monta.ai/)

**Link:** https://www.monta.ai/ · **Type:** Commercial Revit add-in (spatial AI assistant)

- **Disciplines:** BIM/Revit, Open BIM, Mechanical/HVAC, Electrical
- **Open source vs. commercial:** Commercial (proprietary). Free early access / Revit add-in trial; no public self-serve pricing yet.

**What it is:** A commercial Revit-native spatial AI assistant (founded 2024 by Omar Maher and Mohamed El-Geish) that reads drawings, specs, and firm standards to generate and update editable LOD 300/350 Revit models with IFC export. Its December 2026 MEP release updates air, fire alarm, lighting, and power automatically when architectural walls move, with human-in-the-loop approval before changing the model.

**Why MEP engineers should care:**

- Re-coordinates air, fire alarm, lighting, and power automatically after late architectural layout changes (like splitting an open office into meeting rooms) instead of manual rework.
- Checks layouts against project specs and building codes (e.g., ADA, IBC, IRC) and optimizes lighting options for lowest wattage meeting a 500 lux target.
- Works natively with a firm's own Revit templates, family libraries, and linked models, asks for engineer sign-off before applying edits, and exports to Revit or IFC.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Natural-language edits inside Revit are approachable, but HVAC coverage is early (air distribution shown; heating/cooling demos still upcoming) and requires engineering review. |
| Electrical | Moderate | Handles lighting wattage/lux checks, fire alarm, and power layout updates in Revit with code checks, though firm families and standards still need setup. |
| Plumbing | Hard | Plumbing and sprinkler workflows are not live yet (announced as upcoming demos). |
| BMS | N/A | Focused on Revit/IFC spatial design and coordination, not controls or BMS point mapping. |
| CS/BIM Dev | Easy | Native Revit workflow using existing templates and family libraries with IFC export; no custom scripting required. |

**How to try it:** Request or download the free early-access Revit add-in via https://www.monta.ai/ (contact@monta.ai).

**The catch:** Very early for MEP specifically — only air, fire alarm, lighting, and power are shown so far, while plumbing, sprinklers, heating/cooling, and full clash coordination are still upcoming. Proprietary/closed-source with no public pricing yet.

<sub>Verified 2026-12-23 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

### 21. [bim-skills](https://github.com/chuongmep/bim-skills)

**Link:** https://github.com/chuongmep/bim-skills · **Type:** Open-source AI agent skills library for BIM & AEC

- **Disciplines:** BIM/Revit, Open BIM, Mechanical/HVAC, Building Energy, BMS, AI/MCP
- **Open source vs. commercial:** Open-source under MIT license (free).
- **GitHub:** ⭐ 97 stars · License: MIT · Last pushed: 2026-12-19 · Latest release: v0.10.2 (2026-12-19)
- **Related:** [article](https://chuongmep.com/posts/2026-12-19-BIM-Skills-For-AI-Agents)

**What it is:** A curated open-source collection of 140+ modular Agent Skills that packages BIM team workflows — IFC querying/editing, IDS authoring, clash detection, QA/QC audits, ISO 19650 BEPs, MEP sizing, energy analysis, and COBie/IoT/BMS handover — for Claude Code, Codex, Cursor, Gemini CLI, Copilot, and OpenCode.

**Why MEP engineers should care:**

- Includes dedicated `analysis` (MEP sizing, building energy, embodied carbon) and `operations` (COBie, FM asset registers, digital twins, IoT/BMS) skill plugins alongside Revit/AutoCAD/Bonsai modeling skills.
- Standardizes repetitive BIM coordination tasks — clash triage (`/coordination:clash-run`), scored QA/QC checks (`/coordination:qaqc-check`), IDS validation, and IFC summaries (`/data:ifc-summary`).
- Works across every major AI coding agent via the open Agent Skills format with one-command installation (`npx skills add chuongmep/bim-skills`).

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Skills give structured MEP sizing and energy workflows, but engineers still need to run a supported AI agent (Claude Code, Cursor, or Claude Desktop). |
| Electrical | Moderate | Useful for Revit/IFC QA checks, clash triage, and schedule-Excel round trips once installed in an agent. |
| Plumbing | Moderate | Strong fit for clash coordination, IDS compliance checks, and COBie handover prep. |
| BMS | Moderate | Operations plugin covers COBie, FM asset registers, and IoT/BMS handover workflows, though live BMS protocol integration requires separate connectors. |
| CS/BIM Dev | Easy | One-line `npx skills add chuongmep/bim-skills` or shell installer; MIT-licensed Markdown skills are trivial to customize for firm standards. |

**How to try it:** Run `npx skills add chuongmep/bim-skills` (or install via Claude Code `/plugin marketplace add chuongmep/bim-skills`), or download `<skill>.zip` from https://github.com/chuongmep/bim-skills/releases/latest.

**The catch:** Skills guide an AI agent's methodology and scripts rather than acting as a standalone GUI app — output accuracy still depends on the underlying LLM, local Python/IFC tools, and engineering sign-off.

<sub>Verified 2026-12-25 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## Building Energy

### 13. [EnergyPlus-MCP (LBNL)](https://github.com/LBNL-ETA/EnergyPlus-MCP)

**Link:** https://github.com/LBNL-ETA/EnergyPlus-MCP · **Type:** Open-source GitHub repo

- **Disciplines:** Building Energy, Mechanical/HVAC, AI/MCP
- **Open source vs. commercial:** Open source, BSD-3-Clause-style LBNL license (GitHub reports NOASSERTION).
- **GitHub:** ⭐ 136 stars · License: BSD-style (LBNL) · Last pushed: 2026-12-16 · Latest release: v0.3.0 (2026-12-08)

**What it is:** An open-source Model Context Protocol server from Lawrence Berkeley National Laboratory that lets AI assistants load, inspect, modify and simulate EnergyPlus building energy models.

**Why MEP engineers should care:**

- Ask an AI assistant to inspect zones, constructions, schedules and HVAC topology in an IDF model.
- Run parametric changes (envelope, HVAC, loads) and simulations through natural language.
- Generate plots and HVAC system diagrams from simulation results.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Needs EnergyPlus modelling knowledge to judge AI edits. |
| Electrical | N/A | Energy modelling tool. |
| Plumbing | Moderate | Service hot water is part of EnergyPlus, but plumbing design itself is not covered. |
| BMS | N/A | Simulation, not controls. |
| CS/BIM Dev | Easy | Prebuilt Docker image; paste config into Claude Desktop/Cursor. |

**How to try it:** docker pull ghcr.io/lbnl-eta/energyplus-mcp:0.3.0, then point your MCP client at it (config in README).

**The catch:** Requires Docker and an MCP client. Default build targets EnergyPlus 26.2.0. Research-grade (v0.3.0); AI-made model edits still need engineer review.

<sub>Verified 2026-12-18 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## Other

### 20. [OpenConstructionDesign](https://github.com/datadrivenconstruction/OpenConstructionDesign)

**Link:** https://github.com/datadrivenconstruction/OpenConstructionDesign · **Type:** Open-source CAD-BIM editor with native MCP server & CLI

- **Disciplines:** Open BIM, BIM/Revit, Mechanical/HVAC, Electrical, Plumbing, AI/MCP
- **Open source vs. commercial:** Open-source under AGPL-3.0 (free desktop builds for Windows/macOS/Linux, browser demo, CLI, and local MCP server).
- **GitHub:** ⭐ 303 stars · License: AGPL-3.0 · Last pushed: 2026-12-25 · Latest release: v2.1.1 (2026-12-25)
- **Related:** [website](https://openconstructiondesign.com/) · [demo](https://openconstructiondesign.com/demo/)

**What it is:** A free, offline-capable open-source CAD-BIM editor where engineers and AI agents share the exact same 144 modeling tools via a built-in assistant, local MCP server (HTTP or stdio), CLI, Lua, or Python. Supports full IFC2X3/IFC4/IFC4.3 round-trip plus DWG, DXF, PDF, XLSX, BCF, and IDS.

**Why MEP engineers should care:**

- Models MEP building elements natively — ducts, pipes, cable carriers, fixtures, and detailed plant rooms (insulated pipes, flanged valves, pump sets, heat pumps, buffer vessels) — without proprietary BIM license lock-in.
- Let an AI agent draft or audit a model over MCP (`ddc mcp stdio` or HTTP on port 47621) or CLI (`ddc run` / `ddc check`) with human preview-and-Apply control.
- Round-trip IFC2X3/4/4.3 models alongside DWG/DXF drawings, PDF sheets, and XLSX quantity/estimate workbooks from a single `.ddc` project file.

**Day-to-day difficulty:**

| Role | Rating | Why |
| --- | --- | --- |
| Mechanical/HVAC | Moderate | Browser demo and desktop installers make it easy to test plant room and duct modeling, though adopting a new CAD-BIM editor outside Revit takes adjustment. |
| Electrical | Moderate | Supports cable carriers, fixtures, and automated sheet/schedule export, but lacks built-in electrical load/circuiting calculation engines. |
| Plumbing | Moderate | Handles pipe runs, valves, and fixtures with IFC/DWG export; hydraulic sizing still needs external calculation tools. |
| BMS | N/A | CAD-BIM geometry authoring and IFC exchange tool rather than controls or BMS point engineering. |
| CS/BIM Dev | Easy | Clean local MCP server (`ddc mcp stdio`), CLI, Lua, and Python hooks all driving the same 144-tool catalog. |

**How to try it:** Try instantly in the browser at https://openconstructiondesign.com/demo/ or download the desktop/CLI release at https://github.com/datadrivenconstruction/OpenConstructionDesign/releases/latest.

**The catch:** AGPL-3.0 copyleft license requires care before embedding in proprietary SaaS; still young compared to mature Revit MEP libraries and lacks built-in ASHRAE/IEC engineering calculation solvers.

<sub>Verified 2026-12-25 · [Full listing on mepairadar.com](https://mepairadar.com)</sub>

## Contribute / Submit a Tool

Know an open-source repo, AI tool or company that MEP engineers should know about?

- Open a pull request adding it to this list, or suggest it in an issue on this repository.
- Or submit it through the directory form: [https://mepairadar.com/?action=submit](https://mepairadar.com/?action=submit).

Every submission is checked before it is listed: the link must be live, and stars, licenses and features are only stated when verified.

## Sponsor

Support MEP AI Radar as a **Founding Sponsor for €60/month** (first 10 sponsors): [https://mepairadar.com/?action=sponsor](https://mepairadar.com/?action=sponsor).

---

*MEP AI Radar is an independent community resource for MEP / M&E engineers.*
