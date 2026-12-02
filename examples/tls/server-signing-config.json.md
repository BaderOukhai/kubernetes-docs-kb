# tls/server-signing-config.json

> Source: [https://kubernetes.io/examples/tls/server-signing-config.json](https://kubernetes.io/examples/tls/server-signing-config.json) · example file from the Kubernetes docs (content/en/examples)

```json
{
    "signing": {
        "default": {
            "usages": [
                "digital signature",
                "key encipherment",
                "server auth"
            ],
            "expiry": "876000h",
            "ca_constraint": {
                "is_ca": false
            }
        }
    }
}
```
