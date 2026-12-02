# secret/optional-secret.yaml

> Source: [https://kubernetes.io/examples/secret/optional-secret.yaml](https://kubernetes.io/examples/secret/optional-secret.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mypod
    image: redis
    volumeMounts:
    - name: foo
      mountPath: "/etc/foo"
      readOnly: true
  volumes:
  - name: foo
    secret:
      secretName: mysecret
      optional: true
```
