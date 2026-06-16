# Architecture

<p align="center">
  <img src="../assets/diagrams/architecture.svg" alt="EMBER system architecture" width="100%">
</p>

## Design philosophy: modularity

Agentic frameworks change monthly, so EMBER was built so any piece can be
improved, extended, or replaced without re-architecting the agent. Every data
source is wrapped as a tool rather than hard-wired into agent state. That
boundary is what let the team, for example, isolate and fix a token-bleed problem
between sessions, and swap the document-retrieval backend (PageIndex → LlamaIndex)
without touching the agent.

## The agent loop

EMBER's core is a LangGraph ReAct loop. A user query goes to the agent, which
acts (calls a tool) and observes the result, looping until it has enough
to answer — then returns a response. Two details matter:

- **Pydantic-validated tool calls.** Each tool's input schema is a Pydantic model.
  LangChain turns it into the JSON the LLM sees and validates arguments before
  the tool runs, catching malformed calls before they execute.
- **Dynamic, per-user system prompt.** The agent is compiled once and shared
  across requests, while each request carries its own BurnPro3D token (a
  `ContextVar`). A `dynamic_prompt` middleware injects the caller's burn units
  into the prompt at model-call time — and caches per token so the BP3D API is hit
  at most once per session rather than on every ReAct step.
- **Streaming.** `stream_mode="updates"` surfaces tool calls, tool results, and
  the final answer as they arrive, driving token-by-token output in the UI.

### LLM backend (model-agnostic)

NRP-hosted open-weight models and OpenAI both speak the OpenAI API, so a single
`ChatOpenAI` client handles both — provider and model are chosen at runtime and
are fully swappable as better models appear. The default is open-weight models
hosted on the National Research Platform (NRP).

## The tool layer (seven categories)

| Category | What the tools do |
|---|---|
| **BurnPro3D** | List/inspect burn units, plans, ensembles, runs; fetch fuel summaries and run metrics/visualizations; evaluate a finished ensemble. |
| **Weather** | Current observations, 7-day forecast, historical hourly, and monthly ERA5 climatology (Synoptic → Weather.gov → Open-Meteo fallbacks); geocoding. |
| **LANDFIRE** | Browse layers, submit/poll LFPS jobs, summarize cached 30 m fuel/topo rasters, decode attribute codes. |
| **Wildfire docs** | Dense (RAG) retrieval over a wildfire corpus via LlamaIndex; fetch full chunks by id, with citations. |
| **Knowledge graph** | Read-only Cypher and subgraph fetch against a Neo4j graph of ensembles/runs/units/fuels/ignition. |
| **ML recommender** | `recommend_parameters` — objective-driven parameter ranges (see below). |
| **Burn-plan parser** | Extract wind & fuel-moisture inputs from an uploaded burn-plan `.docx` into structured JSON. |

## Data pipelines

The historical foundation is a flat file from the BurnPro3D team of **~14,000
simulated burns across ~1,100 ensembles** (inputs + outputs, but no descriptive
fuel data). Two non-trivial pipelines fan out from it:

1. **ML training data.** Because fuel data is missing for un-simulated units, a
   Python ETL uses each unit's geography to pull LANDFIRE fuel/topography
   layers as a proxy for BP3D's 3D fuel, merges them with the flat file, and
   engineers features (bulk-density stats for surface/midstory/canopy, elevation,
   slope/aspect, canopy base height, tree metrics, unit area/perimeter/centroid).
2. **Neo4j knowledge graph.** The same data is transformed into a graph
   (`Ensembles` → `Runs` via `contains`; `Ensembles` → `Units`/`Fuels`/`Ignition`
   via `input`) so it can be queried in Cypher and visualized.

Live context (weather, the user's BP3D burns) is loaded dynamically through APIs;
the wildfire corpus (28 PDFs + 2 DOCX + 1 CSV) is vectorized and indexed for
retrieval.

## The ML parameter recommender

The recommender is framed as constraint satisfaction, not point prediction —
a deliberate modeling choice. Regressors (linear, random forest, neural net)
topped out at R² ≈ 0.47, not enough for trustworthy value prediction. The
team pivoted to an **ensemble of binary logistic classifiers on threshold
targets** (e.g. *"surface consumption > 90%?"*, *"any boundary escape?"*), chosen
for interpretability, graceful handling of class imbalance, and a calibrated
probability to threshold on.

At inference, `recommend_parameters`:

1. Seeds a realistic wind grid from the unit's historical ERA5 climatology
   (optionally restricted to a burn season) and a season-aware moisture grid.
2. Pulls LANDFIRE fuel features at the unit centroid.
3. Sweeps `wind × direction × fdfm × lfm × spacing` and runs each objective's
   classifier over the whole grid.
4. ANDs the per-objective pass masks and collapses the surviving scenarios
   into recommended ranges plus per-parameter sensitivity.
5. If nothing passes, returns bottleneck diagnostics and a relaxation
   suggestion (e.g. loosen the escape tolerance) instead of a bare "0 passed."

## Observability & persistence

- **MLflow** traces every LLM call, tool call, and ReAct step, and stores
  evaluation runs — the team's debugging, provenance, and model-comparison
  surface. A dev-mode UI toggle exposes token counts, tools used, and timing
  live.
- **PostgreSQL 16 (RDS)** is the primary store for sessions/analyses/history in
  production, with SQLite as the local-dev fallback. LANDFIRE results and
  pre-indexed documents are cached to cut latency; some services are warmed
  at session start so the first question isn't slow.

## Deployment

EMBER runs on AWS: the agent on EC2, the primary database on **RDS
(PostgreSQL 16)**, and model artifacts and the document corpus on
block storage. An MLflow server runs alongside, secured behind auth. The
stack is reverse-proxied and process-managed (nginx / supervisor).
