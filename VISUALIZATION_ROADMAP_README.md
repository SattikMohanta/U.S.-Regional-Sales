# 🎨 From Rudimentary Draft to Executive Dashboard: A Human-First DIY Visualization Roadmap

> **Purpose:** A practical, step-by-step playbook showing **how a real analyst turns a cluttered beginner Tableau draft into an executive-ready, reusable BI system**—covering visual thinking, exact Tableau UI clicks, color architecture, scalable calculations, and a repeatable QA checklist you can clone for any future project.

---

## 🗺️ The 4-Stage Visual Evolution (At a Glance)

| Stage | What It Looked Like | The Human Problem I Spotted | Key Fix Applied |
| :--- | :--- | :--- | :--- |
| **Stage 0: Rudimentary Draft** | `./assets/original_tableau_dashboard_snapshot.png` | *"I squeezed 10 charts onto 1 screen—headers truncated (`Avg Sale..`), bright teal table bars shouted louder than the numbers, and 17 tiny sparklines turned into unreadable noise."* | Stopped adding charts and started auditing hierarchy, accuracy, and whitespace. |
| **Stage 1: White Refined Cut** | `./assets/original_cut_white_refined.png` | *"Stakeholders liked the clean white 2-row wide layout, but needed readable trends, `$` formatting, cohesive maps, and accurate East-only `%` shares."* | Kept `#FFFFFF` simplicity, replaced teal fills with soft tints (`#EFF6FF`/`#FFFBEB`), unified map hues, and built `2×3` Top-6 trend grids. |
| **Stage 2: Dark-Slate Panoramic** | `./assets/original_dashboard_polished.png` | *"For screen shares and portfolio thumbnails, white glared—and I wanted sharper visual contrast between East and Central."* | Translated the exact `2.59:1` wide layout into a low-glare Dark-Slate palette (`#0D1117` + `#38BDF8` Cyan / `#FBBF24` Amber). |
| **Stage 3: Final 2-Page Executive Cut** | `./assets/consolidated_dashboard_snapshot.png` | *"Putting KPIs, 17-row rankings, maps, and trends on one screen forced scrolling on laptops. Executives need KPIs + mix on Page 1, and geography + seasonality on Page 2."* | Split into **Page 1 (KPIs + Pareto Mix)** & **Page 2 (Geo Maps + `2×3` Monthly Trends)** using responsive `Automatic` zero-gap containers. |

---

## 🧭 Part 1: Step-by-Step DIY Roadmap (Beginner Draft → Final Cut)

Think of building a great dashboard in **5 human passes**, never all at once:

### Pass 1: Audit Data Accuracy Before Touching Colors *(The "Trust First" Pass)*
Before styling anything, ask: *"If a VP questions a single percentage on screen, can I defend the math?"*
1. **Check Every Filter Scope:** In our initial draft, `Eastern %sales` accidentally had both `Central` and `East` checked in its `Region` filter (`$1,180,021` denominator instead of `$678,781`). Unchecking `Central` immediately corrected East's #1 category (`Phones` **`14.82%`** over `Chairs` **`14.18%`**).
2. **Audit Metric Names vs. Formulas:** Never label a row count (`COUNT(Orders)`) as *"Orders"* when another card uses distinct orders (`COUNTD([Order ID])`).
   - Alias row counts cleanly as **`Order Line Items`** (`2,848` East / `2,323` Central).
   - Create an explicit **`No. of Orders`** = `COUNTD([Order ID])` alongside **`Avg Sales/order`** = `SUM([Sales]) / COUNTD([Order ID])`.
3. **Standardize Formats Early:** Format every currency measure once (`c"$"#,##0`) and percentages to 2 decimals (`0.00%`) so numbers never look like raw database integers (`45,033` → `$45,033`).

---

### Pass 2: Fix Layout & Information Hierarchy *(The "5-Second Scan" Pass)*
A human viewer reads **top-left → top-right → left-to-right**, not 10 random boxes at once.
1. **Separate Summary From Exploration (2-Page Rule):**
   - **Page 1 (`Consolidated Executive Dashboard`):** Answers *"Who is winning, by how much, and in which categories?"* (Top Title + Delta Badges → 5 Unified KPI Cards → Ranked Horizontal Bars + Detail Tables → 1-Sentence Executive Insight).
   - **Page 2 (`Geo Maps & Monthly Trends`):** Answers *"Where are we selling, and when do demand spikes hit?"* (Side-by-Side State Maps + Top-6 `2×3` Monthly Trends + `Other Peaks` footer).
2. **Use Zero-Gap Tiled Containers (`Horizontal` & `Vertical`):**
   - Put everything inside one outer `Vertical` container, then nest `Horizontal` rows inside it.
   - Use **Outer/Inner Padding (`3px–5px`)** for breathing room—never float boxes blindly, and set Dashboard Size to **`Automatic`** (or `Range`) so nothing clips on a `1366×768` laptop screen.
3. **Eliminate Truncated Labels (`...`):**
   - Give `Sub-Category` row headers at least `100–110px`, measure columns `66–88px`, and trim verbose axis/title text so Tableau never prints `Avg Sale..` or `Sub-Catego..`.

---

### Pass 3: Tame Dense Charts *(Turning 17 Unreadable Sparklines Into `2×3` Small Multiples)*
When you stack 17 line charts vertically in Tableau, each row shrinks to ~20 pixels and becomes flat noise. Here is the DIY fix:
1. **Curate to the Pareto Top 6:** Keep only each region's top 6 revenue drivers (`Phones, Chairs, Storage, Machines, Binders, Copiers` for East; `Chairs, Phones, Binders, Storage, Tables, Copiers` for Central).
2. **Build a `2×3` Trellis Grid Using Two Tiny Calculated Fields:**
   - **Static/Ordered Version** (exact control over card placement):
     ```tableau
     // Grid Col (1 to 3)
     CASE [Sub-Category]
     WHEN "Phones" THEN 1 WHEN "Machines" THEN 1
     WHEN "Chairs" THEN 2 WHEN "Binders" THEN 2
     WHEN "Storage" THEN 3 WHEN "Copiers" THEN 3
     END
     ```
     *(Repeat for `Grid Row` returning `1` for row 1 and `2` for row 2.)*
   - **Scalable Auto-Grid Version** (works for *any* Top-6 filter automatically):
     ```tableau
     // Auto Col (1..3) — Compute Using: Sub-Category
     (INDEX() - 1) % 3 + 1

     // Auto Row (1..2) — Compute Using: Sub-Category
     INT((INDEX() - 1) / 3) + 1
     ```
3. **Clean Up the Grid Chrome:**
   - Put `[Grid Col]` + `MONTH([Order Date])` on **Columns**, and `[Grid Row]` + `SUM([Sales])` on **Rows**.
   - Put `Sub-Category` on **Detail** and **Text**, plus `SUM([Sales])` on **Text**.
   - Right-click `[Grid Col]` and `[Grid Row]` → uncheck **Show Header** (hides `1, 2, 3` and `1, 2`).
   - Right-click `SUM([Sales])` axis → uncheck **Show Header** (removes repetitive vertical `Sales` titles).
   - Under **Label → Marks to Label → Min/Max**, select **Maximum only** and format the Label text as:
     ```text
     <Sub-Category>
     Peak: <SUM(Sales)>
     ```
4. **Don't Lose Secondary Insights:** Add one clean **Text Box (`Other Peaks`)** below the grid calling out notable spikes outside the Top 6 (e.g., Central `Machines $14,300`, East `Bookcases $9,724`).

---

### Pass 4: Apply Intentional Color Coding *(Semantic Palette, Not Rainbow Decoration)*
Color should act like **traffic signals for the brain**—not a box of crayons.
1. **Pick One Color Per Entity (Consistent Everywhere):**
   - Every East KPI, bar, trend line, and state map uses **Blue/Cyan**.
   - Every Central KPI, bar, trend line, and state map uses **Amber/Gold**.
   - Fix your Geo Maps (`Eastern states`, `Central states`) so all 14 East states share shades of Blue/Cyan and all 13 Central states share shades of Amber/Gold—no random pink/brown/green states!
2. **Reserve Red & Green Strictly for Performance Signals:**
   - **Emerald Green:** East's `+35.4%` lead delta pills and **Top 3** sub-categories.
   - **Coral Red:** **Bottom 2** tail sub-categories (`Labels`, `Fasteners`).
   - **Formula for Tableau (`Bottom Color Coding`):**
     ```tableau
     IF ATTR([Sub-Category]) = "Labels" OR ATTR([Sub-Category]) = "Fasteners" THEN "Bottom 2"
     ELSEIF RANK(SUM([Sales])) <= 3 THEN "Top 3"
     ELSE "Standard"
     END
     ```
     *(Tip: Set **Compute Using → `Sub-Category`**. Drop onto **Color** on your `Measure Values` table to highlight Top-3/Bottom-2 numbers, or onto a `MIN(0)` Text placeholder column next to green `Total Sales` on bar charts to color the label text itself!)*
3. **Watch Out for Tableau's White Row-Header Trap (Dark Mode):**
   - If you turn on alternating row striping (**Format → Shading → Row Banding**) on a dark sheet, Tableau darkens the *data pane* but often leaves alternating **row headers (`Chairs`, `Machines`…)** bright white `#FFFFFF`!
   - Always set **Row Banding → Header** to your exact alternating dark shade (`#121822` / `#151C28`) as well as the Pane.
4. **Silence Chart Noise:** Set Grid Lines = **None**, Zero Lines = **None**, and hide redundant bottom `%` axes when bars already carry `$Total (Share %)` labels (`$100,615 (14.82%)`).

---

### Pass 5: Add Interactivity & Polish for Executive Scan
- **Cross-Highlighting (`Dashboard → Actions → Add Highlight Action`):** Highlight on **`Sub-Category`** across all sheets on select, so clicking `Copiers` in East lights up `Copiers` in the breakdown table and Central's side simultaneously.
- **Presentation Export (Optional High-Res Snapshot):** For LinkedIn/GitHub thumbnails, export or render a clean `2400px+` high-DPI visual summary preserving exact verified numbers.

---

## ♻️ Part 2: Making This Playbook Reusable & Scalable

Clone this exact framework for **any** two-group comparison (`West vs. South`, `Online vs. Retail`, `2025 vs. 2026`, `Product A vs. Product B`) using the reusable assets below.

### 1. Copy-Paste Design Token System (Light & Dark Themes)

| Token Role | White Refined Theme *(Print / Docs)* | Dark-Slate Theme *(Screen / BI)* | Where to Apply in Tableau |
| :--- | :---: | :---: | :--- |
| **Dashboard Canvas** | `#F8FAFC` | `#0D1117` | Dashboard → Format → Shading |
| **Card / Worksheet BG** | `#FFFFFF` | `#161D27` | Worksheet Shading (Pane + Header) |
| **Alternating Row Band** | `#EFF6FF` *(A)* / `#FFFBEB` *(B)* | `#121822` *(Bars)* / `#151C28` *(Tables)* | Format Shading → Row Banding (Pane **+ Header**) |
| **Section Header / Col Bar** | `#F1F5F9` | `#1C2533` / `#1E293B` | Text Banner Container + Column Headers |
| **Border Hairline** | `#E2E8F0` | `#2B3648` / `#243044` | Layout Pane → Item Border (`1px` solid) |
| **Primary Group (A)** | `#2563EB` *(Blue)* | `#38BDF8` *(Cyan)* | Group A Marks, Labels, State Map Ramp |
| **Secondary Group (B)** | `#D97706` *(Amber)* | `#FBBF24` *(Gold)* | Group B Marks, Labels, State Map Ramp |
| **Positive / Top-3 Accent** | `#059669` | `#34D399` | Delta Pills & Top-3 Tier Color |
| **Alert / Bottom-2 Accent** | `#DC2626` | `#F87171` | Bottom-2 Tail Tier Color |
| **Primary / Muted Text** | `#0F172A` / `#64748B` | `#F8FAFC` / `#94A3B8` | Titles, KPIs, Axis & Subtitles |

---

### 2. How to Scale From Hardcoded Regions to Dynamic Comparisons
Instead of locking sheets to `"East"` and `"Central"`, convert this template into a universal comparison engine in **3 steps**:
1. Create two string Parameters: **`[Primary Group]`** and **`[Secondary Group]`** (populated from `[Region]`, `[Segment]`, or `[Category]`).
2. Replace static Region filters on Group A sheets with `[Region] = [Primary Group]` (`True`) and on Group B sheets with `[Region] = [Secondary Group]` (`True`).
3. Replace static `Labels`/`Fasteners` checks in your tier formula with pure dynamic ranking so it works even if categories change:
   ```tableau
   IF RANK(SUM([Sales]), 'asc') <= 2 THEN "Bottom 2"
   ELSEIF RANK(SUM([Sales])) <= 3 THEN "Top 3"
   ELSE "Standard"
   END
   ```
4. Pair with the automated **`build_final_cut_twbx.py` / `build_white_refined_twbx.py`** Python styling scripts in `scratch/` whenever you want to batch-apply `THEME` tokens cleanly across dozens of worksheets in seconds.

---

### 3. Pre-Publish Human QA Checklist (Never Skip!)
Run these **6 checks** before sharing any `.twbx` or snapshot with leadership:
- [ ] **Denominator Sanity Check:** Do `% of Total` bars on each regional panel sum to **100.00%** within that single region?
- [ ] **Order vs. Line-Item Clarity:** Are distinct checkout counts (`COUNTD([Order ID])`) clearly separated from line-item row counts (`COUNT(Orders)`)?
- [ ] **Zero Truncation (`..` / `###`):** Open the dashboard at `1366×768` AND `1920×1080`—confirm zero clipped KPI cards, zero horizontal scrollbars, and all 17 rows visible.
- [ ] **Zero Unstyled White Boxes (Dark Mode):** Verify row headers (`Header` Banding) and `Field Labels` match the dark card background (`#000000` / `#ffffff` leak check).
- [ ] **Trellis Label Verification:** Confirm all 6 cells in each `2×3` trend grid display both their `Sub-Category` name and `Peak: $#,##0` (`Label Overlap` / culling checked).
- [ ] **Cross-Highlight Test:** Click one Sub-Category bar in Group A and verify the breakdown table and Group B respond cleanly.
