# pods/private-reg-pod.yaml

> Source: [https://kubernetes.io/examples/pods/private-reg-pod.yaml](https://kubernetes.io/examples/pods/private-reg-pod.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-reg
spec:
  containers:
  - name: private-reg-container
    image: <your-private-image>
  imagePullSecrets:
  - name: regcred
```
