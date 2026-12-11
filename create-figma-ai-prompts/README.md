# Create Figma AI Prompts

## Overview
This repository compares **three versions** of Figma AI prompts tested on the same design input to show how clear structure, layout details, and component/accessibility instructions improve Figma AI drafts. No private or personal data is used anywhere.

## Input Scenario (Same for All Versions)
- **Screen / Feature:** A task & assignment tracker dashboard for university students.

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)
**Prompt:**
> Create a Figma AI design for a student assignment tracker dashboard.

**Output:**
- Produced a rough first draft with basic cards and placeholder text.
- Had uneven spacing, generic labels, and no clear status badges or mobile/desktop responsiveness.

---

### Version 2: Improved Prompt
**Prompt:**
> Design a clean dashboard UI in Figma for college students to track upcoming assignments, deadlines, and completion status. Include a top search/filter bar, summary cards, and an assignment list with due dates and priority tags.

**Output:**
- Generated a clearer layout with filter controls, summary stats, and task rows.
- Still needed stricter spacing consistency, auto-layout rules, and clear empty/overdue states.

---

### Version 3: Detailed Figma AI Prompt (Best)
**Prompt:**
> Create a structured Figma UI draft for a desktop student assignment tracker (1440px) focused on fast deadline scanning and low visual clutter.
>
> Include:
> 1. **Layout & Structure:** Left navigation rail, top header with search and status filter chips (All, Due Soon, Completed), 3 summary metric cards, and a structured assignment table/list.
> 2. **Components & States:** Reusable task rows with course tag, due date, priority badge (High, Medium, Low), checkbox state, and an empty state when no tasks match.
> 3. **Visual & Spacing Constraints:** 8px spacing grid, clear typographic hierarchy, high contrast text, and auto-layout friendly containers ready for manual refinement in Figma.

**Output:**
- Produced a much cleaner, modular draft with well-grouped sections, realistic labels, and status/empty states that were much easier to refine by hand in Figma.

---

## What Worked Best and Why
- **Version 3 worked best** because it specified the exact layout structure, reusable components/states, and spacing/contrast rules while treating the output as a starting draft to refine by hand.
- Changing from Version 1 to Version 3 reduced messy placeholder layouts and made manual polish in Figma much faster.

## How to View This Work
1. Open this public GitHub repository in a normal or private/incognito browser window.
2. Read `README.md` to view the three prompt versions, outputs, and comparison notes.

## What I Learned
- A Figma AI first draft should be treated as a starting point—layout, spacing, text, and components still need manual refinement.
- Giving clear structural and component details in the prompt produces much better initial drafts.
-
