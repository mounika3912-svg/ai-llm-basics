 # Understand AI and LLM Basics

## What I Did
- Learned core LLM concepts such as next-token prediction, pretraining, RLHF, temperature, cutoff dates, and hallucinations.
- Tested an AI tool using a basic prompt and an improved prompt, comparing the outputs without sharing any personal data.

## How to See It
- Read this `README.md` file in the `ai-llm-basics` repository to view the exact prompts, outputs, and takeaways.

## Prompt Comparison
- **Prompt 1 (Basic):** Explain what an API is
- **Output 1:** An API (Application Programming Interface) is a set of rules, protocols, and tools that enables different software applications to communicate and exchange data with each other. It defines the methods and data formats that programs can use to request and exchange information, abstracting the underlying implementation while exposing only specific functionalities.

- **Prompt 2 (Improved):** Explain what an API is in simple words for a beginner using a restaurant waiter analogy and 3 short bullet points.
- **Output 2:** Think of an API like a **waiter in a restaurant**: you (the user) look at the menu and tell the waiter what you want, the waiter takes your order to the kitchen (the server/system), and brings your food back to your table.
  - **Connects two apps:** It acts as a messenger between the app you are using and the server holding the data.
  - **Hides complexity:** You do not need to know how the kitchen cooks the food—just how to place an order.
  - **Controls access:** Just like a menu only offers specific dishes, an API only shares the exact data or actions allowed.
- **What Changed & Why:** Adding a target level ("beginner"), a real-world analogy ("restaurant waiter"), and an output format ("3 short bullet points") made the answer much easier to understand.

## What I Learned
- LLMs predict the next token based on patterns rather than verifying facts, so answers can still be wrong or outdated.
- Specific, well-structured prompts produce much better outputs, and private/personal data should never be included in prompts.
