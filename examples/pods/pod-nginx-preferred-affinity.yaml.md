# pods/pod-nginx-preferred-affinity.yaml

> Source: [https://kubernetes.io/examples/pods/pod-nginx-preferred-affinity.yaml](https://kubernetes.io/examples/pods/pod-nginx-preferred-affinity.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd          
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
```
