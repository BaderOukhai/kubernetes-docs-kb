# pods/probe/pod-with-http-healthcheck.yaml

> Source: [https://kubernetes.io/examples/pods/probe/pod-with-http-healthcheck.yaml](https://kubernetes.io/examples/pods/probe/pod-with-http-healthcheck.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-with-http-healthcheck
spec:
  containers:
  - name: nginx
    image: nginx
    # defines the health checking
    livenessProbe:
      # an http probe
      httpGet:
        path: /_status/healthz
        port: 80
      # length of time to wait for a pod to initialize
      # after pod startup, before applying health checking
      initialDelaySeconds: 30
      timeoutSeconds: 1
    ports:
    - containerPort: 80
```
