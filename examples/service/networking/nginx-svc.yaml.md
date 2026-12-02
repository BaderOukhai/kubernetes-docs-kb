# service/networking/nginx-svc.yaml

> Source: [https://kubernetes.io/examples/service/networking/nginx-svc.yaml](https://kubernetes.io/examples/service/networking/nginx-svc.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nginx
  labels:
    run: my-nginx
spec:
  ports:
  - port: 80
    protocol: TCP
  selector:
    run: my-nginx
```
