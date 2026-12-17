# 04 - Reflection as a LangGraph StateGraph

Fourth step in `reflective-agents-from-scratch`. Re-implements Step 1's raw-Python reflection loop (generate, critique, revise) as an explicit LangGraph `StateGraph`, using a conditional edge instead of a `while` loop.

## What this covers

- `State` — a `TypedDict` holding the task, current output, critique, and attempt count
- `generate`, `reflect`, `revise` — the same three logical steps as Step 1, now as graph nodes
- `decide_next` — a conditional edge function that routes back to `revise` or to `END`, based on the critique or the attempt limit
- A compiled `StateGraph` run via `app.stream(...)`, printing the state after every node transition
- Optional graph visualization (Mermaid diagram, with an ASCII fallback if there's no network access)

## Model note

`llama-3.3-70b-versatile` is now an Enterprise-only model on Groq and returns a 404 for standard API keys. This notebook uses `openai/gpt-oss-120b` instead — same Groq client, same call pattern, no other changes needed.

## Key distinction from Step 1

Same logic, different control flow. Step 1's `if critique_says_good or attempts >= max: break` becomes a standalone `decide_next` function the graph routes on, and the loop body becomes two separate nodes (`reflect`, `revise`) wired together with edges instead of living inside one `while` block.

## How to run

1. `pip install -r requirements.txt`
2. Create a `.env` file in this folder with:
   ```
   GROQ_API_KEY=your_key_here
   ```
3. Open `reflection_langgraph.ipynb` and run all cells.
