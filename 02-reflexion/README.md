# Step 2 — Reflexion

Raw-Python implementation of Reflexion: extends Step 1's Reflection loop with **memory across attempts** and a **concrete evaluation signal**, no agent framework.

## What's here

- `generate(task, memory)` — produces an attempt, informed by past reflections
- `evaluate(task, output)` — runs the output's code against real test cases (not an LLM opinion) and returns pass/fail plus details
- `reflect(task, output, evaluation)` — turns a failure's test details into a concrete verbal reflection
- A memory list that accumulates reflections and feeds into each new `generate` call
- A mini-project: a `flatten(nested_list)` coding task, run for up to 4 attempts, stopping early on pass, printing output/evaluation/reflection each round

## Setup (Google Colab)

1. Upload `reflexion.ipynb` to Colab
2. Add your Groq key to Colab Secrets: left sidebar -> key icon -> new secret named `GROQ_API_KEY` -> paste your key -> toggle notebook access on
3. Run all cells top to bottom

## Note on model

Specced for `llama-3.3-70b-versatile`, decommissioned by Groq on Aug 16, 2026. Defaults to `openai/gpt-oss-120b` instead, overridable via `GROQ_MODEL`.

## vs. Step 1

Step 1's Reflection was one-shot and judged by the LLM's own opinion. Reflexion here loops across attempts, checks success concretely (test cases), and carries reflections forward as memory. That memory doesn't persist beyond a single run of the loop — see the notebook's summary for details.
