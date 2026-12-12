# Develop Ad Copy Prompts

## What I Did
I created and compared **three prompt versions** (V1 Basic, V2 Character-Constrained, V3 Angle-Varied & Policy-Safe) to generate search ad copy drafts from the same input topic using a free AI tool, without including any private or personal data.

## Shared Input Topic (No Personal Data)
- **Product / Offer:** An online note-taking and task organization web app for college students and self-learners
- **Campaign Goal:** Drive clicks and free trial sign-ups from search intent
- **Channel Format:** Google Responsive Search Ad style (up to 30 characters per headline, up to 90 characters per description)
- **Constraint:** No private or personal data, no unverified claims or fake discounts

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)

**Exact Prompt:**
> Write ad copy for a student note-taking and task app.

**Output:**
> **Headlines:**
> - Student Note-Taking and Task App
> - Organize Your Notes and Tasks Easily
> - Best Study Planner App for Students Today
>
> **Descriptions:**
> - Keep your lecture notes, study tasks, and daily reminders in one simple workspace designed for students. Start using it today and stay organized.

---

### Version 2: Character-Constrained Prompt

**Exact Prompt:**
> Act as a performance copywriter. Write 4 headlines and 2 descriptions for a student note-taking and task web app. Every headline must be 30 characters or fewer, and every description must be 90 characters or fewer. Focus on clarity, study organization, and a clear call to action. Do not use personal data.

**Output:**
> **Headlines (<= 30 chars):**
> - Study Notes & Tasks in One App
> - Clean Notes for Busy Students
> - Plan Study Tasks Without Stress
> - Start Your Free Trial Today
>
> **Descriptions (<= 90 chars):**
> - Group lecture notes and daily tasks in one place. Try the free student workspace today.
> - Built for students who want simple notes, clear to-dos, and calm exam prep. Sign up free.

---

### Version 3: Angle-Varied & Strict Character-Budget Prompt (After / Best)

**Exact Prompt:**
> You are a search ad copywriter creating responsive search ad assets for a student note-taking and task web app.
> Input: Web app that combines lecture notes, study checklists, and weekly revision plans; free tier available.
> Rules:
> - Generate 5 headlines covering distinct angles: (1) core benefit, (2) workflow/feature, (3) exam/study outcome, (4) low-friction CTA, (5) short punchy line.
> - Strictly <= 30 characters per headline (include exact character count in parentheses).
> - Generate 2 descriptions, each strictly <= 90 characters (include exact character count in parentheses).
> - Avoid superlatives like "best" or "#1" and avoid private/personal data.

**Output:**
> **Headlines:**
> - Notes & Study Tasks Together (28 chars)
> - Lecture Notes + Weekly Plan (27 chars)
> - Calm Exam Prep & Checklists (27 chars)
> - Try the Free Student Plan (25 chars)
> - Less Clutter. Clearer Study (27 chars)
>
> **Descriptions:**
> - Turn class notes into clear study checklists and weekly plans. Start free in minutes. (87 chars)
> - Keep notes, tasks, and revision schedules synced in one calm space. Try it free today. (87 chars)

---

## Comparison: What Changed and Why

| Version | Key Change | What Worked | Limitation |
| :--- | :--- | :--- | :--- |
| **V1 (Basic)** | Single short prompt with no length limits or angle structure | Quick initial ideas | Exceeds 30-character headline limits and uses generic "best" phrasing |
| **V2 (Character-Constrained)** | Added persona, CTA focus, and explicit character ceilings (<= 30 / <= 90) | Much tighter, cleaner copy suited for ad slots | Still needs manual counting to verify exact character limits |
| **V3 (Angle-Varied & Strict Budget)** | Assigned distinct messaging angles, banned superlatives, and requested character counts | Balanced variety across headlines and concise, action-oriented descriptions | Always double-check character counts directly in the ad tool before publishing |

### What Worked Best and Why
**Version 3** worked best because separating **distinct angles** prevented repetitive headlines while pairing strict **character budgets** with a ban on unsupported superlatives produced clean, practical ad copy.

---

## How to See It
1. Open the GitHub repository link in an **Incognito / Private** browser window[span_2](start_span)[span_2](end_span).
2. Navigate to the `ad-copy-prompts/` folder[span_3](start_span)[span_3](end_span).
3. Open `README.md` to view all exact prompts, outputs, comparison table, and notes[span_4](start_span)[span_4](end_span).

---

## What I Learned
- Giving explicit character limits is essential for ad copy so headlines and descriptions do not get cut off or rejected.
- Assigning different angles (benefit, workflow, outcome, CTA) produces much stronger variations than repeating the same pitch.
- Never include private or personal data in prompts, and always verify character counts before submitting.
