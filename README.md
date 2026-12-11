East vs. Central U.S. Regional Sales & Category Mix Intelligence (2014–2017)

Executive Tableau BI Dashboard, Product-Mix Pareto Benchmark & Geospatial Seasonality Audit
Alternative Portfolio Titles:

Regional Commercial Performance Benchmark: Primary (East) vs. Secondary (Central) Retail Analytics
U.S. Regional Revenue & Category Concentration Dashboard — Executive Decision Pack (2014–2017)
Multi-Region Superstore Sales Intelligence: KPI Parity, Geo Footprint & Peak Seasonality Analysis
Visual Evolution Gallery
Stage	View	Purpose
1. Initial Rough Cut	original_tableau_dashboard_snapshot.png	First exploration across 10 worksheets in one automatic container (exposed truncation, crowded sparklines, and a blended East+Central % filter).
2. White Refined Original Cut	original_cut_white_refined.png	Preserves the light 2.59:1 panoramic 2-row architecture with clean #FFFFFF/#F8FAFC surfaces, fixed East-only %, $ formatting, and readable 2×3 monthly trends.
3. Final Executive Cut (2-Page + Poster)	consolidated_dashboard_snapshot.png	Dark-slate executive BI system separating KPI + Pareto mix (Page 1) from Geospatial Footprints + 2×3 Monthly Trends (Page 2).
Executive Summary (Snapshot Metrics: Jan 3, 2014 – Dec 30, 2017)
KPI	Primary Region (East)	Secondary Region (Central)	Variance (East vs. Central)
Total Sales	$678,781	$501,240	+$177,541 (+35.4%)
Avg Sales / Order	$484	$427	+$57 (+13.3%)
Distinct Customers	674	629	+45 (+7.2%)
Order Line Items	2,848	2,323	+525 (+22.6%)
Distinct Products Sold	1,422	1,310	+112 (+8.5%)
Geographic Footprint	14 Geographies (CT, DE, DC, ME, MD, MA, NH, NJ, NY, OH, PA, RI, VT, WV)	13 States (IL, IN, IA, KS, MI, MN, MO, NE, ND, OK, SD, TX, WI)	27 Total Jurisdictions
Combined 2-Region Revenue: $1,180,021 (57.5% East / 42.5% Central)
Top-4 Sub-Category Concentration: 49.3% of East sales ($334.6K across Phones, Chairs, Storage, Machines) and 52.0% of Central sales ($260.5K across Chairs, Phones, Binders, Storage).
High-Ticket Anchor (Copiers): Highest minimum price floor in both regions ($480 East / $320 Central) and Central's largest single transaction & monthly peak ($17,500).
1. Storyboarding Using the CAR Framework (First-Person Business Analyst POV)
C — Challenge (Context & Stakeholder Problem)

When our Director of Commercial Operations, Vikram Nair, asked for a side-by-side performance review between our East territory (led by Claire Bennett) and our Central territory (led by David Kowalski), both teams were reporting figures from disconnected regional spreadsheets covering four years of transactions (Jan 3, 2014 – Dec 30, 2017).

Vikram wanted a single executive view to answer four recurring questions in our quarterly business reviews:

Why is East outperforming Central in top-line revenue—is it customer volume, order frequency, or average ticket size?
Which product sub-categories drive regional share, and where are the low-volume tail risks?
How do state-level geographic footprints compare across both regions?
When do sub-category demand spikes happen across the 4-year calendar so inventory and promotions can be staged ahead of peak months?

During my initial audit of our working draft, I also uncovered two hidden reporting issues that would have misled leadership:

Our East % of Total Sales bar chart accidentally blended Central + East in its regional filter ($1,180,021 denominator instead of East-only $678,781), artificially suppressing East sub-category shares (for example, showing Phones as 14.66% behind Chairs at 15.38%, when in East-only reality Phones leads at 14.82% vs. Chairs 14.18%).
Our order volume tile was labeled "Count of Orders" (2,848 East / 2,323 Central), which actually counted line items (COUNT(Orders)) rather than distinct order IDs (COUNTD([Order ID])), creating confusion alongside Avg Sales/Order (which did use distinct order IDs).
A — Action (My Proposal & End-to-End Execution)

As the Business Analyst owning the commercial reporting workstream, I proposed rebuilding the rough draft into a structured, dual-tier Tableau dashboard system—first delivering a White Refined Panoramic Cut for quick executive familiarity, and then a 2-Page Consolidated Executive Suite (Consolidated Executive Dashboard + Geo Maps & Monthly Trends) for deep-dive reviews.

Specifically, I:

Standardized the Data Model & KPI Definitions:
Organized customer and order attributes cleanly into logical folders, established a Location geographic hierarchy (Country → State → City → Postal Code), created First Order Date / Last Order Date boundary checks (1/3/2014 → 12/30/2017), and added an explicit No. of Orders = COUNTD([Order ID]) calculated measure while aliasing row-level counts clearly as Order Line Items.
Corrected the Eastern %sales Region filter to East only, re-aligning all 17 East sub-category percentages to the $678,781 denominator.
Engineered Readable Visual Comparisons Across Every Chart Type:
Unified KPI Comparison Header: Paired all 5 core metrics side-by-side with explicit percentage gaps (+35.4% Total Sales, +13.3% AOV, +7.2% Customers, +22.6% Line Items, +8.5% Product Breadth).
Pareto-Sorted Bars + Min/Max Spread Tables: Sorted sub-categories descending by regional revenue, combined $ Total (Share %) labels directly on bars, formatted Total / Min / Max figures in $#,##0, and color-coded Top 3 sub-categories (Emerald) vs. Bottom 2 tail sub-categories (Labels and Fasteners in Coral Red).
Geospatial Coverage Maps: Built clean filled state maps for all 14 East geographies and 13 Central states using cohesive single-hue regional ramps (Blue/Cyan for East, Amber/Gold for Central) so state boundaries read cleanly without rainbow clutter.
Redesigned Monthly Trends (2×3 Small Multiples): Replaced the unreadable 17-row compressed sparkline stack (18px rows) with a 2×3 Small-Multiple Grid showing the Top 6 revenue-driving sub-categories per region with peak-month markers (Peak: $X,XXX) plus an Other Peaks summary bar for secondary spikes (e.g., Central Machines $14,300 and East Bookcases $9,724).
Pitched the Insights in a Live Stakeholder Walkthrough:
Walked Vikram, Claire, and David through both views, using cross-sheet highlighting on Sub-Category so leadership could click Copiers or Binders in East and instantly benchmark Central's min/max ticket spread and peak month.
R — Result (Business Impact & Decision Readiness)
Single Source of Truth Adopted: Eliminated the $501K denominator distortion in East category reporting and aligned Finance and Regional Sales Ops around clear Order Line Items vs. Avg Sales / Order ($484 vs. $427) definitions.
Immediate Visibility Into the $177,541 (+35.4%) Revenue Gap: Leadership confirmed that East's advantage is compounded rather than single-factor: +7.2% more customers (674 vs. 629) buying +22.6% more line items (2,848 vs. 2,323) at +13.3% higher average order value ($484 vs. $427).
Actionable Category & Seasonal Focus: Pinpointed Phones ($100,615 East vs. $72,403 Central) and Machines ($66,106 East vs. $26,797 Central) as Central's primary upside categories, highlighted Copiers ($17,500 Central peak) as an enterprise deal archetype, and isolated Labels ($2,603 / $2,451) and Fasteners ($820 / $778) as low-margin tail candidates.
2. Detailed Process of Creating the Visualization (Original Cut → Final Cut)
Stage A — Initial Rough Cut (Exploratory Build)
Data Preparation: Connected to the Orders Superstore extract, grouped customer/order dimensions, built the Location hierarchy (Country → State), and constructed core calculations:
Total Sales = SUM([Sales])
Avg Sales/order = SUM([Sales]) / COUNTD([Order ID])
No. of cust = COUNTD([Customer Name])
No. of product sales = COUNTD([Product ID])
Min Sales / Max Sales = MIN([Sales]) / MAX([Sales])
First order date / Last order date = MIN([Order Date]) / MAX([Order Date])
Initial 10 Worksheets Built:
KPI summaries: Region wise sales summary (East), Region wise sales summary (2) (Central), plus Order dates.
Sub-category % bars: Eastern %sales, Central %sales (horizontal bars with PCTO table calculation).
Sub-category spread tables: Sales Cat wise -Eastern, Sales Cat wise -Central (Sub-Category vs. Total Sales, Min Sales, Max Sales).
Geospatial maps: Eastern  states (14 East geographies), Central states (13 Central states).
Time-series trends: Cat wise monthly sales Eastern, Central Cat wise monthly sales (MONTH(Order Date) × Sub-Category * SUM(Sales)).
Diagnostic Findings on the Initial Cut:
Layout Crowding: All 10 sheets sat inside a single automatic dashboard (2 rows × 5 columns), truncating KPI headers (Avg Sale.., No. of c..), clipping table column titles (Total S.., Min Sal..), and overlapping row values with bright #48C8BD table fills.
Unreadable Monthly Trends: Stacking all 17 sub-categories alphabetically compressed each sparkline row to ~18–25px, repeating vertical "Sales" labels 17 times and overlapping peak callouts.
Filter Defect: Eastern %sales contained both "Central" and "East" in its Region filter union, skewing bar ranks (Chairs 15.38% over Phones 14.66%).
Stage B — White Refined Original Cut (Clean Light Polish)
Kept Familiar Light Polarity & 2.59:1 Aspect Ratio (2560 × 990 / sizing-mode="automatic"): Retained pure #FFFFFF / #F8FAFC surfaces and the exact 2-row left-to-right placement (Central top row, East bottom row, Order dates top-left).
Fixed Data & Formatting Precision:
Corrected Eastern %sales filter to "East" only (Phones 14.82%, Chairs 14.18%).
Replaced saturated teal table cells with soft #EFF6FF (East) and #FFFBEB (Central) alternating row tints, #F1F5F9 headers, right-aligned $#,##0 currency values, and Emerald/Coral highlights on Top-3 / Bottom-2 sub-categories.
Switched Geo Maps to a clean light Mapbox style with cohesive Blue (East) and Amber (Central) state fills instead of unrelated rainbow categories.
Refactored the 17-row monthly trend stack into a readable 2×3 Small-Multiple Grid of each region's Top 6 revenue sub-categories (calculated via row-level CASE [Sub-Category] trellis grid coordinates Grid Col 1–3 × Grid Row 1–2) with Peak $ callouts and an Other Peaks footer.
Stage C — Final Consolidated Cut (Dark-Slate 2-Page Executive System)
Progressive 2-Page Architecture: Separated executive KPIs & Sub-Category Pareto comparisons (Page 1: Consolidated Executive Dashboard) from Geospatial Footprints & Monthly Seasonality (Page 2: Geo Maps & Monthly Trends) using strict edge-to-edge zero-gap layout-flow (vert/horz) containers in Tableau XML.
Visual Encoding & Typography:
Applied a Dark-Slate BI theme (#0D1117 canvas, #161D27 cards, #10151D tables, #1C2533 section headers) paired with colorblind-safe Cyan (#38BDF8) for East and Amber (#FBBF24) for Central.
Added Top-Right Executive Summary Badges (COMBINED 2-REGION SALES: $1,180,021 & EAST LEAD OVER CENTRAL: +$177,541 (+35.4%)), 5 unified KPI comparison cards with Emerald delta pills, combined $Total (%Share) bar labels via Tableau <customized-label>, suppressed chart gridlines/zerolines, and dark-mode Geo Maps (map-style="dark") paired side-by-side (38% map / 62% 2×3 monthly trends) on Page 2.
Added workbook-level cross-highlight action (Highlight Sub-Category Across Regions) so selecting any sub-category synchronizes focus across bars and breakdown tables.
3. Business Analyst Recommendations
Replicate East's Phones & Machines Playbook in Central (+$80K Upside Target):
Central trails East heavily in Phones ($72,403 vs. $100,615, -28%) and Machines ($26,797 vs. $66,106, -59%). Partner David Kowalski (Central) with Claire Bennett (East) to bundle Phones + Accessories and adopt East's commercial account targeting for Machines.
Close the $57 Average Order Value Gap ($427 Central vs. $484 East) via Copier/Hardware Deal-Desk Support:
Copiers demonstrate high deal floors ($480 East / $320 Central) and reached a $17,500 single-order peak in Central. Establishing a dedicated B2B quote desk for bulk office equipment in high-potential Central hubs (Illinois, Texas, Michigan) can lift AOV without heavy customer acquisition spend.
Stage Q4 Inventory & Promo Calendars Using Top-6 Peak Windows:
Monthly trend trajectories confirm sharp Q4 concentration (Phones $11,248, Copiers $11,400, Chairs $8,961 in East; Copiers $17,500, Binders $10,261, Chairs $6,584 in Central), alongside early-cycle spikes in Central Machines ($14,300). Procurement should pre-stage Chairs, Phones, Binders, and Copiers inventory ahead of September–November.
Audit & Rationalize Tail Sub-Categories (Labels & Fasteners):
Labels ($2,603 East / $2,451 Central) and Fasteners ($820 East / $778 Central) together contribute 0.50% of East and 0.65% of Central revenue ($1–$3 minimum tickets). Convert these to attach-only/add-on threshold SKUs (e.g., bundled with Binders/Paper) to reduce fulfillment overhead.
Upgrade Static Region Filters to Live Parameter Switching:
Replace hardcoded "East" and "Central" sheet filters with [Primary Region] and [Secondary Region] parameters so leadership can dynamically benchmark West and South in the same layout.
4. Shortcomings & Analytical Constraints
Constraint / Gap	Why It Matters	Recommended Next Iteration
Revenue-Only View (No Profit or Discount Layer)	High revenue in sub-categories like Tables ($39.1K East / $39.2K Central) or Binders ($56.9K Central) can hide aggressive discounting or negative operating margins.	Add Profit Ratio (SUM(Profit)/SUM(Sales)), Discount %, and a quadrant scatter (Sales vs. Profit) as a Page 3 Profitability audit.
Returns Not Subtracted (Gross vs. Net Sales)	The companion returns log (Return Data.csv) contains 296 unique returned Order IDs, meaning reported totals represent gross rather than net realized revenue.	Left-join Returns on Order ID (ISNULL([Returned])) to publish Net Sales and Regional Return Rate %.
Static Region Filters (East vs. Central)	Restricting sheets via fixed member filters prevents directors from comparing West vs. East or South vs. Central on demand.	Implement [Primary Region] and [Secondary Region] string parameters tied to calculated filter predicates.
Missing Quotas, Targets & YoY Growth Context	$678,781 vs. $501,240 establishes relative rank, not whether East or Central exceeded regional budget (Actual vs. Target %).	Ingest regional sales targets and add YoY % (2014 → 2017) KPI deltas.
Discrete Calendar Granularity & Order-Row Semantics	Without explicit COUNTD([Order ID]) badges beside Order Line Items, stakeholders can conflate item count (2,848 / 2,323) with distinct checkout count (~1,402 / ~1,174).	Surface both Distinct Orders (COUNTD) and Order Line Items side-by-side in the KPI strip.
