# 📊 U.S. Regional Sales & Category Mix Intelligence

![Tableau](https://img.shields.io/badge/Tableau-Desktop%20%26%20Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Role](https://img.shields.io/badge/Role-Business%20Analyst-0A66C2?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Sample%20Superstore%20(2014--2017)-1E293B?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-QA%20Verified%20%26%20Production%20Ready-10B981?style=for-the-badge)


> **Comapny:** Crestline Workspace Group

> **Brief:** a mid-market B2B/B2C office-outfitting and commercial hardware supplier serving 27 US states and territories

> **Executive Summary:** An end-to-end regional performance benchmarking suite in Tableau comparing **$1,180,021** in 4-year retail sales (`Jan 3, 2014 – Dec 30, 2017`) across **Primary Region (East: $678,781)** and **Secondary Region (Central: $501,240)** featuring KPI parity, Pareto category mix, single-hue geospatial maps, and `2×3` small-multiple monthly trajectories.

---
## TL:DR


**When Commercial Ops asks why one region is outpacing another by $177.5K, a raw spreadsheet won't give leadership an answer in 10 seconds—and an unvalidated dashboard might give them the wrong one.**

I recently audited a 4-year transactional sample extract, comparing its flagship East ($678.8K) vs. Central ($501.2K) territories ($1.18M combined). Before publishing the benchmarking suite, pre-QBR QA caught a multi-region filter leak that nearly flipped the #1 category, along with a line-item vs. distinct-order ambiguity that would have skewed ticket-size reporting.

Once the logic was locked down, the revenue gap stopped looking like a footprint story:

#### The +35.4% lead is a basket-size story, not a headcount story. East holds only +7.2% more customers than Central (674 vs. 629), yet drives +22.6% higher line-item volume (2,848 vs. 2,323) and a +13.3% higher average order value ($484 vs. $427). Central isn't failing to acquire accounts—it’s failing to expand them.

#### Category concentration exposes where the wallet share lives. The top 4 of 17 sub-categories carry 49.3% of East sales ($334.6K) and 52.0% of Central sales ($260.5K). East pulls ahead on Phones ($100.6K vs. $72.4K) and Machines ($66.1K vs. $26.8K — nearly 2.5× Central).

#### High-ticket floors and Q4 timing dictate inventory bets. Copiers hold the highest minimum price floor in both regions ($480 East / $320 Central) and Central's single largest order peak ($17,500). Pairing that with 2×3 monthly trend trajectories highlights sharp Q4 surges across Chairs, Phones, Binders, and Copiers.

**For a Commercial Ops Lead**, this settles the footprint debate: adding reps won't close the gap until attach rates catch up.

**For a Regional Director**, it forces a real capital-allocation trade-off before QBR—standardize attach pricing on Phones/Machines, or concentrate enterprise sales capacity on Copiers.

**For Finance**, it ensures the forecast reflects distinct-order economics rather than inflated line-item counts.


Pretty charts are easy to publish. Catching the filter leak before QBR and turning a $177.5K gap into a budget decision is the actual job.

**If you were advising the Central director next quarter, where would you place the bet—closing the Machines/Phones attach gap, or doubling down on enterprise Copier accounts?**

---

## 🖼️ Visual Evolution Gallery

| Stage | Design Goal | Asset |
| :--- | :--- | :--- |
| **1. Initial Rough Cut** | First exploratory 10-worksheet single-page layout (surfaced text truncation, overlapping 17-row sparklines, and a blended East+Central `%` filter). | `./assets/original_tableau_dashboard_snapshot.png` |
| **2. White Refined Panoramic Cut** *(`2560×990`)* | Retains a bright `#FFFFFF`/`#F8FAFC` canvas and the original `2.59:1` 2-row flow while fixing East-only `%`, `$` formatting, light geo maps, and `2×3` monthly trends. | `./assets/original_cut_white_refined.png` |
| **3. Dark-Slate Panoramic** *(`2560×990`)* | Mirrors the exact 2-row panoramic placement in high-contrast dark slate (`#0D1117` / `#161D27`) for executive screen share & recruiter quick-scan. | `./assets/original_dashboard_polished.png` |
| **4. Final Executive Consolidated Cut** *(2-Page `.twbx` + Poster)* | Separates **Page 1** (Unified 5-Card KPI Delta Strip + Ranked Sub-Category Bars & Breakdown Tables) and **Page 2** (Side-by-Side Geo Maps + `2×3` Monthly Trends) with zero-gap responsive tiling. | `./assets/consolidated_dashboard_snapshot.png` |

---

## 📈 Executive KPI Scorecard

| Metric | Formula / Definition | Primary Region (**East**) | Secondary Region (**Central**) | East vs. Central Variance |
| :--- | :--- | :---: | :---: | :---: |
| **Total Sales** | `SUM([Sales])` | **$678,781** | **$501,240** | **+$177,541 (+35.4%)** |
| **Avg Sales / Order** | `SUM([Sales]) / COUNTD([Order ID])` | **$484** | **$427** | **+$57 (+13.3%)** |
| **Distinct Customers** | `COUNTD([Customer ID])` | **674** | **629** | **+45 (+7.2%)** |
| **Order Line Items** | `COUNT(Orders)` *(row-level items)* | **2,848** | **2,323** | **+525 (+22.6%)** |
| **Distinct Products Sold** | `COUNTD([Product ID])` | **1,422** | **1,310** | **+112 (+8.5%)** |
| **Geographic Footprint** | Unique `State` jurisdictions | **14 Geographies** *(CT, DE, DC, ME, MD, MA, NH, NJ, NY, OH, PA, RI, VT, WV)* | **13 States** *(IL, IN, IA, KS, MI, MN, MO, NE, ND, OK, SD, TX, WI)* | **27 Total Jurisdictions** |

- **Combined 2-Region Revenue:** **$1,180,021** (`57.5%` East / `42.5%` Central).
- **Top-4 Sub-Category Concentration:** **49.3%** of East revenue (`$334.6K` across Phones, Chairs, Storage, Machines) and **52.0%** of Central revenue (`$260.5K` across Chairs, Phones, Binders, Storage).
- **High-Ticket Anchor (`Copiers`):** Highest minimum sale floor in both territories (**`$480`** East / **`$320`** Central) and Central's largest single order & monthly peak (**`$17,500`**).

---

## 📖 1. Business Storyboard — 
### 👥 Stakeholders
- **Vikram Nair** — *Director of Commercial Operations (Executive Sponsor)*
- **Claire Bennett** — *Director of Sales, East Region*
- **David Kowalski** — *Director of Sales, Central Region*
- **Sattik Mohanta (Me)** — *Business Analyst (Dashboard Architect & Data QA Lead)*

---
- **Vikram Nair (Director of Commercial Operations, Executive Sponsor)** wants distinct-order basket economics—not raw rep headcount or line-item volume—so he can settle the East vs. Central footprint debate, redirect QBR budget away from blind territory hiring, and start closing the +13.3% AOV gap next quarter.

- **Claire Bennett (Director of Sales, East Region)** wants validated category concentration benchmarks and Q4 seasonality curves across Phones ($100.6K), Machines ($66.1K), and Copiers ($480 floor) so she can defend East's +35.4% revenue lead ($678.8K), protect top-tier basket value ($484 AOV), and lock in Q4 peak inventory and quota commitments ahead of the buying surge.

- **David Kowalski (Director of Sales, Central Region)** wants clear trade-off modeling between the Phones/Machines attach gap and high-ticket Copier accounts ($17,500 peak) so he can pick one focused capital-allocation play—rather than spreading reps thin across 17 sub-categories—and build higher-value Q4 pipeline ahead of peak demand.

- **Sattik Mohanta (Business Analyst — Dashboard Architect & Data QA Lead)** wants filter-verified, distinct-order revenue baselines free of multi-region filter leaks and line-item ambiguity so executive leadership can sign off on East vs. Central ($1.18M) territory scorecards with confidence and eliminate post-QBR restatements in the upcoming planning cycle.

---
### 🔹 C — Challenge (Operational Blind Spot & Audit Findings)
Ahead of our quarterly business review, **Vikram Nair** asked for a head-to-head performance benchmark comparing **Claire Bennett's East territory** (`$678,781`) against **David Kowalski's Central territory** (`$501,240`). Both regional teams were presenting numbers out of separate operational spreadsheets spanning four years (`Jan 3, 2014 – Dec 30, 2017`), leaving four core executive questions unanswered in under 30 seconds:
**1. **Is East outperforming Central purely due to customer count (**`14`** **vs.** **`13`** geographies), or are customers buying larger baskets and higher-ticket items?**
**2.** **Which of the 17 product sub-categories drive regional share, and which tail categories create fulfillment drag?**
**3.** ***How do state-level footprints compare visually without distracting multi-color map clutter?**
**4.** **When do monthly demand spikes hit across the 4-year window so procurement and promotions can pre-stage stock?**

During my pre-briefing audit of our initial Tableau draft, I also uncovered **two critical data-quality issues** that would have distorted executive decisions:
- **Blended `%` Filter Trap:** `Eastern %sales` carried a `Central + East` union filter (`$1,180,021` denominator instead of East-only `$678,781`), artificially compressing East shares and flipping the top two ranks (`Chairs 15.38%` over `Phones 14.66%` instead of East's actual **`Phones #1 at 14.82%`** vs. **`Chairs #2 at 14.18%`**).
- **Order-Count Ambiguity:** Row-level line counts (`2,848` East / `2,323` Central) were labeled *"Count of Orders"* alongside an `Avg Sales/order` metric calculated with `COUNTD([Order ID])` (`~1,402` East / `~1,174` Central distinct orders), risking misinterpretation of order frequency vs. basket depth.

---

### 🔹 A — Action (What I Proposed & Built as the Business Analyst)
I proposed replacing separate regional spreadsheets with a **unified, dual-format Tableau benchmarking suite**—delivering a clean **White Refined Panoramic Cut** for light-mode/print executive handouts alongside a **Dark-Slate 2-Page Interactive Dashboard** (`Consolidated Executive Dashboard` + `Geo Maps & Monthly Trends`) for live QBR walkthroughs:

1. **Reformed the Data Model & KPI Semantics:**
   - Built a clean `Location` hierarchy (`Country → State`), added `First order date` / `Last order date` range controls (`1/3/2014 → 12/30/2017`), isolated the `Eastern %sales` filter strictly to `"East"`, aliased row-level counts explicitly as **`Order Line Items`**, and added **`No. of Orders = COUNTD([Order ID])`**.
2. **Designed Side-by-Side Visual Parity & Pareto Clarity:**
   - Paired all 5 core metrics in a unified top comparison strip with explicit percentage lead badges (`+35.4%` Total Sales, `+13.3%` AOV, `+7.2%` Customers, `+22.6%` Line Items, `+8.5%` Product Breadth).
   - Sorted all 17 sub-categories descending by regional revenue, combined `$ Total (Share %)` labels directly on horizontal bars, formatted currency values as `$#,##0`, and color-coded **Top 3** revenue drivers (Emerald) vs. **Bottom 2** tail sub-categories (`Labels` and `Fasteners` in Coral Red).
3. **Engineered Readable Geo Maps & `2×3` Monthly Trends:**
   - Replaced rainbow categorical state colors with cohesive **Blue/Cyan (East)** and **Amber/Gold (Central)** regional ramps across all `14` East and `13` Central jurisdictions.
   - Replaced the compressed 17-row monthly sparkline stack (`25px` rows) with a **`2×3` Small-Multiple Grid** showing each region's Top 6 revenue drivers with peak-month dollar callouts, paired with an **`Other Peaks`** summary bar for secondary spikes.
4. **Facilitated the Stakeholder Walkthrough:**
   - Configured `Sub-Category` cross-highlighting (`tsc:brush`) so **Vikram**, **Claire**, and **David** could click any category (e.g., `Copiers`, `Machines`, or `Chairs`) during the review to compare East vs. Central volume, price floor/ceiling, and share simultaneously.

---

### 🔹 R — Result (Decision Impact)
- **Single Source of Truth Adopted:** Eliminated the `$501K` East denominator error and aligned Sales Ops and Finance on `Order Line Items` vs. `Avg Sales / Order` (`$484` vs. `$427`) definitions.
- **Confirmed the Compound Drivers Behind East's `+$177,541` (`+35.4%`) Lead:** Leadership saw immediately that East's advantage is multi-factor—`+7.2%` more customers (`674` vs. `629`), `+22.6%` more line items (`2,848` vs. `2,323`), and `+13.3%` higher average order value (`$484` vs. `$427`).
- **Focused Next-Quarter Targets:** Isolated Central's `Phones` (`$72.4K` vs. `$100.6K`) and `Machines` (`$26.8K` vs. `$66.1K`) revenue deficits, validated `Copiers` (`$17,500` Central peak) as an enterprise deal-desk model, and flagged `Labels` & `Fasteners` (`<0.65%` combined share) for fulfillment bundling.

---

## 🛠️ 2. Detailed Process of Creating the Visualization (Original → White Refined → Final Cut)

### Stage 1: Data Connection, Hierarchy & Core Calculations
- Connected to the `Sample - Superstore` `.hyper` extract (`Orders` left-joined with `Returns` on `Order ID`), structured logical customer/order folders, and built the `Location` hierarchy (`Country → State`).
- Verified core calculations:
  - `Total Sales`: `SUM([Sales])`
  - `Avg Sales/order`: `SUM([Sales]) / COUNTD([Order ID])`
  - `No. of cust`: `COUNTD([Customer ID])`
  - `No. of Orders`: `COUNTD([Order ID])`
  - `No. of product sales`: `COUNTD([Product ID])`
  - `Min Sales` / `Max Sales`: `MIN([Sales])` / `MAX([Sales])`
  - `First order date` / `Last order date`: `MIN([Order Date])` / `MAX([Order Date])`
  - `Sub-Category Tier Color`:
    ```tableau
    IF ATTR([Sub-Category]) = "Labels" OR ATTR([Sub-Category]) = "Fasteners" THEN "Bottom 2"
    ELSEIF RANK(SUM([Sales])) <= 3 THEN "Top 3"
    ELSE "Standard"
    END
    ```

### Stage 2: Geographic Footprint Maps (`Eastern states` & `Central states`)
- Plotted `Longitude (generated)` × `Latitude (generated)` with `State` on Detail/Color (`Multipolygon` marks), isolating `14` East geographies and `13` Central states.
- Remapped `[none:State:nk]` categorical colors in the datasource from unrelated pastel colors to unified regional ramps (**Blue/Cyan** `#1d4ed8`–`#38bdf8` for East; **Amber/Gold** `#92400e`–`#fbbf24` for Central) paired with `light` Mapbox for the White Refined Cut and `dark` Mapbox (`#0f141c` pane) for the Dark Final Cut.

### Stage 3: Monthly Trends (`2014–2017`) — 17-Row Stack → `2×3` Small-Multiple Trellis
- **Initial Flaw:** Placing `Sub-Category * SUM(Sales)` on Rows compressed all 17 lines into `25px`-tall rows with 17 repeated vertical `"Sales"` labels and overlapping peak numbers.
- **Trellis Redesign:** Filtered both monthly trend sheets to each region's **Top 6 revenue Sub-Categories** (`East`: Phones, Chairs, Storage, Machines, Binders, Copiers; `Central`: Chairs, Phones, Binders, Storage, Tables, Copiers) and added row-level `CASE [Sub-Category]` trellis coordinate fields (`Grid Col` `1–3` × `Grid Row` `1–2`):
  - Placed `([Grid Col] * MONTH([Order Date]))` on **Columns** and `([Grid Row] * SUM([Sales]))` on **Rows**.
  - Hid the raw `1, 2, 3` / `1, 2` grid headers and repetitive vertical `Sales` axis (`display="false"`), turned off gridlines/zerolines, and used `<customized-label>` with `mark-labels-mode="range"`, `mark-labels-range-min="false"`, and `mark-labels-cull="false"` to label each card's peak month (`Sub-Category` + `Peak: $#,##0`).
  - Added an **`Other Peaks`** summary banner below the grid (`Central Machines $14,300`, `East Bookcases $9,724`, etc.) so secondary spikes remain visible.

### Stage 4: Sub-Category `%` Bars & Min/Max Breakdown Tables
- **Filter & Sort Correction:** Removed `"Central"` from `Eastern %sales` so percentages divide strictly by East's `$678,781`, and applied descending revenue sorts across all bar and table sheets.
- **Combined Bar Labels:** Encoded both `Total Sales` and `PCTO(Total Sales)` via `<customized-label>` (`$100,615 (14.82%)`) while hiding redundant bottom `%` axis clutter.
- **Currency & Header-Banding Fixes:** Formatted dollar columns with `c"$"#,##0;("$"#,##0)`, resized measure/header widths (`106px` Sub-Category, `66px` measure cells) to prevent truncation, and added explicit `band-color` rules on `<style-rule element="header">` (`scope="rows"` and `scope="cols"`) so alternating `#ffffff` white row-header boxes never appear in dark mode.

### Stage 5: Dashboard Architecture & Responsive Tiling
- **Initial Rough Cut (`1284×495`):** All 10 worksheets crammed onto 1 automatic sheet with truncated KPI labels (`Avg Sale..`) and bright `#48C8BD` table cells.
- **White Refined Cut (`_White_Refined.twbx` & `original_cut_white_refined.png`):** Kept the clean `#FFFFFF` / `#F8FAFC` aesthetic and exact `2.59:1` 2-row panoramic order (`Central` top row, `East` bottom row, `Order dates` top-left) with soft `#EFF6FF` / `#FFFBEB` zebra striping and readable `2×3` trends.
- **Dark-Slate Final Cut (`_Final_cut.twbx` & `consolidated_dashboard_snapshot.png`):** Split into **Page 1 (`Consolidated Executive Dashboard`)** and **Page 2 (`Geo Maps & Monthly Trends`, `38%` Map / `62%` `2×3` Trends)** inside zero-gap `layout-flow` (`vert`/`horz`) containers with `sizing-mode="automatic"` so cards and all 17 sub-category rows fit cleanly from `1366×768` laptops to `1920×1080` displays.

---

## 💡 3. Business Analyst Recommendations

1. **Close Central's `Phones` (`-28%`) & `Machines` (`-59%`) Revenue Gap (`+$80K` Upside):**
   - East outperforms Central heavily in `Phones` (`$100,615` vs. `$72,403`) and `Machines` (`$66,106` vs. `$26,797`). Pair **David Kowalski** (Central) and **Claire Bennett** (East) to bundle `Phones + Accessories` and replicate East's commercial account targeting across Central's industrial hubs (`IL`, `MI`, `TX`).
2. **Lift Central's `$427` Average Order Value Toward East's `$484` (`+13.3%` Gap) via Copier/Hardware Deal-Desk Support:**
   - `Copiers` show the highest minimum floor (`$480` East / `$320` Central) and Central's largest single-order peak (`$17,500`). Creating a dedicated B2B quote desk for high-ticket office equipment can lift Central's ticket size without proportional acquisition cost.
3. **Pre-Stage Q4 Inventory & Promo Calendars Ahead of Historical Peak Months:**
   - Monthly curves confirm strong Q4 surges (`East`: `Phones $11,248`, `Copiers $11,400`, `Chairs $8,961`; `Central`: `Copiers $17,500`, `Binders $10,261`, `Chairs $6,584`), alongside early-cycle spikes in Central `Machines` (`$14,300`). Supply chain should front-load safety stock before September–November.
4. **Rationalize Long-Tail SKUs (`Labels` & `Fasteners`):**
   - `Labels` (`$2,603` East / `$2,451` Central) and `Fasteners` (`$820` East / `$778` Central) represent **`0.50%` of East** and **`0.65%` of Central** sales with `$1–$3` minimum tickets. Convert these into cart-threshold add-ons paired with `Binders`/`Paper` to protect net fulfillment margin.
5. **Parameterize Region Selection for Self-Service Benchmarking:**
   - Replace hardcoded `"East"` and `"Central"` sheet filters with `[Primary Region]` and `[Secondary Region]` parameters so leadership can dynamically compare **West** and **South** using the exact same layout.

---

## ⚠️ 4. Shortcomings, Constraints & Next-Phase Roadmap

| Constraint / Gap | Analytical Impact | Next-Phase Enhancement |
| :--- | :--- | :--- |
| **Revenue-Only View (No `Profit`, `Discount`, or `COGS`)** | High top-line revenue in `Tables` (`$39.1K` East / `$39.2K` Central) or `Binders` (`$56.9K` Central) can mask heavy discounting or negative operating margins. | Add Profit Ratio (`SUM(Profit)/SUM(Sales)`), average Discount %, and a Sales-vs-Profit quadrant scatter as Page 3. |
| **Returns Not Subtracted (Gross vs. Net Sales)** | The companion returns log (`Return Data.csv`) contains **`296` unique returned Order IDs**, so dashboard totals reflect **gross** rather than **net** realized revenue. | Left-join `Returns` on `Order ID` (`ISNULL([Returned])`) to surface Net Revenue and Regional Return Rate %. |
| **Static Region Filters (`East` vs. `Central`)** | Fixed member filters prevent executives from switching dynamically to `West` or `South` without duplicating sheets. | Bind `[Primary Region]` and `[Secondary Region]` parameters to calculated filter predicates. |
| **Missing Quotas, Targets & YoY Growth** | `$678,781` vs. `$501,240` establishes relative rank, not whether either territory met its annual budget (`Actual vs. Target %`). | Ingest regional quota tables and add YoY (`2014 → 2017`) growth variance pills. |
| **Distinct Orders vs. Order Line Items** | Without displaying `COUNTD([Order ID])` directly alongside `Order Line Items` (`2,848` / `2,323`), casual readers may confuse item rows with checkout volume. | Surface both **`Distinct Orders`** (`~1,402` / `~1,174`) and **`Order Line Items`** side-by-side in the KPI strip. |



