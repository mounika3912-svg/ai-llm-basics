# Develop UI/UX Design Prompts

## Overview
This project documents and compares **three versions** of UI/UX design prompts tested on the same design scenario to show how clear user goals, platform details, and constraints improve UI/UX outputs. No private or personal data is included in any prompt or output.

## Scenario (Same Input for All Versions)
- **Product:** A mobile expense and split-bill tracker for college students and roommates.

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)
**Prompt:**
> Design a UI/UX for an expense tracker app.

**Output:**
- Suggested generic screens (Home, Add Expense, Profile) and basic layout ideas.
- Lacked clear user flow details, edge cases, and mobile-specific usability considerations.

---

### Version 2: Improved Prompt
**Prompt:**
> Act as a UI/UX designer. Design the mobile app UI for a budget and bill-splitting app for college students. Include main screens, navigation flow, typography hierarchy, and color palette ideas.

**Output:**
- Provided a clearer screen list (Dashboard, Quick Add, Group Split, Settle Up) and basic navigation flow.
- Added visual hierarchy and color suggestions, though accessibility and edge cases were still light.

---

### Version 3: Detailed Prompt with Constraints (Best)
**Prompt:**
> Act as a senior product UI/UX designer. Design a mobile-first (iOS & Android) UI/UX concept for college students and roommates who need to log daily expenses and split shared bills quickly without confusion.
>
> Include:
> 1. Target user and core goal (fast expense logging and clear "who owes whom" balances).
> 2. Key screens and user flow (Onboarding/Group setup, Home Balance Dashboard, Quick Add Expense, Split Breakdown, and Settle Up).
> 3. Layout, platform, and accessibility constraints (thumb-friendly bottom navigation, WCAG AA contrast, and empty/pending states).
> 4. Design system notes (color roles, typography scale, and component states).

**Output:**
- Generated a structured user flow, specific UI components, status states (settled vs. pending), and accessibility-focused layout choices ready for wireframing.

---

## What Worked Best and Why
- **Version 3 worked best** because it clearly named the user, their goal, the platform, and practical constraints (fast logging, thumb reach, contrast, and edge states).
- Moving from Version 1 to Version 3 changed the output from a generic outline into a practical, structured UI/UX direction.

## How to View This Work
1. Open this GitHub repository in a browser or private/incognito window.
2. Read `README.md` to see all three prompt versions, outputs, and comparison notes.

## What I Learned
- Clear user goals, platform context, and constraints make UI/UX prompts much more useful than vague requests.
- Mentioning states and accessibility early leads to cleaner and more realistic design outputs.
-
