# Develop Customer Persona Prompts

## What I Did
I created and compared **three prompt versions** (V1 Basic, V2 Structured, V3 Research-Grounded & Actionable) to generate a realistic customer persona from the same anonymized product research inputs using a free AI tool, without including any private or personal data.

## Shared Input Data (Anonymized Research Notes — No Personal Data)
- **Product:** A lightweight browser-based budget and expense tracker for early-career professionals
- **Observed User Patterns (Aggregated & Anonymized):**
  - Users aged 22–28 living in metro cities managing rent, food delivery, and small monthly savings goals
  - Most drop off from complex spreadsheets within 2 weeks because manual categorization takes too long
  - Primary trigger to try an app: realizing salary runs low mid-month without knowing where small expenses went
  - Key decision factors: fast 10-second entry, clear weekly spending limit view, and free starter tier

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)

**Exact Prompt:**
> Create a customer persona for a budgeting app for young professionals.

**Output:**
> **Name:** Priya Sharma  
> **Age:** 25  
> **Job:** Marketing Executive  
> **Bio:** Priya is a busy young professional who loves coffee, traveling, and shopping online. She wants to save more money and buy a house someday. She struggles to stick to a budget because she forgets to track her spending and finds finance apps too boring.

---

### Version 2: Structured Prompt

**Exact Prompt:**
> Act as a UX researcher. Based on these anonymized findings—users aged 22–28 in metro cities who quit spreadsheets after 2 weeks due to manual effort, struggle with mid-month cash dips from small daily expenses, and want 10-second expense logging plus a weekly limit view—create a customer persona. Include sections for Demographics, Goals, Pain Points, Current Habits, and Buying Triggers. Use a fictional placeholder name and no real personal data.

**Output:**
> **Persona:** "Budget-Conscious Beginner" (Placeholder: Aarav, 24)  
> - **Demographics:** Junior Software Analyst, lives in a shared apartment in a metro city, entry-level salary.  
> - **Goals:** Know exactly how much discretionary money is safe to spend each week; build a small emergency fund.  
> - **Pain Points:** Abandons detailed spreadsheets after two weeks; loses track of frequent small UPI/card spends; feels stressed around the 20th of the month.  
> - **Current Habits:** Checks bank balance only when a payment feels tight; notes big bills mentally but ignores small daily orders.  
> - **Buying Triggers:** Will adopt a free app if logging an expense takes under 10 seconds and shows a simple weekly remaining balance.

---

### Version 3: Research-Grounded & Decision-Ready Prompt (After / Best)

**Exact Prompt:**
> You are a product strategist building a research-backed customer persona from verified, anonymized user interviews.
> Grounding Data (do not invent unsupported facts):
> - Segment: Early-career workers (22–28) managing rent, daily food orders, and starter savings
> - Friction: Abandon spreadsheets within 14 days due to manual category tagging
> - Trigger moment: Mid-month balance shock from small untracked transactions
> - Must-haves: <10-second logging, clear weekly safe-to-spend number, free tier
> Output Format:
> 1. Role Archetype & Snapshot (fictional label, no real PII)
> 2. Jobs-to-be-Done (Functional & Emotional)
> 3. Top 3 Evidence-Backed Pain Points (linked directly to input data)
> 4. Objections & Dealbreakers (what makes them uninstall)
> 5. Product & Messaging Implications (1 concrete feature + 1 headline angle)
> Keep tone objective, specific, and concise (under 220 words).

**Output:**
> **1. Role Archetype & Snapshot**  
> *The Mid-Month Reality Checker* — Age 22–28, early-career salaried employee living in a metro city, balancing fixed rent with frequent small digital payments.
>
> **2. Jobs-to-be-Done**  
> - **Functional:** Log daily expenses in under 10 seconds and see a clear weekly safe-to-spend balance.  
> - **Emotional:** Feel in control of money without guilt or spreadsheet fatigue.
>
> **3. Evidence-Backed Pain Points**  
> - **Spreadsheet Drop-Off:** Quits manual trackers within 14 days because sorting categories feels like homework.  
> - **Invisible Micro-Spends:** Frequent small food and commute orders drain funds unnoticed until mid-month.  
> - **Delayed Visibility:** Checking raw bank statements only shows past damage, not what is safe to spend today.
>
> **4. Objections & Dealbreakers**  
> - Mandatory paid subscription upfront, slow multi-step entry forms, or cluttered investment charts.
>
> **5. Product & Messaging Implications**  
> - **Feature Focus:** Default to a single "Weekly Left to Spend" gauge on the home screen with one-tap entry.  
> - **Messaging Angle:** *"See what's safe to spend this week—without touching a spreadsheet."*

---

## Comparison: What Changed and Why

| Version | Key Change | What Worked | Limitation |
| :--- | :--- | :--- | :--- |
| **V1 (Basic)** | Generic one-line prompt with zero research data | Fast output | Invents clichés ("loves coffee and shopping") that are not useful for product decisions |
| **V2 (Structured)** | Fed anonymized research findings and requested 5 standard persona sections | Eliminated stereotypes and grounded pain points in actual user behavior | Still descriptive rather than directly tied to product/messaging decisions |
| **V3 (Research-Grounded & Decision-Ready)** | Added strict "do not invent facts" rule, Jobs-to-be-Done, dealbreakers, and product/messaging takeaways | Every point traces back to research data and translates directly into actionable product decisions | Requires clean, verified research notes beforehand |

### What Worked Best and Why
**Version 3** worked best because instructing the AI **not to invent unsupported traits** and requiring **dealbreakers + product/messaging implications** turned a generic bio into a trustworthy, practical decision tool.

---

## How to See It
1. Open the GitHub repository link in an **Incognito / Private** browser window.
2. Navigate to the `customer-persona-prompts/` folder.
3. Open `README.md` to view all exact prompts, outputs, comparison table, and notes.

---

## What I Learned
- Without real research inputs, AI defaults to generic stereotypes that can mislead product and marketing decisions.
- Explicitly telling the AI to stick only to provided anonymized data keeps personas accurate and trustworthy.
- Adding "Objections/Dealbreakers" and "Product Implications" makes a persona immediately useful for real work.
