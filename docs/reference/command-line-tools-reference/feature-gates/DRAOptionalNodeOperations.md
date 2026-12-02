# DRAOptionalNodeOperations

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAOptionalNodeOperations/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRAOptionalNodeOperations/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for optional node-local operations in Dynamic Resource
Allocation (DRA). This allows drivers to declare that specific node operations
(`NodePrepareResources` and/or `NodeUnprepareResources`) can be skipped for
their devices, enabling the `kubelet` to bypass unnecessary gRPC calls.

For more information, see
[Optional node operations](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-features/#optional-node-operations)
in the Dynamic Resource Allocation documentation.
