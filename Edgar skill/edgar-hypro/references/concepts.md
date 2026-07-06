# Edgar HyPro — Concepts, Glossary & Formulas

Definitions and formulas behind the software. Source: Edgar HyPro 2.12 handout. For where to configure these, see `components.md` and `workflows.md`.

## Economic terms

**LCOH — Levelized Cost of Hydrogen.** The core optimization objective: the cost per kg of hydrogen over the project, with future costs discounted to today's price level. Shown as a percentage breakdown by cost component; the exact composition is in the CSV export. Optimization finds the plant configuration and sizing that **minimizes LCOH** while meeting the minimum coverage ratios.

**LCOE — Levelized Cost of Electricity.** Used when you own/operate a renewable plant and want to price its electricity at cost (an alternative to modelling its CAPEX/OPEX separately).

**CAPEX** — capital/investment expenditure. **OPEX** — operating expenditure. **TOTEX** — total expenditure (CAPEX + OPEX). Economic results break CAPEX, OPEX and revenues down by system component; a TOTEX & revenue table is downloadable.

**H2 flag.** A toggle on "other" cost items: when enabled, the item is included in the LCOH calculation. Subsidies are entered as **negative** figures with the H2 flag enabled.

**Discount rate.** Discounts future costs to the current price level; directly affects LCOH.

**Inflation rate.** Applied **linearly** across the whole period under consideration; affects OPEX and revenues.

**Price development rate.** Per-item positive or negative % change over selected years. **Year 0 = year of investment; Year 1 = first year of operation.**

**Period under consideration.** The project duration; the profitability table spans this many years.

**Funding.** Investment funding vs. operating-cost funding (two entries if both); absolute or % rates; investment subsidies can be capped; applied to the whole system or individual components, in defined payout years.

## Coverage & utilization ratios

**Minimum coverage ratio** — a **constraint** on optimization. For H2 consumers and electricity consumers, Edgar aims to hold the specified coverage at **every simulation step (per minute)**. If it can't be met within the optimization limits, the LCOH result gets a **yellow warning sign** (see `troubleshooting.md`).

Formulas (annual):
- **H2 consumer coverage rate** = Delivered H2 [t/a] ÷ Required H2 [t/a]
- **Power consumers coverage rate** = Electricity Delivered ÷ Electricity Required
- **Utilization ratio of power producers** = Electricity Used ÷ Electricity Provided

The electrolysis utilization also corresponds to its remaining potential as a percentage of the **8,760 hours** in a year.

## Battery

**C-Rate** — maximum charge/discharge power relative to capacity.
- **1 C** = full capacity charged/discharged in **1 hour**.
- **0.5 C** = full charge/discharge in a **minimum of 2 hours**.

**Charge/discharge losses** — example at 8% losses: charging 600 kWh draws 600 / 0.92 = **652 kWh**; discharging 600 kWh delivers 600 × 0.92 = **552 kWh**. Because of these losses, stored electricity always costs more than its purchase price.

**Operating modes:**
- **H2 demand-responsive** — store only surplus generation to raise self-consumption; battery used before grid but after generation profiles.
- **Price-regulated** — charge with the cheapest electricity (grid included) only below a price threshold, to extend electrolysis runtime.

## Gas storage — Woehler diagram

The **Woehler diagram** describes a pressure vessel's resistance to dynamically changing pressure, expressed as the **number of cycles** it survives. A full cycle = one complete pressure rise and fall (smaller-amplitude cycles can nest inside). **Larger pressure changes → fewer survivable cycles** before replacement (material fatigue). Used to calculate **reinvestment costs**.

Example from the handout: with 500 bar pressure changes a given storage must be replaced after **~5,000 cycles**; with only 100 bar changes, the same storage lasts **~70,000 cycles**.

## Electrolyzer load behavior

**Upper calorific value (HHV) of hydrogen = 39.3889 kWh/kg.**

- **Stationary load behavior** — efficiency η is constant across all load states: η = 39.3889 kWh/kg ÷ system energy consumption.
- **Dynamic load behavior** — efficiency varies with load; more realistic and preferred where data exists.
- **Preferred load point** — in cascades, the operating point of highest efficiency (ties broken toward higher load). It is **at most 93%**, because the **lower load limit is 7%**; that 7% headroom is what starts the next unit in the cascade.

**Operating modes:**
- **H2 demand-driven** — electricity supply + minimum H2-consumer demand drive operation; runs continuously while enough power is available; off only when no consumer draws and storage is 100% full; on grid power only when storage is short but demand exists.
- **Price-controlled** — runs on cheapest electricity; stops above the upper price threshold; off completely if price is **70% above** the threshold during the forecast period or supply is insufficient. Longer forecast period = fewer on/off switches.

## Compressor characteristic diagram

A **4-dimensional** diagram: H2 mass flow and power consumption both depend on the ratio of **outlet to inlet pressure**. Example: inlet 255 bar + outlet 300 bar → power ≈ 40.6 kW and H2 mass flow ≈ 470.2 kg/h. Default **maximum pressure ratio per stage = 2.5** (outlet/inlet), overridable.

## Pipes

**C-value** — friction/smoothness constant: **125** for normal steel pipes, **200** for particularly smooth (e.g. internally coated) pipes. Larger inner diameter raises max transferable mass flow but needs thicker walls; shorter pipe raises max transferable mass flow. Edgar assumes straight pipes.

## Optimization mechanics

- **Solution space / design parameters** — the ranges within which the algorithm may search.
- The algorithm **varies the design parameters** to find the lowest-LCOH configuration while respecting minimum coverage ratios.
- It can size: renewable generation rated capacity; number of electrolysis units (same and different types); number of LP tanks (same type); number of HP tanks (same type); number of battery units (same type).
- **Generations & box plots** — results are organized by LCOH and by generation; a healthy run's LCOH range **narrows toward a minimum** with no warning sign. Box plots show min, max, quantiles and median.

## Component/pressure vocabulary

- **LP** — low pressure. **MP/MD** — medium pressure. **HP/HD** — high pressure.
- **HRS** — Hydrogen Refueling Station. **MEGC** — Multi-Element Gas Container. **PPA** — Power Purchase Agreement.
- **AEL** — alkaline electrolysis. **PEM** — proton-exchange-membrane electrolysis.
- **SoC** — State of Charge (battery).
