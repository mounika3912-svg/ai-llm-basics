# Generate Analytics Report Prompts

## What I Did
I created and compared three prompt versions (V1 Basic, V2 Structured, V3 Research/Data-Grounded & Action-Ready) to generate an analytics report summary from the same anonymized, dummy analytics dataset using a free AI tool, without including any private or personal data.

## Shared Input Data (Anonymized Analytics Notes — No Personal Data)
- **Product / Context:** Weekly performance metrics for a sample online storefront (anonymized/dummy data)
- **Observed Metrics (Aggregated & Non-Personal):**
  - Week 1: 1,200 visits, 60 orders, $3,000 revenue
  - Week 2: 1,500 visits, 66 orders, $3,168 revenue
  - Week 3: 1,350 visits, 54 orders, $2,592 revenue
  - Additional context: No traffic-source breakdown, refund rates, or external campaign notes are included in the raw dataset.

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)
**Exact Prompt:**
> Summarize this analytics data: Week 1 had 1,200 visits, 60 orders, $3,000 revenue; Week 2 had 1,500 visits, 66 orders, $3,168 revenue; Week 3 had 1,350 visits, 54 orders, $2,592 revenue.

**Output:**
The store had a decent three-week run. Traffic and sales went up in Week 2 and dipped a bit in Week 3, which is pretty normal for online businesses. Overall, things look steady with room to grow.

---

### Version 2: Structured Prompt
**Exact Prompt:**
> Act as a data analyst. Using the weekly storefront metrics provided (1,200 visits, 60 orders, $3,000 revenue in Week 1; 1,500 visits, 66 orders, $3,168 revenue in Week 2; 1,350 visits, 54 orders, $2,592 revenue in Week 3), generate an analytics report. Include sections for Executive Summary, Metric Trends, Key Observations, and Next Steps. Use only anonymized/dummy figures and do not include any personal data.

**Output:**
- **Executive Summary:** Across the three-week period, activity peaked in Week 2 across visits, orders, and revenue before declining in Week 3.
- **Metric Trends:**
  - Visits: 1,200 (Week 1) -> 1,500 (Week 2) -> 1,350 (Week 3)
  - Orders: 60 (Week 1) -> 66 (Week 2) -> 54 (Week 3)
  - Revenue: $3,000 (Week 1) -> $3,168 (Week 2) -> $2,592 (Week 3)
- **Key Observations:** Week 3 visits (1,350) stayed above Week 1 (1,200), even though orders (54) and revenue ($2,592) fell below Week 1.
- **Next Steps:** Check what changed in Week 3 (such as promotions, checkout flow, or visitor mix) and compare against historical baselines.

---

### Version 3: Data-Grounded & Decision-Ready Prompt (After / Best)
**Exact Prompt:**
> You are a careful analytics reporting assistant creating a concise report from verified, anonymized metrics. Grounding Data (do not invent unsupported facts or external causes):
> - Week 1: 1,200 visits, 60 orders, $3,000 revenue
> - Week 2: 1,500 visits, 66 orders, $3,168 revenue
> - Week 3: 1,350 visits, 54 orders, $2,592 revenue
>
> Rules: Use only the provided numbers or direct calculations verified against the source data; state any percentage changes clearly; explicitly list missing context rather than guessing reasons. Output Format:
> 1. Report Snapshot (totals & peak week)
> 2. Week-over-Week Metric Breakdown (exact numbers & percentages)
> 3. Data Gaps & Missing Context
> 4. Actionable Follow-Ups (1 check + 1 reporting improvement)
> Keep tone objective, specific, and concise (under 220 words).

**Output:**
1. **Report Snapshot**
   - Total across Weeks 1–3: 4,050 visits, 180 orders, and $8,760 revenue. Peak week for all three metrics was Week 2 (1,500 visits, 66 orders, $3,168).
2. **Week-over-Week Metric Breakdown**
   - Visits: +25.0% in Week 2 vs. Week 1 (1,500 vs. 1,200); -10.0% in Week 3 vs. Week 2 (1,350 vs. 1,500), or +12.5% vs. Week 1.
   - Orders: +10.0% in Week 2 vs. Week 1 (66 vs. 60); -18.18% in Week 3 vs. Week 2 (54 vs. 66), or -10.0% vs. Week 1.
   - Revenue: +5.6% in Week 2 vs. Week 1 ($3,168 vs. $3,000); -18.18% in Week 3 vs. Week 2 ($2,592 vs. $3,168), or -13.6% vs. Week 1.
3. **Data Gaps & Missing Context**
   - Traffic sources, conversion rates, refund rates, and reasons for the Week 3 order/revenue drop are not present in the provided data.
4. **Actionable Follow-Ups**
   - Check: Audit Week 3 order completion and pricing/promo logs against the raw dataset.
   - Reporting Improvement: Include channel-level counts and order timestamps in future exports.

---

## Comparison: What Changed and Why

| Version | Key Change | What Worked | Limitation |
| :--- | :--- | :--- | :--- |
| **V1 (Basic)** | Generic one-line summary request with minimal constraints | Fast, high-level overview | Vague wording ("pretty normal") without exact figures or percentages |
| **V2 (Structured)** | Added analyst role and 4 clear report sections | Easy to scan and separated trends from next steps | Can still offer broad assumptions without strict verification rules |
| **V3 (Data-Grounded & Decision-Ready)** | Added strict "do not invent facts" rule, explicit percentage/source check requirement, missing-data callouts, and concise format | Every number and percentage traces directly to the source data, and missing context is clearly flagged | Requires clean, verified input numbers and manual verification before publishing |

## What Worked Best and Why
Version 3 worked best because instructing the AI not to invent unsupported causes, state percentages clearly, and call out missing information turned a generic summary into a reliable, verifiable analytics report. Checking every number and percentage against the source data ensured accuracy before sharing.

## How to See It
1. Open the GitHub repository link in an **Incognito / Private** browser window.
2. Navigate to the target folder or repository root.
3. Open `README.md` to view all exact prompts, outputs, comparison table, and notes.

## What I Learned
- Vague prompts produce generic summaries that lack exact figures and clear structure.
- Explicit constraints against guessing or inventing reasons make AI analytics outputs much safer and more trustworthy.
- Always checking every number and percentage against the source data is essential before submitting or sharing an AI-generated report.
