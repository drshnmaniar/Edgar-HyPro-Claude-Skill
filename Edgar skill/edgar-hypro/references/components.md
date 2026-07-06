# Edgar HyPro — System Components & Settings

Configuration reference for every component, with Edgar's recommended settings and the reasons behind them. Source: Edgar HyPro 2.12 handout. For definitions (LCOH, C-rate, Woehler, coverage ratios) see `concepts.md`; for problems see `troubleshooting.md`.

## Contents
- [Power generation](#power-generation)
- [Electricity (battery) storage](#electricity-battery-storage)
- [Electrolyzer](#electrolyzer)
- [Low-pressure (LP) gas storage](#low-pressure-lp-gas-storage)
- [Fuel cell](#fuel-cell)
- [Compressor](#compressor)
- [High-pressure (HP) gas storage](#high-pressure-hp-gas-storage)
- [H2 consumer](#h2-consumer)
- [Trailer / MEGC filling station](#trailer--megc-filling-station)
- [Electricity consumer](#electricity-consumer)
- [Configuration of pipes](#configuration-of-pipes)
- [Economic data (configuration screen)](#economic-data-configuration-screen)

---

## Power generation

**On-site power generation** — activate when electricity is generated nearby (on site) **and** the generation system is connected via a **direct line**. Enter generation profiles in the Data Manager or use a provided profile; choose a fixed or variable electricity price per profile.

**Off-site power generation** — activate when a **PPA** (Power Purchase Agreement) exists with an external producer, **or** you produce and supply the electricity yourself but it is **not** connected via a direct line. **Surplus power from off-site generators is not fed into the grid.**

If you own/operate the renewable plant (applies to on-site and off-site), two ways to model its cost:
- **Option 1:** create an electricity tariff of **0 €/MWh** in the Data Manager and enter the plant's investment + operating costs under "other investment and operating costs".
- **Option 2:** set your individual electricity production cost (**LCOE**) as the electricity supply price in the Data Manager (electricity sold at cost price).

**Grid connection point** — when switched on, power can come from off-site generators and the power grid. Enable **power limitation** to cap the transformer's active power; the limit applies **both** to power drawn (from off-site generators and grid) **and** to feed-in of excess power. Investment cost can be given specifically (€) or absolutely (€/kW); maintenance specifically (€/a) or as a % of CAPEX.

**Power grid:**
- **Grid import allowed** — covers consumer demand when higher-priority on-site/off-site generation is insufficient, respecting the minimum coverage ratios. Extra electricity is drawn from the public grid to make up a shortfall.
- **Grid feed-in allowed** — surplus on-site electricity is fed into the public grid, generating revenue counted in the economic calculation.

**Prioritizing supply:** use the arrow buttons. Common order: generation profiles → battery storage (downstream priority) → grid supply (backup, lowest priority). Sort generators by **lowest electricity price** to achieve the lowest LCOH. **Don't forget to save.**

**Generation profiles in the Data Manager:** select producer technology; define nominal power (enables the scaling function in optimization); upload as **.csv**; time steps quarter-hourly or hourly; time frame day/week/year.

---

## Electricity (battery) storage

- Use battery templates from the Data Manager.
- **During optimization, set the SoC starting value to 0%** so the minimum storage capacity is guaranteed (pre-stored energy would distort the result).
- Specify the **number of storage modules** as a fixed value or via optimization limits.
- **C-Rate** = maximum charge/discharge power relative to capacity. 1 C = full capacity in 1 hour; 0.5 C = full charge/discharge in a minimum of 2 hours.
- **Charging/discharging losses** reduce delivered energy. Example at 8% losses: charging 600 kWh needs 600 / 0.92 = 652 kWh; discharging delivers 600 × 0.92 = 552 kWh.

**Operating modes:**
- **H2 demand-responsive operation** (increase self-consumption): only **surplus** electricity from generation profiles is stored (up to max charge power) before any feed-in. Battery has lower priority than generation profiles but is used **before** grid power, discharging at its max rate to cover demand before switching to grid.
- **Price-regulated operation** (extend electrolysis runtime): the battery is charged with the **cheapest** electricity — including grid electricity if cheaper — but only when the price is **below the set threshold**. Because of charge/discharge losses, stored energy always costs more than its purchase price, so battery power is used only when it beats generation profiles and grid. If the grid connection point is capacity-limited, electrolysis gets priority and the battery receives only the residual power.

---

## Electrolyzer

- Standardized **AEL & PEM** templates from **1–10 MW** are available in the Data Manager and can be used directly.
- To analyze heat-utilization potential, also activate that button in the plant diagram.
- The electrolyzer's **outlet pressure** and **nominal mass flow rate** come from the Data Manager and are displayed so you can pick a suitable LP gas storage.

**H2 demand-driven operation:** electricity supply and the minimum demand from H2 consumers determine operation; electricity is sourced by the priorities you set (sort by lowest price for lowest LCOH). Electrolysis runs when enough power is available from generation profiles and battery; it switches **off** only when no H2 consumer is drawing and storage is 100% full; it runs on **grid** power only when H2 storage is insufficient but consumers still demand hydrogen.

**Price-controlled operation:** the system runs on the cheapest available electricity; if the price exceeds the **upper price threshold**, production stops. Batteries follow their own mode. A **longer forecast period** means fewer on/off switches; a few hours lets electrolysis respond more flexibly to cheap electricity. Electrolysis switches off completely if, during the forecast period, the price is **70% above the upper threshold** or supply is insufficient.

**Cascade (multiple units):** up to **25 electrolysis units** can be simulated/optimized. Total nominal power and total nominal mass flow = single-unit values × number of units.

**Load behavior & preferred load point:**
- **Stationary:** efficiency η is constant across all load states, η = upper calorific value of hydrogen (39.3889 kWh/kg) ÷ system energy consumption.
- **Dynamic:** more realistic; preferred where data is available. In cascade operation the preferred load point is set to the highest-efficiency operating point (if several share the max efficiency, the one with the highest load is chosen).
- The preferred load point is **at most 93%**, because the **lower load limit is 7%** — that 7% headroom is used to start the next unit in a cascade.

---

## Low-pressure (LP) gas storage

- Use the matching templates from the Data Manager. Acts as **buffer storage** after electrolysis, decoupling the electrolyzer from the downstream compressor.
- The tank can only be filled up to the **electrolysis outlet pressure**.
- **During optimization, set the initial fill level to 0%** — pre-stored hydrogen would have an LCOH of 0 €/kg and skew the result.
- The **minimum fill level** reserves a percentage of capacity exclusively for low-pressure consumers and reduces pressure fluctuations on the compressor (e.g. 30%), extending storage service life.
- **Sizing recommendation:** size the buffer to hold roughly **1 hour** of the electrolyzer's maximum production (see its nominal mass flow).
- Data Manager holds technical data (pmin, pmax, volume per unit, Woehler diagram) and economic data (CAPEX, OPEX).

---

## Fuel cell

- Use the matching templates from the Data Manager. The fuel cell **reconverts H2 into electricity** to cover the demand of **other electricity consumers** — so you must activate and select electricity consumers.
- To analyze heat-utilization potential, activate that button in the plant diagram.
- The fuel cell is **supplied with H2 exclusively from the low-pressure gas storage**.
- **The fuel cell and the electrolyzer cannot run at the same time.**
- The fuel cell is for **off-grid applications only** — if it shows **0 operating hours, make sure the power grid is switched off** (see `troubleshooting.md`).
- Its load-behavior **characteristic curve** is valid within a defined operating range (upper/lower load limit) and is uploaded as a **.csv** from the fuel-cell data sheet.

---

## Compressor

- Activate the compressor when the **H2 consumer pressure is higher than the electrolysis pressure**.
- Select a product template from the Data Manager. **The compressor flow rate must match the electrolyzer's production capacity.**
- The **minimum inlet pressure must be lower** than the electrolysis production pressure.
- If an HP (HD) storage is used, the **maximum inlet pressure must equal the highest storage pressure**.

**Characteristic diagram (4-dimensional):** H2 mass flow and power consumption both depend on the ratio of outlet to inlet pressure. Example: inlet 255 bar, outlet 300 bar → power ≈ 40.6 kW and H2 mass flow ≈ 470.2 kg/h. You set the output pressure.

**Compressor sizing proposal (simplified model):**
- Default **max pressure ratio per stage = 2.5** (outlet/inlet), overridable.
- Min/max system pressure derive from the minimum LP-storage pressure and the maximum pressure of all selected H2 consumers, HP storage and trailer filling, plus the pressure increase from the pipework.
- Investment and operating costs are set individually.

---

## High-pressure (HP) gas storage

- Use suitable HP templates from the Data Manager. **MD and HD** storages can be used — mind each one's characteristic pressure range.
- Define the number of storage units, or optimization limits.
- **Reinvestment costs are calculated via the Woehler diagram** (see `concepts.md`).
- To judge whether an HP storage is worthwhile, **run two optimizations — one with it and one without — and compare.**

---

## H2 consumer

- H2 consumer profiles come from the Data Manager, categorized by **low-pressure and high-pressure** applications, with keyword search.
- **Prioritize** consumers with the arrows. Fixed rule: **HD (high-pressure) gas storage always has the second-lowest priority.**
- **Minimum coverage** is a constraint on LCOH optimization: the simulation aims to hold this coverage in every step (per minute).
- **Linear scaling** rescales the H2 demand. **Don't forget to save.**
- Data Manager: upload H2 consumption profiles as **.csv** (HRS, industry, pipeline, …); time steps quarter-hourly/hourly; time frame day/week/year; define **sales price** (for revenue) and **delivery pressure** to the consumer.

---

## Trailer / MEGC filling station

For filling trailers and MEGCs (multi-element gas containers). Use the templates from the Data Manager.

- Define up to **12 ports (slots)**. Watch the **maximum mass flow across all ports** so demand doesn't persistently exceed the electrolyzer's max mass flow.
- Create a **separate port per MEGC type**; for identical MEGCs, just enter the number of identical ports.
- Here you set only the **port cost**; the H2 selling price is set under **Economic data**; trailer/MEGC purchase costs go under **Additional capital costs**.
- **Time between fillings** = the gap after one MEGC leaves a port until the next is connected and filled.
- **Max mass flow during filling** + **minimum filling rate** set how fast H2 flows in. Examples (max flow 15 g/s): min filling rate 100% → must fill at the full 15 g/s every minute; 50% → between 7.5 and 15 g/s depending on available hydrogen; **0% → the MEGC is an optional H2 consumer, filled only when production exceeds other consumers' demand.**
- Data Manager holds technical data (pressure range, changeover time) and economic data (CAPEX & OPEX flat rates).

---

## Electricity consumer

- Use templates for additional electricity consumers from the Data Manager.
- **Prioritize** electricity consumers and enter a **minimum coverage rate** — Edgar HyPro aims to hold it at every simulation step (per minute).
- **Automatic linear scaling** of the consumption profile. **Don't forget to save.**
- Data Manager: upload consumption profiles as **.csv** (industry, e-mobility, …); define the **sales price** for revenue.

---

## Configuration of pipes

Pipes can be added to supply **H2 consumers, the fuel cell, HD gas storage, and trailer filling stations**.

- **Inner diameter:** larger diameter → higher max transferable H2 mass flow, **but** requires greater wall thickness (higher stress). Make sure a pipe with that inner diameter exists on the market / in catalogs or norms for the relevant maximum pressure.
- **Estimated pipe length:** shorter pipe → higher max transferable mass flow. Edgar assumes **straight pipes**; use a more conservative estimate if bends and fittings add transfer resistance.
- **C-value:** a constant for pipe friction / material smoothness. Use **125 for normal steel pipes** and **200 for particularly smooth pipes** (e.g. internally coated).

---

## Economic data (configuration screen)

**Economic boundary conditions:**
- **Period under consideration** = project duration; the profitability table spans that number of years.
- **Inflation rate** acts linearly over the whole period (affects OPEX and revenues).
- **Discount rate** discounts future costs to today's price level and affects the LCOH.
- Enter investment & repair costs of the **pipelines**.
- Grid purchase/feed-in prices and the trailer-filling H2 selling price are set here. Water consumption for electrolysis (entered in the Data Manager) is offset here.

**Other CAPEX & other OPEX:**
- **H2 flag:** when enabled, the cost item is included in the LCOH calculation.
- **Subsidies:** enter **negative** figures (with the H2 flag enabled).
- **Price development rate:** positive or negative %; single or multiple years selectable. **Year 0 = year of investment; Year 1 = first year of operation.**

**Funding** (if available for a project):
- Choose **investment funding** vs. **operating-cost funding** (create two entries if it covers both).
- Funding as an absolute amount or a percentage; investment subsidies can be capped at a maximum.
- Fund the **whole system or individual components**, and set the payout years.
