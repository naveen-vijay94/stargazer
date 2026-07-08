# stargazer

**A production-grade GitOps platform on EKS with an AI incident-response agent that diagnoses, proposes, and — with human approval — heals.**

> In [Lies of P](https://en.wikipedia.org/wiki/Lies_of_P), a *stargazer* is both a watcher and a restore point — the place the world returns to a known-good state. That's this platform's job: observe everything, and when something breaks, bring it back.

🚧 **Status: early development.** This repo is being built in public, milestone by milestone — expect scaffolding, work-in-progress code, and honest commit history. Follow along via [Issues](../../issues) and [Milestones](../../milestones).

---

## What this is

Two things, built in sequence on one architecture:

**Phase 1 — The platform.** A complete EKS environment provisioned from zero with Terraform: pull-based GitOps via ArgoCD, policy enforcement with OPA Gatekeeper, default-deny network policies, full observability (Prometheus / Grafana / Loki), and canary deployments with automatic rollback via Argo Rollouts. Develops locally on [kind](https://kind.sigs.k8s.io/); validates on real EKS.

**Phase 2 — The agent.** An AI SRE agent (Claude via AWS Bedrock) wired to Alertmanager. When an alert fires, it investigates using read-only MCP tools (PromQL, Loki queries, Kubernetes API), posts a structured diagnosis as a GitHub issue, proposes a remediation from an allowlisted runbook library as a pull request, and executes only after human approval. Its accuracy is measured against a suite of scripted chaos scenarios — the eval table will live right here in this README.

## The workload

The platform runs a deliberately breakable demo system — a Pokémon team-analysis service:

- **`teambuilder-api`** (Go) — REST API accepting teams for analysis; sync path via gRPC, async via Redis queue
- **`analyzer-worker`** (Go) — computes type coverage; serves gRPC, consumes the queue
- **`loadgen`** (Python) — continuous realistic traffic: sine-wave baseline, random spikes, natural error mix

Every service carries a built-in **fault-injection interface** (error rates, latency, memory leaks, crash loops, silent deadlocks — flippable at runtime). The workload isn't the point; it's a failure laboratory the platform gets to heal.

## Architecture

```
GitHub (source of truth)
 ├─ terraform/  ──▶ provisions VPC, EKS, IAM/IRSA, ECR
 ├─ apps/       ──▶ ArgoCD (pull-based) ──▶ workloads on EKS/kind
 └─ agent/      ──▶ the Phase 2 brain

Incident path:
Prometheus alert ─▶ Alertmanager ─▶ agent ─▶ MCP tools (kubectl / PromQL / Loki)
      ─▶ diagnosis (GitHub issue) ─▶ runbook proposal (PR) ─▶ human approval ─▶ gated execution
```

Full architecture details and design rationale live in [`docs/`](docs/) as Architecture Decision Records — starting with why ArgoCD over Flux, why local-first on kind, and why the agent proposes rather than acts.

## Stack

Terraform · EKS (spot) · kind · ArgoCD · Argo Rollouts · OPA Gatekeeper · Prometheus · Grafana · Loki · Go · Python · gRPC (buf) · Redis · Claude on AWS Bedrock · GitHub Actions

## Roadmap

Tracked entirely in this repo: [Milestones](../../milestones) map to build stages, each task is an issue labeled `deep-work` or `shallow-work`. Phase 1 (platform) ships first and stands alone; Phase 2 (agent) builds on top.

## License

[MIT](LICENSE)
