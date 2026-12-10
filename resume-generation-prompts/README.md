# Resume Generation Prompts

## Overview
What I did: Tested and iterated prompts using an AI assistant to generate a clean, structured fresher software/intern resume draft without using any real personal or private data.

## Iteration 1 (Before)
### Prompt
Write a resume for a fresher looking for a software developer internship.

### Output
**[Name]**  
[Email] | [Phone] | [LinkedIn] | [GitHub]

**Objective**  
Motivated computer science fresher seeking a software developer internship to apply programming skills and learn new technologies in a dynamic team environment.

**Education**  
Bachelor of Engineering in Computer Science  
[College Name] — Expected [Year]

**Skills**  
Languages: Python, Java, C++, HTML, CSS, JavaScript  
Tools: Git, VS Code

**Projects**  
- **Student Management System:** Built a basic CRUD application to manage student records.
- **Portfolio Website:** Created a responsive personal portfolio webpage.

### What Changed & Why
- **Before vs. After change:** The first prompt was broad and gave generic filler lines (like "dynamic team environment") and a basic template without strict anti-hallucination or privacy guardrails. In the second prompt, I assigned a clear role/context, specified exact sections and bullet structure, added placeholder rules, and explicitly banned personal data and invented metrics.
- **Why:** Clear structure and explicit constraints prevent vague fluff, avoid accidental real personal info, and stop the AI from making up fake numbers or achievements that aren't true.

## Iteration 2 (After Improvement)
### Prompt
Act as a technical hiring reviewer. Help me draft a concise, honest resume outline for an entry-level Software Developer / Intern candidate using only placeholder fields (such as [Full Name], [City], [Project 1], [Tech Stack]).
Follow these rules:
1. Never include real names, phone numbers, emails, addresses, IDs, or real organization names.
2. Never invent metrics, percentages, or user counts; use [metric] placeholders only where real numbers exist.
3. Structure into: Target Role & Summary (max 3 lines), Core Technical Skills, Projects (2-3 bullets per project using Action + Tool/Stack + Outcome), and Education.
4. Keep language direct, specific, and free of clichés.

### Output
**[Full Name]**  
[City, State] | github.com/[username-placeholder] | linkedin.com/in/[profile-placeholder]

**Target Role & Summary**  
Entry-level Software Developer Intern with hands-on academic and self-driven experience building web and backend applications. Focused on writing clean, maintainable code, debugging issues systematically, and collaborating in Git-based workflows.

**Core Technical Skills**  
- **Programming & Web:** Python, JavaScript, HTML5, CSS3, SQL  
- **Frameworks & Tools:** Git, GitHub, REST APIs, VS Code  

**Projects**  
- **[Project Name 1 — e.g., Task Tracker App]** (`[Tech Stack]`)  
  - Built [core feature, e.g., task creation, filtering, and status updates] using [framework/language].  
  - Connected [frontend/backend] to [database/storage] to persist user data reliably across sessions.  
  - Improved [specific workflow or code organization, e.g., input validation and error handling] during testing.  

- **[Project Name 2 — e.g., API Utility / Mini Tool]** (`[Tech Stack]`)  
  - Implemented [endpoints/scripts] to automate [specific task] and format JSON responses.  
  - Tracked revisions and resolved bugs using Git branches and pull/commit history.  

**Education**  
**[Degree Name, e.g., B.E. / B.Tech in Computer Science]**  
[Institution Placeholder] | Expected [Graduation Year] | CGPA/Percentage: [Score Placeholder or omit]

## How to View My Work
1. Open the `resume-generation-prompts/` folder in this GitHub repository.
2. Read `README.md` to view the before-and-after prompts, outputs, and explanations.

## What I Learned
- **Specificity beats vagueness:** Defining exact sections, bullet formats, and tone turns generic AI text into a practical starting draft.

- **Guardrails matter:** Explicitly forbidding personal data and fake metrics keeps drafts safe and truthful before real details are added.
- **Iterative refinement:** Comparing before and after outputs makes it easy to spot weak phrasing and tighten instructions.
-
