# DRAResourcePoolStatus

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAResourcePoolStatus/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAResourcePoolStatus/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the ResourcePoolStatusRequest API for querying the
[availability of devices in DRA resource pools](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#resource-pool-status).
When enabled, users can create ResourcePoolStatusRequest objects to get a
point-in-time snapshot of device availability (total, allocated, available, and
unavailable devices) for a specific driver and optionally a specific pool.
A controller in kube-controller-manager processes these one-time requests and
populates the status with pool information.
