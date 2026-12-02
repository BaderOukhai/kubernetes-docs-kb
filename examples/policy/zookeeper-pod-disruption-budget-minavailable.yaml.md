# policy/zookeeper-pod-disruption-budget-minavailable.yaml

> Source: [https://kubernetes.io/examples/policy/zookeeper-pod-disruption-budget-minavailable.yaml](https://kubernetes.io/examples/policy/zookeeper-pod-disruption-budget-minavailable.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: zk-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: zookeeper
```
