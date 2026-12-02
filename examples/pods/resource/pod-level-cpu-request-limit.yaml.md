# pods/resource/pod-level-cpu-request-limit.yaml

> Source: [https://kubernetes.io/examples/pods/resource/pod-level-cpu-request-limit.yaml](https://kubernetes.io/examples/pods/resource/pod-level-cpu-request-limit.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-demo
  namespace: pod-resources-example
spec:
  resources:
    limits:
      cpu: "1"
    requests:
      cpu: "0.5"
  containers:
  - name: cpu-demo-ctr
    image: vish/stress
    args:
    - -cpus
    - "2"
```
