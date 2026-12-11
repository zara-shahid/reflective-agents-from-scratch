# 03 - Self-Correction with External Verification

Third step in `reflective-agents-from-scratch`. Extends Step 2's coding-task setup, but replaces the "does this look right" judgment (whether from the model itself or from an LLM reading test results) with real code execution as the source of truth.

## What this covers

- `generate_code(task)` — LLM generates a first-pass implementation
- `run_and_verify(code, test_cases, function_name)` — **no LLM call.** Executes the generated code, calls the function against every test case, and captures the real return values or exceptions
- `diagnose(code, error_output)` — LLM call that explains what's wrong, grounded in the actual execution output from `run_and_verify`
- `fix(code, diagnosis)` — LLM call that produces a corrected function based on that grounded diagnosis
- `self_correct(...)` — loops verify → diagnose → fix until tests actually pass or a max attempt limit is hit, printing every cycle (code, real execution output, diagnosis, fixed code)

The mini-project is an `is_prime(n)` task with edge cases (negative numbers, 0, 1, 2) that a first attempt commonly gets wrong, so you can watch verification-driven correction happen.

## Key distinction from Step 2

Step 2 (Reflexion) used test cases too, but the pass/fail signal was still routed through the model as feedback text. Here, `run_and_verify` runs the code directly and reports real Python output — actual return values, actual tracebacks. The LLM only comes back in afterward, to read that real result and act on it.

## How to run

1. `pip install -r requirements.txt`
2. Create a `.env` file in this folder with:
   ```
   GROQ_API_KEY=your_key_here
   ```
3. Open `self_correction_verification.ipynb` and run all cells.

## Limitation

This pattern needs a mechanical way to check correctness (code, math, structured data). It doesn't apply to open-ended tasks like writing, where there's no execution step to hand back an objective pass/fail.
