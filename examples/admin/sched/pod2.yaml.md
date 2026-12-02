# admin/sched/pod2.yaml

> Source: [https://kubernetes.io/examples/admin/sched/pod2.yaml](https://kubernetes.io/examples/admin/sched/pod2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: annotation-default-scheduler
  labels:
    name: multischeduler-example
spec:
  schedulerName: default-scheduler
  containers:
  - name: pod-with-default-annotation-container
    image: registry.k8s.io/pause:3.8
```
