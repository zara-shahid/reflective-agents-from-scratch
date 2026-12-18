# 05 - Measuring Whether Reflection Actually Helps

Fifth step in `reflective-agents-from-scratch`. Builds a small eval set with criteria defined upfront, and measures whether the Step 4 LangGraph reflection agent actually improves output quality compared to single-pass generation — instead of eyeballing outputs like Steps 1-4 did.

## What this covers

- `EVAL_SET` — 6 tasks, criteria fixed before generation: 3 coding tasks with test cases, 3 open-ended tasks with a scoring rubric
- `score(task_record, output)` — dispatches to `score_coding` (runs the code, returns fraction of tests passed, no LLM involved) or `score_open` (LLM-as-judge against the explicit rubric, 0-1 scale)
- `baseline_generate(task)` — single-pass generation, no reflection
- The Step 4 reflection agent, reused as the system under test
- A run over the full eval set: both conditions generated and scored per task, then aggregated into average scores and improved/same/worse counts

## Model note

Uses `openai/gpt-oss-120b`, same as Steps 3-4, since `llama-3.3-70b-versatile` is now Enterprise-only on Groq.

## Key distinction from Steps 1-4

Earlier steps built reflection loops and looked at whether individual outputs seemed better. This step asks the question directly, with criteria set before any output exists, and reports numbers — including where reflection makes things worse (overcorrection), which is easy to miss by eyeballing.

## How to run

1. `pip install -r requirements.txt`
2. Create a `.env` file in this folder with:
   ```
   GROQ_API_KEY=your_key_here
   ```
3. Open `measuring_improvement.ipynb` and run all cells. Expect ~18-24 LLM calls total (6 tasks x baseline + reflection loop + judge calls for the 3 open-ended tasks).
