# Create Few-Shot Prompts

## What I Did
- **AI Tool Used:** Gemini
- **Task / Problem:** Convert raw customer support messages into a consistent short format with `Issue` and `Priority` (`Low`, `Medium`, `High`).

## How to See It
1. Open this repository in a browser (including an Incognito/Private window to confirm it is publicly accessible).
2. Read the **Before Prompt and Output** and **After (Few-Shot) Prompt and Output** sections below to compare the results.

## Before Prompt and Output
**Prompt:**
> Extract the issue and priority (Low, Medium, High) for this message: "App crashes right after login on Android."

**Output:**
> Issue: App crashes right after login on Android.
> Priority: High

## After (Few-Shot) Prompt and Output
**Prompt:**
> Follow the exact format shown in the examples below.
>
> Example 1:
> Input: "Can I change my display name in profile settings?"
> Output: Issue: Profile display name change | Priority: Low
>
> Example 2:
> Input: "Invoice PDF is not downloading on desktop browser."
> Output: Issue: Invoice PDF download failure | Priority: Medium
>
> Example 3:
> Input: "Payment was deducted twice during checkout."
> Output: Issue: Duplicate payment on checkout | Priority: High
>
> Now process this input:
> Input: "App crashes right after login on Android."
> Output:

**Output:**
> Issue: App crash after login on Android | Priority: High

## What Changed and Why
- **What changed:** In the before prompt, no examples were provided, so the AI chose its own multi-line layout. In the after prompt, three input-output examples were given, so the AI followed the exact single-line `Issue: ... | Priority: ...` pattern and concise wording style.
- **Why:** Few-shot examples show the model the exact structure, tone, and labeling pattern expected before it generates the answer for the new input.

## What I Learned
- Few-shot prompting works best when you want consistent formatting, tags, or classification across many similar inputs without writing long rules.
-
