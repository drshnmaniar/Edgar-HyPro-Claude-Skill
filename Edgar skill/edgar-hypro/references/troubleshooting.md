# Edgar HyPro — Troubleshooting

Symptom → cause → fix for the common problems, warning signs, and "why isn't this working" questions. Many behaviors that look like bugs are **intended**. Source: Edgar HyPro 2.12 handout (plus Edgar's stated recommendations). For deeper background see `concepts.md` and `components.md`; to escalate see `official-resources.md`.

## How to diagnose
1. Get the exact symptom: the warning text, which component, and what the user expected vs. saw.
2. Match it below. If several apply, start with the closest component.
3. Explain the **cause**, then give the **fix** as steps. If it's genuinely uncovered or looks like a real defect, escalate to support.

---

## Optimization & results

**Yellow warning sign on the LCOH result.**
- Cause: the **minimum coverage ratios** for consumers could not be met within the optimization limits. Often the LCOH range also fails to narrow across generations.
- Fix: **lower the minimum coverage requirement** and/or **widen the optimization limits (design parameters)**, then re-run. Always check the result for suitability before trusting it.

**Optimization won't converge / the LCOH range doesn't narrow across generations.**
- Cause: the constraints can't be satisfied inside the current solution space.
- Fix: relax constraints (lower minimum coverage) or enlarge the search range. A healthy run shows the LCOH range narrowing toward a minimum with **no** warning sign.

**LCOH looks suspiciously low / optimization result seems "too good".**
- Cause: hydrogen or energy was **pre-stored** at the start. Pre-stored H2 has an LCOH of 0 €/kg and distorts the optimization.
- Fix: during optimization set the **LP storage initial fill level to 0%** and the **battery SoC starting value to 0%**.

**Not sure whether an HP (high-pressure) storage helps the business case.**
- Fix: run **two optimizations — one with the HP storage, one without** — and compare LCOH and KPIs in the variant comparison.

**Results/inputs changed but nothing updated.**
- Cause: unsaved changes. Several screens (power supply, H2 consumers, electricity consumers) explicitly warn "Don't forget to save".
- Fix: save the component/tab, then recalculate.

---

## Fuel cell

**There's no on/off button on the fuel cell — I can't switch it off (or on).**
- Cause: the fuel cell's on/off control only appears once there is another **H2 consumer** to compare against.
- Fix: **switch on another H2 consumer first**; the on/off button then appears on the fuel cell.

**Fuel cell shows 0 operating hours.**
- Cause: the fuel cell is **off-grid only**, and the **power grid is still switched on**. It also **cannot operate at the same time as the electrolyzer**.
- Fix: **switch the power grid off**. Confirm the fuel cell has selected electricity consumers to serve and that it isn't scheduled to run concurrently with electrolysis.

**Fuel cell won't produce power even off-grid.**
- Cause: it is supplied with H2 **exclusively from the low-pressure gas storage**, and needs **other electricity consumers** activated to have a demand to cover.
- Fix: ensure LP storage can supply it and that electricity consumers are activated/selected.

---

## Electrolyzer

**Electrolysis keeps running on expensive grid power.**
- Cause: this happens by design when H2 storage is insufficient but consumers still demand hydrogen. Priorities/prices may also be ordered poorly.
- Fix: sort power generators by **lowest electricity price**, add/enlarge storage, or review the demand vs. supply balance. In price-controlled mode, electrolysis stops above the upper price threshold.

**Electrolysis switches on/off too often (or too rarely) in price-controlled mode.**
- Cause: the **forecast period** length controls switching. Short forecast = more flexible/more switching; long forecast = fewer switches.
- Fix: tune the forecast period. Note: electrolysis switches off completely if, during the forecast period, the price is **70% above the upper threshold** or supply is insufficient.

**Can't get more than one electrolyzer / cascade not behaving.**
- Cause/behavior: up to **25 units** of the same type are allowed; total nominal power and mass flow scale with unit count. The **preferred load point maxes at 93%** (lower load limit 7%), and the spare 7% is used to start the next unit.
- Fix: set the number of units (or optimization limits) and expect the 7%/93% load logic in cascades.

---

## Storage (LP / HP / battery)

**LP buffer storage won't fill above a certain pressure.**
- Cause: it can only be filled up to the **electrolysis outlet pressure** — that's the physical limit of the buffer.
- Fix: this is expected. If you need higher pressure downstream, that's the compressor's job.

**Compressor cycles hard / storage wears out fast (frequent replacement).**
- Cause: large pressure amplitudes shorten storage life (Woehler diagram) and stress the compressor.
- Fix: set an LP-storage **minimum fill level** (e.g. 30%) to damp pressure fluctuations; size the buffer for ~1 h of the electrolyzer's max production.

**Battery not charging when I expect it to (price-regulated mode).**
- Cause: in price-regulated mode the battery **only charges below the set price threshold**, and if the grid connection point is capacity-limited, **electrolysis gets priority** and the battery receives only residual power.
- Fix: check the price threshold and grid-connection power limit. Remember charge/discharge losses make stored energy more expensive than its purchase price, so it's used only when it beats other sources.

---

## Compressor

**Compressor sizing proposal looks wrong or won't accept my pressures.**
- Cause: constraints. The **minimum inlet pressure must be below** the electrolysis production pressure; with an HP storage the **maximum inlet pressure must equal the highest storage pressure**; the flow rate must match the electrolyzer.
- Fix: align inlet pressures and flow rate to those rules. Default max pressure ratio per stage is **2.5** (overridable). System min/max pressure derive from LP-storage min pressure and the max pressure of consumers/HP storage/trailer plus pipe pressure increase.

**When do I even need a compressor?**
- Activate it only when the **H2 consumer pressure is higher than the electrolysis pressure**.

---

## Power supply & grid

**Off-site surplus isn't being fed into the grid.**
- Cause: **by design — surplus power from off-site generators is not fed into the grid.** Only on-site surplus can be, and only if "grid feed-in allowed" is on.
- Fix: expected behavior; use on-site generation with grid feed-in if you need feed-in revenue.

**Consumers aren't covered even though I have generation.**
- Cause: "grid import allowed" may be off, or higher-priority generation is insufficient.
- Fix: enable **Grid import allowed** so the grid tops up shortfalls (respecting minimum coverage ratios), and review supply prioritization.

**Grid power/feed-in seems capped unexpectedly.**
- Cause: the **power limitation** at the grid connection point applies to **both** draw and feed-in.
- Fix: adjust or disable the transformer power limitation if the cap is unintended.

---

## Data Manager & permissions

**I can't edit or delete a data set.**
- Cause: either it's an **Edgar default entry** (provided to all users, not editable/deletable) or your **role** (employee) lacks permission.
- Fix: **Duplicate** the entry and edit the copy (use a clear name), or have an **administrator** make the change.

**My edits affect other projects / I lost my original values.**
- Cause: Data Manager entries are shared templates across projects.
- Fix: use **Duplicate** before editing so the original record is preserved.

---

## CSV / Excel

**Exported CSV shows numbers wrong in Excel (decimals as periods, misread types).**
- Fix: **Data → From Text/CSV**, choose **"Do not detect data types"**, click **Load**. If decimals are periods instead of commas, press **Ctrl+H** and **Replace All** (point → comma).

---

## Trailer / MEGC filling

**An MEGC only fills sometimes / is treated as optional.**
- Cause: its **minimum filling rate is 0%**, which classifies it as an **optional** H2 consumer — filled only when production exceeds other consumers' demand.
- Fix: raise the minimum filling rate (e.g. 50–100%) if it should be filled reliably.

**Filling station demand starves other consumers.**
- Cause: total max mass flow across ports can exceed the electrolyzer's max mass flow.
- Fix: keep the **sum of port mass flows** within the electrolyzer's capacity; adjust port count, per-port max mass flow, or time between fillings.

---

## When to escalate

If a problem isn't explained here and doesn't match an intended behavior, or you suspect a genuine defect, direct the user to **official support** (`official-resources.md`) — via the in-app support button/contact form or email. Useful details to include: project/calculation name, the exact warning text, the component and settings involved, and what was expected vs. observed.
