# LLM Inference Server with Batching and Caching

📅 **April 2026** (class project) · tidied for GitHub in December 2026

A FastAPI server for a small language model (`facebook/opt-125m`) that answers faster in two ways:

- **Caching:** a repeated prompt gets its saved answer back without running the model.
- **Batching:** requests that arrive together are run through the model as one group.

```mermaid
flowchart LR
    R[Request] --> C{In cache?}
    C -->|yes| A[Answer in about 1 ms]
    C -->|no| B[Batcher<br/>up to 8 requests or 50 ms] --> M[OPT-125M] --> S[Save to cache] --> A2[Answer]
```

## Results

Measured on a MacBook Air, CPU only.

| Test | Result |
|---|---|
| First request (not cached) | 757 ms |
| Same request again (cached) | 1.1 ms |
| 10 requests at once (not cached) | 2.2 s average, 2.8 s for all 10 |

**Under load it matters more.** In a later test of about 200 requests, uncached answers took about 3,350 ms (median) and cached ones about 25 ms. Those two are read off a [monitoring dashboard](https://github.com/pujan910/llm-monitoring-governance), which estimates the median from time ranges. The table above times single requests directly.

Caching only helps when prompts repeat, so the gain depends on the traffic. The raw numbers are in [`benchmarks/results`](benchmarks/results). The [performance report](analysis/performance_report.md) quotes a separate run, so its numbers differ slightly.

![Cached vs. uncached latency](analysis/visualizations/cold_vs_warm.png)
![Cache hit rate over time](analysis/visualizations/hit_rate_over_time.png)

## Run it

```bash
git clone https://github.com/pujan910/llm-inference-server.git
cd llm-inference-server
pip install -r requirements.txt
python -m uvicorn src.server:app --port 8000
```

Then, in a second terminal:

```bash
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain machine learning", "max_tokens": 50}'

python benchmarks/run_benchmarks.py    # latency, batching and cache tests
python benchmarks/load_generator.py    # low, medium and high load
```

| Endpoint | What it returns |
|---|---|
| `POST /generate` | Generated text |
| `GET /stats` | Cache hit rate, batch sizes, CPU and memory |
| `GET /health` | Server and model status |

## Settings

Set these in a `.env` file. The defaults are in `src/config.py`.

| Setting | Default | Meaning |
|---|---|---|
| `MAX_BATCH_SIZE` | 8 | Most requests in one batch |
| `BATCH_TIMEOUT_MS` | 50 | Longest wait for a batch to fill |
| `CACHE_TTL_SECONDS` | 300 | How long an answer stays cached |
| `CACHE_MAX_ENTRIES` | 1000 | Most answers kept |

## Files

| Path | What it does |
|---|---|
| `src/server.py` | API and request flow |
| `src/batching.py` | Groups requests by size or time limit |
| `src/caching.py` | Cache with expiry, a size limit and hashed keys |
| `benchmarks/` | Benchmark scripts and saved results |
| `analysis/` | [Performance report](analysis/performance_report.md) and [governance memo](analysis/governance_memo.md) on privacy and cache risks |

## See also

[llm-monitoring-governance](https://github.com/pujan910/llm-monitoring-governance) adds monitoring, drift checks and a risk review to this server.

*Built for a graduate MLOps course at the University of Illinois Chicago.*
