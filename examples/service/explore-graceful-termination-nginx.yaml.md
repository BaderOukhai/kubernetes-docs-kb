# service/explore-graceful-termination-nginx.yaml

> Source: [https://kubernetes.io/examples/service/explore-graceful-termination-nginx.yaml](https://kubernetes.io/examples/service/explore-graceful-termination-nginx.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```
