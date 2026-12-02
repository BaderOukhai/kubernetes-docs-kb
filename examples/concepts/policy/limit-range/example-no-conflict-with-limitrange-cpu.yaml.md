# concepts/policy/limit-range/example-no-conflict-with-limitrange-cpu.yaml

> Source: [https://kubernetes.io/examples/concepts/policy/limit-range/example-no-conflict-with-limitrange-cpu.yaml](https://kubernetes.io/examples/concepts/policy/limit-range/example-no-conflict-with-limitrange-cpu.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example-no-conflict-with-limitrange-cpu
spec:
  containers:
  - name: demo
    image: registry.k8s.io/pause:3.8
    resources:
      requests:
        cpu: 700m
      limits:
        cpu: 700m
```
