# Use Zero-Shot Prompting

## What I Did
- **AI Tool Used:** Gemini
- **Task / Problem:** Summarize a product release note for non-technical users without providing any few-shot examples.

## How to See It
1. Open this repository in a browser (including an Incognito/Private window to confirm it is publicly accessible).
2. Read the **Before Prompt and Output** and **After (Zero-Shot) Prompt and Output** sections below to compare the results.

## Before Prompt and Output
**Prompt:**
> Summarize this update: "We refactored the authentication middleware, added token rotation on refresh, and improved database index usage on user session queries."

**Output:**
> The authentication system was updated with token refresh rotation and better database indexing for session lookups.

## After (Zero-Shot) Prompt and Output
**Prompt:**
> Rewrite the following technical update in 2 short bullet points for non-technical users. Avoid jargon, explain the user benefit clearly, and do not include any examples.
>
> Update: "We refactored the authentication middleware, added token rotation on refresh, and improved database index usage on user session queries."

**Output:**
> - **Stronger account security:** Your sign-in session refreshes more safely in the background to help keep your account protected.
> - **Faster page loading:** Logging in and browsing while signed in feels quicker and more responsive.

## What Changed and Why
- **What changed:** The before prompt asked for a generic summary, giving a short technical paraphrase. The after prompt stayed zero-shot (no examples) but added clear audience, format, jargon-free rules, and user-benefit instructions, producing clear non-technical bullet points.
- **Why:** Even without examples, specifying the target audience, output length/format, and constraints guides the model to focus on what actually matters for that use case.

## What I Learned
- Zero-shot prompting works well for straightforward tasks when you clearly state the goal, audience, format, and constraints upfront.
- Adding clear boundaries in a zero-shot prompt can dramatically improve clarity without needing examples.
