# admin/sched/pod1.yaml

> Source: [https://kubernetes.io/examples/admin/sched/pod1.yaml](https://kubernetes.io/examples/admin/sched/pod1.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: no-annotation
  labels:
    name: multischeduler-example
spec:
  containers:
  - name: pod-with-no-annotation-container
    image: registry.k8s.io/pause:3.8
```
