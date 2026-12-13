# Create Power BI Insight Prompts

## What I Did
I created and compared three prompt versions (V1 Basic, V2 Schema & Visual-Structured, V3 DAX-Grounded & Verification-Ready) to generate Power BI executive insights and DAX measures from the same anonymized, dummy dataset using a free AI tool, without including any private or personal data.

## Shared Input Data (Anonymized Power BI Model Schema & Dummy Metrics — No Personal Data)
- **Data Model / Tables (Dummy Schema):**
  - `Sales` (`OrderID`, `OrderDate`, `Region`, `Category`, `Revenue`, `Cost`, `Quantity`)
  - `Calendar` (`Date`, `Month`, `Quarter`, `Year`)
- **Aggregated Sample Figures (Non-Personal):**
  - Q1 Total Revenue: $120,000 | Q1 Total Cost: $78,000 | Q1 Orders: 1,500
  - Q2 Total Revenue: $144,000 | Q2 Total Cost: $97,200 | Q2 Orders: 1,800
  - Regional Q2 Split: North ($64,000), South ($42,000), West ($38,000)

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)
**Exact Prompt:**
> Give me Power BI insights and a DAX formula for this sales data: Q1 Revenue $120,000, Cost $78,000; Q2 Revenue $144,000, Cost $97,200. Regions in Q2: North $64,000, South $42,000, West $38,000.

**Output:**
Sales grew nicely in Q2 compared to Q1, and the North region performed the best. You can use a basic DAX measure like `Total Sales = SUM(Sales[Revenue])` and show it on a bar chart to track your growth.

---

### Version 2: Structured Prompt
**Exact Prompt:**
> Act as a Power BI BI analyst. Using the anonymized schema (`Sales[OrderDate, Region, Category, Revenue, Cost]` linked to `Calendar[Date]`) and dummy Q1–Q2 metrics (Q1: $120,000 revenue, $78,000 cost; Q2: $144,000 revenue, $97,200 cost; Q2 Regions: North $64,000, South $42,000, West $38,000), generate:
> 1. Key Performance Insights (Revenue & Margin trends)
> 2. Recommended Power BI Visuals
> 3. DAX Measures for Total Revenue, Profit Margin %, and QoQ Revenue Growth %
> Do not use any personal or private data.

**Output:**
- **Key Performance Insights:**
  - Revenue increased by 20% from Q1 ($120,000) to Q2 ($144,000).
  - Gross profit rose from $42,000 in Q1 to $46,800 in Q2, though gross margin dipped slightly from 35.0% to 32.5%.
  - North led Q2 revenue at $64,000 (44.4% of Q2 total).
- **Recommended Power BI Visuals:**
  - KPI Cards for Revenue, Profit Margin %, and QoQ Growth %.
  - Clustered Bar Chart for Q2 Revenue by Region.
- **DAX Measures:**
  - `Total Revenue = SUM(Sales[Revenue])`
  - `Profit Margin % = DIVIDE(SUM(Sales[Revenue]) - SUM(Sales[Cost]), SUM(Sales[Revenue]), 0)`
  - `QoQ Revenue Growth % = VAR PrevQ = CALCULATE([Total Revenue], PREVIOUSQUARTER('Calendar'[Date])) RETURN DIVIDE([Total Revenue] - PrevQ, PrevQ, 0)`

---

### Version 3: Schema-Grounded & Verification-Ready Prompt (After / Best)
**Exact Prompt:**
> You are a senior Power BI developer creating verified dashboard insights and production-safe DAX from anonymized data.
> Grounding Schema & Data (do not invent columns or external business causes):
> - Tables: `Sales[OrderID, OrderDate, Region, Category, Revenue, Cost, Quantity]`, `Calendar[Date, Month, Quarter, Year]` (one-to-many active relationship on `Date` -> `OrderDate`).
> - Metrics: Q1 Revenue $120,000, Q1 Cost $78,000, Q1 Orders 1,500; Q2 Revenue $144,000, Q2 Cost $97,200, Q2 Orders 1,800; Q2 Regions: North $64,000, South $42,000, West $38,000.
>
> Rules: Use ONLY provided column names and verified math; handle divide-by-zero safely with `DIVIDE()`; explicitly note missing context instead of guessing; include a DAX testing checklist before publishing. Output Format:
> 1. Verified Executive Insights (exact numbers & percentages)
> 2. Production-Ready DAX Measures (formatted with `DIVIDE`)
> 3. Dashboard Layout & Visual Mapping
> 4. Pre-Publish DAX & Data Verification Checklist
> Keep response concise and structured.

**Output:**
1. **Verified Executive Insights**
   - **Revenue & Volume:** Q2 revenue grew +20.0% QoQ ($144,000 vs. $120,000) alongside a +20.0% order increase (1,800 vs. 1,500), keeping Average Order Value flat at $80.00.
   - **Margin Compression:** Gross profit increased +11.43% ($46,800 vs. $42,000), but Gross Margin % declined by -2.5 percentage points (35.0% in Q1 to 32.5% in Q2) because costs grew faster (+24.62%) than revenue.
   - **Regional Concentration:** North accounted for 44.44% ($64,000) of Q2 revenue, followed by South at 29.17% ($42,000) and West at 26.39% ($38,000).
   - **Data Gap:** Regional cost splits and product-category breakdowns are not in the summary, so root causes of the Q2 cost rise cannot be confirmed without slicing `Sales[Category]`.
2. **Production-Ready DAX Measures**
   ```dax
   Total Revenue = SUM(Sales[Revenue])

   Gross Profit = SUM(Sales[Revenue]) - SUM(Sales[Cost])

   Gross Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)

   QoQ Revenue Growth % =
   VAR PriorQuarterRev = CALCULATE([Total Revenue], PREVIOUSQUARTER('Calendar'[Date]))
   RETURN
       DIVIDE([Total Revenue] - PriorQuarterRev, PriorQuarterRev, 0)
