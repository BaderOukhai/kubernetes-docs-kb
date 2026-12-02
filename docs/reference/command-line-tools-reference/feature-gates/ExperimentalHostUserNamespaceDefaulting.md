# ExperimentalHostUserNamespaceDefaulting

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExperimentalHostUserNamespaceDefaulting/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ExperimentalHostUserNamespaceDefaulting/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enabling the defaulting user
namespace to host. This is for containers that are using other host namespaces,
host mounts, or containers that are privileged or using specific non-namespaced
capabilities (e.g. `MKNODE`, `SYS_MODULE` etc.). This should only be enabled
if user namespace remapping is enabled in the Docker daemon.
