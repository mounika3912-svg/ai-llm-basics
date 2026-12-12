# Generate LinkedIn Post Prompts

## What I Did
I created and compared **three prompt versions** (V1 Basic, V2 Structured, V3 Role + Hook + Experience-Driven) to generate LinkedIn post drafts from the same input topic using a free AI tool, without including any private or personal data.

## Shared Input Topic (No Personal Data)
- **Topic:** Learning Git branching and resolving merge conflicts during a team project
- **Audience:** Beginner developers and students
- **Goal:** Share a practical takeaway in a clear, engaging LinkedIn post

---

## Prompt Versions & Outputs

### Version 1: Basic Prompt (Before)

**Exact Prompt:**
> Write a LinkedIn post about learning Git branching and merge conflicts for beginners.

**Output:**
> Learning Git branching and merge conflicts is important for developers. Branches help you work on features separately, and merge conflicts happen when two changes touch the same lines. Practice regularly to get better at Git and collaborate smoothly with your team. #Git #Programming #Coding

---

### Version 2: Structured Prompt

**Exact Prompt:**
> Act as a developer advocate. Write a short LinkedIn post for beginners about what I learned from handling Git merge conflicts on a project. Include a strong opening hook, 3 concise bullet points with actionable tips, and a closing question to encourage comments. Keep it under 150 words and avoid jargon overload.

**Output:**
> Merge conflicts used to make me nervous—until I realized they just mean two ideas collided.
>
> Here is what helped me handle Git branches and conflicts much better:
> - Pull latest changes often before starting a new branch
> - Keep branches small and focused on one task
> - Read both sides carefully instead of blindly accepting changes
>
> Every conflict is a chance to slow down and check what actually changed. How do you usually untangle a messy merge? #Git #DeveloperTips #SoftwareEngineering

---

### Version 3: Experience-Driven & Specific Prompt (After / Best)

**Exact Prompt:**
> You are a software engineering student writing an authentic LinkedIn post based on real hands-on experience. Topic: resolving a tricky merge conflict while working on a shared feature branch before a deadline. Structure:
> 1. Hook based on a real moment of friction (no clichés)
> 2. What went wrong and how I checked the diff calmly
> 3. One clear lesson beginners can apply today
> 4. Low-pressure question at the end
> Tone: honest, practical, grounded, 130–170 words. Do not use fake metrics or personal details.

**Output:**
> Five minutes before pushing a feature update, `git status` reminded me I had a merge conflict—and for a second I almost panicked.
>
> Instead of rushing, I opened the diff, checked what my teammate and I each changed, and tested the combined code locally before committing. The fix took ten minutes, not an hour, because I stopped guessing and read the lines carefully.
>
> When you're learning Git, conflicts aren't a sign you broke the repo—they're a checkpoint asking you to verify your work. Treating `git diff` as a checklist instead of an error message changed how confident I feel shipping code.
>
> What's one coding habit that helped you stay calm when something broke? #BuildInPublic #Git #WebDevelopment

---

## Comparison: What Changed and Why

| Version | Key Change | What Worked | Limitation |
| :--- | :--- | :--- | :--- |
| **V1 (Basic)** | Single generic request with no structure or persona | Fast draft generation | Sounds generic, textbook-like, and lacks a hook or engagement |
| **V2 (Structured)** | Added role, format (hook + bullets + question), and word limit | Much cleaner readability and clear takeaways | Still slightly generalized rather than grounded in a specific moment |
| **V3 (Experience-Driven)** | Added real scenario framing, step-by-step reflection, and specific constraints | Most natural voice, clear cause-and-effect, and genuine reflection | Needs real user edits if adapting to another personal story |

### What Worked Best and Why
**Version 3** worked best because constraining the prompt to a **specific situation, natural progression (friction → calm check → lesson), and clear length/tone boundaries** stopped the AI from writing generic motivational filler.

---

## How to See It
1. Open the GitHub repository link in an **Incognito / Private** browser window.
2. Navigate to the `linkedin-post-prompts/` folder.
3. Open `README.md` to view all exact prompts, outputs, comparison table, and notes.

---

## What I Learned
- Small, focused prompt constraints (structure, tone, and length) improve output quality far more than vague adjectives like "make it viral."
- Grounding prompts in real, non-private experiences makes AI drafts sound much more authentic and useful to readers.
- Always review and verify AI outputs before publishing, and never paste private or personal data into prompts.
-
