# PodReadyToStartContainersCondition

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodReadyToStartContainersCondition/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodReadyToStartContainersCondition/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the kubelet to mark the [PodReadyToStartContainers](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-has-network) condition on pods.

This feature gate was previously known as `PodHasNetworkCondition`, and the associated condition was
named `PodHasNetwork`.
