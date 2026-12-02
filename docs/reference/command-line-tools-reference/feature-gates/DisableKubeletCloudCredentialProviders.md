# DisableKubeletCloudCredentialProviders

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DisableKubeletCloudCredentialProviders/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DisableKubeletCloudCredentialProviders/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enabling the feature gate deactivated the legacy in-tree functionality within the
kubelet, that allowed the kubelet to authenticate to a cloud provider container registry
for container image pulls.
