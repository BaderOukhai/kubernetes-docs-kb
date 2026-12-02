# debug/counter-pod.yaml

> Source: [https://kubernetes.io/examples/debug/counter-pod.yaml](https://kubernetes.io/examples/debug/counter-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: counter
spec:
  containers:
  - name: count
    image: busybox:1.28
    args: [/bin/sh, -c,
            'i=0; while true; do echo "$i: $(date)"; i=$((i+1)); sleep 1; done']
```
