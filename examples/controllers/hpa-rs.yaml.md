# controllers/hpa-rs.yaml

> Source: [https://kubernetes.io/examples/controllers/hpa-rs.yaml](https://kubernetes.io/examples/controllers/hpa-rs.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: frontend-scaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: ReplicaSet
    name: frontend
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50
```
