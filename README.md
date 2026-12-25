# Heat-Partitioned Relief Catch for Liquid Ammonia with a Freezing-Brine Dryness Bed

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Industrial Extreme Environments](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=industrial-extreme-environments)

---

### Why We Invented This Technology
Docket: open problem #12503 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Overfilled or boiling ammonia vessels can push liquid through relief valves, producing dense toxic clouds. This invention is an always-open, near-atmospheric catch fitted to the existing vent termination. It inverts knockout-drum practice by deliberately partitioning stored heat. The liquid catch is lined so it holds almost no heat, and trapped ammonia therefore cannot boil violently. Downstream, a bed of brine capsules, recharged by ambient air, freezes to evaporate residual mist and superheat the exit vapor. Exit temperature then becomes auditable evidence of dryness. A thermoelectric element powered by the captured cold trips the liquid feed. Bulk liquid is retained within a stated design inventory, flash vapor leaves dry, and relief is never blocked.

## Background & Prior Work
The CSB reports that about 275 lb of ammonia escaped through one relief valve at Cuisine Solutions, with liquid content keeping the cloud low ([CSB report](https://www.csb.gov/assets/1/6/cuisine_solutions_investigation_report_final_for_pdf1.pdf)). Atmospheric knockout drums, covered by API 521, are the known fix. They are sized on holdup and droplet diameter ([API ballot draft](https://eballotprodstorage.blob.core.windows.net/eballotscontainer/521_e9-WI_11-20250610.pdf)).

Related art moves heat differently. [US5901557](https://patents.google.com/patent/US5901557) heats fluid from the tank's bulk liquid before the relief valve. [US3257780](https://patents.google.com/patent/US3257780A/en) separates spacecraft vent flow, then warms the gas. Neither search excerpt mentions a finite latent store. Insulated spill basins are also known. Here, by contrast, wetted heat capacity is minimized where liquid collects and concentrated only where mist passes, with the total stored heat setting a hard limit on added vapor.

## Competitive Landscape & Strategic Edge
Plants can choose fabricated knockout drums, water diffusion tanks, emergency pressure control systems, or mesh inserts such as [AMACS MistFix](https://amacs.com/documents/AMACS-Technical-Articles/Ask-AMACS-MistFix1.pdf). Drums separate liquid, but a bare steel shell boils part of the catch and then leaks ambient heat into it. Water tanks need freeze protection and create aqueous waste. Pressure control systems reduce demand on relief valves but do not treat what a valve discharges. The blind spot is that separator performance is specified by droplet size, which nobody can check after an event. This design converts dryness into a temperature record. It also connects at the open end of the vent, where installation does not require opening the ammonia pressure boundary.

## Core Concept
**Inverted assumption.** Conventional design treats a drum's heat as incidental. Here, heat is a hazard beneath the liquid and an asset beside the mist. The unit is one vertical vessel with four zones in series: inlet, cold catch, mist pad and dryness bed. A re-accelerating exit nozzle follows. No valve or moving part sits in the main path.

**Reference duty (calculated).**
- Vessel: 1.2 m × 3.6 m horizontal surge drum holding 2.3 t, with a 250 psig relief valve.
- Discharge: 3 kg/s of saturated liquid at 46 °C.
- Flash: vapor fraction x = Δh_f/h_fg ≈ 371/1370 ≈ 0.27 at 1 atm. This gives 0.8 kg/s of vapor and 2.2 kg/s of liquid at −33 °C.

**Capture inventory.** M_catch = 0.15·M_vessel + ṁ_feed·t_trip. The 15% covers thermal expansion from −10 to 46 °C, which expels about 12.7% of a liquid-full vessel, plus an estimated 1–3% for boiling swell. A 1.5 kg/s feed stopped within 120 s adds 180 kg, for a total of about 530 kg. A 1.0 m³ catch holds 680 kg. On a shared header, size for the worst credible simultaneous discharge.

**Zone 1, cold catch.**
- The existing vent outlet enters through a braced gooseneck and an enlarging 200 mm tangential nozzle at about 28 m/s.
- Liquid spins to the wall and falls through a grating into a 1.1 m diameter pan of 1 mm 304L stainless steel. The pan is backed by 100 mm of sealed cellular glass inside a 304L shell.
- Cooling the pan and foam from 35 °C releases about 1.7 MJ, boiling roughly 1.2 kg in ten minutes. A 600 kg bare steel drum would release about 19 MJ and boil 14 kg.
- Steady wall leakage is about 125 W (0.3 kg/h), against about 3 kW (8 kg/h) uninsulated. Allow 1 kg/h for heat entering from above. This gives operators about a day to recover the liquid.

**Zone 2, mist pad.** A 150 mm knitted 304 stainless pad sits in a 0.72 m diameter neck. Vapor velocity is about 2.2 m/s, consistent with a Souders–Brown coefficient of 0.08 m/s. Drained liquid returns to the catch.

**Zone 3, dryness bed.**
- The bed is 0.7 m deep and contains 30 mm HDPE spheres with 1.5 mm walls. Each is 90% filled with potassium chloride–water eutectic (about 20 wt%, freezing near −10.7 °C), leaving expansion space.
- It holds about 128 kg of brine and has 34 m² of surface. Packed-bed correlations give U ≈ 88 W/m²K, so UA ≈ 3.0 kW/K.
- For an assumed 1% liquid carryover, evaporation needs 30 kW and 10 K of superheat needs 18 kW. The required UA is about 2.4 kW/K at the freezing plateau, leaving roughly 25% margin.
- Latent heat alone (about 250 kJ/kg) lasts about 11 minutes. Ambient air recharges the bed by melting it.
- Colder sites use sodium chloride eutectic (−21 °C), a 1.0 m bed and a 5 K superheat target.

**Dryness evidence.** At 1 atm, wet ammonia holds the exit near −33 °C. Two shielded sensors above the bed log temperature, backed by a mechanical minimum-reading thermometer. Acceptance is an exit at least 10 K above saturation (5 K for the cold-climate version). Falling to saturation means the bed is spent or overloaded. A 10 µm droplet needs about 0.06 s to evaporate at 10 K superheat, against 0.09 s of bed residence. Larger droplets must be stopped by the pad.

**Passivity rule.** Passivity-based control is built into the structure instead of software. Let S be the heat stored above −33.3 °C in all ammonia-wetted parts, and let p̃ and Q be back pressure and flow. The design must satisfy:
1. *Bounded generation:* added vapor ≤ S₀/h_fg + leakage. The catch contributes about 1.2 kg. The bed and capsules hold at most 64 MJ, so they can add no more than 47 kg even if flooded.
2. *Positive damping:* dp̃/dQ > 0 throughout the operating range, checked by blower test. The unit then acts as a dissipative load and cannot feed energy into valve chatter.

These rules fix the location and maximum size of every warm mass.

**Guaranteed opening.** Estimated losses are 5.4 kPa at the 100 mm exit nozzle, which preserves the upward jet, plus about 3.5 kPa elsewhere. That is about 5% of a 10% back-pressure allowance (172 kPa) at 250 psig. A 300 mm frangible disc, vented upward to a safe location, opens an independent bypass at 15 kPa if ice or debris blocks the bed. A loose, tethered 0.4 kg cap excludes rain.

**Self-powered feed trip.** Four series bismuth-telluride modules bridge a metal finger in the catch sump and an ambient fin block. An estimated 10 K across each gives about 2 V open-circuit and 0.12 W matched, enough for a boost circuit and latching relay. The relay contact joins the existing emergency-stop string, stopping feed pumps and closing liquid feeds. Weather cools both sides equally, limiting false trips. Relief and separation do not depend on this circuit.

**Human-factors input.** Like a runaway-truck ramp, the unit is finite, always available, needs no action during the event, and must be reset afterward.

## Physics & Logical Feasibility
The device does not eliminate ammonia release. In the 250 psig case, about 27% of saturated liquid must flash and leaves as vapor. At 150 psig the fraction is about 21%. Colder overfill liquid flashes less. Dry ammonia vapor at −33 °C has a density near 0.89 kg/m³, lighter than ambient air, whereas aerosol makes the cloud dense.

Critical assumptions are 1% or lower carryover past the pad, a non-foaming inventory, adequate allowance in the existing vent line, and discharge within the capture inventory. Beyond that inventory, liquid passes through the open unit: containment is lost, but relief continues. Passivity therefore ensures bounded behavior and an open path, while capture depends on correct volume sizing and feed isolation.

## Implementation Readiness & Key Constraints
All components are established types. Estimated human-led development is 6–9 months for air–water and nitrogen testing, 6–12 months for instrumented ammonia discharge trials at a qualified facility, then a pilot, fitting a 2–3 year route.

Installation sequence:
1. Audit relief scenarios and header hydraulics.
2. Set the skid and new exit stack beside the live vent.
3. Couple the gooseneck to the open termination under a work permit, planned as an hours-long task with relief kept available.
4. Run the blower, sensor and trip tests.

Loaded mass is roughly 1.3 t. Roof installations need structural review and a frame spreading load to joists or columns; ground mounting is preferable. The discharge height and separation distances required by the applicable code must be preserved. Each design needs review by a relief-system engineer.

## Utility & Purpose
The unit addresses liquid discharge from surge drums, recirculators and receivers at existing food plants, covering boiling swell, overfill and thermal expansion within one sizing rule. Workers, neighbors and emergency responders benefit because the largest hazard, airborne liquid, is retained in a labelled vessel. Operators gain three audit records: the capture calculation, periodic pressure-drop test and exit-temperature log. Captured ammonia is transferred by trained personnel to a rated recovery cylinder. It is never returned automatically, because it may contain air or water. A plant can therefore install engineered disengagement voluntarily, without waiting for ANSI/IIAR 2 to require it.

## Potential Applications & Impact
Immediate uses are ammonia-refrigerated food processing, cold storage, breweries and ice rinks. With recalculated materials, saturation temperatures and freezing media, the same partition could serve propane systems, ammonia fuel bunkering and fertilizer terminals. Flammable services would need separate ignition and dispersion analysis.

The wider contribution is a new design variable for emergency separators: where wetted heat is located. Specifying a "maximum added vapor" from stored energy would complement droplet-size criteria. Exit superheat could also provide a performance-based compliance measure where standards currently lack one. If testing supports it, that measure could be used by insurers, auditors and code committees regardless of which separator is installed, helping turn vapor–liquid disengagement from a design assertion into a recorded result.

## Market/Adoption Feasibility (If Applicable)
A preliminary, unquoted estimate is US$25,000–60,000 per unit before structural work. Fabricated stainless steel and installation dominate; brine capsules and thermoelectric modules are minor. Because the body stays below 15 psig, it should generally fall outside ASME Section VIII pressure-vessel scope, subject to jurisdictional confirmation. That can shorten procurement. Three standard catch sizes with interchangeable bed cartridges would suit local fabricators. Upkeep consists of an annual blower test, capsule inspection, rainwater check and cold-pack test of the trip. Adoption can be driven by hazard analyses, insurers and CSB recommendations. Main barriers are roof loading, undersized headers and the absence of a mandatory requirement.

## Risk & Counterarguments
A skeptic may say that a conventional insulated drum is sufficient. It may capture most bulk liquid, but it does not dry residual mist or supply post-event evidence. Other risks include undersized inventory, rainwater reacting exothermically with ammonia, leaking capsules, chloride corrosion, bed icing and sensor error. Mitigations are conservative sizing, drain checks, a brine-compatible bed tray, the frangible bypass and duplicate sensors. Superheated gas can still carry oversized droplets, so temperature must be validated against direct mist sampling. Ammonia–air mixtures can be flammable during initial purging, requiring suitable electrical classification. Vapor leaving the stack remains toxic, so dispersion analysis, reporting and evacuation plans are still necessary.

## Open Questions & Future Research Directions
Priority tests should measure carryover from flash-atomized ammonia, the relation between exit superheat and residual liquid, and capsule life through repeated freezing. Trials should also cover partially frozen beds, wind-driven rain, low-flow relief and slugs from long headers. Trip response must be demonstrated in summer and winter. Thermal-expansion and swell allowances need checking against established two-phase vessel models. An optional embodiment adds a plant-refrigerated condensing coil to recover some flash vapor. It is not primary, because it adds refrigeration dependence and a coil-leak path. Open standards work could define a common dryness certificate combining temperature, pressure drop and captured mass.

## Novelty Threshold Justification
**Medium Novelty.** Knockout drums, insulation, mesh pads, latent-storage capsules and thermoelectric generators are individually known. The closest art found is [US5901557](https://patents.google.com/patent/US5901557), which uses bulk-liquid heat upstream of relief, and [US3257780](https://patents.google.com/patent/US3257780A/en), which warms vent gas after separation. The asserted advance is specific: a downstream relief catch with minimal wetted heat beneath captured liquid, a finite freezing-brine store reserved for residual mist, a stored-energy limit on added vapor, and exit superheat as dryness evidence. The searches did not reveal that combination. However, only result excerpts were reviewed, so this is not a legal novelty or freedom-to-operate opinion.

## References & Prior Art Checks
- [CSB Cuisine Solutions report](https://www.csb.gov/assets/1/6/cuisine_solutions_investigation_report_final_for_pdf1.pdf) and [recommendations](https://www.csb.gov/recommendations/?F_InvestigationId=3630)
- [API 521 ballot draft](https://eballotprodstorage.blob.core.windows.net/eballotscontainer/521_e9-WI_11-20250610.pdf), not an adopted standard
- [US5901557](https://patents.google.com/patent/US5901557); [US3257780](https://patents.google.com/patent/US3257780A/en)
- [AMACS MistFix](https://amacs.com/documents/AMACS-Technical-Articles/Ask-AMACS-MistFix1.pdf)
- From recall: ANSI/IIAR 2; API 521; ASME Section VIII; Souders–Brown, Ergun and Wakao packed-bed correlations

**Prior art searched:**
1. "patent cryogenic or ammonia relief valve vent liquid separator insulated catch vessel phase change material heat storage evaporates entrained droplets superheated vapor vent stack". Used: US5901557, US3257780.
2. "ammonia refrigeration relief valve discharge liquid two-phase atmospheric knockout drum retrofit CSB Cuisine Solutions report IIAR vapor-liquid disengagement". Used: CSB report, CSB recommendations.
3. "blowdown knockout drum low thermal mass internal insulation reduce boil-off of captured flashing liquid passive heat sink packed bed mist evaporator vent patent". Used: API ballot draft, AMACS MistFix.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/heat-partitioned-relief-catch-for-liquid-ammonia-with-a-freezing-brine-dryness-bed)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-heat-partitioned-relief-catch-for-liquid-ammonia-with-a-freezing-brine-dryness-bed)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-heat-partitioned-relief-catch-for-liquid-ammonia-with-a-freezing-brine-dryness-bed)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Heat-Partitioned-Relief-Catch-for-Liquid-Ammonia-with-a-Freezing-Brine-Dryness-Bed.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Heat-Partitioned-Relief-Catch-for-Liquid-Ammonia-with-a-Freezing-Brine.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Heat-Partitioned-Relief-Catch-for-Liquid-Ammonia-with-a-Freezing-Bri.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/rXqDhvVU-YuckJtqW30Uad4MA3t_BuvERLMKeicoR9c)
- [View Implementation Guide on Arweave](https://arweave.net/Mg6XqF8kX_LPcssIq7s0YTCXh-vS193iTS4tDJjID5Q)

**Suggested Citation:**
> Unpatentable.org (2026). *Heat-Partitioned Relief Catch for Liquid Ammonia with a Freezing-Brine Dryness Bed.* Defensive Publication Series.
> https://unpatentable.org/innovation/heat-partitioned-relief-catch-for-liquid-ammonia-with-a-freezing-brine-dryness-bed

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Industrial Extreme Environments",
  "published": "2026-12-25",
  "arweave_main_tx": "rXqDhvVU-YuckJtqW30Uad4MA3t_BuvERLMKeicoR9c",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Mg6XqF8kX_LPcssIq7s0YTCXh-vS193iTS4tDJjID5Q",
  "value_unlocked": "$0.27B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
