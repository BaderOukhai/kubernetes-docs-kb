# RestartAllContainersOnContainerExits

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RestartAllContainersOnContainerExits/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/RestartAllContainersOnContainerExits/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the ability to specify
`RestartAllContainers` as an action in container `restartPolicyRules`. When a container's exit matches a rule with this action, the entire Pod is terminated and restarted in-place.

`RestartAllContainersOnContainerExits` depends on both the `ContainerRestartRules` and `NodeDeclaredFeatures` feature gates. If the dependent feature gates are not enabled, kubelet startup can fail.

See [Restart All Containers](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-all-containers) for more details.
