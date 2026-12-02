# DRADeviceTaintRules

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADeviceTaintRules/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/DRADeviceTaintRules/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enables support for
[tainting devices through DeviceTaintRule objects](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/device-taints/#device-taints-and-tolerations)
when using dynamic resource allocation to manage devices.

This feature gate has no effect unless you also enable the `DRADeviceTaints` feature gate.
