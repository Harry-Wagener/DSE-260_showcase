# My contributions

EMBER was a four-person DSE-260 capstone. My role was engineer / architect. This page describes my personal contibutions. My team and I made contrubutions collectivly throughout the project. Teammates led the knowledge-graph, ETL, significant potions engineering and tooling, document retrieval, and the front-end
credit to the team in the [README](../README.md).

## 1. The agent core

I built EMBER's **LangGraph ReAct agent** (`agent.py`):

- A **model-agnostic LLM backend** — one OpenAI-compatible client driving either
  NRP-hosted open-weight models or OpenAI, selected at runtime via CLI flags /
  env, so models can be swapped as better ones appear and compared in MLflow.
- A **dynamic, per-user system prompt.** The agent is compiled once and shared
  across all requests, but each request carries its own BurnPro3D session token
  via a `ContextVar`. A `dynamic_prompt` middleware injects that caller's burn
  units into the prompt at model-call time and caches per token, so a shared
  agent stays per-user correct without re-hitting the BP3D API on every step.
- The **streaming loop** (`stream_mode="updates"`) that surfaces tool calls,
  results, and the final answer as they arrive, plus **MLflow autologging** of
  every run.

## 2. The ML parameter recommender

I built `recommend_parameters` (`recommend_parameters.py`), the tool that turns
burn objectives into actionable parameter ranges:

- Framed parameter selection as **constraint satisfaction** over an ensemble of
  **threshold logistic classifiers**, after regressors proved too weak (R² ≈ 0.47)
  for value prediction.
- Built the **inference pipeline**: a realistic ind grid from historical ERA5
  climatology + season-aware moisture grids, LANDFIRE fuel features read
  from cache at the unit centroid, a full parameter sweep, per-objective
  classifier inference, and an AND of pass masks to find scenarios meeting
  all goals.
- Returned ranges and per-parameter sensitivity, and when nothing passes,
  bottleneck diagnostics with a relaxation suggestion so the agent can
  iteratively help the user rather than dead-end.

## 3. The evaluation framework

I built the **LLM-as-judge evaluation harness** (`eval.py`) on `mlflow.genai`:

- Three judges via `make_judge` (tool-call correctness, tool-call
  efficiency, relevance), inspired by from the MLFlow's built in judges with the judge model routed independently of the
  agent under test (NRP via an explicit base-url + auth header).
- A batched runner (to work around rate limits) that aggregates yes/no judge
  feedback into per-scorer pass rates and persists results to MLflow + flat files
  for cross-run comparison — the basis for the [results](results.md) table.

## 4. Supporting work

- Authored the majority agent's system prompt (domain glossary, tool-routing rules,
  response style) and several tools (BurnPro3D and weather/climatology).
- Contributed to  MLflow observability setup, and to the
  team's repository documentation.
