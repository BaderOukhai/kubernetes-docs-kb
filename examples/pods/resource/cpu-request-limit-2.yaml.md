# pods/resource/cpu-request-limit-2.yaml

> Source: [https://kubernetes.io/examples/pods/resource/cpu-request-limit-2.yaml](https://kubernetes.io/examples/pods/resource/cpu-request-limit-2.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cpu-demo-2
  namespace: cpu-example
spec:
  containers:
  - name: cpu-demo-ctr-2
    image: vish/stress
    resources:
      limits:
        cpu: "100"
      requests:
        cpu: "100"
    args:
    - -cpus
    - "2"
```
