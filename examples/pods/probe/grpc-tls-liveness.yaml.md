# pods/probe/grpc-tls-liveness.yaml

> Source: [https://kubernetes.io/examples/pods/probe/grpc-tls-liveness.yaml](https://kubernetes.io/examples/pods/probe/grpc-tls-liveness.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: grpc-tls-app
spec:
  containers:
  - name: app
    image: registry.k8s.io/e2e-test-images/agnhost:2.40
    command: ["/agnhost", "grpc-health-checking", "--port=8443"]
    ports:
    - containerPort: 8443
    livenessProbe:
      grpc:
        port: 8443
        mode: TLS
      initialDelaySeconds: 5
      periodSeconds: 10
```
