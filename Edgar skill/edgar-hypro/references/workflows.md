# Edgar HyPro — Workflows

End-to-end guidance: account setup, building a project, running a calculation, and reading results. Source: Edgar HyPro 2.12 handout.

## Contents
- [Account, users and roles](#account-users-and-roles)
- [Step 1 — Create a project](#step-1--create-a-project)
- [Step 2 — Define a plant configuration (optional)](#step-2--define-a-plant-configuration-optional)
- [Step 3 — The Data Manager](#step-3--the-data-manager)
- [Step 4 — Create a calculation](#step-4--create-a-calculation)
- [Defining the power supply](#defining-the-power-supply)
- [LCOH optimization](#lcoh-optimization)
- [Analyzing simulation results](#analyzing-simulation-results)
- [Comparison of variants](#comparison-of-variants)
- [Editing exported CSV files in Excel](#editing-exported-csv-files-in-excel)

## Account, users and roles

- **My Profile:** update personal details and password, and change the interface language (e.g. to English).
- **Customers:** maintain a customer database inside Edgar; customer records can be linked to projects.
- **Team:** add further users to the company account. Roles differ in permissions:
  - **Account owner** — controls the company account; full use of Edgar plus user-account management.
  - **Administrator** — works on projects like an employee, and can define global constraints in the Data Manager that apply to all projects.
  - **Employee** — can create, edit and calculate projects, but can only view projects they created themselves.

Role management is how you control who may edit/delete shared Data Manager entries (administrator vs. employee).

## Step 1 — Create a project

- Enter a unique project name and any project-specific information.
- Create a **separate project per use case** when you want to model a different supply situation or location.
- You can link a record created under the **Customers** tab.
- Completed projects can be moved to the **archive** later.

## Step 2 — Define a plant configuration (optional)

A plant configuration is a **template** ("system diagram") answering "Which components should my H2 system contain?"

- Enter a name, then select/deselect components and pre-define them (the **pencil icon**).
- Creating a template is **optional** — you can go straight to the calculations instead.
- Note the dependency: some components only become controllable once a related one is active (e.g. the fuel cell's on/off button appears only after another H2 consumer is switched on — see `troubleshooting.md`).

## Step 3 — The Data Manager

The Data Manager is Edgar's **central library**. All data for individual components (technical + economic), load profiles, and electricity prices are saved here and reused as templates across projects.

Good practice:
- Keep data sets **up to date and well maintained**. The **Edgar standard/default data sets** are a first point of reference.
- **Edgar default entries are provided to every user and cannot be edited or deleted.** To change one, use **Duplicate** and edit the copy (give it a clear name so the original stays intact).
- Use **role management** so only authorized users (administrators) edit or delete entries.

## Step 4 — Create a calculation

Two calculation types:

- **Optimization** — you define only a **solution space** (ranges/limits). The optimization algorithm searches within it for the configuration with the **lowest LCOH**. Best for sizing and configuration decisions.
- **Individual simulation** — you build a system with **precisely defined** components. Best when you already know the design and want its results.

## Defining the power supply

Under the power-supply tab:
- Use **categorized generation profiles** from the Data Manager.
- **Automatic linear scaling** rescales the generation profile to the nominal output you enter (or to the optimization limits).
- **Prioritize** generation profiles with the arrow buttons. Typical priority order: generation profiles first, then **battery storage** (downstream priority), then **grid supply** (lowest priority = "backup").
- For each generator, pick a **static or flexible electricity tariff** from the Data Manager.
- **Don't forget to save.**

Generation profiles in the Data Manager: select producer technology; define nominal power (needed for the scaling function in optimization); upload profiles as **.csv**; time steps **quarter-hourly or hourly**; time frame **day, week or year** (e.g. wind or PV profiles).

Electricity prices can be linked flexibly: grid purchase and grid feed-in under **Economic data**; on-site/off-site generation prices under **Power supply**; using the profiles from **Electricity Prices** in the Data Manager, as a static price or a flexible price curve.

## LCOH optimization

**Why optimize:** find the optimal configuration and sizing for the whole system, identify the ideal power-supply option, get reliable results quickly, avoid iterative manual simulations.

**What the algorithm can size** (to meet the selected consumers' demand at minimum LCOH):
- rated capacity of renewable generation profiles,
- number of electrolysis units (same and different types),
- number of low-pressure storage tanks (same type),
- number of high-pressure tanks (same type),
- number of battery storage units (same type).

**How it works:** design parameters define the search range; the algorithm varies them to find the lowest-LCOH configuration while respecting the **minimum electricity and hydrogen coverage ratios** you set.

**Reading the optimization overview:** a box plot shows all simulations organized by LCOH and by generation (min, max, quantiles, median). Downloadable as .csv or .png.

**Validating a good run** (see also `troubleshooting.md`):
- LCOH shown **without a warning sign** → restrictions are respected.
- The LCOH range **narrows across generations** toward a minimum.
- A **yellow warning sign** means the minimum coverage ratios could not be met and the range does not narrow → lower the minimum coverage requirement and/or widen the optimization limits, and check the result for suitability.

You can convert an optimization result into an individual simulation for further analysis.

## Analyzing simulation results

**KPI Dashboard:**
- H2 quantity produced and its allocation among consumers; details of the proposed compressor sizing.
- Box plots of storage utilization (min/max levels, median, quantiles).
- Coverage-rate and utilization KPIs (see formulas in `concepts.md`).
- Download graphs as **.svg or .png**; the magnifying-glass icon opens the detailed results.

**Energy balance:** detailed annual energy consumption; downloadable as CSV.

**Progression charts:** 9 power-component graphs, 14 H2-component graphs, and 2 waste-heat graphs. Zoom to a time range down to **1 minute**; toggle individual components; annual view; download as .svg/.png. Convention: **grid feed-in = negative values, grid supply = positive values**. In the zoom view both diagrams share the same time selection at 1-minute resolution.

**Economic results:** CAPEX, OPEX and revenues broken down by system component; percentage composition of the LCOH; expandable/collapsible cost items; TOTEX & revenue table downloadable. Exact cost components are in the CSV export. (LCOH formula: see `concepts.md`.)

## Comparison of variants

Found as a separate menu item in the left navigation bar. Use it to compare:
- multiple plant designs/configurations for one site,
- different power-supply options,
- the same design under different economic conditions (stress test / sensitivity analysis),
- preferred calculations from different projects.

The **percentage increase always refers to the reference calculation (the 1st column)**.

## Editing exported CSV files in Excel

Profiles and trend charts export from Edgar as CSV. If Excel shows the numbers wrong:

1. **Data** tab → **From Text/CSV**, select the file.
2. Under **Data Type Detection**, choose **"Do not detect data types"**.
3. Click **Load**.
4. If decimals show as periods instead of commas, press **Ctrl+H** and **Replace All** (point → comma).
