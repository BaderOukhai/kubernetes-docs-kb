# pods/pod-nginx-required-affinity.yaml

> Source: [https://kubernetes.io/examples/pods/pod-nginx-required-affinity.yaml](https://kubernetes.io/examples/pods/pod-nginx-required-affinity.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd            
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
```
