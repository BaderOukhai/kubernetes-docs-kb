# PodLevelResourceManagers

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodLevelResourceManagers/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodLevelResourceManagers/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable _Pod-level resource managers_: the ability for the Topology, CPU, and
Memory managers to use information from `.spec.resources` to perform NUMA
alignment for an entire pod and manage resources flexibly for the containers
within that pod.
