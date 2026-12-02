# policy/priority-class-resourcequota.yaml

> Source: [https://kubernetes.io/examples/policy/priority-class-resourcequota.yaml](https://kubernetes.io/examples/policy/priority-class-resourcequota.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: pods-cluster-services
spec:
  scopeSelector:
    matchExpressions:
      - operator : In
        scopeName: PriorityClass
        values: ["cluster-services"]
```
