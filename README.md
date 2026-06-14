# gpu-cost-analyzer

> **Free, open-source GPU waste analyzer for Kubernetes** — by [KostIQ](https://github.com/kostiq-ai)

Most teams run their GPUs at **~5% utilization** (Cast AI, 2026 State of Kubernetes report). That means up to 95% of your GPU spend is waste — idle nodes, over-provisioned pods, on-demand instances that should be spot, and workloads that never get scheduled efficiently.

`gpu-cost-analyzer` scans your Kubernetes cluster and estimates how much GPU spend you're wasting — for free, in minutes.

## What It Checks

- 🔍 **GPU utilization** — actual vs. requested, per pod/namespace
- 💸 **Idle GPU detection** — nodes running below threshold
- 📊 **Over-provisioning** — requested resources vs. real usage
- 🏷️ **Pricing tier analysis** — on-demand workloads eligible for spot/reserved
- 📈 **Estimated monthly savings** — dollar-valued, with assumptions shown

## Quick Start

```bash
pip install gpu-cost-analyzer    # (coming soon)
gpu-cost-analyzer scan --kubeconfig ~/.kube/config
```

Or read-only against billing export:

```bash
gpu-cost-analyzer estimate --billing-csv aws-cur.csv
```

## Why We Built This

We're [KostIQ](https://github.com/kostiq-ai) — we help AI companies cut GPU infrastructure costs by 30-60%. This tool is the free, self-serve version of the first step in our audit. If it finds significant waste and you want help fixing it, [reach out](#).

## How It Works

Built on open standards: [FOCUS](https://focus.finops.org) for billing normalization, Prometheus + DCGM for GPU metrics, [OpenCost](https://opencost.io) for allocation. No data leaves your environment.

## Roadmap

- [ ] v0.1 — Billing CSV waste estimation
- [ ] v0.2 — Live cluster scan (Prometheus/DCGM)
- [ ] v0.3 — Spot eligibility analysis
- [ ] v0.4 — HTML report output

## License

MIT — use it freely.

## Security

This tool is **read-only**. It never modifies your cluster or transmits your data externally. See [SECURITY.md](SECURITY.md).
