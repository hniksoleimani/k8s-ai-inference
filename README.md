# k8s-ai-inference

Serving **computer-vision and LLM models on Kubernetes**: optimised, autoscaled, measured and load-tested.

> Status: planning. See [PLAN.md](PLAN.md) for milestones.

## What this is

A YOLO vision model (exported to ONNX, optionally TensorRT) and a small open LLM served on Kubernetes, with queue-based autoscaling, latency/throughput/cost dashboards and k6 load tests. Runs on the `homelab-gitops` cluster; CPU-only is fine for the demo.

## Planned stack

PyTorch / Ultralytics YOLO · ONNX Runtime (TensorRT optional) · FastAPI or Triton · a CPU-friendly LLM server (llama.cpp / Ollama; vLLM if a GPU is available) · KEDA · Prometheus/Grafana · k6 · Argo CD
