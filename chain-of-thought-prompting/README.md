# Implement Chain-of-Thought Prompting

## What I Did
- **AI Tool Used:** Gemini
- **Task / Problem:** A shopkeeper buys a notebook for ₹40, sells it for ₹50, buys it back for ₹60, and sells it for ₹70. Find the net profit.

## How to See It
1. Open this repository in a browser (including an Incognito/Private window to confirm it is publicly accessible).
2. Read the **Before Prompt and Output** and **After (Chain-of-Thought) Prompt and Output** sections below to compare the responses.

## Before Prompt and Output
**Prompt:**
> A shopkeeper buys a notebook for ₹40, sells it for ₹50, buys it back for ₹60, and sells it for ₹70. What is the net profit?

**Output:**
> The net profit is ₹20.

## After (Chain-of-Thought) Prompt and Output
**Prompt:**
> Solve this step by step. Track every cash outflow (money spent) and cash inflow (money received) separately, show each step clearly, verify the net difference, and then state the final net profit.

**Output:**
> Step 1: First purchase — Cash spent = ₹40 (Cash flow: -₹40).
> Step 2: First sale — Cash received = ₹50 (Cash flow: +₹50).
> Step 3: Second purchase (buy back) — Cash spent = ₹60 (Cash flow: -₹60).
> Step 4: Second sale — Cash received = ₹70 (Cash flow: +₹70).
> Step 5: Total cash spent = ₹40 + ₹60 = ₹100.
> Step 6: Total cash received = ₹50 + ₹70 = ₹120.
> Step 7: Net profit = Total cash received - Total cash spent = ₹120 - ₹100 = ₹20.
>
> Final Answer: The net profit is ₹20.

## What Changed and Why
- **What changed:** In the before version, the AI gave a short direct answer without showing intermediate calculations. In the after version using chain-of-thought prompting, the AI broke the problem down into step-by-step cash inflows and outflows before giving the final answer.
- **Why:** Asking the model to reason step by step forces it to track each transaction explicitly rather than jumping straight to an answer, which reduces mistakes in multi-step logic and calculation tasks.

## What I Learned
- Chain-of-thought prompting makes AI reasoning transparent and easier to verify.
- Step-by-step prompting helps most in multi-step math, logical puzzles, debugging, and decision-making tasks where skipping a step can lead to errors.
-
