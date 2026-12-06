# Develop Task-Specific Prompts

## What I Did
- **AI Tool Used:** Gemini
- **Task / Problem:** Convert a rough developer note about a login bug into a structured QA bug report ready for an issue tracker.

## How to See It
1. Open this repository in a browser (including an Incognito/Private window to confirm it is publicly accessible).
2. Read the **Before Prompt and Output** and **After (Task-Specific) Prompt and Output** sections below to compare the results.

## Before Prompt and Output
**Prompt:**
> Write a bug report for this: "Users get a 500 error when they enter a space at the end of their email on the login page."

**Output:**
> **Bug Report**
> When users enter a space at the end of their email address on the login page, the system returns a 500 Internal Server Error. This needs to be fixed so users can log in properly.

## After (Task-Specific) Prompt and Output
**Prompt:**
> Act as a QA engineer writing a bug ticket for a web application issue tracker. Using only the details below, create a structured bug report with these exact sections: `Title`, `Severity`, `Steps to Reproduce`, `Expected Result`, `Actual Result`, and `Suggested Fix`. Keep each section concise and actionable.
>
> Note: "Users get a 500 error when they enter a space at the end of their email on the login page."

**Output:**
> **Title:** Login fails with HTTP 500 error when email contains a trailing space
>
> **Severity:** Medium
>
> **Steps to Reproduce:**
> 1. Open the login page.
> 2. Enter a valid email address followed by a trailing space (e.g., `user@example.com `).
> 3. Enter a valid password and click Login.
>
> **Expected Result:** Trailing whitespace is trimmed automatically (or a clear validation message is shown), and login succeeds without a server crash.
>
> **Actual Result:** The server throws an unhandled `500 Internal Server Error`.
>
> **Suggested Fix:** Trim leading and trailing whitespace on the email input field on both the frontend and backend before authentication lookup.

## What Changed and Why
- **What changed:** The before prompt asked generically for a bug report, producing a single short paragraph without reproduction steps or expected vs. actual behavior. The after prompt was tailored specifically for a QA bug-tracking workflow with a defined role, exact section headers, and conciseness rules.
- **Why:** Task-specific prompts align the AI's output with the exact workflow, terminology, and fields required for that job, making the output immediately usable without manual rewriting.

## What I Learned
- Generic prompts produce generic paragraphs, whereas task-specific prompts with clear roles, required sections, and constraints produce ready-to-use work artifacts.
- Tailoring prompts to the exact downstream task saves editing time and ensures important details are never missed.
-
