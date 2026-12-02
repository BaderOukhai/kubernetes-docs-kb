# ExecProbeTimeout

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExecProbeTimeout/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExecProbeTimeout/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Ensure kubelet respects exec probe timeouts.
This feature gate exists in case any of your existing workloads depend on a
now-corrected fault where Kubernetes ignored exec probe timeouts. See
[readiness probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).
