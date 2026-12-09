# Step 1 — Basic Reflection

Raw-Python implementation of the Reflection pattern: **generate → critique → revise**, as three separate LLM calls, no agent framework.

## What's here

- `generate(task)` — produces an initial output for a task
- `reflect(task, output)` — critiques that output honestly, pointing out specific flaws
- `revise(task, output, critique)` — produces an improved output using the critique
- A mini-project that runs the loop once on a concrete task (writing a Python function) and prints each stage so the improvement is visible

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env
# add your GROQ_API_KEY to .env
```

## Run

```bash
jupyter notebook basic_reflection.ipynb
```

Run all cells top to bottom. Output prints in three blocks: initial output, critique, revised output.

## Note on model

The step was specced for `llama-3.3-70b-versatile`, but Groq decommissioned it on Aug 16, 2026. The notebook defaults to `openai/gpt-oss-120b` instead, overridable via `GROQ_MODEL` in `.env`.

## Next

Step 2 covers Reflexion — turning this single-pass loop into an iterative one with memory across iterations.
