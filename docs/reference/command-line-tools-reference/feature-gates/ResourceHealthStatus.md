# ResourceHealthStatus

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ResourceHealthStatus/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ResourceHealthStatus/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable the `allocatedResourcesStatus` field within the `.status` for a Pod. The field
reports additional details for each container in the Pod,
with the health information for each device assigned to the Pod.

Starting in v1.36 (beta), the health report includes an optional `message` field that
provides additional human-readable context about the health status, such as error details
or failure reasons.

This feature applies to devices managed by both [Device Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/#device-plugin-and-unhealthy-devices) and [Dynamic Resource Allocation](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#device-health-monitoring). See [Device plugin and unhealthy devices](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/#device-plugin-and-unhealthy-devices) for more details.
