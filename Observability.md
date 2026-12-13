# Observability

How to see what the chatbot is doing in production, and what is not covered yet.

## What is recorded

Every real chat turn is captured by `OnlineTracer` (`evaluation/online_tracer.py`) and written to SQLite at `DATA_DIR/online_traces.db`. In production `DATA_DIR` is the encrypted EBS volume mounted at `/data`, so traces survive container restarts and are included in the daily snapshots.

| Field | Meaning |
|---|---|
| `thread_id`, `ts` | conversation and time |
| `status` | `ok`, `error` or `interrupted` (waiting for human approval) |
| `latency` | seconds for the turn |
| `tools`, `tool_errors` | which tools ran and how many failed |
| `llm_calls`, `input_tokens`, `output_tokens` | model usage per turn |
| `feedback` | thumbs up / down from the UI |
| `question`, `answer` | text, with secret-like strings redacted before writing |

## Service-level objectives

`python -m evaluation.online_eval` scores the recent traces against these targets (defined in `evaluation/online_eval.py`, tune to your traffic):

| Objective | Target |
|---|---|
| Success rate | at least 97% |
| p95 latency | at most 20 s |
| Tool error rate | at most 5% |
| Tool calls in one turn | at most 6 (loop guard) |
| Secret-like text in answers | 0 |
| Thumbs-down rate | at most 15% |
| Stock purchases completed without an approval pause | 0 |

Also reported: p50 latency, average tool calls and tokens per turn, empty answers and the tool mix.

## Running the online evaluation

```bash
python -m evaluation.online_eval --hours 24
python -m evaluation.online_eval --hours 24 --judge-sample 10     # LLM-judge 10 random answers (costs tokens)
python -m evaluation.online_eval --hours 24 --fail-on-alert       # exit 1 if any objective is breached
```

Only reference-free checks run online, because production has no ground truth. Drift is measured against the offline baseline (`evaluation/results/offline_baseline.json`), which is created by running the offline evaluation first:

```bash
python -m evaluation.offline_eval --min-score 85
```

## From failures to tests

1. A breached objective or a thumbs-down points to a bad turn.
2. Review the trace, and copy the question into `evaluation/dataset.py` with the expected tools and answer.
3. The next offline run gates on it, so the failure cannot return unnoticed.

## Platform signals

- **Container health:** the Docker image has a `HEALTHCHECK`, and `deploy/deploy.sh` waits for it before switching traffic, then rolls back automatically if it fails.
- **Load balancer:** the ALB health checks the app on port 8501.
- **Deploy history:** every deploy is an SSM Run Command, logged in AWS Systems Manager, and every image is tagged with the commit SHA.

## Not covered yet

- No Prometheus `/metrics`, Grafana dashboards or alert rules for this app. The other projects in this portfolio (the travel planner and Agent-Blog) have them.
- No CloudWatch alarms or SNS notifications in the Terraform. `online_eval` has to be run by hand or on a schedule.
- No distributed tracing. Traces are per-turn rows, not spans.

**Suggested next steps:** schedule `online_eval --fail-on-alert` (a cron entry on the instance or a GitHub Actions `schedule`), add a CloudWatch alarm on ALB 5xx and unhealthy hosts, and export the existing trace fields as Prometheus metrics.
