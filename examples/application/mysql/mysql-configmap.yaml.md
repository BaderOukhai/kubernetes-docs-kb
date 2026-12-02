# application/mysql/mysql-configmap.yaml

> Source: [https://kubernetes.io/examples/application/mysql/mysql-configmap.yaml](https://kubernetes.io/examples/application/mysql/mysql-configmap.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql
  labels:
    app: mysql
    app.kubernetes.io/name: mysql
data:
  primary.cnf: |
    # Apply this config only on the primary.
    [mysqld]
    log-bin
  replica.cnf: |
    # Apply this config only on replicas.
    [mysqld]
    super-read-only
```
