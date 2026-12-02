# InPlacePodVerticalScalingExclusiveCPUs

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InPlacePodVerticalScalingExclusiveCPUs/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/InPlacePodVerticalScalingExclusiveCPUs/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable resource resizing for containers in Guaranteed pods with integer CPU requests.
It applies only in nodes with `InPlacePodVerticalScaling` and `CPUManager` features enabled,
and the CPUManager policy set to `static`.
