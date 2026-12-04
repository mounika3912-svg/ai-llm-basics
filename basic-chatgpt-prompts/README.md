# Create Basic ChatGPT Prompts

## What I Did
Tested a basic prompt without length limits and an improved prompt with a clear bullet/word limit using an AI tool, without sharing any private or personal data.

## How to See It
Read this file (`basic-chatgpt-prompts.md`) in this public GitHub repository.

## Prompts and Outputs

### 1. Basic Prompt (No Limit)
**Prompt:** Explain what a Git branch is.  
**Output:** A Git branch is a separate line of development in a Git repository. It allows you to create an isolated workspace where you can build new features, experiment with ideas, or fix bugs without affecting the main codebase (often called `main` or `master`). Internally, a branch in Git is simply a movable pointer to a specific commit. As you make new commits on that branch, the branch pointer moves forward automatically. Once your changes are tested and ready, you can merge the branch back into the main branch so everyone gets the updates.

### 2. Improved Prompt (With Bullet & Word Limit)
**Prompt:** Explain what a Git branch is in 3 short bullet points, maximum 15 words per bullet.  
**Output:**
- **Isolated workspace:** Lets you test features or bug fixes without breaking the main code.
- **Lightweight pointer:** Points to a commit and moves forward as you commit.
- **Easy merging:** Combines finished changes back into the main branch safely.

## What Changed and Why
Added a clear structure (3 bullet points) and a strict length limit (max 15 words per bullet) so the response stays concise and focused instead of becoming overly long.

## What I Learned
Saving both the exact prompt and output helps others see and repeat what I did, and setting length/format limits fixes overly long answers.
