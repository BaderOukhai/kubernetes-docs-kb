# WatchListClient

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WatchListClient/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/WatchListClient/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Allows an API client to request a stream of data rather than fetching a full list. 
This functionality is available in `client-go` and requires the 
[WatchList](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/) 
feature to be enabled on the server. 
If the `WatchList` is not supported on the server, the client will seamlessly fall back to a standard list request.
