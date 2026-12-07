# Create Debugging Prompts

## What I Did
Tested a before debugging prompt and an after debugging prompt to find, fix, and explain a bug in a sample Python function using an AI tool, without sharing any private or personal data[span_4](start_span)[span_4](end_span).

## How to See It
Read this file (`debugging-prompts/README.md`) in this public GitHub repository (including in an Incognito/Private window to confirm public access)[span_5](start_span)[span_5](end_span).

## Prompts and Outputs

### 1. Before
- **Prompt:** Fix this Python code:
   python
def get_average(numbers):
    total = 0
    for n in numbers:
        total += n
    return total / len(numbers)

- **Output:**
   python
def get_average(numbers):
    total = 0
    for n in numbers:
        total += n
    return total / len(numbers)
  
*(In a quick run, it only added `len(numbers) > 0` without explaining why an empty list crashed.)*

### 2. After
- **Prompt:** Act as a senior Python engineer. Debug the following function, explain the exact root cause of any crash or edge-case bug (especially empty lists or non-numeric values), provide a clean fixed version with type hints and clear error handling, and add 2 short test cases without changing the overall logic:
  python
def get_average(numbers):
    total = 0
    for n in numbers:
        total += n
    return total / len(numbers)

- **Output:**
- **Root Cause:** Calling `get_average([])` raises a `ZeroDivisionError` because `len(numbers)` is `0`, and passing non-numeric items can raise a `TypeError` during addition.
- **Fixed Code:**
   python
def get_average(numbers: list[float]) -> float:
    """Return the arithmetic mean of a non-empty list of numbers."""
    if not numbers:
        raise ValueError("Cannot compute average of an empty list.")

    total = 0.0
    for n in numbers:
        if isinstance(n, bool) or not isinstance(n, (int, float)):
            raise TypeError("All items in numbers must be int or float.")
        total += float(n)

    return total / len(numbers)


# Test cases
print(get_average([10, 20, 30]))  # 20.0
print(get_average([5.5, 4.5]))    # 5.0


## What Changed and Why
- **What changed:** The before prompt asked generically to "fix" the code, whereas the after prompt requested the root cause, edge-case handling (empty list and invalid types), type hints, and test cases.
- **Why:** Asking for root-cause analysis and specific edge cases prevents surface-level patches and produces safer, easier-to-maintain debugging solutions.

## What I Learned
Giving exact error scenarios and edge cases in a debugging prompt helps the AI pinpoint real bugs and write reliable fixes instead of guessing.
