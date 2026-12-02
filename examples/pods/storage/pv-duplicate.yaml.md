# pods/storage/pv-duplicate.yaml

> Source: [https://kubernetes.io/examples/pods/storage/pv-duplicate.yaml](https://kubernetes.io/examples/pods/storage/pv-duplicate.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml

apiVersion: v1
kind: Pod
metadata:
  name: test
spec:
  containers:
    - name: test
      image: nginx
      volumeMounts:
        # a mount for site-data
        - name: config
          mountPath: /usr/share/nginx/html
          subPath: html
        # another mount for nginx config
        - name: config
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
  volumes:
    - name: config
      persistentVolumeClaim:
        claimName: task-pv-claim
```
