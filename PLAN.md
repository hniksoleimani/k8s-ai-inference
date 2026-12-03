# k8s-ai-inference: plan

## Goal

Show production-grade model serving on Kubernetes, the overlap between DevOps and ML infrastructure, with real numbers: latency, throughput, cost per 1,000 requests, and behaviour under load.

## Context

Builds on Hani's MLOps experience (TensorRT/ONNX, FastAPI, Docker Swarm at ParsTech AI) and on the `homelab-gitops` cluster. GPU access is uncertain, so the plan works on CPU and treats GPU as an optional extra.

## Decisions

- Deployed through Argo CD onto the homelab-gitops cluster.
- CPU-first; any GPU work is an optional extra feature.
- Every claim in the write-up is backed by a measured number from the load tests.

## Workflow

Every feature follows the same steps. Nothing starts until Hani says "go".

1. **Agree:** confirm the "Done when" for the feature.
2. **Branch:** `git switch <branch>` (already created from `main`).
3. **Build:** only that feature; keep notes in `NOTES.md`.
4. **Check:** it runs from a clean state with the documented commands.
5. **Review:** Hani checks it; repeat 3–4 until approved.
6. **Merge:** merge into `main`, mark the feature Done below.

## Features

| # | Feature | Branch | Done when | Status |
|---|---|---|---|---|
| 0 | Scope & models | `docs/scope` | Vision model and LLM chosen, target metrics defined, architecture diagram | Planned |
| 1 | Model export | `feature/model-export` | YOLO exported to ONNX (TensorRT if possible); accuracy and speed compared to the original | Planned |
| 2 | Vision serving | `feature/vision-serving` | Containerised inference API with health checks, deployed via Argo CD | Planned |
| 3 | LLM serving | `feature/llm-serving` | Small open LLM served behind an API on the cluster | Planned |
| 4 | Autoscaling | `feature/autoscaling` | KEDA scales replicas on queue length or request rate; scale-up/down shown | Planned |
| 5 | Metrics & cost | `feature/metrics` | Grafana dashboard: p50/p95 latency, throughput, errors, cost per 1,000 requests | Planned |
| 6 | Load testing | `feature/load-test` | k6 scenarios with results table and graphs; bottleneck identified and improved | Planned |
| 7 | Write-up | `docs/case-study` | README and case study with diagram and before/after numbers | Planned |

## Portfolio deliverables

- Portfolio card: "Serving CV and LLM models on Kubernetes"
- Case-study page with dashboards and load-test results
- Link to this repo

## Open questions

- [ ] Any GPU available (local or rented by the hour)?
- [ ] Which vision task: licence plates, faces (privacy!) or generic objects?
- [ ] Which small LLM?
