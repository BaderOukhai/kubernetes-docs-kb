# PodHasNetworkCondition

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodHasNetworkCondition/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/PodHasNetworkCondition/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the kubelet to mark the [PodHasNetwork](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-has-network)
condition on pods. This was renamed to `PodReadyToStartContainersCondition` in 1.28.
