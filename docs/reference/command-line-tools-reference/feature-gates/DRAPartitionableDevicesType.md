# DRAPartitionableDevicesType

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAPartitionableDevicesType/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAPartitionableDevicesType/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables the `PartitionTypeAttribute` field on ResourceSlices, which opts a
[partitionable](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#partitionable-devices)
resource pool into the typed partition summary view of
[ResourcePoolStatusRequest](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#resource-pool-partition-summary).
The field names a device attribute (such as a MIG profile) whose value groups
each partition type, so that a ResourcePoolStatusRequest can report how many
devices of each partition type are still allocatable. This builds on the
[`DRAPartitionableDevices`](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#DRAPartitionableDevices)
and
[`DRAResourcePoolStatus`](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/#DRAResourcePoolStatus)
feature gates, both of which must also be enabled.
