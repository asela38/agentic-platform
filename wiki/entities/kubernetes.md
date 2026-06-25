---
type: entity
created: 2026-06-25
updated: 2026-06-25
tags: [entity, kubernetes, prior-art, control-plane]
---

# Kubernetes (K8s)

Container orchestration system and the **load-bearing analogy** for this project: a mature, declarative control plane that continuously reconciles actual cluster state toward a desired spec.

## Reference components
- **kube-apiserver** — single front door; all components communicate through it (hub-and-spoke → decoupling, audit, etcd protection).
- **etcd** — consistent key-value store; single source of truth.
- **kube-scheduler** — assigns unscheduled pods to nodes by resource fit.
- **kube-controller-manager** — runs the [[reconciliation-loop]]s driving actual→desired ([[desired-vs-actual-state]]).
- **kubelet** — per-node agent ensuring assigned pods run (the data-plane runtime analog).
- **kube-proxy** — per-node network rules.

## Why it's the analogy (and where it breaks)
K8s gives us declarative desired-state + continuous reconciliation, liveness via [[health-checks-heartbeats]], anti-split-brain via [[leases-and-fencing]]. It **breaks** for agents on determinism, run-state shape, and failure semantics — see [[architecture]] and [[open-questions]].

## Appears in
- [[understand-control-plane]]
- [[control-plane]] · [[data-plane]] · [[reconciliation-loop]] · [[desired-vs-actual-state]] · [[leases-and-fencing]] · [[health-checks-heartbeats]]
- [[architecture]]
