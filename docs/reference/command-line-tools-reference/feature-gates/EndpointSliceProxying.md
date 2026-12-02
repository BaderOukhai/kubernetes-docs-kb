# EndpointSliceProxying

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EndpointSliceProxying/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/EndpointSliceProxying/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

When enabled, kube-proxy running
 on Linux will use EndpointSlices as the primary data source instead of
 Endpoints, enabling scalability and performance improvements. See
 [Enabling Endpoint Slices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/).
