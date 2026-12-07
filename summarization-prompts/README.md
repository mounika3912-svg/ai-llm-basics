# Write Summarization Prompts

## What I Did
- **AI Tool Used:** Gemini
- **Task / Text:** Summarized a short public article on how artificial intelligence is used in healthcare diagnostics and clinical oversight.

## How to See It
1. Open this repository in a browser (including an Incognito/Private window to confirm it is publicly accessible).
2. Read the **Before Prompt and Output** and **After (Summarization) Prompt and Output** sections below to compare the responses.

## Before Prompt and Output
**Prompt:**
> Summarize this text: Artificial intelligence is transforming healthcare by assisting doctors in early disease detection, medical imaging analysis, and personalized treatment planning. In 2024, several hospitals reported up to a 30% reduction in diagnostic turnaround time when using AI-assisted radiology tools. However, healthcare experts emphasize that AI systems still require human oversight to prevent bias, protect patient privacy, and ensure clinical accountability.

**Output:**
> Artificial intelligence is helping doctors detect diseases early, analyze medical images, and plan personalized treatments, reducing diagnostic turnaround times by up to 30% in 2024, though experts note human oversight is still needed for privacy, bias, and accountability.

## After (Summarization) Prompt and Output
**Prompt:**
> Act as a technical editor. Summarize the following passage into exactly 3 concise bullet points for a busy healthcare administrator. Highlight the main benefit, key statistic, and primary risk/limitation, keep each bullet under 15 words, and use only the facts provided in the text without adding outside information: Artificial intelligence is transforming healthcare by assisting doctors in early disease detection, medical imaging analysis, and personalized treatment planning. In 2024, several hospitals reported up to a 30% reduction in diagnostic turnaround time when using AI-assisted radiology tools. However, healthcare experts emphasize that AI systems still require human oversight to prevent bias, protect patient privacy, and ensure clinical accountability.

**Output:**
> - **Core Applications:** AI supports early disease detection, medical imaging analysis, and personalized treatment plans.
> - **Efficiency Impact:** AI-assisted radiology tools cut diagnostic turnaround times by up to 30% in 2024.
> - **Key Requirement:** Human oversight remains essential to prevent bias, protect privacy, and maintain accountability.

## What Changed and Why
- **What changed:** In the before version, the AI gave a single generic paragraph that packed all ideas into one long sentence. In the after version using structured summarization prompting, the AI organized the summary into three short, labeled bullet points covering the core benefit, statistic, and limitation separately.
- **Why:** Defining a clear role, target audience, bullet format, and strict length/fact constraints forces the model to extract only the most important facts cleanly and makes the summary much easier to scan quickly.
-
