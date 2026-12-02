# pods/topology-spread-constraints/one-constraint-with-nodeaffinity.yaml

> Source: [https://kubernetes.io/examples/pods/topology-spread-constraints/one-constraint-with-nodeaffinity.yaml](https://kubernetes.io/examples/pods/topology-spread-constraints/one-constraint-with-nodeaffinity.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
kind: Pod
apiVersion: v1
metadata:
  name: mypod
  labels:
    foo: bar
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        foo: bar
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: zone
            operator: NotIn
            values:
            - zoneC
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.1
```
