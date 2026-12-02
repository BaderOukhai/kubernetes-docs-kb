# WindowsEndpointSliceProxying

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WindowsEndpointSliceProxying/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WindowsEndpointSliceProxying/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When enabled, kube-proxy running on Windows will use
EndpointSlices as the primary data source instead of Endpoints, enabling scalability and
performance improvements. See
[Enabling Endpoint Slices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/).
