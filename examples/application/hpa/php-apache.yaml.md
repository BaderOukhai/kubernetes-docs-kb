# application/hpa/php-apache.yaml

> Source: [https://kubernetes.io/examples/application/hpa/php-apache.yaml](https://kubernetes.io/examples/application/hpa/php-apache.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```
