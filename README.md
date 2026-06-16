# EMBER — Expert Model for Burn Evaluation and Reasoning

**An agentic AI assistant for prescribed-burn planning, built on BurnPro3D.**

A burn planner asks a question in plain English: "Recommend wind and moisture
for a late-spring burn of Sedgewick aiming for ≥80% surface consumption and no
escape"  and EMBER runs a LangGraph ReAct agent that dispatches to more than
two dozen specialized tools: live BurnPro3D simulation data, trained ML
fire-behavior classifiers, weather and LANDFIRE fuel APIs, dense retrieval over
a wildfire-document corpus, and a Neo4j knowledge graph. It then synthesizes a
grounded, streamed answer with source citations.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangChain%2FLangGraph-1C3C3C?logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React%20%2F%20Vite-61DAFB?logo=react&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?logo=neo4j&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)

> **DSE-260 Capstone · UC San Diego (Data Science MAS)** · in collaboration with
> WIFIRE / BurnPro3D at the San Diego Supercomputer Center. Presented at the
> SCIL showcase, 2026.

---

> ### A note on this repository
> This is a **portfolio write-up**. EMBER's full source lives in a private
> partner repository owned by the BurnPro3D group,
> it isn't published here. What this repo contains: the project story, the
> architecture, the evaluation results, and a clear account of my contributions.

---

## Why this matters

Wildfires impose an estimated $87–424 billion in annual costs in the US, and
the trend is rising. Prescribed burns are one of the most effective ways to
reduce hazardous fuel buildup — but planning one is hard: BurnPro3D's 3D fire
simulator (QUIC-Fire) has many interacting parameters, simulations are slow, and
a planner must reconcile weather, climate, fuels, and regulations drawn from very
different data sources. EMBER integrates those sources behind a natural-language
interface so a burn boss can plan and interpret simulations with far less
manual, technical work.

## What EMBER does

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="EMBER system architecture" width="100%">
</p>

- **Reasons and acts.** A LangGraph ReAct loop repeatedly calls tools and
  observes results until it can answer — with token-by-token streaming to the UI.
- **Recommends burn parameters with ML.** Given a unit and objectives, it returns
  the wind/moisture/spacing ranges that satisfy every goal (see below).
- **Retrieves grounded knowledge.** Dense (RAG) retrieval over NWCG guidance,
  burn plans, and fire-science papers, with citations.
- **Queries a knowledge graph.** A Neo4j graph of ~1,100 ensembles / ~14,000 runs
  answers similarity and pattern questions and renders in the UI.
- **Pulls live context.** Weather (observations / forecast / ERA5 climatology),
  LANDFIRE 30 m fuel & topography rasters, and the user's own BurnPro3D burns.
- **Is observable and model-agnostic.** Runs on open-weight LLMs hosted by NRP
  (or OpenAI), with every call traced and evaluated in MLflow.

## Highlighted results

EMBER was evaluated on a 72-question bank across multiple LLMs using an
LLM-as-judge harness (relevance, tool-call correctness, tool-call efficiency)
plus token and latency tracking. Headline:

| Model (open-weight unless noted) | Relevance | Tool correctness | Tool efficiency | Error rate |
|---|---|---|---|---|
| **gpt-oss** | **100%** | 67% | 81% | 0% |
| **qwen3** | **100%** | **76%** | 10% | 0% |
| **qwen3-small** | **100%** | 71% | 71% | 0% |
| gpt-4o-mini *(OpenAI)* | 76% | 71% | 0% | 5% |
| kimi | 90% | 52% | 90% | 0% |

Top models reach near-perfect relevance**; tool-call correctness/efficiency
is where models separate. Full table (with tokens & latency) and analysis:
[**docs/results.md**](docs/results.md).

## My contributions

EMBER was a four-person capstone; I was the engineer/architect. The pieces I
owned (verifiable via git history in the source repo):

- **The agent core** — the LangGraph ReAct agent, swappable NRP/OpenAI LLM
  backend, and a per-user dynamic system prompt.
- **The ML parameter recommender** — the threshold-classifier sweep that turns
  burn objectives into feasible parameter ranges.
- **The evaluation framework** — the MLflow `make_judge` LLM-as-judge harness and
  question bank.

Details and evidence: [**docs/contributions.md**](docs/contributions.md).

## Contents 

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | The agent loop, the tool layer, data pipelines, the ML modeling story, and the AWS deployment. |
| [docs/results.md](docs/results.md) | Full evaluation methodology and the cross-LLM results table. |
| [docs/contributions.md](docs/contributions.md) | What I built, with specifics. |
| [assets/poster.pdf](assets/poster.pdf) · [assets/presentation.pdf](assets/presentation.pdf) | The SCIL poster and the final presentation. |

## Tech stack

**Agent & backend:** Python, LangChain / LangGraph, FastAPI (SSE streaming),
Pydantic · **ML:** scikit-learn (threshold logistic classifiers), pandas, NumPy,
rasterio · **Retrieval & graph:** LlamaIndex (dense RAG), Neo4j (Cypher) ·
**LLMs:** NRP-hosted open-weight models (gpt-oss, qwen3, kimi, …), OpenAI ·
**Ops:** MLflow, PostgreSQL 16 (RDS) / SQLite, AWS (EC2 · RDS · EBS), React/Vite.

> EMBER was deployed on AWS during the capstone (`app.ember-agent.tech`); as a
> student deployment, live availability may vary.

## Team & partners

Built by Grant (Harrison) Wagener, Faizan Haque, Duy Nguyen, and
Thomas Brehme for the DSE-260 capstone, advised by Ilkay Altintas, Melissa
Floca, Daniel Crawl, and Leticia Lee. Thanks to the WIFIRE / BurnPro3D team
and the SCIL Lab at UC San Diego, the National Research Platform (NRP),
and the National Data Platform (NDP) for hosting and guidance.

