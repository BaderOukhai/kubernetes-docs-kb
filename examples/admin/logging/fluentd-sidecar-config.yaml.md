# admin/logging/fluentd-sidecar-config.yaml

> Source: [https://kubernetes.io/examples/admin/logging/fluentd-sidecar-config.yaml](https://kubernetes.io/examples/admin/logging/fluentd-sidecar-config.yaml) · example file from the Kubernetes docs (content/en/examples)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluentd-config
data:
  fluentd.conf: |
    <source>
      type tail
      format none
      path /var/log/1.log
      pos_file /var/log/1.log.pos
      tag count.format1
    </source>

    <source>
      type tail
      format none
      path /var/log/2.log
      pos_file /var/log/2.log.pos
      tag count.format2
    </source>

    <match **>
      type google_cloud
    </match>
```
