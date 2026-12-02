# InPlacePodVerticalScalingExclusiveMemory

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InPlacePodVerticalScalingExclusiveMemory/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InPlacePodVerticalScalingExclusiveMemory/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allow resource resize for containers in Guaranteed Pods when the memory manager policy is set to `"Static"`.
Applies only to nodes with `InPlacePodVerticalScaling` and memory manager features enabled.
