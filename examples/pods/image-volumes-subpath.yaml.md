# pods/image-volumes-subpath.yaml

> Source: [https://kubernetes.io/examples/pods/image-volumes-subpath.yaml](https://kubernetes.io/examples/pods/image-volumes-subpath.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: image-volume
spec:
  containers:
  - name: shell
    command: ["sleep", "infinity"]
    image: debian
    volumeMounts:
    - name: volume
      mountPath: /volume
      subPath: dir
  volumes:
  - name: volume
    image:
      reference: quay.io/crio/artifact:v2
      pullPolicy: IfNotPresent
```
