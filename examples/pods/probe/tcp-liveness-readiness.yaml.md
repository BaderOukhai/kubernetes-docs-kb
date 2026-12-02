# pods/probe/tcp-liveness-readiness.yaml

> Source: [https://kubernetes.io/examples/pods/probe/tcp-liveness-readiness.yaml](https://kubernetes.io/examples/pods/probe/tcp-liveness-readiness.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: goproxy
  labels:
    app: goproxy
spec:
  containers:
  - name: goproxy
    image: registry.k8s.io/goproxy:0.1
    ports:
    - containerPort: 8080
    readinessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 10
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 10
```
