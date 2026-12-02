# APIServingWithRoutine

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/APIServingWithRoutine/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/APIServingWithRoutine/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

This feature gate enables an API server performance improvement:
the API server can use separate goroutines (lightweight threads managed by the Go runtime)
to serve [**watch**](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes)
requests.
