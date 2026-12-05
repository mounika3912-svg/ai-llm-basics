# Structured Prompts

## What I Did
Tested a basic prompt and an improved structured prompt (with role, constraints, and clear output format) using an AI tool, without sharing any private or personal data.

## How to See It
Read this file (`structured-prompts/README.md`) in this public GitHub repository.

## Prompts and Outputs

### 1. Basic Prompt (No Structure)
* **Prompt:** Write a Python function to check if a number is prime.
* **Output:**
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, n):
        if n % i == 0:
            return False
    return True

### 2. Improved Prompt (Structured with Role, Constraints & Format)
* **Prompt:** Act as a Python developer. Write a function to check if an integer is prime. Handle negative numbers, 0, 1, and non-integers safely, check up to the square root, and include 2 test cases. Return only clean code.
* **Output:**
def is_prime(n):
    if not isinstance(n, int) or isinstance(n, bool) or n <= 1:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

print(is_prime(2))   # True
print(is_prime(15))  # False

## What Changed and Why
Added a clear role, edge-case rules (0, 1, negative numbers, non-integers), square-root loop optimization, and a strict output format so the code is cleaner and safer than the basic version.

## What I Learned
Saving both the exact prompt and output makes it easy to compare results, and giving clear structure + constraints gets better answers right away.
