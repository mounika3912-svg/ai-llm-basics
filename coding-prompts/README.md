# Develop Coding Prompts

## What I Did
Tested a basic coding prompt and an improved coding prompt with clear input/output rules, edge cases, and clean code requirements using an AI tool, without sharing any private or personal data[span_5](start_span)[span_5](end_span).

## How to See It
Read this file (`coding-prompts/README.md`) in this public GitHub repository (including in an Incognito/Private window to confirm public access)[span_6](start_span)[span_6](end_span).

## Prompts and Outputs

### 1. Basic Prompt (No Constraints)
- **Prompt:** Write a Python function to check if a string is a palindrome.
- **Output:**
python
def is_palindrome(s):
    return s == s[::-1]


### 2. Improved Prompt (With Edge Cases & Clean Code Rules)
- **Prompt:** Act as a Python developer. Write a clean, well-documented function `is_clean_palindrome(text: str) -> bool` that checks if a string is a palindrome after ignoring spaces, punctuation, and letter case. Handle empty strings safely, include brief inline comments, and add 3 simple test cases.
- **Output:**
python
import re


def is_clean_palindrome(text: str) -> bool:
    """Return True if text reads the same forward and backward (ignoring case and non-alphanumeric chars)."""
    if not text:
        return False

    # Keep only letters and numbers, then normalize to lowercase
    cleaned = re.sub(r"[^A-Za-z0-9]", "", text).lower()
    return cleaned == cleaned[::-1]


# Simple test cases
print(is_clean_palindrome("Never odd or even"))  # True
print(is_clean_palindrome("hello"))              # False
print(is_clean_palindrome(""))                   # False


## What Changed and Why
- **What changed:** The basic prompt returned a minimal one-liner that failed on uppercase letters, spaces, and punctuation. The improved prompt produced a type-annotated function that normalizes text, handles empty input, includes comments, and provides test cases.
- **Why:** Specifying edge cases (case, punctuation, empty strings), expected behavior, comments, and test cases makes the AI generate safer, production-ready code instead of a bare snippet.

## What I Learned
Clear requirements and edge-case instructions save debugging time when generating code with AI tools.
