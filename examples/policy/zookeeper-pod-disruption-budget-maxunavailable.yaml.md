# policy/zookeeper-pod-disruption-budget-maxunavailable.yaml

> Source: [https://kubernetes.io/examples/policy/zookeeper-pod-disruption-budget-maxunavailable.yaml](https://kubernetes.io/examples/policy/zookeeper-pod-disruption-budget-maxunavailable.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: zk-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: zookeeper
```
