# SchedulerAsyncPreemption

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerAsyncPreemption/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerAsyncPreemption/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable running some expensive operations within the scheduler, associated with
[preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/), asynchronously.
Asynchronous processing of preemption improves overall Pod scheduling latency.
