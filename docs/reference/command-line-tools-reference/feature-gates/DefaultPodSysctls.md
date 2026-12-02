# DefaultPodSysctls

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DefaultPodSysctls/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DefaultPodSysctls/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `defaultPodSysctls` field in [KubeletConfiguration](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/), allowing Node administrators to specify a default set of namespaced kernel parameters (sysctls) that the `kubelet` applies to all Pods on the Node. See [Setting Sysctls for All Pods](https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/#setting-sysctls-for-all-pods) for more details.
