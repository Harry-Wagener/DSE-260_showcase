# Evaluation & results

## Methodology

EMBER is evaluated with a reproducible LLM-as-judge harness built on
`mlflow.genai.evaluate()`. A 72-question bank (designed to exercise the
agent's tool routing) runs through the agent in batches — batching avoids
provider rate limits — and each answer is scored by three judges created with
`mlflow.genai.make_judge`:

| Scorer | Question it answers |
|---|---|
| `relevance_to_query` | Does the answer contain information relevant to the question? |
| `tool_call_correctness` | Did the agent call the expected tool(s) for the request? |
| `tool_call_efficiency` | Was tool usage free of redundancy (no needless/duplicate calls)? |

Each judge returns a strict **yes/no**, mapped to 1/0 so a column mean reads as a
**pass rate**. Two design choices make the harness robust:

- **Judge independence.** The judges are routed to an NRP judge model
  (default `gpt-oss`) independently of the agent under test, so you can grade an
  OpenAI agent with an open-weight judge or vice-versa.
- **Cost & latency tracking.** Total tokens and end-to-end latency are captured
  per question via MLflow GenAI, alongside the quality scores.

## Results

Across the 72-question bank (open-weight models hosted on NRP, plus OpenAI's
`gpt-4o-mini` for comparison):

| Model | Latency (ms) | Relevance | Tool correctness | Tool efficiency | Total tokens | Error rate |
|---|---:|---:|---:|---:|---:|---:|
| **gpt-oss** | 37,914 | **100.0%** | 66.7% | 81.0% | 1,913,821 | 0.0% |
| **qwen3** | 82,296 | **100.0%** | **76.2%** | 9.5% | 1,055,396 | 0.0% |
| **qwen3-small** | 77,639 | **100.0%** | 71.4% | 71.4% | 1,438,817 | 0.0% |
| kimi | 55,101 | 90.5% | 52.4% | 90.5% | 608,381 | 0.0% |
| gpt-4o-mini *(OpenAI)* | **9,679** | 76.2% | 71.4% | 0.0% | 801,027 | 4.8% |
| olmo | 94,455 | 76.2% | 4.8% | 95.2% | 292,341 | 33.3% |

----

- **Relevance saturates.** `gpt-oss`, `qwen3`, and `qwen3-small` reach
  near-perfect relevance — the agent reliably produces on-topic answers.
- **Tool behavior is the differentiator.** Models separate on tool-call
  correctness and efficiency. `qwen3` has the best correctness (76%) but poor
  efficiency (10% — it over-calls); `gpt-oss` and `qwen3-small` strike a better
  balance. There's a real correctness vs efficiency tension to tune for.
- **Speed vs. quality.** `gpt-4o-mini` is by far the fastest and cheapest but
  trades away efficiency and reliability (5% error rate); `olmo` is fast on tokens
  but unreliable (4.8% correctness, 33% error rate).
- **Open-weight is competitive.** The strongest results come from open-weight
  models hosted on NRP, validating a fully open, observable stack.

## Limitations & next steps

- **Expert evaluation is the real bar.** LLM-as-judge scales for rapid iteration,
  but accuracy and operational utility ultimately need prescribed-burn
  professionals in the loop. Early sessions with fire practitioners informed the
  UI and a user walkthrough.
- **Grow the question bank** to broaden tool/capability coverage and surface
  recurring failure modes, then fix them with targeted system-prompt / tool
  updates.
- **Known constraints:** escape-prediction models are directional (limited
  accuracy); LANDFIRE-heavy tools can produce large contexts; multi-user scaling
  needs per-user LLM credentialing (a single shared key was used for testing).
