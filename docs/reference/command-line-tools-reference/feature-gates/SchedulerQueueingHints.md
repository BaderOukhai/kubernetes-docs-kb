# SchedulerQueueingHints

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerQueueingHints/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/SchedulerQueueingHints/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables scheduler [queueing hints](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/#queueinghint),
which benefits to reduce the useless requeuing.
The scheduler retries scheduling pods if something changes in the cluster that could make the pod scheduled.
Queueing hints are internal signals that allow the scheduler to filter the changes in the cluster
that are relevant to the unscheduled pod, based on previous scheduling attempts.
