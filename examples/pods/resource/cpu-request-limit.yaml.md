# pods/resource/cpu-request-limit.yaml

> Source: [https://kubernetes.io/examples/pods/resource/cpu-request-limit.yaml](https://kubernetes.io/examples/pods/resource/cpu-request-limit.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-demo
  namespace: cpu-example
spec:
  containers:
  - name: cpu-demo-ctr
    image: vish/stress
    resources:
      limits:
        cpu: "1"
      requests:
        cpu: "0.5"
    args:
    - -cpus
    - "2"
```
