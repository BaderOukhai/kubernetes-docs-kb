# ShardedListAndWatch

> Source: [https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ShardedListAndWatch/](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/ShardedListAndWatch/) · Kubernetes v1.37 official docs (kubernetes/website) · type: feature_gate

Enable support for the `shardSelector` parameter on **list** and **watch** requests,
allowing clients to receive a filtered subset of objects based on hash ranges of
metadata fields (such as UID). See
[Sharded list and watch](https://kubernetes.io/docs/reference/using-api/api-concepts/#sharded-list-and-watch)
for more details.
