# DRADeviceCompatibilityGroups

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADeviceCompatibilityGroups/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADeviceCompatibilityGroups/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for [device compatibility groups](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#device-compatibility-groups)
in DRA. Drivers can declare opaque compatibility groups on each
`consumesCounters` entry of a device in a ResourceSlice, and the scheduler
only co-allocates devices drawing from the same counter set when their
declared groups intersect. Requires `DRAPartitionableDevices` to be enabled.
