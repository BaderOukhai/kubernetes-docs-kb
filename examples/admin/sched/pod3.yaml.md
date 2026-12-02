# admin/sched/pod3.yaml

> Source: [https://kubernetes.io/examples/admin/sched/pod3.yaml](https://kubernetes.io/examples/admin/sched/pod3.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: annotation-second-scheduler
  labels:
    name: multischeduler-example
spec:
  schedulerName: my-scheduler
  containers:
  - name: pod-with-second-annotation-container
    image: registry.k8s.io/pause:3.8
```
