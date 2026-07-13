# stargazer

**A production-grade GitOps platform on EKS with an AI incident-response agent that diagnoses failures, proposes fixes, and acts only after a human approves.**

> In [Lies of P](https://en.wikipedia.org/wiki/Lies_of_P), a *stargazer* is both a watcher and a restore point: the place where the world returns to a known-good state. Same job here. Observe everything, and when something breaks, bring it back.

🚧 **Status: Stage 0 (Go ramp + local cluster) in progress.** This repo is being built in public, milestone by milestone. Expect scaffolding, work-in-progress code, and an honest commit history. Follow along via [Issues](../../issues) and [Milestones](../../milestones).

---

## What this is

Two things, built in sequence on one architecture.

**Phase 1 is the platform.** A complete EKS environment provisioned from zero with Terraform: pull-based GitOps via ArgoCD, policy enforcement with OPA Gatekeeper, default-deny network policies, observability with Prometheus, Grafana, and Loki, and canary deployments with automatic rollback via Argo Rollouts. Development happens locally on [kind](https://kind.sigs.k8s.io/); EKS exists only for validation runs and gets torn down the same day.

**Phase 2 is the agent.** An AI SRE (Claude via AWS Bedrock) wired to Alertmanager. When an alert fires, it investigates using read-only MCP tools (PromQL, Loki queries, the Kubernetes API), posts a structured diagnosis as a GitHub issue, and proposes a remediation from an allowlisted runbook library as a pull request. Merging that PR is the approval gate. Nothing executes without it.

## The workload

The platform runs a Pokémon team-analysis service, chosen because it is small enough to understand in one sitting and easy to break in interesting ways:

- **`teambuilder-api`** (Go): REST API accepting teams for analysis; sync requests reach the worker over gRPC with deadlines, async requests go through a Redis queue
- **`analyzer-worker`** (Go): computes type coverage; serves gRPC and consumes the queue
- **`loadgen`** (Python): continuous traffic with a sine-wave baseline, random spikes, and a realistic mix of valid and invalid requests

Every service carries a built-in fault-injection interface (error rates, latency, memory leaks, crash loops, silent deadlocks) that can be flipped at runtime. It's a failure laboratory: something for the platform, and later the agent, to detect and heal.

## Architecture

```
GitHub (source of truth)
 ├─ terraform/   provisions VPC, EKS (spot), IAM/IRSA, ECR
 ├─ apps/        ArgoCD (pull-based) syncs workloads to kind / EKS
 └─ agent/       Phase 2

Request paths:
  loadgen ─▶ teambuilder-api ─▶ Redis queue ─▶ analyzer-worker   (async)
  loadgen ─▶ teambuilder-api ───── gRPC ─────▶ analyzer-worker   (sync)

Incident path:
  Prometheus alert ─▶ Alertmanager ─▶ agent ─▶ read-only MCP tools
    ─▶ diagnosis (GitHub issue) ─▶ runbook proposal (PR)
    ─▶ human merges ─▶ gated execution ─▶ verification comment
```

Design rationale lives in [`docs/`](docs/) as Architecture Decision Records, starting with why ArgoCD over Flux, why local-first on kind, and why the agent proposes rather than acts.

## Evals

Coming with Phase 2. The agent's diagnostic accuracy will be measured against scripted chaos scenarios, five runs per scenario, and the results table will sit at the top of this README, including at least one failure mode analyzed honestly.

## Stack

Terraform · EKS (spot) · kind · ArgoCD · Argo Rollouts · OPA Gatekeeper · Prometheus · Grafana · Loki · Go · Python · gRPC (buf) · Redis · Claude on AWS Bedrock · GitHub Actions

## Roadmap

Tracked entirely in this repo: [Milestones](../../milestones) map to build stages, and each task is an issue labeled `deep-work` or `shallow-work`. Phase 1 (the platform) ships first and stands on its own; Phase 2 (the agent) builds on top of it.

## License

[MIT](LICENSE)